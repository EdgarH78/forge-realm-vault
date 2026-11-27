---
Summary: The Fastify HTTP gateway on port 3001. Hosts asset/map/credits/map-forge/image-gen/export routes, validates HS256 JWTs (both `forgerealm-auth` user-session tokens and scope-bounded `atlasforge-render` service tokens), streams job and map-forge events as SSE from Postgres event logs (no events-topic subscriptions), streams map-forge SSE from the Postgres event log, and owns the Postgres connection pools for both the `atlasforge` and `atlasforge_agents` databases.
Tags: #service #api #fastify #sse #atlasforge
---

# API-Service

## Stack & bootstrap

`apps/api/` is Fastify 5 + TypeScript 5.5. Construction in `apps/api/src/index.ts`:

1. Load dotenv (`.env.local` → `.env`).
2. Configure Pub/Sub — set `GOOGLE_CLOUD_PROJECT` defaulted to `scryforge`; routing happens automatically once `PUBSUB_EMULATOR_HOST` is read by the client.
3. Open `pg.Pool`s — `atlasforge` (5 conn dev / 20 prod) and `atlasforge_agents` (3 conn dev / 10 prod). `DATABASE_URL` / `AGENT_DATABASE_URL` env vars; `DATABASE_SSL` toggle.
4. Construct repositories (Postgres — most now imported from `@atlasforge/asset-infra` and `@atlasforge/agent-runtime`, the rest from `apps/api/src/infrastructure/`) and application services (`AssetService`, `AssetRelationshipService`, `PaletteService`, `MapForgeService`, `DebugService`). Credits go through the [[CreditSystem]] ledger interfaces on a third pool to `atlasforge_ledger` (`LEDGER_DATABASE_URL`, else `DATABASE_URL` repointed).
5. Register routes (+ `/healthz`) and, in `start()`, CORS, rate-limit, and the auth `preHandler` on every `/api/*` URL.
6. No SSE subscriptions: the job (ingest, image gen, export) and map-forge SSE routes read Postgres event logs (`job_event_log`, `generation_event_log`).
7. `app.listen(PORT, '0.0.0.0')` — default 3001.

## Route surface

| Mount | Surface |
|---|---|
| `/api/assets/*` | upload init + ingest + search (always scoped to the JWT user) + get (owner only; another user's id → 404) /delete + relationships + decompose + versions + promote + stretch sections + sliced render (every per-asset route is owner only, another user's id → 404 like a missing one; relationship POST checks both ends) + ingest SSE `/api/assets/events?ingestId=` (see [[Asset]], [[AssetStorage]], [[AssetFacets-and-Search]]) |
| `/api/palettes/*`, `/api/maps/:mapId/palette` | palette CRUD/import/export and per-map palette pinning (`map-palettes.ts`) |
| `/api/maps/*` | persisted map records + versions + `current` |
| `/api/image-generation/*` | `generate` / `accept` / `upload-reference` for [[AgenticImageGenerationPipeline]] runs + SSE `events?generationId=` |
| `/api/assets/:id/{archive,activate,metadata,scale,flip}`, `/api/assets/bulk-{archive,activate}` | status + metadata changes (`assetStatus.ts`) |
| `/api/maps/export*` | enqueue dd2vtt exports (`POST /api/maps/export`) + SSE `/api/maps/export/:jobId/status` (`map-export.ts`) |
| `/api/map-forge/*` | `estimate`, `sessions` create/get, `messages`, `approve`, `cancel`, `artifacts` for [[MapForgeAgent]] sessions + SSE `sessions/:id/events` |
| `/api/debug/*` | agent-runs / trees / stages / artifacts / failures / tags / trace / credits grant — registered only when `DEBUG_ROUTES_ENABLED=true` |
| `/api/credits/*` | `balance` from `IAccountInquiry.getBalance` ([[CreditSystem]]). userId is JWT-only — never a query param. |
| `/api/admin/credits/*` | Admin comp grants and per-user balance; separate admin JWT. |
| `/api/service/pack-imports/:importId/quota-charge` | Orchestrator only (service token, D1): charge a pack import's new bytes to the token user's quota once (`IPackImportRepository.charge`, idempotent on `charged_at`, overage allowed, E23). The import must be the token `sub`'s, else 404 before any charge (Orchestrator JWT Trust PR-4, which deleted `/internal/`, `internalAuth` and `INTERNAL_API_SECRET`). |
| `/api/media/sign`, `/api/media/wall-thumb` | signed read URLs + a 200-entry LRU thumb cache. Only asset-file paths (`parseAssetFilePath`) whose file backs a live asset the caller owns (`findOwnedFileHashes`); `media/sign` returns `signedUrl: ''` for any other path, `wall-thumb` 404s, checked before the cache |

## Layering — non-negotiable

Every route in `apps/api/` follows the same three-layer shape. **No exceptions for "debug-only", "internal", or "small" routes** — the layering is what keeps the service testable, swappable, and consistent.

```
HTTP handler (apps/api/src/routes/*.ts)
   │   parses request, calls one or more application services,
   │   serializes response. Contains zero SQL, zero business logic,
   │   zero direct database access.
   ▼
Application service (apps/api/src/application/*.ts)
   │   orchestrates repositories, applies business rules, owns
   │   transactions. Returns domain types, not raw rows.
   ▼
Repository (*Postgres.ts — apps/api/src/infrastructure/, packages/asset-infra, packages/agent-runtime)
   │   the only layer that knows SQL. One repository per aggregate
   │   (Asset, Map, Palette, etc.). Implements an interface defined
   │   alongside the domain entity in packages/schema.
```

**Hard rules:**

- **No inline SQL in route handlers.** If a route needs data, the route imports a service, the service uses a repository, the repository runs the query. A route that pastes a `pool.query(...)` is a bug, not a shortcut.
- **No new fields in route handlers.** Domain shape lives in `packages/schema`. If a route needs to return a new shape, define it there.
- **One repository per aggregate.** Cross-aggregate reads (e.g. "failures across assets + generations") go in an application service that calls both repositories, not in a god-repository.
- **Repositories return domain objects, not rows.** `Row → DomainEntity` mapping happens at the repo boundary so services never see snake_case columns.

This applies to anything new — read endpoints, debug endpoints, admin endpoints, internal tooling endpoints. Same rule.

## Consumers call the API through typed clients

Every consumer of the API — [[UI-Service]], [[RenderService]] (limited), and any internal tool like the local debug MCP server — talks to the API through a **typed client class**, never `fetch<unknown>` with inline JSON.parse.

- A consumer-side `ApiClient` (or `XxxClient`) class exposes one method per endpoint it uses.
- Each method has an explicit return type. Response shapes are declared as `interface` / `type` in the consumer's own source (or, when sharing makes sense, in `packages/client` / `packages/schema`).
- The client wraps auth (JWT minting / refresh), base URL, error mapping. Tools / route handlers / agents call client methods, never `fetch` directly.
- `unknown` and `any` in API response handling are smells. If you find yourself writing `const x = await fetch(...) as unknown`, stop and add the type.

This is what makes consumers refactor-safe when the API surface evolves: a method signature change surfaces as a TypeScript error, not a runtime crash three calls down.

## Auth middleware

`apps/api/src/middleware/auth.ts` decorates every protected route with `request.user: { userId, tier, patronStatus }`. It runs as a `preHandler` on every `/api/*` URL, reads the token from `Authorization: Bearer` or a `?token=` query param (for `EventSource`), and accepts these HS256 JWTs signed with `JWT_SECRET_CURRENT`, told apart by issuer and audience:

- `iss === 'forgerealm-auth'`, **no `aud`** — user-session tokens. Admitted on every user route; `/api/service/*` refuses them (403), and `/api/admin/*` takes only admin tokens.
- `iss === 'forgerealm-auth'`, `aud === 'atlasforge-api-service'` — **service tokens** the [[Orchestrator-Service]] mints per call (`mintServiceToken(userId)` in `@atlasforge/shared/auth`, 5-minute lifetime, Orchestrator JWT Trust D1). `request.user = { userId: sub, tier: 'service', patronStatus: 'unknown' }`, so the access gate never locks a running job. Admitted on every user route (the same owner checks apply to `sub`) and the **only** kind `/api/service/*` admits (`serviceAuthMiddleware`, chosen by `authenticateApiRequest` from the matched route pattern).
- Any other `aud` — including `atlasforge-orchestrator`, the job-token audience (PR-5) — is refused with 401, so a job token can never act as a session. **Load-bearing:** this relies on `forgerealm-auth` session tokens carrying no `aud`; if that service ever adds one, the classification here must change with it.
- The rate limiter (`middleware/rateLimit.ts`, onRequest, so keyed by IP in practice) exempts verified service tokens: every orchestrator asset read comes from one address for all users.
- `iss === 'atlasforge-render'` — service tokens (`scope=assets:read`) minted by [[Orchestrator-Service]]'s `RenderServiceClient` for the [[RenderService]] (decommissioned) to fetch asset bytes. **Admitted only on four asset reads, each with its one method**: `GET /api/assets/:id`, `POST /api/media/sign`, `GET /api/assets/:assetId/sliced`, `GET /api/media/wall-thumb` (D-14 / T-11-01; the method check was added in Orchestrator JWT Trust PR-2, before it the id pattern also admitted DELETE, search and relationships POST); all other routes reject with 403.

30-second `clockTolerance` absorbs cross-container clock skew (Pitfall 6). User-session tokens are never re-signed by the API; the [[UI-Service]] refreshes them through `forgerealm-auth` (Forge Credits PR-11 D1).

## SSE streaming pattern

The API is the *only* surface SSE clients (browsers, the review tool) talk to. Since dungeondraft-pack-imports PR-1 (chore `job-sse-multi-instance`) the API subscribes to **no** events topic. The upload (`GET /api/assets/events?ingestId=`), image generation (`GET /api/image-generation/events?generationId=`) and export (`GET /api/maps/export/:jobId/status`) streams live in `routes/jobEvents.ts` and share one helper, `streamJobEvents` (`routes/jobEventStream.ts`), over `agent_runtime.job_event_log`:

1. Reads only rows whose `user_id` is the authenticated caller, so another user's job id streams nothing.
2. Sends a `connected` frame, then replays the log from the start, or after `Last-Event-ID` on a reconnect. Each frame is `id: <seq>` plus `data: <payload-json>` (no `event:` line; the type is inside the payload).
3. Polls every second, ends after `complete` or `error`, answers 204 to a reconnect whose last event was terminal, keeps alive every 15 s and ends after 30 minutes without a terminal event.
4. Per-route `connected` frame and payload mapper: upload and image generation pass the envelope through; export maps it to `{ type (default progress), jobId, progress, downloadUrl, error, timestamp }`.

Reuse `streamJobEvents` for any new job stream (the pack-import stream is planned on it). Every API instance reads the same log, so any instance serves any connection.

The API authors **no** agent state. Map-forge, image-gen, ingest and export events all originate at [[Orchestrator-Service]] (ingest/export moved from the now-retired [[Worker-Service]] in retire-worker PR-5); the API only streams them. Map-forge SSE (`GET /api/map-forge/sessions/:id/events`) has its own route over `agent_runtime.generation_event_log` through `MapForgeService.listEventsAfter`, with the same `Last-Event-ID` and polling model plus planning-phase rules (a fresh connection replays from the start only during `planning`) and 204 for a finished run with nothing newer.

## Databases

- `atlasforge` — `assets`, `asset_files`, `asset_relationships`, `asset_stretch_sections`, `palettes`, `palette_items`, `map_palettes`, `maps`, `map_versions`, `map_labels`, `generation_prompts`, `user_storage_limits`, etc. Migrations: `apps/api/migrations/*.sql`. **No credit data is here** — balances and pricing config live in the `atlasforge_ledger` database; migration 034 dropped the last `atlasforge` credit tables ([[CreditSystem]]).
- `atlasforge_agents` — the `agent_runtime` schema: `sessions`, `turns`, `tasks`, `messages`, `tool_calls`, `prompt_calls`, `artifacts`, `checkpoints`, `generations`, `generation_events`, `generation_event_log`, `job_event_log`, plus the audit tree (`stages`, `stage_tags`) and `idempotency_keys`. Migrations: `apps/api/migrations/agents/*.sql`.

Both pools shut down cleanly on `SIGINT` — in-flight queries drain, then `pool.end()`.

## Cross-service calls (sync HTTP)

The API makes **no** synchronous call to [[ImageService]] any more: reject promotion (`AssetService.promoteRejectedCandidate` + the API's `ImageServiceProcessingClient`) was deleted in retire-worker-and-image-service PR-3. `POST /api/assets/:assetId/promote` is now only the owner's Drafted→Active accept (non-owner → 404, Rejected → 422), and `GET /api/assets/:assetId/versions` returns `{ versionChain }`. Asset reprocess is gone: `POST /api/assets/:id/reprocess` (which published to `atlas-asset-reprocess-requests` and returned 202) was deleted with the image-service in retire-worker-and-image-service PR-4. Generation lives in [[Orchestrator-Service]].

## Rate limiting & graceful shutdown

`@fastify/rate-limit` registered globally — 100 requests per minute, keyed by `request.user.userId` or IP; no per-route overrides. Shutdown is minimal: a `SIGINT` handler calls `pool.end()` on both DBs and exits. There is no `SIGTERM` handler, no `app.close()` drain, and no Pub/Sub unsubscribe.
