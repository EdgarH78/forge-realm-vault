---
Summary: **RETIRED** (retire-worker-and-image-service PR-7): `apps/worker/`, `Dockerfile.worker`, the `build-worker`/`push-worker`/`deploy-worker` Cloud Build steps, the compose `worker` service and its mcp-debugger (9304) are deleted. Every job it once ran is in [[Orchestrator-Service]]: map-forge and image-gen (Phase 1, #611/#613), upload ingestion and map export (PR-5 workflows behind Pub/Sub ingresses), and the credit outbox and audit/asset retention (PR-6 Temporal Schedules). Asset reprocess was deleted outright in PR-4. The orchestrator's dev env file moved from `apps/worker/.env.local` to `apps/orchestrator/.env.local`. The prod `atlasforge-worker` Cloud Run service (health-only since PR-6) stays until the refactor's teardown. The rest of this note is history. Was: The (now slim) background processor. No API surface (only a bare health-check listener for Cloud Run). **Subscribes to no Pub/Sub topics any more:** upload ingestion and map export moved to [[Orchestrator-Service]]'s `assetIngestWorkflow` / `mapExportWorkflow` in retire-worker-and-image-service PR-5. (Asset reprocess and its `AssetReprocessHandler` were deleted with the image-service in retire-worker-and-image-service PR-4.) **The agentic image-gen and map-forge handlers moved to [[Orchestrator-Service]]** (image-gen in Phase 1; map-forge at cutover #611, agent code deleted #613) — the worker no longer subscribes to `atlas-image-gen-requests` or `atlas-agent-requests`, and no longer calls [[RenderService]]. **Runs no jobs since PR-6:** the Patreon credit outbox poller and the audit/asset retention timers became [[Orchestrator-Service]] Temporal Schedules (`credit-outbox`, `audit-retention-daily`, `asset-retention-daily`). Only the health listener remains; PR-7 deletes the worker. Makes no synchronous HTTP calls to other services.
Tags: #service #worker #pubsub #background #retired #atlasforge
---

# Worker-Service

> **Retired.** Deleted from the repo in retire-worker-and-image-service PR-7. By then it had no subscriptions (PR-5), no timers (PR-6) and only a health listener. Nothing in the repo depends on it. The sections below describe the last state of the service before deletion; read them as history.

## Stack & bootstrap

`apps/worker/` is TypeScript 5.5 + Node 22-slim (`Dockerfile.worker`). `apps/worker/src/index.ts`:

1. Load dotenv.
2. (No Pub/Sub client since PR-5.)
3. (No Postgres pools, storage, or ledger since PR-6.)
4. (No prompt-store wiring any more — it went with the map-forge pipeline at the 2f cutover; compose still sets `PROMPTS_PATH`.)
5. (`ImageGenerationServiceV2`, `MapForgeAgent`, `AssetIngestionService`, `MapExportProcessor` and, since PR-6, `CreditOutboxPoller` were removed — those paths now run in [[Orchestrator-Service]].)
6. (No subscriptions since PR-5.)
7. (No timers since PR-6.)
8. Open a bare health-check HTTP listener on `PORT` (default 8080) answering `200 ok` to every request — needed for Cloud Run's startup probe. No routes.

## Subscriptions

None since retire-worker-and-image-service PR-5.

> **Moved to [[Orchestrator-Service]]:** `atlas-image-gen-requests-sub` (Phase 1), `atlas-agent-requests-sub` (map-forge cutover #611, #613), and in PR-5 `atlas-asset-ingest-requests-sub` (was `AssetIngestionService.processIngest`, now `AssetIngestIngress` → `assetIngestWorkflow` → `ingestAsset`) and `atlas-map-export-requests-sub` (was `MapExportProcessor`, now `MapExportIngress` → `mapExportWorkflow` → `exportMap`). The orchestrator copies verify the JWT the API now forwards and take the owner from its subject; the worker's `TEST_USER_ID` fallback is gone.

## Sync HTTP clients

None. The last one, `IMAGE_SERVICE_URL` → [[ImageService]] (`ImageServiceProcessingClient`, used only by the reprocess handler), was deleted in retire-worker-and-image-service PR-4 together with `GeminiVisionBoundingBoxClient`. The worker's direct-to-Gemini generation path and its [[RenderService]] client (`RenderClient`, formerly used by the deleted `SelfEvalAndFixPhase` to capture per-room PNGs) both moved to [[Orchestrator-Service]] — generation is now the `generateAndProcess` activity, per-room rendering the `renderRoom` activity (mints its own per-call render JWT).

## JWT in message envelopes

The [[API-Service]] publishes request messages with the originating user's JWT embedded in the envelope (ingest and export too, since PR-5). The worker verifies none and consumes none: `apps/worker/src/auth.ts` was deleted in PR-4. `verifyToken` lives on in `@atlasforge/shared/auth` for the orchestrator's ingresses.

## Cron jobs

None since retire-worker-and-image-service PR-6. The three timers moved to [[Orchestrator-Service]] as Temporal Schedules: `CreditOutboxPoller` (hourly) became `creditOutboxWorkflow` → `drainCreditOutbox` every 2h; `startAuditRetentionJob` / `startAssetRetentionJob` (boot + 24h) became `auditRetentionWorkflow` / `assetRetentionWorkflow` at 04:00 / 04:15 UTC.

> **Credit expiry is NOT here anymore.** The old `startExpiryCronJob` (`setInterval` + advisory lock, burning expired cohorts) was removed — expiry is now a daily **Temporal Schedule** (`expireCohortsWorkflow`) in [[Orchestrator-Service]], and balances live in the owned ledger database. See [[CreditSystem]].

## Cross-package imports

The shared Postgres repositories (`AssetRepositoryPostgres`, `AssetFileRepositoryPostgres`, `UserStorageLimitsRepositoryPostgres`, …) now live in the `@atlasforge/asset-infra` package, and `AuditTreeRetentionRepositoryPostgres` in `@atlasforge/agent-runtime`; `AssetRetentionRepositoryPostgres` moved from `apps/api` into `@atlasforge/asset-infra` in PR-6, so no app reaches into another's `src/` any more. The `@atlasforge/schema` package defines the *interfaces* (`IAssetRepository`, etc.); the *Postgres implementations* are shared between the API and worker rather than duplicated. See [[Architecture-Decoupling]] §3 for the repository-pattern rule.

## Deployment topology

Cloud Run service (`deploy-worker`: `--no-allow-unauthenticated`, 1 GiB / 2 CPU, `--min-instances=1`, `--max-instances=5`, `--no-cpu-throttling`; no `--concurrency` flag, so Cloud Run's default applies). No public ingress — the only HTTP listener is the health check. No inbound work since PR-5 and no timers since PR-6; no outbound connections. `AUTH_OUTBOX_DATABASE_URL` moved to the orchestrator's `--set-secrets`.
