---
Summary: Seven request topics (pack import added by dungeondraft-pack-imports PR-9), five events topics (plus DLQ) wire the service mesh. Every long-running operation has a **request** topic ([[Orchestrator-Service]]'s ingresses subscribe; the retired [[Worker-Service]] used to) and usually an **events** topic, which nothing reads any more: SSE events go through Postgres event logs (see Durability). The "DB write is truth, Pub/Sub is liveness" rule from [[Architecture-Decoupling]] §4 applies — every consumed event also writes a row to `generation_events` so a reconnecting subscriber can reconstruct history. Local dev uses the GCP cloud-sdk emulator on port 8085 with topics auto-created on container start; prod provisions through [[Deployment]]'s `ensure-pubsub` step.
Tags: #pubsub #service-mesh #events #atlasforge
---

# PubSub-Topology

## The pairs

From `docker-compose.yml`'s `pubsub-setup` container in local dev, and from `cloudbuild.yaml`'s `ensure-pubsub` step in prod ([[Deployment]]):

| Request topic | Events topic | Purpose |
|---|---|---|
| `atlas-agent-requests` | `atlas-agent-events` | [[MapForgeAgent]] lifecycle: create, message, approve. Consumed by [[Orchestrator-Service]] (`startMapForgeIngress`). Since chore `map-forge-sse-multi-instance`, map-forge events go to the Postgres event log instead (see Durability). **The topic is still published to**: Map Forge's asset-forge child workflows inherit the parent's `eventsTopic` and emit `source: 'asset-forge'` events there, which nothing reads. Do not delete the topic, or those emits fail and retry. `atlas-agent-events-sub` has no consumer; cloudbuild no longer creates it, and the existing prod subscription is removed by hand |
| `atlas-asset-ingest-requests` | `atlas-asset-ingest-events` | Uploaded-asset processing — see [[AssetStorage]]. Consumed by [[Orchestrator-Service]] (`AssetIngestIngress` → `assetIngestWorkflow`, retire-worker-and-image-service PR-5); the message carries a job `token` (`asset-ingest`, `ingestId`) |
| `atlas-asset-build-requests` | — | **Orphan**: still provisioned (compose + cloudbuild) but no code publishes or subscribes to it |
| `atlas-image-gen-requests` | `atlas-image-gen-events` | [[AgenticImageGenerationPipeline]] runs. Consumed by [[Orchestrator-Service]] (`startImageGenIngress`) |
| `atlas-map-export-requests` | `atlas-map-export-events` | Map exports (PNG / WEBP / JPEG / dd2vtt). Consumed by [[Orchestrator-Service]] (`MapExportIngress` → `mapExportWorkflow`, PR-5); the message carries a job `token` (`map-export`, `jobId`) and an untrusted `userId` |
| `atlas-pack-import-requests` | — | Dungeondraft pack imports (dungeondraft-pack-imports PR-9). The API's `POST /api/pack-imports/:id/commit` publishes `{ source: 'pack-import', importId, format, token, traceId, timestamp }`; [[Orchestrator-Service]] (`PackImportIngress`) verifies the job token (`pack-import`, `importId`) and starts `packImportWorkflow` as `pack-import-<importId>`. No events topic: progress goes to `job_event_log` and streams from `GET /api/pack-imports/:id/events`. The e2e API points at a missing `atlas-pack-import-requests-e2e` |
| `atlas-asset-reprocess-requests` | `atlas-asset-reprocess-events` | **Retired** (retire-worker-and-image-service PR-4): the API route, worker handler and the compose/cloudbuild provisioning are deleted; nothing publishes or subscribes. The prod topics and `atlas-asset-reprocess-requests-sub` remain until the refactor's teardown, run by hand |
| — | `atlas-tier-change-events` | Patreon tier changes, published outside this repo (forgerealm-auth). **No consumer**: `CreditSyncService` was removed in Forge Credits PR-9; paid charges now reach the orchestrator's `credit-outbox` Schedule through `forgerealm_auth.credit_outbox` ([[CreditSystem]]). Not provisioned by compose or cloudbuild |

Subscriptions append `-sub` (e.g. `atlas-agent-requests-sub`, `atlas-agent-events-sub`). Prod creates a sub for every request topic and none for events topics (the API streams Postgres event logs instead). Local dev still creates `atlas-agent-events-sub` and four `*-events-e2e-sub` subs; the agent-events ones have no consumer.

## Envelope shape

Every message — request and event — carries the same outer envelope:

```json
{
  "source": "map-forge" | "asset-ingest" | "image-gen" | ...,
  "traceId":      "<uuid>",
  "generationId": "<uuid>",
  "timestamp":    "ISO 8601",
  ...payload
}
```

`traceId` and `generationId` are usually the same UUID; they're the join key the [[UI-Service]] and the [[API-Service]] SSE relay filter on. Every request envelope carries a **job token** in `token` (Orchestrator JWT Trust S1, D2, PR-5): the API signs it at publish time with `mintJobToken({ userId, jobType, jobId })` (`@atlasforge/shared/auth`; HS256, `iss: forgerealm-auth`, `aud: atlasforge-orchestrator`, claims `sub`, `job_type` ∈ map-forge/image-gen/map-export/asset-ingest/pack-import, `job_id`, 1-hour life). It replaced the caller's forwarded session JWT, so session tokens no longer sit in Pub/Sub retention or dead-letter topics. The API signs only after it has authorized the caller for that job (an owner check, or an id it generated). The [[Orchestrator-Service]] ingress runs `verifyJobToken(token, { jobType, jobId })` on **every** message, Map Forge `message`/`approve`/`cancel` included, and drops (acks with a warn) a missing, invalid, expired, session, service, or other-job token. The workflow's `userId` is the verified `sub`, never the body's; the token never enters workflow input (S2). A Pub/Sub backlog older than an hour drops the job.

## The request lifecycle

The canonical flow for any long-running operation:

1. **HTTP in.** Client `POST /api/{operation}` to [[API-Service]]. Auth middleware validates the JWT and decorates `request.user`.
2. **Publish request.** API constructs the message envelope (including a job token signed for this user and job), publishes to `atlas-X-requests`, returns 202 / `{ ingestId | generationId, status: 'processing' }` synchronously. HTTP round-trip is done.
3. **Orchestrator consumes.** [[Orchestrator-Service]]'s ingress subscription on `atlas-X-requests-sub` receives the message, verifies the job token for the topic's job type and the message's id (`verifyJobToken`, `@atlasforge/shared/auth`), dispatches to the handler.
4. **Orchestrator emits events.** The handler publishes progress events to `atlas-X-events` as work proceeds. Every event also writes a row to `generation_events` (or sibling table) in `atlasforge_agents`.
5. **API streams.** The orchestrator writes each event to a Postgres event log (`generation_event_log` for map-forge, `job_event_log` for everything else); every [[API-Service]] instance polls the log for the SSE connections it holds (see Durability). No API instance subscribes to an events topic.
6. **Client observes.** [[UI-Service]] gets `progress / phase_started / phase_completed / complete / error` and updates its UI.

## Ack semantics

Workers ack messages on completion — success **or** error. The reasoning: errors are observable to the client via published `error` events; redelivering the same message would re-fail the same way. Pub/Sub redelivery is reserved for outright handler crash (the message never gets acked). Handlers must be idempotent under crash redelivery — the orchestrator ingresses start workflows with `REJECT_DUPLICATE` on a deterministic workflow id (`asset-ingest-<ingestId>`, `map-export-<jobId>`, `generationId`), `ingestAsset` is keyed `ingest:<ingestId>` and returns an already-created asset, `exportMap` writes the same output path.

## Durability — DB write is truth

**Map-forge events do not use Pub/Sub.** The orchestrator's `publishEvent` activity routes `source: 'map-forge'` envelopes to `agent_runtime.generation_event_log` (`logMapForgeEvent`, keyed `(generation_id, seq)`, a repeat is ignored). The API's SSE route streams from that table: it resumes after `Last-Event-ID`; a fresh connection replays from the start only while the run is in `planning` (so a pending question or plan preview shows) and otherwise starts at the latest event; it then polls once a second, and each frame's `id` is the event `seq`. A finished run with nothing newer gets 204, which stops EventSource reconnecting. Emits must be sequential: the reader's cursor is the highest seq read, so seqs committed out of order can skip one. Every API instance reads the same table, so any instance can serve any connection. Before this, all instances shared `atlas-agent-events-sub`, Pub/Sub delivered each event to one of them, and an event that reached an instance without the browser's connection was acked and lost (prod, 2026-11-14). The older `generation_events` table is not written by anything.

**Asset ingest, image gen and export events do not use Pub/Sub either** (dungeondraft-pack-imports PR-1, chore `job-sse-multi-instance`). The orchestrator's `publishEvent` writes every non-map-forge envelope, with the job owner's `userId`, to `agent_runtime.job_event_log` (`stream_id` TEXT, `seq`, `user_id`, `payload`; a repeat `(stream_id, seq)` is ignored, so a Temporal retry writes once). `stream_id` is TEXT because Map Forge's asset-forge children use `<generationId>:asset:<key>` ids; their events land here too and nothing reads them. The API's three job SSE routes stream that log through `streamJobEvents` (see [[API-Service]]), filtered to the authenticated owner, replaying from the start (which also covers an event emitted before the browser connected) or after `Last-Event-ID`. The three `*-events-sub` subscriptions have no consumer and cloudbuild no longer creates them; the events topics stay until a later teardown. Neither log has retention yet, and `job_event_log` has no cascade.

## Local dev — the emulator

The `pubsub-setup` container in `docker-compose.yml` runs a one-shot Python script against the cloud-sdk emulator on port 8085. It creates 14 (topic, subscription) tuples across 10 topics idempotently (catching "already exists"), then `list_topics` / `list_subscriptions` to verify before exiting. `depends_on` gates api and orchestrator on `pubsub-setup`'s `service_completed_successfully`.

Every Pub/Sub client sees `PUBSUB_EMULATOR_HOST=pubsub:8085` and `GOOGLE_CLOUD_PROJECT=scryforge` in env — the GCP client library auto-routes to the emulator when those are set.

## Prod

Same APIs, real GCP Pub/Sub project. Differences:

- `PUBSUB_EMULATOR_HOST` unset; client uses Application Default Credentials.
- Topics + subscriptions created by `cloudbuild.yaml`'s `ensure-pubsub` step (see [[Deployment]]), not by a setup container. The script is idempotent: `describe ... || create`.
- Subscription configs: `--ack-deadline=600` on every request subscription (LLM calls can take minutes).
- Dead-letter topic (`atlas-dead-letters`, drained by `atlas-dead-letters-sub` with 7d retention) wired to every request subscription with `--max-delivery-attempts=5`. **gcloud rejects values below 5** — the minimum was raised by GCP in 2026. If you see "argument --max-delivery-attempts: Value must be greater than or equal to 5", that's the constraint.
- Pub/Sub service account `service-${PROJECT_NUMBER}@gcp-sa-pubsub.iam.gserviceaccount.com` gets `roles/pubsub.publisher` on the DLQ topic and `roles/pubsub.subscriber` on every request subscription — the cloudbuild script grants these at every deploy.

## Adding a new topic

A subscription added in app code must be added in **three** places. Skipping any of them produces a deploy that builds + pushes + provisions cleanly, but crashes the orchestrator at startup in prod because `waitForSubscription` throws on the missing subscription.

1. **Consuming code** — `apps/orchestrator/src/ingress/*` reads the subscription name from an env var with a hardcoded default: `process.env.MAP_EXPORT_REQUESTS_SUBSCRIPTION || 'atlas-map-export-requests-sub'`. The default IS the prod name.
2. **Local dev provisioner** — append the tuple `('atlas-X-requests', 'atlas-X-requests-sub')` (and the matching `-events` tuple if there's an events topic) to `topics_subs` in `docker-compose.yml` under the `pubsub-setup` container.
3. **Prod provisioner** — `cloudbuild.yaml` `ensure-pubsub` step has **three** shell strings to update:
   - `topics="..."` — add both `atlas-X-requests` and `atlas-X-events` (every topic must exist before any subscription can be created against it).
   - `request_subs="..."` — add `atlas-X-requests-sub:atlas-X-requests` so the orchestrator ingress subscription gets DLQ wiring.
   - `event_subs` — removed (dungeondraft-pack-imports PR-1). No service subscribes to an events topic; a new SSE stream writes to `job_event_log` and reuses the API's `streamJobEvents` instead.
4. **Update the table above** in this note so the compass tracks reality.

(`infra/pubsub.yaml` + `infra/ensure-pubsub.sh` call themselves the "source of truth", but nothing invokes them — cloudbuild's inline lists are what prod actually runs.)

There is no CI guard that enforces these three places agree. The dominant failure pattern: vitest passes (subscription is mocked), local dev works (docker-compose has the entry), prod deploy ships, the orchestrator crash-loops on startup, TCP probe times out, deploy is marked failed. The only diagnostic is `gcloud logging read 'resource.type="cloud_run_worker_pool" AND resource.labels.worker_pool_name="atlasforge-orchestrator"' --freshness=15m` — the cloudbuild log only says "container failed to start". See [[Deployment]] § "Health checks and rollback".

## What is NOT in Pub/Sub

- **Streaming LLM output.** Token-by-token gen is handled inline by the orchestrator's activities; only progress events (start, phase, complete) hit Pub/Sub.
- **Asset bytes.** Bytes go directly client → signed-URL → GCS/MinIO. Pub/Sub messages only reference paths.
- **User authentication.** Job tokens travel inside message envelopes, but session auth itself is HTTP-only (`forgerealm-auth`).
- **Render-service RPCs.** [[RenderService]] (decommissioned) is a synchronous HTTP service; the orchestrator's `renderRoom` activity calls it directly. Pub/Sub would add an extra hop for an already-fast operation.
