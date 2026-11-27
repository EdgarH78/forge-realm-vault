---
Summary: The **asset-forge agent** — the system that turns one furnishing/asset request into a finalized, background-removed asset image. Like [[MapForgeAgent]] it is NOT a class (no `AssetForgeAgent.ts`); it is the `assetForgeWorkflow` durable workflow (`apps/orchestrator/src/workflows/assetForgeWorkflow.ts`) + its activities + three ADK agents (`intent_assessor` / `prompt_refiner` / `facet_extractor` (extraction mode only)) run through one `AdkAgentRunner`, with the pure marker/background-colour logic in `@atlasforge/asset-forge-core`. It makes **exactly one generation: assess → refine → generate → [extract facets] → persist → charge** (single pass since retire-worker-and-image-service PR-3; the evaluator retry loop, ranking and Rejected candidates are gone). Runs two ways: standalone (image-gen Pub/Sub ingress) and as a **child workflow** fanned out from [[MapForgeAgent]]'s dedup barrier. See [[Temporal-Workflow-Activity-Boundary]].
Tags: #asset-forge #image-gen #orchestrator #agent #temporal #adk #atlasforge
---

# AssetForgeAgent

The asset-forge agent generates one asset image from a request and finalizes it (background removed, persisted, credited). There is **no `AssetForgeAgent` class** — the agent is the `assetForgeWorkflow` (deterministic, single pass) + its activities + the ADK agents it drives. Its activities' headers (e.g. `generateAndProcess`) call it a port of the worker's `AgenticImageGenerationPipeline.generate()`; the agent persona lives in the prompt store + `AdkAgentRunner`, not in a TS class. This is the inner loop; [[MapForgeAgent]] is the outer one.

## The control flow
`assess → attempt-1 [refine → generate] → [extractFacets] → persist → charge` — one generation, no workflow-level retry (refactor AD7, B6):
```
canAffordAction     (advisory pre-flight)
assessIntent        (ADK intent_assessor → IntentAssessment)
refinePrompt        (ADK prompt_refiner, free-text + marker lines)
generateAndProcess  (Gemini direct gen → in-process post-processing on a worker thread → persist candidate)
[extractFacets]     (extraction mode only)
persistAsset → chargeUser   (produceAndCharge pairing)
```
- **Failure** — a `generateAndProcess` failure that survives Temporal's 2 activity attempts (transient error, `StorageLimitError`, `ProcessingOptionsInvalid`) emits an `error` event and fails the run with a non-retryable `GenerationFailedError` carrying the cause. Map-forge drops that furnishing; a standalone request errors.
- **Duplicate** — `{kind:'duplicate'}` from `generateAndProcess` (the `(owner, sha256)` dedup) ends the run as `{kind:'duplicate'}`: audit closes `completed`, nothing is persisted or charged, no second image.
- **Extraction mode** (`mode:'extraction'`, from map-forge Objects or a library upload) — `generateAndProcess` uses `image-gen/extract/image` driven off `extractionLabel` + the reference; then `extractFacets` (`facet_extractor`) derives facets from the generated image (best-effort, null ⇒ keep intent facets).
- **Output**: `{kind:'completed', assetId}` or `{kind:'duplicate'}`. `persistAsset` receives only the `chosen` candidate (refs + refine decision) — no `rejected[]`, no attempt count.
- **Quality trade (accepted, AD7/R2)** — a refused background is persisted and charged; nothing re-rolls it. Over 872 local generations the removed loop paid for 1.72x the images, and in runs that retried, attempt 1 still won 56% of the time.
- **Progress events** — `assess`, `refine`, `generate`, plus `evaluate` before facet extraction; no attempt/score fields.

The workflow is deterministic — all I/O is proxied activities ([[Temporal-Workflow-Activity-Boundary]] §1). Refs (never image Buffers) cross the workflow/activity boundary.

## Activities
**ADK-agent activities** (each runs a `prompt_*`/`image_*` agent via `IAgentRunner`; all fall back to DEFAULTS on failure rather than throw — durability parity with the old worker):
- `assessIntent` — `intent_assessor`, structured output → `IntentAssessment` (category, art style, facets); applies caller `overrides`.
- `refinePrompt` — `prompt_refiner`, **free-text** (`runText`, no output schema — the YAML emits marker lines); loads `image-gen/<category>/refine` → falls back `image-gen/refine`. No image parts; `has_prior_attempt` is always `'false'`, so the YAMLs' prior-attempt/feedback branches stay inert (prompt files unchanged).
- (`evaluateImage` / `image_evaluator` and the `image-gen/**/evaluate` prompts were deleted in PR-3.)

**Side-effect activities** (throw → Temporal retries):
- `generateAndProcess` — the gen pipeline: prompt resolve → bg/method select → reference threading → **Gemini direct gen** → **in-process post-processing**: `toPostProcessOptions` maps the prompt's `ProcessingOptions` (mapped *before* the paid Gemini call; removal without a valid colour → non-retryable `ProcessingOptionsInvalid`) and [[ImageProcessing]]'s `IAssetImagePostProcessor` runs on its worker-thread pool, so the flood fill never blocks activity I/O or heartbeats (ERD AD6). It decides from the pixels whether a background exists; the `BackgroundVerdict` is logged and recorded as `bgVerdict` on the background-removal audit action → **persist candidate** as a Drafted v1(raw)/v2(processed) version chain. Returns `{kind:'created', rawRef, processedRef}` or `{kind:'duplicate'}` — refs only, no residual signal. The only reference image it threads is the caller's `userReferenceRef` (extraction crop, floor palette, user upload).
- `persistAsset` — finalize of the generated candidate (`finalizeAsset` status transitions on the already-Drafted rows; placement facets from `DEFAULT_PLACEMENT` = bottom/cardinal); pre-signs a 24h thumb URL; builds the `RecorderAssetAuditSink`.
- `resolveAssetInfo` — reads a minted asset's dims + `size`/`wall_attached` facets for [[MapForgeAgent]]'s `compileRoom` (`{ok:false}`, never throws).
- `extractFacets` — extraction mode only, once on the generated image (`{…} | null`, never sinks the run).
- `canAffordAction` / `chargeUser` · `publishEvent` · the audit recorder set.

## How it uses Temporal
- **Idempotency** (`shared/idempotency.ts`: get → run `fn` → `putIfAbsent` → re-read) keys: `generateAndProcess` → `${generationId}:attempt:1:gen` (the attempt number is a constant now, kept byte-identical, ERD §5.2); `persistAsset` → `${generationId}:persist`; `publishEvent` → `${generationId}:event:${seq}`. `chargeUser` does **not** use the util — the ledger event's unique idempotency key replays a retried charge at the source of truth.
- **Replay** — `__fixtures__/assetForgeWorkflow.history.bin` is a single-pass recording (PR-3). Pre-PR-3 histories (the retry loop, `evaluateImage`) do not replay against this code, so in-flight `assetForgeWorkflow` runs are terminated before such a deploy.
- **Retry policy** — `generateAndProcess` is bounded to `maximumAttempts: 2` (every retry re-bills Gemini; it is the *only* generation retry — the workflow has no loop); persistAsset/chargeUser `5`, events/audit `3`, ADK agents + canAffordAction `3`.
- **Throttled queue** — `generateAndProcess` runs on `GEMINI_IMAGE_TASK_QUEUE` ('gemini-image-gen'). `worker.ts` pulls it (+ `genHeroImage`/`genReferenceImage`) out of the default worker and spins a second activity-only worker with the throttle spread in. Throttle is opt-in env: `GEMINI_IMAGE_MAX_RPS` → `maxTaskQueueActivitiesPerSecond` (server-enforced, the 429 defense), `GEMINI_IMAGE_MAX_CONCURRENT` → `maxConcurrentActivityTaskExecutions`. Unset → SDK default (unlimited), never a hard cap. Prod sets `GEMINI_IMAGE_MAX_CONCURRENT=4` in `cloudbuild.yaml` (retire-worker-and-image-service M13): post-processing now runs in the orchestrator, so this cap is what keeps a Map Forge burst inside the 2Gi worker pool.

## Two invocation paths
- **(a) Standalone** — the image-gen ingress subscribes `atlas-image-gen-requests`, verifies the job token (`image-gen`, `generationId`), trusts the verified `sub` over body `userId`, and `client.start('assetForgeWorkflow', { workflowId: generationId, ... })` (`REJECT_DUPLICATE` → re-delivery is a safe no-op).
- **(b) Child of map-forge** — [[MapForgeAgent]]'s map-wide dedup barrier fans out one `executeChild(assetForgeWorkflow, ...)` per unique `dedupKey` (the same chair in N rooms generated once); child `generationId = ${parent}:asset:${dedupKey}`, threaded `levelPalette`/`levelMaterials` + per-asset `creditCost`. A failed/duplicate child drops its furnishings (`{ok:false}`) rather than sinking the map.

## Refiner-owns-strategy contract
The refiner is the **sole authority** over the strategy markers, emitted as trailing free-text lines and parsed by `parseRefineMarkers` (`@atlasforge/asset-forge-core`):
```
BACKGROUND_COLOR: #FF00FF
BACKGROUND_REMOVAL_METHOD: chroma-key-flood
USE_REFERENCE_IMAGE: false
```
Ported **verbatim** from the worker's `PromptRefiner`. `generateAndProcess` consumes them as authoritative (refiner color wins over the category default; refiner method wins over the `chroma-key-flood` default for chroma backgrounds). `USE_REFERENCE_IMAGE` is still parsed into `RefineResult.useReferenceImage` for grammar parity but nothing consumes it — there is no prior image. `@atlasforge/asset-forge-core` is now just `refineMarkers.ts` (+ `RefineResult`) and `backgroundColor.ts`; `gates`/`ranking`/`feedback`/`retryStrategy`/`priorAttempt`/`unevaluated` were deleted. Allowlists: `ALLOWED_BG_COLORS = CHROMA_BG_HEXES` (magenta default; gray dropped), `ALLOWED_REMOVAL_METHODS = {chroma-key, chroma-key-flood}` (SAM removed). See [[ImageService]].

## Credits + audit + persistence
`canAffordAction` is an advisory pre-flight; the **authoritative** charge is `chargeUser` **after** `persistAsset` (asset rows stay finalized on insufficiency — the worker end-state), idempotent via the ledger event's idempotency key ([[CreditSystem]]). The `agent_runtime` audit tree opens a `run` root + one `generation` stage; `persistAsset`'s `RecorderAssetAuditSink` records one `asset-persist` action for the accepted asset with the verdict `{attemptCount: 1, refinedPrompt, acceptedRefineResult}` (the metadata the review projector keys on); no Rejected rows or `rejected_candidate_for` links are produced (DF2 keeps the historical ones). A persisted candidate is an `AssetVersionRef = {assetId, version}`; the chosen v2 is promoted to its target status (`targetStatus`, default `Drafted`; map-forge children pass `Active`). **`DuplicateCandidate` is a Result, not a throw** — `persistCandidate` returns null on the `(owner, sha256)` dedup; `generateAndProcess` maps it to `{kind:'duplicate'}` (throws aren't replay-stable, and the idempotency wrapper stores Results).

This is the live replacement for the worker's deleted [[AgenticImageGenerationPipeline]]; the durability/grain rules are [[Temporal-Workflow-Activity-Boundary]].
