---
Summary: RETIRED (2026-10-18). The `_*` invoke-var convention has no live consumer: the worker auditing decorators that read it were deleted in #613, and orchestrator activities call `prompt.render()` and attribute calls explicitly through `RecordingAgentRunner`. Kept as a redirect; see [[Review-Capture-Pipeline]].
Tags: #testing #retired #atlasforge #foundational #integration-tests
---

# The `_*` Invoke Convention  *(retired)*

> **Status: RETIRED — no consumer.** `ImageGenPrompt.invoke` still copies `_*` keys onto `rendered.parameters`, but nothing reads them. Do not follow this convention for new agents; capture attribution goes through `RecordingAgentRunner` and explicit audit stages ([[Review-Capture-Pipeline]]). The text below is historical.

Agent code routes per-call attribution (room, attempt, prompt identity) through invoke-time arguments without polluting the prompt template's variable space. The mechanism is implicit and easy to break — this atom documents the contract that every prompt invocation MUST follow if its capture should attribute correctly.

## The convention

Callers pass invoke-time metadata via `_*`-prefixed keys on the `invoke()` arguments object:

```typescript
await imageGenPrompt.invoke({
  // ─── prompt vars (consumed by the YAML template) ───
  category: 'top-down',
  reference_image_url: refUrl,
  // ─── system metadata (mirrored to parameters; not template-consumed) ───
  _room_id: roomId,
  _attempt_index: attempt,
});
```

`ImageGenPrompt.invoke` then (`LLMPrompt.invoke` does **not** mirror `_*` keys — it only sets `_promptName`):

1. Renders with all variables; `_*` keys are undeclared and unreferenced, and `VariableValidator` skips the unknown-variable warning for them (they are not stripped).
2. Mirrors the `_*` keys onto `rendered.parameters`.
3. Historically, the worker audit decorator on the outbound seam read `rendered.parameters` and recorded the call against the right room / attempt / stage in the `agent_runtime` tree.

Code that needs per-room/per-attempt routing — e.g. attributing `top-down-room-{roomId}` captures back to a room's wire stage — reads `parameters._room_id` rather than parsing slug filenames.

## What is non-spoofable

`_promptName` is **system-reserved**. It is set by the prompt's own `metadata.name` field in the YAML (loaded by [[prompt-store]] at construction time), not by `invoke()` callers. If a caller passes `_promptName` as an invoke var, it is silently dropped from the mirrored parameters — the system-set name wins.

This was load-bearing when the projector's `stageTypeForAction` mapped `metadata.promptName` → wire stage type via `PROMPT_NAME_TO_STAGE_TYPE`. Neither exists in the review-service backend now: `auditProjection.ts` labels an action node from `AUDIT_META.promptName` (stamped by `RecordingAgentRunner` from its explicit `ctx.promptName`), and stage types come from the workflow-opened stages.

Everything else (`_room_id`, `_attempt_index`, future `_*` keys) is caller-stamped and trusted — the discipline lives at the call site.

## Who consumes it

After PRs R-3 + R-4 (2026-06) the consumers were the worker's auditing decorators — **all deleted with the worker map-forge surface in #613** (only a comment in `RecordingAgentRunner.ts` names `AuditingLLM` as its predecessor). The only remaining `invoke()` callers are the unwired worker `ImageGenerationAgent` and `packages/agents` `createPromptAgent`. What they did:

- **`AuditingLLM`** reads `parameters._promptName` and stamps it on the `llm-call` action's metadata.
- **`AuditingImageGenerator`** reads `parameters._promptName` (image-gen prompt name like `image-gen/walls/refine`) and the per-room `_room_id` to attribute captures.
- **`AuditingRenderClient`** doesn't go through a prompt, so it reads `RenderOptions.roomId` / `attemptIndex` directly (same conceptual channel, different transport).

The room/attempt context is *also* set on the audit stage tree itself — today by the workflows' `startAuditStage({ stageType: STAGE_TYPE.room | attempt, metadata: { roomId | attemptIndex } })` (the worker's `withStage` is gone), so the projector derives it from the stage tree. In the orchestrator that stage channel, plus `RecordingAgentCtx.metadata`, is the only one.

## Historical context — the retired Capturing\* wrappers

The convention was originally introduced for the integration-test `CapturingLLM` / `CapturingImageGenerator` / `CapturingRenderClient` / `CapturingApplyFix` / `CapturingArtifactRepository` helpers that wrote `apps/worker/test-fixtures/**/__output__/` capture trees for the review tool to read. Those wrappers were deleted in PR R-4 once the auditing decorators ([[Review-Capture-Pipeline]]) became the sole capture path — the integration tests now assert directly against the `agent_runtime` audit tree.

The convention itself outlived the wrappers. Any future capture consumer (production or test) reads `rendered.parameters` the same way.

## What can break attribution

The historical bug: a new prompt invocation that omits `_room_id` (or stamps it wrong) silently lands its captures on a `top-down-room-unknown` placeholder, and the review tool's per-room view shows mystery calls under no room.

The audit decorator can't enforce this — `_room_id` is a soft optional. Mitigations:

- **Lint surface:** when adding an LLM or image-gen invocation in a per-room loop, scan call sites for the convention.
- **Test surface:** the old `map-forge.integration.test.ts` (deleted) asserted per-room counts; the live harness is now `run-map-forge-integration` (`scripts/capture-map-forge-fixture.sh`). `ImageGenPrompt.invoke.test.ts` pins the mirror + `_promptName` non-spoofability.
- **Stage-tree backup:** the orchestrator's `roomWorkflow` / `roomEvalWorkflow` / `assetForgeWorkflow` open `room` / `attempt` stages with `roomId` / `attemptIndex` metadata, so correlation comes from the stage tree even when an action's own metadata is missing.

## Boundaries

- How the decorators record + correlate: [[Review-Capture-Pipeline]].
- The wire contract the captures project into: [[Review-Service]].
- The prompt-store seam that mirrors `_*` keys onto `rendered.parameters`: read `packages/prompt-store/src/types.ts` for the exact API.
