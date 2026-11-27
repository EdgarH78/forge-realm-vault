---
Summary: The `apps/orchestrator` service — a Temporal worker running ADK agents that **replaced** the worker's hand-rolled agent pipeline ([[MapForgeAgent]] / [[PhaseOrchestrator]] / [[AgenticImageGenerationPipeline]]) for map-forge and asset-forge. Both are **cut over** in dev/`main` (the worker's agent code is deleted — #611/#613); the remaining work is prod / Temporal Cloud (Phase 4). All-TypeScript: official `@google/adk` + the Temporal TS SDK. Pub/Sub stays both ingress (request topics → start / signal workflows) and egress (events topic, byte-identical envelopes) so the API↔UI contract is unchanged; the `agent_runtime` DB stays system-of-record, Temporal history is ops-only. See `.ai/plans/2026-06-09-adk-temporal-migration/`.
Tags: #service #orchestrator #temporal #adk #migration #atlasforge
---

# Orchestrator-Service

## Why it exists
The worker's agent pipeline was hand-rolled: a bespoke [[PhaseOrchestrator]] state machine, custom retry loops in [[AgenticImageGenerationPipeline]], manual resume-via-DB-state, and a web of auditing decorators (~32k LOC). It worked but was brittle and had no durable-execution story — a crash or deploy mid-generation lost in-flight work. The orchestrator **replaced** the *agents* with **ADK** (the agent loop, tool-calling, structured output, multimodal) and the *runtime* with **Temporal** (crash/upgrade-safe durable execution, child-workflow fan-out, mid-job upgrades); the worker's agent code (`apps/worker/src/agents/**`, the standalone image-gen handler, `AgenticImageGenerationPipeline`) is now **deleted** (#583 / #611 / #613). The slim worker survives only for its timers (Patreon credit grants + audit/asset retention — see [[Worker-Service]]); upload ingestion and map export moved here in retire-worker-and-image-service PR-5.

It also hosts the [[CreditSystem]] Temporal surface: the ledger activities (`canAfford` pre-checks, charges, run hold and settle, AI cost recording) used by the generation workflows, and three ledger Schedules: daily expiry (`expireCohortsWorkflow`), hourly orphaned-hold settle, and the daily ledger invariant check. Since retire-worker PR-6 it also runs the jobs that were worker timers, as Schedules in `schedules/registerSchedules.ts` (UTC calendars, `SKIP` overlap, ids are stable and a spec change needs delete + re-create): `credit-outbox` (`creditOutboxWorkflow` → `drainCreditOutbox`, every 2h at :45; claims `forgerealm_auth.credit_outbox` batches through `AUTH_OUTBOX_DATABASE_URL` until empty, grants via `IAccountAdmin.grantCredits`, exactly-once from the ledger key `patreon:<user>:<chargedSecond>`; `DisabledCreditOutbox` when the URL is unset), `audit-retention-daily` 04:00 and `asset-retention-daily` 04:15 (`runAuditRetention` / `runAssetRetention` with `asOf` = run start; each takes its `pg_advisory_lock` on one client via `withAdvisoryLock`, never `pool.query`). All ledger I/O is activities-only so workflows stay deterministic ([[Temporal-Workflow-Activity-Boundary]]). In production the hourly sweep's `credits.hold.sweep_completed` line doubles as the orchestrator's liveness signal (the "orchestrator stalled" alert, `infra/alerts/`).

## Topology (API contract unchanged)
- **Ingress** — the orchestrator consumes the SAME Pub/Sub request topics the worker did (`atlas-agent-requests`, `atlas-image-gen-requests`, and since PR-5 `atlas-asset-ingest-requests` / `atlas-map-export-requests`). A `create` starts a workflow keyed `workflowId = generationId`; `message` / `approve` become Temporal **signals** to the running workflow. The [[API-Service]] keeps publishing to those topics; every message carries an API-signed job token that the ingress verifies against its job type and the message's id before it starts, signals or cancels anything (Orchestrator JWT Trust PR-5, see [[PubSub-Topology]]).
- **Upload ingestion and map export (PR-5)** — `startJobIngresses` wires `AssetIngestIngress` and `MapExportIngress` (job token verified, `userId` from its `sub`, malformed or unauthenticated messages dropped with a warn) to `TemporalJobGateway`, which starts `assetIngestWorkflow` (`asset-ingest-<ingestId>`) or `mapExportWorkflow` (`map-export-<jobId>`) with `REJECT_DUPLICATE`. Each runs one coarse activity on the main queue: `ingestAsset` (idempotency key `ingest:<ingestId>`; `AssetIngestionService` copies staging, creates the asset, then deletes staging) and `exportMap` (`MapExportProcessor` over `IImageTranscoder` / `Dd2vttAssembler`). Validation and missing-source errors are non-retryable; a failure ends in the worker's `error` event, not a failed workflow. Events keep the worker payloads through `publishEvent` (`source` `asset-ingest` / `map-export`). The export input carries the walls, so it warns above 1.5 MB (Temporal's 2 MB payload cap).
- **Egress** — activities write the SAME SSE event envelope (`{source, traceId: generationId, generationId, ...data, timestamp}`) to a Postgres event log, not Pub/Sub: `source: 'map-forge'` goes to `agent_runtime.generation_event_log` (`logMapForgeEvent`), everything else to `agent_runtime.job_event_log` with the job owner's `userId` (`publishEvent`, `ActivityDeps.jobEventLog`, dungeondraft-pack-imports PR-1). The API streams both logs as SSE. Workflows still pass `topic` / `eventsTopic`, unused until the events topics are torn down. See [[PubSub-Topology]].
- **Prod** runs against **Temporal Cloud** (namespace `atlasforge-prod.bbewr`, API key over TLS, via `config/temporalConnection.ts`; `NODE_ENV=production` without a key fails at boot) as the Cloud Run worker pool `atlasforge-orchestrator` (Forge Credits PR-17); **local dev** runs the Temporal stack in Docker Compose (ports 7233 gRPC / 8233 UI).

## Layout (boundary by location)
```
apps/orchestrator/src/
  worker.ts        # composition root: builds deps, registers createActivities(deps) on two
                   #   Workers (`orchestrator` queue + throttled `gemini-image-gen` queue)
  config/          # boot-time env assertions (pure, injected env, so testable —
                   #   worker.ts itself is coverage-excluded live-IO bootstrap)
  workflows/       # DETERMINISTIC only — no I/O, no Date, no adk/genai imports
  activities/      # all non-determinism: ADK agents, clients, side-effects
    createActivities.ts  # the closure-DI factory
  ingress/         # Pub/Sub request subscribers → Temporal start/signal gateways
  schedules/       # registers the ledger, credit-outbox and retention Schedules
  api/             # ApiClient: the orchestrator's calls to the API as a user (fresh service token per call)
  render/          # render-service client (renderRoom; only the flag-off per-room eval uses it)
  shared/          # idempotency util + repository, event envelope builder
  db/  pubsub/     # agent_runtime + app DB pools, Pub/Sub client bootstraps (IO, coverage-excluded)
```
The contracts that govern this code live in [[Temporal-Workflow-Activity-Boundary]].

## Reaching user data (Orchestrator JWT Trust)
- **Asset reads go through the API**, never the app DB (PR-2). `ApiClient` (`api/ApiClient.ts`) implements `IAssetReader.getAsset(userId, assetId)` → `{ kind: 'found', asset } | { kind: 'not-found' }` as one `GET /api/assets/:id` (D3, no batch route), so the API's owner check decides; another user's asset looks missing. Each call mints a fresh 5-minute service token (`aud: atlasforge-api-service`, `sub = userId`); no token ever enters workflow input or history. 5xx/401/403/429 and bad bodies throw `ApiError` (not marked non-retryable); network errors and timeouts (30 s) propagate. Temporal retries them only where the activity lets them out (`resolveAssetInfo`, `cropReferenceRegion`); the degrading image activities, `signReferenceImage` and the image-gen ingress swallow them, as they did a failed DB read.
- Consumers: `AssetImageResolver` (built per call in `createActivities` for the input's `costContext.userId` / `userId`), `resolveAssetInfo` and `signReferenceImage` (inputs carry `userId`), `renderRoom`'s inline bundle (`userInlineAssetReader`), and the image-gen ingress's `ReferenceAssetResolver`. Bytes still come from object storage by the returned path.
- `API_BASE_URL` is a boot requirement (`assertOrchestratorConfig`): unset, every read would fail and the reading activities would degrade into a green run with empty rooms.
- `AssetRepositoryPostgres` remains only for the DF1 writers (asset persistence, intermediates, ingest).
- **Import quota goes through the API** (PR-4): `ApiClient` implements `IPackImportQuota.chargeQuota(userId, importId, newBytes)` → `{ kind: 'charged', charge } | { kind: 'refused', status, reason }` over `POST /api/service/pack-imports/:importId/quota-charge`. 400/404/409 are refusals, which `finalizePackImport` turns into a non-retryable `invalid_import`; anything else is a retryable `ApiError`. The API checks that the import is the user's. `InternalApiClient`, `INTERNAL_API_BASE_URL` and `INTERNAL_API_SECRET` are gone.

## System-of-record
The `agent_runtime` Postgres DB remains the authoritative store for generation status + the audit stage/action/artifact tree that the [[Review-Service]] reads. The audit recorder + retention repos were **extracted to the shared `@atlasforge/agent-runtime` package** so api / worker / orchestrator import it cleanly — resolving the worker's old cross-app `apps/api/src` import (cf. [[Worker-Service]]). Temporal's own event history is **internal durability only** — never read by the API. Anything that must survive a restart is an artifact, not just a Temporal variable.

## Mapping to what it replaced
| Was (`apps/worker`, deleted #611/#613) | Orchestrator |
|---|---|
| [[MapForgeAgent]] handleCreate/Message/Approve | `mapForgeParentWorkflow` + Pub/Sub→signal ingress |
| [[PhaseOrchestrator]] + the `*Phase` chain | nested child workflows (parent → `levelWorkflow` → `roomWorkflow` for discovery; then the parent fans out deduped `assetForgeWorkflow` children, runs the `compileRoom` activity per room, and flag-gated `roomEvalWorkflow` children) |
| [[AgenticImageGenerationPipeline]] | the Asset-Forge workflow + ADK agents (coarse activities) |
| `withConcurrency` manual fan-out | Temporal child-workflow fan-out (`executeChild` + `allSettled`) |

Pure modules (`DungeonIRCompiler`, validators, geometry kernels) were extracted **verbatim** into the shared `@atlasforge/map-ir` package — no runtime coupling, imported by the orchestrator activities.

## Status
**Phases 0–3 landed on `main`.** Phase 0 (Temporal stack + idempotency/credit/event/audit primitives), Phase 1 (Asset-Forge cut over — orchestrator owns `atlas-image-gen-requests`, #583), Phase 2 (Map-Forge nested workflow tree cut over — orchestrator owns `atlas-agent-requests`, #611), Phase 3 (worker agent code deleted #613; the live API+SSE integration harness rebuilt #614). Proven **live end-to-end**: a real map ran planning → images → compile → validate → commit and produced a committed map. **Phase 4** (prod / Temporal Cloud) is Forge Credits PR-16 and PR-17: the orchestrator deploys as a Cloud Run worker pool against Temporal Cloud. Full plan + live status: `.ai/plans/2026-06-09-adk-temporal-migration/README.md` (§0 tracker).
