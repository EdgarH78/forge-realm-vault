---
Summary: The headless-Chromium map-rendering microservice on port 5200. Hosts the [[UI-Service]]'s headless bundle at `/headless/` and exposes `POST /render` that drives a single warm Playwright browser to produce a PNG from a `SerializedMap`. **Decommissioned in prod** (commit bd4d9fd4, 2026-08-23): no longer built or deployed by `cloudbuild.yaml`, and in dev it sits behind the `render` compose profile (left down; captures run without it). Code is kept runnable. Its only caller is [[Orchestrator-Service]]'s `renderRoom` activity, reached only via `roomEvalWorkflow` behind the OFF `mapForge.perRoomEval` flag. JWT is forwarded verbatim to [[API-Service]] for asset fetches inside the page; [[API-Service]] enforces the scope bound.
Tags: #service #render #headless #playwright #atlasforge
---

# RenderService

## Status — decommissioned

Commit bd4d9fd4 removed `build-render-service`, `push-render-service`, `deploy-render-service`, `set-api-render-service-url` and the `_RENDER_SERVICE` substitution from `cloudbuild.yaml` — it billed ~$207/mo at `--min-instances=1` while serving zero requests. CI builds exclude it (`.github/workflows/ci.yml` `--filter='!@atlasforge/render-service'`). In `docker-compose.yml` it carries `profiles: ["render"]`, so it only starts with `docker compose --profile render up render-service`. The orchestrator compose env still sets `RENDER_SERVICE_URL=http://render-service:5200`; `assertOrchestratorConfig` requires it only when `mapForge.perRoomEval` is on, and `featureFlags.ts` builds `StaticFeatureFlags([])` (all off). Everything below describes the code as it stands, not a running service.

## Stack & shape

`apps/render-service/` is Fastify 5 + Playwright 1.59 (runtime image `mcr.microsoft.com/playwright:v1.59.1-jammy`) + TypeScript 5.5. Single binary, single process, single warm Chromium. `Dockerfile.render-service` ships Chromium + the UI's `dist/` bundle. Port 5200. `/health` is wired to return 503 *until* `BrowserPool.start()` completes, so a caller sees the service as ready only when it can actually render.

## BrowserPool — exactly one warm page

`apps/render-service/src/browser/BrowserPool.ts` owns one `Browser` + one `BrowserContext` + one `Page` for the lifetime of the process. Cloud Run `concurrency = 1` (D-08) — exactly one render is in flight at any moment, so the single-page design fits the deployment.

Launch options (`launchOptions.ts`): `--no-sandbox`, `--disable-dev-shm-usage`, `--disable-gpu`, `--use-angle=swiftshader`, `--use-gl=angle`, `--hide-scrollbars`; the 2 GB `/dev/shm` comes from docker-compose `shm_size: '2gb'`, not a Chromium flag. Each `render()` call:

1. Installs a `page.route('**/api/**', handler)` for backend fetches (plus a storage-origin route when `RENDER_STORAGE_REWRITE_FROM` is set).
2. `page.goto('/headless/?headless=1')` if the page hasn't loaded the bundle yet (warm-path: skip).
3. `page.evaluate(window.__renderMap, { map, ...dims })` with a 10-second timeout (`RENDER_TIMEOUT_MS`).
4. Extracts the rendered PNG as base64 via `PIXICanvasExtractor`.
5. `page.unroute('**/api/**')` in a `finally` so the per-request JWT closure doesn't leak to the next render (W3 fix).

`BrowserNotReadyError` and `RenderTimeoutError` bubble up to the route handler for HTTP error mapping.

## Static server — the UI's headless bundle

`registerStaticUiDist(app)` mounts all of `apps/ui/dist` at the root prefix (the headless HTML references `/assets/headless-*.js` absolutely) with a 404 fallback that serves `dist/headless/index.html` for any `/headless/*` path. In dev, the volume is bind-mounted: `./apps/ui/dist:/app/apps/ui/dist:ro,z` — frontend rebuilds in the [[UI-Service]] container immediately become available to the render service without rebuilding `Dockerfile.render-service`. In prod, `dist/` is baked into the image at build time.

The headless bundle is one of two entry points produced by Vite (`vite.config.ts` inputs `main` and `headless`). It strips chrome, panels, and input controllers, leaving exactly the canvas + the `window.__renderMap(opts)` function — enough to render a map and nothing more. This is the same WorldCanvas / [[AtlasForgePixiCanvas]] that the [[UI-Service]] uses; identical geometry, identical output, by [[Architecture-Determinism]] design.

## POST /render

Two body shapes are accepted (Phase 13.2 Wave 2):

- **Legacy** — body is `SerializedMap`. `computeRenderDimensions(map)` derives the bbox from map geometry.
- **Envelope** — body is `{ map: SerializedMap, renderOpts?: RenderBbox, attachments?: AssetAttachments }` (detected via `'map' in body`). `renderOpts` carries six pre-computed fields `{ worldOriginX, worldOriginY, worldWidth, worldHeight, width, height }` used verbatim, bypassing server-side bbox math; `attachments` carries inline asset bytes. The orchestrator's `renderRoom` sends the envelope (bbox + inline assets from `buildInlineAssets`) so per-room renders frame exactly the room.

Auth: `Authorization: Bearer <jwt>` required, 401 if missing. **The JWT is not verified here** — it's forwarded verbatim to [[API-Service]] for asset fetches; the API middleware is the verifier (D-13/D-14). This is the documented one-way trust — the render service trusts inbound callers (a tampered token will be rejected when it hits the API), but it never elevates privilege.

Error mapping: `RenderTooLargeError` → 413, `EmptyMapError` → 400, `RenderTimeoutError` → 504, anything else → 500 `RENDER_FAILED`.

## Asset-fetch interception

When the headless page's [[AtlasForgePixiCanvas]] resolves `CanvasImage` references, it issues `fetch` calls for `/api/media/sign` or signed URLs that resolve to GCS / MinIO. The route handler installed at start of each render:

1. Sees the request inside the page context.
2. Decides whether to fulfill or continue based on the URL.
3. For backend requests, adds `Authorization: Bearer <jwt>` from the per-render closure.
4. For dev: rewrites `localhost:9000` → `minio:9000` per `RENDER_STORAGE_REWRITE_FROM/TO` env vars so the headless browser inside the container can reach MinIO over the docker network.
5. `route.continue()` with the modified request.

The JWT in the closure is the same token the caller ([[Orchestrator-Service]]'s `RenderServiceClient`) provided. Its `iss=atlasforge-render, scope=assets:read` claim is what limits the blast radius — [[API-Service]] admits this token only on the four asset-read endpoints, and rejects everything else with 403.

## Caller — RenderServiceClient

[[Orchestrator-Service]] holds an `IRenderServiceClient` instance — `apps/orchestrator/src/render/RenderServiceClient.ts`.
The worker's own `agents/RenderClient.ts` was deleted with the rest of its agent code in #611/#613, so the
worker no longer reaches the render service at all.

It reads `RENDER_SERVICE_URL` and throws `ConfigurationError` when it is unset (corrected 2026-08-16 —
it used to default to `http://localhost:5200`, which inside the orchestrator container is the
orchestrator, so a missing variable produced `fetch failed` per room and a GREEN run because the
eval path is non-fatal). Each call mints a fresh HS256 JWT (`iss=atlasforge-render`, `scope=assets:read`, short TTL ~5min), POSTs to `/render`, and receives PNG bytes. The DI seam is `ActivityDeps.renderServiceClient` (`createActivities.ts`), injected once in
`worker.ts`; `MapForgeAgentOptions.createRenderClient` and `CapturingRenderClient` went with the
worker agent code in #611/#613 and no longer exist.

## Graceful shutdown

`SIGINT` / `SIGTERM` triggers:

1. `app.close()` — stop accepting new HTTP connections, drain in-flight requests.
2. `browserPool.stop()` — close the page, context, and browser cleanly so Chromium doesn't leave orphan processes.

Both run in independent `try / catch` blocks (B4 fix) — if `app.close()` hangs, the browser still gets cleaned up; if `browserPool.stop()` errors, the HTTP server already drained.

## What this service is NOT

- **Not stateful.** Same map → same PNG (modulo Chromium font-rendering quirks across versions, which are pinned by `Dockerfile.render-service`).
- **Not a generic browser farm.** One renderer, one purpose: turn a `SerializedMap` into a PNG. No scraping, no PDF generation, no screenshotting arbitrary URLs.
- **Not the only place [[AtlasForgePixiCanvas]] runs.** It runs identical canvas code to the [[UI-Service]]'s WorldCanvas. The contract: if the screen renders it, the PNG matches.
