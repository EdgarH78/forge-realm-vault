---
Summary: SUPERSEDED. The inner assess→refine→generate→evaluate retry loop (`apps/worker/src/AgenticImageGenerationPipeline.ts`) for AI asset images was DELETED in the ADK+Temporal migration — asset-forge image generation moved to [[Orchestrator-Service]] in Phase 1 (the worker's standalone handler went at the #583 cutover; the shared classes + this pipeline were deleted in #613 once map-forge no longer used them). Its successor, the Asset-Forge workflow (`assetForgeWorkflow`), first kept the same loop over coarse ADK activities; since retire-worker-and-image-service PR-3 it is a single pass (assess→refine→generate→persist, no evaluator, no retry loop). Kept as a redirect.
Tags: #image-gen #retry-loop #superseded #atlasforge
---

# AgenticImageGenerationPipeline  *(superseded)*

> **Status: SUPERSEDED — code deleted.** `AgenticImageGenerationPipeline.ts` + the worker `IntentAssessor` / `PromptRefiner` / `ImageEvaluator` were removed (#583 handler cutover, #613 shared-class deletion). The live agent is **[[AssetForgeAgent]]** (the `assetForgeWorkflow` in [[Orchestrator-Service]]) — read that for the current implementation.

## What replaced it
- The bounded `maxAttempts = 3` **retry loop** became the `assetForgeWorkflow` orchestration, and was then removed entirely (PR-3): the workflow makes exactly one generation; each step is a coarse, idempotent **activity** ([[Temporal-Workflow-Activity-Boundary]]).
- `intentAssessor.assess` → **`assessIntent`** activity; `promptRefiner.refine` → **`refinePrompt`**; generate + post-process → **`generateAndProcess`** (Gemini direct gen + in-process [[ImageProcessing]] post-processing since PR-2, idempotency-wrapped). `imageEvaluator.evaluate` became `evaluateImage`, which PR-3 deleted along with the evaluate prompts.
- The **refiner-owns-strategy** rule carries over into the ADK agents: the refiner is the sole authority over `backgroundColor` / `backgroundRemovalMethod` (the marker lines; `USE_REFERENCE_IMAGE` is still parsed but unused). There is no evaluator and no severity-gated retry any more; see [[AssetForgeAgent]].
- Map-forge consumes asset-forge as a **child workflow** per unique asset (fanned out from the dedup barrier in `mapForgeParentWorkflow`), replacing the old `AssetResolver`-closure call site.
- Per-asset credit deduction is now the `chargeUser` activity (authoritative, post-persist); exhaustion surfaces as a `CREDITS_EXHAUSTED` event rather than a thrown `InsufficientCreditsError`.
