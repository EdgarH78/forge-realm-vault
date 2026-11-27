---
Summary: Production deploys are triggered by pushes to `main` via GitHub Actions, which submits `cloudbuild.yaml` to Google Cloud Build. Three Docker images build in parallel (api, ui, orchestrator), then a strict ordering kicks in — Pub/Sub provisioning, DB migrations, agent and ledger DB creation, then per-service Cloud Run deploys. There is no URL-injection pass any more: the worker ← image-service pass went with the image-service (retire-worker-and-image-service PR-4). The render-service, image-service and worker are not deployed (the worker's steps were deleted in retire-worker-and-image-service PR-7). The orchestrator deploys as a Cloud Run worker pool against Temporal Cloud (Forge Credits PR-17). Auth is GCP Workload Identity Federation (no static keys). Drift between the deploy script and the application code is the dominant failure mode — see [[PubSub-Topology]] for the canonical example.
Tags: #deployment #ci-cd #cloud-build #cloud-run #atlasforge
---

# Deployment

## Trigger

Pushes to `main` only. `.github/workflows/ci.yml`'s `deploy` job (`if: github.ref == 'refs/heads/main' && github.event_name == 'push'`) runs after `build` (typecheck + lint + vitest + turbo build, excluding review-service and render-service) and `security` (npm audit + audit-ci) pass. (The .NET `image-service-tests` job was deleted in retire-worker-and-image-service PR-4.) The deploy job authenticates to GCP via Workload Identity Federation (provider + SA come from repo vars `GCP_WORKLOAD_IDENTITY_PROVIDER` / `GCP_SERVICE_ACCOUNT`; recorded as org-level provider `projects/1060995100938/locations/global/workloadIdentityPools/github-actions`), then runs `gcloud builds submit --config=cloudbuild.yaml --substitutions=SHORT_SHA=${GITHUB_SHA::7}`.

PRs do not deploy. Force-pushing or pushing directly to main bypasses no gates beyond the CI workflow itself — there is no manual approval step.

## Pipeline shape (cloudbuild.yaml)

15 steps with explicit `waitFor` dependencies. Parallelism is real where dependencies allow it.

```
build-api ─────────┐
build-ui ──────────┤     (3× parallel docker build)
build-orchestrator ┘
       │
       ▼
push-* (3× parallel; each gated on its build)

ensure-pubsub (independent, waitFor '-')

push-api ──► migrate ──► create-agent-db ──► migrate-agents
                 └──► create-ledger-db ──► migrate-ledger

deploy-api ◄────────── migrate, migrate-agents, migrate-ledger, ensure-pubsub
deploy-orchestrator ◄─ push-orchestrator, migrate, migrate-agents, migrate-ledger, ensure-pubsub

deploy-ui (parallel; only needs push-ui)
```

The render-service build/push/deploy steps and `set-api-render-service-url` were removed in commit bd4d9fd4 (2026-08-23) — see [[RenderService]]. The image-service build/push/deploy steps, `set-worker-image-service-url`, the `_IMAGE_SERVICE` substitution and its `images:` entries were removed in retire-worker-and-image-service PR-4 — see [[ImageService]]. The worker's `build-worker`/`push-worker`/`deploy-worker` steps, the `_WORKER_SERVICE` substitution and its `images:` entries were removed in retire-worker-and-image-service PR-7 — see [[Worker-Service]]. The prod `atlasforge-image-service` and `atlasforge-worker` Cloud Run services stay until the refactor's teardown, run by hand.

Total wall-clock: ~12–15 minutes. (The former long pole, `deploy-worker` with the largest image, was deleted in PR-7.)

## The pre-deploy steps

1. **`ensure-pubsub`** — idempotent shell loop over a hardcoded topic/subscription list. Creates missing topics + subscriptions, configures DLQ for request subs. See [[PubSub-Topology]] for the recipe to add a topic. **This is the most common drift source** — application code can add a new subscription without touching this list, and the orchestrator will crash at startup in prod.
2. **`migrate`** — runs `node --import tsx/esm apps/api/dist/apps/api/src/db/migrate.js` (with `MIGRATIONS_DIR=/app/apps/api/migrations`) inside the freshly-built API image against the `atlasforge` database. SQL files in `apps/api/migrations/001_*.sql` … forward only.
3. **`create-agent-db` → `migrate-agents`** — derives `AGENT_DATABASE_URL` from `DATABASE_URL` by string-replacing the db name, creates `atlasforge_agents` if missing, then runs the agent migration set from `apps/api/migrations/agents/`. The same migrate.js binary is reused via `MIGRATIONS_DIR` env override.
4. **`create-ledger-db` → `migrate-ledger`** — same pattern for the Forge Credits ledger database `atlasforge_ledger` ([[CreditSystem]]), running `packages/credits/migrations/`. Runs after `migrate`, in parallel with the agent DB steps. The api and orchestrator derive the ledger URL from `DATABASE_URL` the same way; production sets no `LEDGER_DATABASE_URL` (PR-17 D3).

If any of these fail, the deploy aborts and no Cloud Run revision is created.

## URL injection — why deploys aren't strictly parallel

Cloud Run assigns each service a URL like `https://atlasforge-api-{hash}-uc.a.run.app`, knowable only **after** the service is deployed. No deployed service needs another's URL at runtime today. The last pass, **Worker → Image Service** (`set-worker-image-service-url`), was removed with the image-service in retire-worker-and-image-service PR-4; the worker itself was deleted from the repo in PR-7.

The former **Render Service ↔ API** passes (`deploy-render-service` baking `RENDER_API_BASE_URL`, and `set-api-render-service-url`, which was a no-op because `apps/api` never read `RENDER_SERVICE_URL`) were removed with the render-service in bd4d9fd4. `RENDER_SERVICE_URL`'s only reader is `apps/orchestrator/src/render/RenderServiceClient.ts`; if the orchestrator is ever deployed with `mapForge.perRoomEval` on, it belongs on the orchestrator, not the API. The API no longer calls the image-service at all (its `promoteRejectedCandidate` path and `IMAGE_SERVICE_URL` fallback were deleted in retire-worker-and-image-service PR-3), so deploy-api needs no image-service URL.

An `update-env-vars` call implicitly creates a new Cloud Run revision. Every revision counts toward the 1000-revisions-per-service quota; old revisions get garbage-collected after about a week.

**Serialization rule (load-bearing):** when more than one step does `services update --update-env-vars` against the *same* service, those steps must be chained via `waitFor`, never left to run concurrently. Two concurrent updates race the revision baseline — one fails with a 409 (aborting the build) or is silently lost (last-writer-wins drops one set of env vars). Today no step updates a deployed service, so there is nothing to chain; the rule applies to any update step added later.

## Formance (removed)

The self-hosted Formance ledger and its Cloud Build steps, backup job and secret were removed in PR-15 (#724); credits live in the owned ledger database ([[CreditSystem]]). The one-time production teardown runbook is in `.ai/features/forge-credits/prs/PR-15.md` (Part B).

## Auth and secrets

- **GCP auth:** Workload Identity Federation maps the GitHub Actions OIDC token to the `scryforge-ci-cd@scryforge.iam.gserviceaccount.com` service account. No static keys are stored in GitHub.
- **Runtime secrets:** Cloud Run pulls from GCP Secret Manager via `--set-secrets`. Current secrets: `ATLASFORGE_DATABASE_URL`, `JWT_SECRET_CURRENT`, `GOOGLE_AI_KEY`, `OPENAI_API_KEY`, `REPLICATE_API_TOKEN`, `ADMIN_JWT_SECRET` (api, Forge Credits PR-17), `TEMPORAL_API_KEY` (orchestrator). Cloud Run refuses a revision that names a missing secret, so a new secret is created before the PR that mounts it merges. `INTERNAL_API_SECRET` was unmounted by Orchestrator JWT Trust PR-4 (the orchestrator charges quota through `/api/service/` with a service token at `API_BASE_URL`); the Secret Manager secret itself is deleted by Edgar after that refactor. The orchestrator mounts `GOOGLE_AI_KEY` as `GOOGLE_GENAI_API_KEY`, the only name ADK reads. Migrations (app, agents, ledger) also use `ATLASFORGE_DATABASE_URL` (the `availableSecrets` block in cloudbuild.yaml).
- **No `.env` files in prod.** All config is via `--set-env-vars` (non-secret) or `--set-secrets` (secret).

## Health checks and rollback

Cloud Run runs a TCP probe against the service's port on every new revision. If the container doesn't bind within ~240 seconds, the revision is marked failed, traffic stays on the previous good revision, and the cloudbuild step exits non-zero (failing the whole deploy). The user-facing site keeps running on the old revision throughout.

This is the failure mode you see when a service's startup function throws — e.g. a `readFileSync` ENOENT on a missing prompt file. The process exits with code 1, the port never opens, TCP probe times out, deploy fails. (The orchestrator is a worker pool with no port or probe: a boot throw there — e.g. `waitForSubscription` on a missing Pub/Sub subscription — shows as a crash-looping instance, not a failed deploy.) **Always check Cloud Run logs (`gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="atlasforge-api"'`, or `resource.type="cloud_run_worker_pool"` for the orchestrator) when this happens — the cloudbuild log only shows "container failed to start", which isn't actionable on its own.**

There is no automatic rollback step beyond Cloud Run's traffic-pin behaviour. To roll back a service after a successful-but-broken deploy, use `gcloud run services update-traffic <service> --to-revisions=<prior>=100`.

## Drift modes — the dominant failure class

Three lists need to stay in sync whenever app code adds a Pub/Sub subscription:

1. The consumer code (`apps/orchestrator/src/ingress/*`), with a default subscription name.
2. The local-dev provisioner (`docker-compose.yml` `pubsub-setup` container's `topics_subs` list).
3. The prod provisioner (`cloudbuild.yaml` `ensure-pubsub` step's `topics` and `request_subs` / `event_subs` shell strings).

CI doesn't enforce that these three agree. Local dev tests pass because (1) and (2) match; production deploys silently ship an orchestrator that crashes at startup because (3) lagged behind. See [[PubSub-Topology]] § "Adding a new topic" for the explicit checklist.

Other latent drift surfaces with similar risk: prompt-store YAML files (must be in the image at a path the service resolves at module-init), JSON schema files (same), and any `readFileSync` at module load. The Dockerized layout puts compiled code at `apps/orchestrator/dist/apps/orchestrator/src/...` — three directories deeper than source — so relative `__dirname` paths that worked in dev silently break in prod. Use `createRequire(import.meta.url).resolve('@atlasforge/<pkg>/package.json')` to anchor file paths to the workspace package instead of the file's location on disk.

## What is NOT in this pipeline

- **Compiled UI bundle to CDN.** [[UI-Service]] is served via the `atlasforge-ui` Cloud Run service (a node serve container), not a static-asset CDN. No CDN-purge step.
- **Smoke tests post-deploy.** The cloudbuild ends after the last service is updated. No probe asserts that `/healthz` returns 200 or that a map renders end-to-end. CI run is green as soon as Cloud Run accepts the revision.
- **Manual approvals.** Push to main = deploy. There is no staging environment between dev and prod.
- **A Temporal cluster.** Production uses Temporal Cloud (`infra/temporal/README.md`). The [[Orchestrator-Service]] itself is deployed: `build-orchestrator` → `push-orchestrator` → `deploy-orchestrator`, a Cloud Run **worker pool** (`gcloud run worker-pools deploy`, 1 instance, no port, no TCP probe). It post-processes in process ([[ImageProcessing]]) and needs no other service's URL. Alerts on its logs live in `infra/alerts/` and are created once by hand, not by the pipeline.
- **[[RenderService]].** Decommissioned (bd4d9fd4).

## Cross-references

- [[PubSub-Topology]] — topic/subscription list, "Adding a new topic" recipe.
- [[Worker-Service]] — RETIRED (PR-7); its startup throws were the classic deploy failure. [[Orchestrator-Service]] owns the subscriptions now.
- [[Architecture-Decoupling]] § 4 — "DB write is truth, Pub/Sub is liveness" — explains why missing subscriptions can crash startup rather than degrade gracefully.
