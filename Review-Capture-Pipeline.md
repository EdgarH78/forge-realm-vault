---
Summary: How Map Forge and Asset Forge runs get captured for review. **One source:** the orchestrator's Temporal workflows open the `agent_runtime` audit tree (stages · actions · action_artifacts) through best-effort audit activities (`startAuditRun` / `startAuditStage` / `endAuditStage`) and thread a serializable `AuditStageRef` into each activity; activities record their own actions against it — `RecordingAgentRunner` (llm-call), `recordImageGenAction` / inline `generateAndProcess` (image-gen, background-removal), `RecorderAssetAuditSink` (asset-persist). All writes go through `RunAuditRecorderPostgres` (`packages/agent-runtime`), which swallows its own failures. `AssetPersister.finalizeAsset` links the accepted asset with a `verdict` (single-pass since retire-worker-and-image-service PR-3: no rejected candidates are linked any more). The worker-side `AuditingLLM` / `AuditingImageGenerator` / `AuditingRenderClient` / `AuditRunContext` (AsyncLocalStorage) decorators were deleted with the worker agent surface (#613, 2026-06), as was the earlier file-capture sibling (R-3 + R-4). [[Review-Service]] projects the resulting tree as-is (`projectRunTree` / `projectNodeDetail`); the UI is [[Review-NodeTree-UI]].
Tags: #review #tooling #atlasforge #service-architecture #foundational
---

# Review Capture Pipeline

The review tool reviews *real* model output, so something has to run the real agent and persist every model decision in a reviewable shape. That "something" is the orchestrator's audit path — the same workflows serve production and the live integration harness (`run-map-forge-integration`). This atom documents what gets recorded, how attribution works, and where the audit tree lives.

## One source: agent_runtime

Captured runs land in three tables under the `agent_runtime` schema (a separate physical DB from `atlasforge`):

| Table | Shape |
|-------|-------|
| `stages` | Tree of generation lifecycle frames (`STAGE_TYPE`): `run` → `phase` / `level` → `room` / `attempt` / `generation` / `facet-extraction`. Each row carries `name`, `stage_type`, `metadata` (`{ levelIndex, roomId, attemptIndex, … }`), status, and parent. |
| `actions` | Leaf events under a stage (`ACTION_TYPE`): `llm-call`, `image-gen`, `background-removal`, `render`, `asset-persist`, `floor-plan-check`, `stair-zone` (`image-service` is still declared). Carries `action_type`, `metadata` (`{ promptName, provider, … }`), model/token/cost/latency telemetry. |
| `action_artifacts` | Per-action input/output payloads. `kind` ∈ {`text`, `asset`, `json`}; `direction` ∈ {`input`, `output`}; `asset_id` is the soft cross-DB ref to the main `atlasforge.assets` table. |

The `agent_runtime` DB is read-only from the review service ([[Review-Service]] holds the three-pool wiring). [[Architecture-Decoupling]] §3 (repository pattern, artifact handoff): the review service has no dependency on the orchestrator or worker — the agent_runtime row shapes are the entire contract (it keeps its own copy of the `AUDIT_META` keys; producers import `packages/schema/src/domain/audit/auditMetadataKeys.ts`).

## Recording seams (orchestrator)

There is no ambient context: the workflow owns the tree shape and hands each activity an `AuditStageRef {stageId, rootStageId}`; absent ref ⇒ the activity records nothing.

- **Audit activities** (`apps/orchestrator/src/activities/auditActivities.ts`) — `startAuditRun` (open-or-reuse the root via `findRootStage`, carrying the resumed `nextSequence`), `startAuditStage`, `endAuditStage`, `recordAuditAction`, `recordAuditArtifact`. Not idempotency-wrapped; a retry may duplicate a child row (accepted).
- **`RecordingAgentRunner`** (`activities/agents/RecordingAgentRunner.ts`, built via `wrapAgentRunner`, a no-op without stage + recorder) — one `llm-call` action per `run`/`runText`: input text artifact (system + user prompt), one input `asset` artifact per image part with a `sourceRef`, output text/json; model/tokens/latency; records on failure too. `promptName` comes from the activity's `RecordingAgentCtx` and is stamped as `AUDIT_META.promptName`.
- **`recordImageGenAction`** (`activities/audit/recordImageGen.ts`) — hero / reference `image-gen` actions (prompt in, persisted asset out). `generateAndProcess` records its `image-gen` + `background-removal` actions inline.
- **Render** — `render` actions are written by `roomEvalWorkflow` (the `renderRoom` snapshot, persisted as an `Intermediate` asset; disposition `accepted-no-render` when the render-service fails) and `drawRoomWireframe` (wireframe asset). Render-service is deprecated/left down, so expect `accepted-no-render` locally.

`RunAuditRecorderPostgres` is wired in `apps/orchestrator/src/worker.ts` when `AUDIT_ENABLED=true`, else `NullRunAuditRecorder` (well-formed handles, no writes). Sequence allocation is the producers' job: [[AgentRunAudit-Sequencing]].

## Asset linkage (T-B7) — accepted only

`AssetPersister` (`packages/asset-infra`) writes linkage through an `IAssetAuditSink`. The `persistAsset` activity builds a `RecorderAssetAuditSink` over the workflow's generation stage (starting at `auditSequenceBase`: 2, or 3 after an extraction-mode facet stage) and passes it to `finalizeAsset` as a per-call override; the persister's default sink is `NullAssetAuditSink`. `finalizeAsset` calls `recordAssetOutput(chosenV2.id, { accepted: true, verdict })` — one `asset-persist` action with one output `asset` artifact carrying `{ accepted: true, verdict }`. `AssetAuditOutputMetadata` is narrowed to that accepted shape; nothing writes `accepted: false` any more.

`AuditVerdict` (P-3) is now `{ attemptCount: 1, refinedPrompt, acceptedRefineResult }`. Historical runs' artifacts still carry the old shape (`finalEvaluation`, `rejectedCandidates[]` with per-attempt eval classes) — the review frontend's `VerdictJson` keeps those fields optional, so old runs still render.

The reject→accepted grouping for **historical** runs is still resolved at *projection time* via `asset_relationships.relationship_type='rejected_candidate_for'` (`AuditAssetResolver.resolveRejectedParents`, kept read-only under DF2); new runs produce no such rows.

The v1 raw image (pre-bg-removal) is NOT separately recorded; it's reached at projection time via `assets.parent_version_id` (`AuditAssetResolver.resolveRawParents`) and surfaced as the asset descriptor's `final-raw` variant. Same "row absent → silently omit" policy as the other resolvers.

## Stage-tree correlation

Attribution is structural: workflows open explicit `level` / `room` / `attempt` / `generation` stages and stamp `AUDIT_META` keys (`levelIndex`, `roomId`, `attemptIndex`) on stage and action metadata; activities pass domain hints through `RecordingAgentCtx.metadata`. Producers MUST import the `AUDIT_META` / `STAGE_TYPE` / `ACTION_TYPE` constants — a typo silently mis-attributes (the historical "everything lands on `top-down-room-unknown`" bug). The prompt-store `_*` invoke-time keys (`_room_id`, `_promptName`) are still mirrored onto `rendered.parameters`, but no recorder reads them now.

Map Forge has no whole-map `final-render` stage any more (deleted with the worker agent); per-room renders live under each room's eval `attempt` stage.

## Asset Forge

`assetForgeWorkflow` writes the same tree: a standalone run owns a `run` root + `generation` child; a map-forge child nests one `generation` stage under the parent's `assets` phase. Under the generation stage: the assess llm-call, **one** `attempt-1` stage (refine llm-call, image-gen, background-removal), an optional `extract-facets` stage, then the single `asset-persist`. No separate writer.

## Projection back to the wire contract

The review service projects `agent_runtime` rows as-is into the tree-shaped `RunTree` / `NodeDetail` wire contract the frontend consumes (see [[Review-Service]] for the wiring and `apps/review-service/backend/src/services/auditProjection.ts` — `projectRunTree` / `projectNodeDetail` — for the pure projection functions). The frontend renders the tree directly; the flatten-and-reconstruct path was deleted in the LangGraph redesign Phase 6 (2026-06).

## What was retired (R-3 + R-4 + R-5, #613; 2026-06)

- Worker `AuditingLLM` / `AuditingImageGenerator` / `AuditingRenderClient` / `AuditRunContext` (`withAuditRun` / `withStage`) — deleted with `apps/worker/src/agents/**` (#613); the orchestrator path above replaces them.
- `StageManifestWriter` (numbered per-stage JSON + `manifest.json`) — deleted.
- `writeAttemptArtifacts` (per-asset `verdict.json` + raw/processed/final images) — deleted.
- `CapturingLLM` / `CapturingImageGenerator` / `CapturingRenderClient` / `CapturingApplyFix` / `CapturingArtifactRepository` — deleted.
- `apps/worker/test-fixtures/**/__output__/` runtime trees — no longer produced; the audit DB is the sole capture path.
- `REVIEW_DB_ENABLED` flag — removed; the DB IS the source.

## Boundaries

- What reads the captured tree and serves it: [[Review-Service]].
- How a reviewer navigates a run: [[Review-NodeTree-UI]].
- The pipelines being captured: [[MapForgeAgent]], [[AssetForgeAgent]], [[Orchestrator-Service]], [[AssetVersioning-and-Relationships]] (for the v2→v1 raw link). Sequence contract: [[AgentRunAudit-Sequencing]].
- Foundational rules cited: [[Architecture-Decoupling]] (DI, repositories, artifact handoff), [[Architecture-Determinism]] (audit truth = projector source of truth), [[Type-Discipline]] (narrow at the DB/JSON boundary).
