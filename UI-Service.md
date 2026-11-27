---
Summary: The browser-side React + Vite + PIXI client. Port 5173 in dev. Mounts the AtlasUI plugin architecture, renders maps through [[AtlasForgePixiCanvas]], and talks to [[API-Service]] over HTTP + SSE. Authentication delegates to `forgerealm-auth` both locally (with a mock Patreon) and in prod; every request carries `Authorization: Bearer <jwt>`. The UI never touches [[PubSub-Topology]] directly — all eventing is SSE through the API.
Tags: #service #ui #frontend #atlasforge
---

# UI-Service

## Stack & layout

`apps/ui/` is a Vite 6 + React 18 + TypeScript 5 SPA. Bundled with Tailwind 3, Zustand 4, PIXI 8, react-router-dom 6, Immutable.js (bezier-js arrives via `@atlasforge/shared`; `@atlasforge/shared/map-core` is aliased to source). Build inputs in `vite.config.ts` are `main` (the editor) and `headless` (a stripped-down bundle the decommissioned [[RenderService]] loads inside Chromium). Production target: Cloud Run via `Dockerfile.ui` (`serve -s dist` on node:22-slim) serving on port 8080; dev target: `npm run dev` binding `0.0.0.0:5173` with a proxy forwarding `/api`, `/agent`, `/healthz` to `VITE_API_HOST:VITE_API_PORT`.

## Bootstrap

`apps/ui/src/main.tsx` calls `initAuth()` then mounts `<App />` (which renders `AppRoutes` from `routes/index.tsx`). During app start:

1. Token capture — `/auth/callback?token=…` route (`AuthCallback`) stashes the JWT (in memory + `localStorage` key `af_token`, via `atlasforge/api/auth.ts`).
2. DI bootstrap — `VectorLibrary`, `MapItemFactory`, and every system module under `apps/ui/src/atlasforge/system_modules/*` register through [[AtlasModule-and-AtlasLibrary]] against the `AtlasDIContainer`. Libraries register first (`CoreUILibrary`, `PenLibrary`, `VectorLibrary`); feature modules register second.
3. Module routes — `/map/:mapId/modules/:moduleId(/:modeId)` (map-scoped) and `/modules/home/:modeId` (other flat `/modules/*` routes redirect home) resolve to `routes/ModuleRoute.tsx`, which activates the module via `module.onActivate(api, di)`, exposes its modes, and renders the active mode's `panelUI` through [[FunctionalComponent-and-Renderer]] → [[AtlasUIElementRenderer]].
4. Canvas — `components/WorldCanvasMVVM.tsx` owns the PIXI `Application` and instantiates exactly one [[AtlasForgePixiCanvas]]. Domain map state lives in [[Map]] / [[Layer-and-Level]] / [[MapItem-Hierarchy]] and is rendered through the canvas's projection pipeline.

## Auth flow

Local dev (Forge Credits PR-18): `http://localhost:3099/auth/login?app=atlasforge` → the real `forgerealm-auth` container, built from the sibling `../the-forgerealm-auth` checkout → the mock Patreon's user picker on `:8090` → 302 to `/auth/callback?token=…&refresh_token=…`. Mock user "admin" is the seeded dev user `00000000-…001` (tier master, role admin). The JWT format and the auth code are the same as prod; only Patreon is mocked.

Every fetch through `authFetch` attaches `Authorization: Bearer <token>` (SSE `EventSource`s pass it as `?token=`, which the API middleware also accepts). Responses carrying `X-Refreshed-Token` (when the token is within 30 minutes of expiry) replace the in-memory token in place.

## Render targets

Three independent render surfaces, all sharing the same DI container:

- **Canvas** — `WorldCanvasMVVM` → [[AtlasForgePixiCanvas]] → PIXI display tree. `pixi.js` imports are confined to the adapter side — `app/canvas/*`, `app/api/*` (e.g. `PIXICanvasExtractor`), `app/input/*`, `controllers/*`, `components/WorldCanvasMVVM.tsx`, `headless/renderMap.ts` (16 files); none under `atlasforge/` (plugin API + system modules).
- **Chrome (panels, dialogs, top bar)** — modules return `panelUI: AtlasUIElement` and `topBarUI: AtlasUIElement` from [[AtlasModule-and-AtlasLibrary]]; the multi-pass renderer flattens them; [[AtlasUIElementRenderer]] translates to React JSX rendered through `DialogRenderer`, `ModePanelRenderer`, `TopBarRenderer`.
- **Headless** — `apps/ui/headless/index.html` → `src/headless.tsx` is a minimal entry that boots WorldCanvas only (no chrome, no input controllers). [[RenderService]] (decommissioned) loads it as `/headless/?headless=1` and drives renders via `window.__renderMap`.

## SSE consumption

The UI subscribes to API-side SSE endpoints, each scoped by its own job id:

- `/api/map-forge/sessions/{sessionId}/events` — [[MapForgeAgent]] lifecycle (planning_contract, planning_progress, phase_started, progress, phase_completed, credits_exhausted)
- `/api/assets/events?ingestId=…` — asset upload progress
- `/api/image-generation/events?generationId=…` — agentic gen progress
- `/api/maps/export/{jobId}/status` — dd2vtt export progress

Reconnect-resume reconstructs missed events by re-querying the API; see [[PubSub-Topology]] for the underlying durable-history rule.

## What the UI is NOT

It is **not** a Pub/Sub consumer; **not** a JWT issuer; **not** an asset bytes mover (signed URLs go directly to GCS/MinIO via PUT). It is also not the only render target — the [[RenderService]] (decommissioned; kept runnable behind the `render` compose profile) runs the same Vite bundle headless inside Chromium for the orchestrator's per-room eval renders (`renderRoom`, behind the OFF `mapForge.perRoomEval` flag). Anything that must render identically in both surfaces must be deterministic, which is exactly why [[Architecture-Determinism]] and [[Vector-Math-Extensions]] are written the way they are.
