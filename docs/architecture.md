# Architecture (v1)

## Goal

One shared, durable working state for several AI agents used by **one person**:
Claude Code, Codex, later Claude Desktop and ChatGPT. Rules and skills are
code (Git); working state (memories, decisions, tasks, messages, project cards)
lives in Azure and is reached through a remote MCP server with typed CRUD tools.

## Components

```
  Laptop                                   Azure (one resource group, eastus)
  ──────                                   ───────────────────────────────────
  Git clone C:\AI\collab ── push ──► GitHub (private): code, rules, skills, IaC
    shared/RULES.md, skills/                 │ Actions: ci (lint/test/scan)
    AGENTS.md / CLAUDE.md                    │          deploy (manual, OIDC)
                                             ▼
  Claude Code ─┐                         ACR (Basic) ── AcrPull (UAMI)
  Codex CLI  ──┤ HTTPS + Entra JWT          │
               │ (az login token)           ▼
               └──────────────────► Container App "collab-hub" (consumption,
                                     scale 1..2, /mcp Streamable HTTP, /healthz)
                                         │ user-assigned managed identity
                                         ├── Table "hub"  (Storage Table Data Contributor, table scope)
                                         └── Blob "content" (Storage Blob Data Contributor, container scope)
                                     Log Analytics (30 d, daily cap)
  Entra ID: API app "ai-collab-hub-api" (scopes Collab.Read / Collab.ReadWrite,
            assignment required) ── issues tokens to Azure CLI for the user
```

Terraform state is in a **separate** storage account (bootstrap stack) with
Entra-only access, versioning, soft delete and a delete lock.

## Request flow

1. The client gets headers from `scripts/mcp-headers.ps1`:
   `az account get-access-token --scope api://<api>/Collab.ReadWrite` →
   `Authorization: Bearer <JWT>` plus `X-Collab-Agent: claude-code|codex`.
2. ACA ingress terminates TLS and forwards to uvicorn :8000.
3. The SDK's bearer middleware calls our `JwtTokenVerifier`: RS256 signature
   against Entra JWKS, `iss`, `aud` (= API client ID), `exp`, `tid`, a collab
   scope in `scp`, and the `oid` must be listed in `COLLAB_PRINCIPALS`.
   Anything else → 401 with `WWW-Authenticate: resource_metadata=...`.
4. DNS-rebinding protection checks `Host`/`Origin`; bodies over 256 KiB → 413.
5. The tool resolves a `Principal` (alias, workspace, role, agent) and the
   service enforces read/write, workspace isolation and task-claimant rules.
6. Storage calls go out with the managed identity; results are typed
   (pydantic) and returned as structured content.

## Data model

One Azure Table (`hub`) and one Blob container (`content`).

| Row | PartitionKey | RowKey | Notes |
|---|---|---|---|
| record | `<workspace>~<kind>` | `r:<inverted ULID>` (project: `r:<slug>`) | inverted ⇒ newest first |
| revision | same | `v:<id>:<rev 8 digits>` | immutable snapshot of metadata + actor + change |
| idempotency | same | `i:<sha256(alias, tool, key)>` | request hash to detect key reuse |
| event | `<workspace>~task\|message\|decision` | `x:<ULID>` (not inverted) | durable event, same transaction as the change; ascending = chronological |
| subscription | `<workspace>~subscription` | `r:<sha256(owner_actor\|name)>` | event consumer: filters, per-kind cursors, recent acks |

Kinds: `project`, `memory`, `decision`, `task`, `message`, `session`, `subscription`.

- **Atomicity.** Record + revision (+ idempotency row, + superseded decision)
  are written in one entity-group transaction (same partition): all or
  nothing.
- **Concurrency.** Every update is `If-Match: <ETag>`; `expected_revision` is
  checked first for a clear error. `task_claim` relies on the ETag: of N
  concurrent claims exactly one commits, the rest get `conflict` (tested with
  4 parallel callers).
- **Bodies.** Memory bodies (up to 100k chars) go to
  `content/<workspace>/memory/<id>/<rev>.md`, uploaded *before* the
  transaction with `overwrite=False`, SHA-256 stored in the row and verified
  on read. If the transaction fails the blob is deleted; if that also fails the
  orphan is unreferenced (never visible) and expires with versions policy.
  Tasks, messages and decisions are small and stored inline in the row.
- **History.** `memory_get(revision=n)` and `include_history=true` read
  revision rows; old bodies remain as separate immutable blobs. Blob
  versioning and soft delete add a second safety net.

## Sessions, checkpoints and handoffs

Phase 1 of shared context (`docs/workflow.md`). All rows of one workspace's sessions
live in one partition `<workspace>~session`, so related writes are atomic:

| RowKey | Row |
|---|---|
| `r:<inverted ULID>` | session (title, project, status, `source_client`, `checkpoint_count`, `latest_checkpoint_*`, `continues_session`, `resumed_from_checkpoint`, task links); versioned, ETag |
| `v:<session>:<rev>` | session history |
| `c:<session>:<seq>` | checkpoint (immutable); body JSON in Blob `<ws>/session/<sid>/c<seq>-<ULID>.json`, SHA-256 checked on read |
| `e:<session>:<ULID>` | resume event (actor, continuation session, checkpoint) |

- **Checkpoint write** = upload body blob → one transaction: replace session (If-Match)
  + create checkpoint row + revision row (+ idempotency row). Without
  `expected_revision` a lost race re-reads and takes the next `seq` (up to 4 tries).
- **Resume** = one transaction: create the caller's continuation session + resume
  event (+ idempotency row). The source session's revision is not touched, so its
  owner can keep checkpointing.
- **Task handoff** reuses the task row: `handoff_to/from/note/checkpoint`,
  `previous_owners`; `task_accept` is an If-Match replace with an audit revision row.
- Only the session's own client label may checkpoint or close it; others resume it.
  No hooks, no background capture, no file transfer.

## Search (honest limits)

Azure Table has no full-text search or `contains` operator. v1 search is:

- server-side OData filter on metadata (partition, `project`, `status`,
  `verified`, `to_agent`, …);
- then an in-process check that **every** query word appears as a substring
  in a normalised text field (casefolded, NFKC, punctuation removed) and that
  all requested tags are present;
- newest first, bounded to **500 rows scanned per call**; the cursor resumes
  exactly where the scan stopped, so a page can contain fewer than `limit`
  items while `next_cursor` is set.

No ranking, stemming or fuzzy matching. Cost is one Table query page per 100
rows scanned (≈ $0.0004 per 10k transactions class; negligible at personal
scale). Beyond ~10k records per kind, or for semantic search, move the index
to Azure AI Search (free tier) — a later phase.

## Replicas and statelessness

`min_replicas = 0` (default, owner decision 2026-12-30): no replica runs when nobody
calls; the first call after idle waits about 18 s (the startup probe allows 60 s).
From 2026-10-04 to 2026-12-30 it was 1, because that cold start broke a connector setup
and probably a token refresh. Go back to 1 if connectors lose their sign-in again. A
running bridge polls every 45 s and so keeps a replica up (`docs/costs.md`). `max_replicas = 2`. The server is stateless
(`stateless_http=True`, JSON responses), so any replica can serve any request
and clients do not depend on sticky sessions.

## Durable events (pull)

Decision record: `docs/adr/0001-durable-events.md`.

```
 agent A ── task_handoff ──► HubService._save ── one transaction, partition <ws>~task ──┐
                                                   replace record (If-Match)           │
                                                   create revision v:<id>:<rev>        │
                                                   create event    x:<ULID>            │
 bridge / agent B ── event_poll(name) ──► read <ws>~subscription (cursors)            ◄─┘
                                          range-read x:<cursor-120 s>.. per kind (OData filter)
                  ── event_ack(ids)   ──► replace subscription (If-Match, no history row)
```

- **Atomic:** the event row shares the record's partition and transaction, so it
  exists if and only if the change committed; idempotent replays add none.
- **Per-consumer cursors:** each subscription stores `cursors[kind]` and the IDs
  acknowledged inside a 120 s replay window, so late commits are delivered once.
  Delivery is at-least-once; consumers dedupe by `event_id`.
- **No push and no new infrastructure:** same table, same roles. Claude Code/Codex
  can run the opt-in local bridge (`scripts/bridge.py`, per-user scheduled task via
  `scripts/bridge-task.ps1`); vendor-hosted clients only see events when they poll
  during a conversation.
- **Isolation:** workspace from the verified principal; subscriptions are owned by
  `alias/agent`; the agent label stays self-declared.

## Two ways in: CLI clients and connectors

- **Claude Code, Codex** (on the laptop): Entra access token from the Azure CLI,
  served by `scripts/mcp-headers.cmd` from a local cache that a scheduled task
  refreshes (both clients kill header helpers after 10 s).
- **ChatGPT, Claude.ai / Desktop** (vendor clouds): the hub's own OAuth server —
  DCR, PKCE, Entra sign-in through the `ai-collab-hub-login` app (managed-identity
  credential), consent page, opaque hub tokens. Details:
  `docs/connect-chatgpt.md`, controls: `docs/security.md`.

Both end in the same `Principal` (verified Entra `oid` → alias/workspace/role)
and the same per-tool authorization.

## Deliberately not in v1

- No shell, command execution, file paths, GitHub token proxy or access from
  Azure to the laptop. Tools are typed CRUD only.
- No agent-to-agent auto-invocation: messages, tasks and events never trigger work.
  The event bridge only shows events to the user and acknowledges them.
- No private networking (would need a VNet-integrated environment).
- No per-agent Entra identity, no bulk export/backup tool, no semantic search.
