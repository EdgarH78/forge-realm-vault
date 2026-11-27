# Engineering Compass: AtlasForge

## 🎯 Core Philosophy
We build strictly **boring, deterministic, and decoupled** backend architectures. 
Velocity must never be bought by sacrificing system predictability. No runaway automation loops.

## 🧱 Architectural Guardrails
* **Decoupled State Engine:** The visual or rendering canvas (PixiJS) is a pure projection layer. Geometric state logic must live in immutable, interface-driven vector models.
* **Interface-First Engineering:** Before writing any implementation logic, declare the TypeScript interfaces or contracts. 
* **Human Sovereignty:** Claude Code must operate in Plan Mode first. No automated file modification loops or blind commits allowed.

## 🗺️ System Index

### Foundational Rules
* [[Architecture-Determinism]] — Rules for state mutation and logic isolation.
* [[Architecture-Decoupling]] — The seven mechanisms that keep no two subsystems knowing about each other directly.
* [[Type-Discipline]] — Type safety beats convenience: no `null`/`undefined` for domain values, no `unknown` past a deserialization boundary, no `any` anywhere. Applies to writing code, not just reviewing it.

### Subsystem: Canvas & Geometry
* [[PolyPathVector]] — Composite immutable vector; the canonical multi-segment shape.
* [[Vector-Math-Extensions]] — Pure-function kernels under `packages/shared/src/map-core/vectors/geometry/`; total, deterministic, policy-parameterized.
* [[AtlasForgePixiCanvas]] — The PixiJS adapter; one-way projection layer from immutable state to display tree. PIXI is abstracted away from core logic: module code and map-core never import it.
* [[VectorCanvas]] — Server-side `AtlasCanvas` in backend-only `server-core`; vectors to SVG to PNG via Sharp, textures skipped, palette-only deterministic wireframes. The UI may never import it.

### Subsystem: Map Domain
*(The map model lives in `packages/shared/src/map-core/` — `@atlasforge/shared/map-core` — not `apps/ui`.)*
* [[Map]] — Aggregate root; immutable; orchestrates render and is the boundary that crosses into the canvas.
* [[MapItem-Hierarchy]] — `IMapItem` contract, the three abstract base classes, and the concrete-kind catalog (Wall, Tile, Door, etc.).
* [[Layer-and-Level]] — Container shapes that organize items; layer policy routes new items to their semantic home.
* [[MapSerializer]] — JSON round-trip boundary; transient stripping, versioned migrations, asset-reference-only image persistence.
* [[RoomGeometry]] — A building room is a scale tier + aspect bucket from one 37-entry table; dimensions, image ratio, feet and density are derived. Planner owns the tier, layout the ratio, the envelope is a box carved ≤15%; drift tests pin every prose restatement.
* [[Readout-Rotation-Convention]] — what a readout `rotation` means (0 faces down, clockwise, y down), why the measured box outranks it for orientation, and the one front-vector table the compiler and the wall snap derive facing from.

### Subsystem: Service Architecture
* [[UI-Service]] — Vite/React/PIXI browser client (port 5173); plugin-based modules; SSE consumer.
* [[API-Service]] — Fastify gateway (port 3001); routes, JWT middleware, SSE relay, both Postgres pools.
* [[Worker-Service]] — RETIRED (retire-worker PR-7): `apps/worker` and its build, deploy and compose service deleted; every job it ran (map-forge, image-gen, ingest/export, credit grants, retention) is in [[Orchestrator-Service]]. History.
* [[PubSub-Topology]] — Seven request + five events topics (plus DLQ), all request topics consumed by the Orchestrator; request/event duality; durable DB write + ephemeral liveness signal; the canonical drift surface.
* [[ImageProcessing]] — `@atlasforge/image-processing`, server-only TS replacement for the image-service: buffers in/out, flat-cell classify + discover-then-flood + feather, downscale, WebP, export transcode, and `IImageProcessor`/`ImageProcessorSharp` (thumbnails, metadata, slicing); post-processing runs on an internal worker-thread pool; sharp internal only; pinned by C# visual-equivalence fixtures.
* [[ImageService]] — **RETIRED** (retire-worker-and-image-service PR-4): the .NET 8 processor (port 5100), deleted with asset reprocess; kept as history and as the measured rationale [[ImageProcessing]] ports.
* [[RenderService]] — **DECOMMISSIONED** in prod (bd4d9fd4); headless Chromium (port 5200) behind the `render` compose profile; renders SerializedMap → PNG only for the orchestrator's off-by-default per-room eval.
* [[Deployment]] — GitHub Actions → Cloud Build pipeline; 3 parallel image builds (api, ui, orchestrator), ordered Pub/Sub + DB (app, agents, ledger) + service rollout; no URL-injection pass; orchestrator deploys as a worker pool.

### Subsystem: Asset Domain
* [[Asset]] — Core immutable entity; identity, status, visibility, builders, authz rule.
* [[AssetFacets-and-Search]] — JSONB facets, weighted `tsvector` trigger, trigram fuzzy match, GIN indexes; the `search(SearchQuery)` surface.
* [[AssetStorage]] — `AssetFile` content-dedup by SHA-256, sharded GCS paths, 5 MB cap; `IStorageService` abstraction; init-upload → staging → Pub/Sub ingest lifecycle.
* [[AssetVersioning-and-Relationships]] — Version chains, lineage edges, stretch sections; relationships point at specific version UUIDs for reproducibility.

### Subsystem: AtlasUI
* [[AtlasUIElement]] — Framework-neutral, `type`-tagged element shape (base interface + per-primitive subtypes) for every UI primitive; plain data, no React, no PixiJS.
* [[FunctionalComponent-and-Renderer]] — Component runtime: `AtlasForgeFC`, multi-pass renderer, keyed hooks with state keyed by element `id` (globally unique, never disposed).
* [[AtlasModule-and-AtlasLibrary]] — Plugin architecture: modules with modes, libraries, selection-priority dispatch, `system_modules/` catalog.
* [[AtlasUIElementRenderer]] — The React boundary; the single 1,375-line dispatcher; the only file that knows AtlasUI primitives in React land.

### Subsystem: Agent Pipeline
*(The map-forge + asset-forge agents are **live** — their implementations moved to Temporal in the ADK+Temporal migration but the agents persist as the orchestrator's workflow trees, below. The two **class** atoms here ([[PhaseOrchestrator]] / [[AgenticImageGenerationPipeline]]) are SUPERSEDED redirects — those worker classes were deleted; their roles folded into the live agents.)*
* [[DeepAgent]] — Generic plan-reflect-execute loop; the runtime under `PromptAssistantAgent` in `packages/agents`; no app consumes it today.
* [[MapForgeAgent]] — **Live** — the map-forge agent: turns a prompt into a committed battlemap via the `mapForgeParentWorkflow` nested child-workflow tree (clarify→charge→plan→levels [hero, rooms/features/topology/layout, floor-plan gate, room wireframe→reference→readout]→approve→dedup→asset-gen (Objects via extraction)→compile→eval (flag, off)→commit) + ADK activities in [[Orchestrator-Service]].
* [[AssetForgeAgent]] — **Live** — the asset-forge agent: one request → finalized background-removed asset via the single-pass `assetForgeWorkflow` assess→refine→generate→[extract facets]→persist→charge (no retry loop, evaluator or Rejected candidates since PR-3); runs standalone or as a child of [[MapForgeAgent]]'s dedup barrier.
* [[PhaseOrchestrator]] — **SUPERSEDED** (worker class deleted #613) → its sequential phase chain is now the [[MapForgeAgent]] workflow structure in [[Orchestrator-Service]].
* [[AgenticImageGenerationPipeline]] — **SUPERSEDED** (worker class deleted #583/#613) → now the [[AssetForgeAgent]] workflow in [[Orchestrator-Service]].
* [[Prompt-Versioning]] — When a prompt change needs a new `vN.yaml` and when it is an in-place correction: add a version when what the model is asked to PRODUCE changes, edit in place when the prompt restates a fact the CODE owns. Selection is the numeric max of FILENAMES while `metadata.version` is unvalidated (three shipped prompts disagreed); prose restating a code constant must be pinned or it goes quietly false.
* [[Test-Capture-Wrappers]] — **RETIRED** — the `_*` invoke-var convention has had no consumer since #613; capture attribution goes through `RecordingAgentRunner` ([[Review-Capture-Pipeline]]).

### Subsystem: Orchestrator (ADK + Temporal)
* [[Temporal]] — The durable workflow runtime: workers poll a task queue and run deterministic workflows + side-effecting activities. Activities are registered via `Worker.create({ activities })` and invoked by name at runtime. Registration/proxy mechanics, signals, child workflows, replay, local-vs-Cloud.
* [[Orchestrator-Service]] — The `apps/orchestrator` Temporal worker that **replaced** the hand-rolled agent pipeline ([[MapForgeAgent]] / [[PhaseOrchestrator]] / [[AgenticImageGenerationPipeline]]) with ADK agents on Temporal. Map-forge + asset-forge **cut over** (worker agent code deleted #611/#613), Phase 4 (prod / Temporal Cloud) remaining. Also runs upload ingestion and map export (`assetIngestWorkflow` / `mapExportWorkflow`, retire-worker PR-5). Owns the credit-outbox and retention Schedules (retire-worker PR-6). Pub/Sub stays ingress+egress so the API/UI contract is unchanged.
* [[Temporal-Workflow-Activity-Boundary]] — The load-bearing orchestrator rules: deterministic workflows vs side-effecting activities, coarse activity grain, the closure-DI factory, idempotent side-effects, and the byte-compatible egress envelope.

### Subsystem: Credits & Billing
* [[CreditSystem]] — The credit economy on an **owned double-entry ledger** (`packages/credits`, database `atlasforge_ledger`): four read-or-write interfaces (`IAccountInquiry`, `ICostRecorder`, `IAccountManager`, `IAccountAdmin`) over a posting engine that owns account selection; grants as 90-day lots drawn oldest first, then Debt; Map Forge run holds and settles; per-call AI cost in USD separate from per-action credit charges; Forge Realm revenue books; Patreon grants from the auth outbox; ledger I/O Temporal-activities-only. Formance removed (PR-15).

### Subsystem: Review & Capture Tooling
* [[Review-Service]] — Localhost-only Fastify backend + React SPA for human review of AI output; one source — the `agent_runtime` audit DB — with signed asset images and reviewer tags persisted to `stage_tags` via a narrowly-scoped RW pool.
* [[Review-NodeTree-UI]] — The review frontend: a data-driven LangGraph-style node tree rendering the `agent_runtime` stage/action/artifact tree as-is (no client reconstruction), with lazy artifact bodies, Monaco/image-viewer dispatch, per-node `nodeRef` tagging, and live-run polling.
* [[Review-Capture-Pipeline]] — How Map Forge + Asset Forge runs get captured: the orchestrator's Temporal workflows open the `agent_runtime` tree via audit activities and thread an `AuditStageRef` into activities, which record via `RecordingAgentRunner` (llm-call), `recordImageGenAction` (image-gen) and `RecorderAssetAuditSink` (asset-persist); `AssetPersister.finalizeAsset` links the accepted asset with a P-3 verdict (no rejects since PR-3).
* [[AgentRunAudit-Sequencing]] — The ordering contract for the audit tree: the projector merges a stage's child-stages + own actions into ONE list sorted by `sequence`, so a stage's direct children must draw from a single monotonic counter (mix stages+actions on one stage → they collide). Recorder mechanisms (`startStage` explicit, `recordAction` MAX+1-over-actions, root `nextSequence`) are sibling-blind; producers coordinate. Worked examples: asset-forge generation stage (assess=0 / attempt-1=1 / [extract-facets=2] / persist=2|3) + map-forge `discovery` sub-stage.