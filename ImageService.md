---
Summary: **RETIRED** (retire-worker-and-image-service PR-4): `apps/image-service/`, `Dockerfile.image-service`, its Cloud Build steps, compose service, CI job and pre-commit step are deleted; [[ImageProcessing]] replaces it in process. The prod `atlasforge-image-service` Cloud Run service stays until the refactor's teardown. The rest of this note is history. Was: the .NET 8 stateless image-processing microservice on port 5100. Phase 8 D-02 made it processing-only: `POST /api/process` runs the chroma-key background-removal pipeline (+ deterministic bbox-crop), resize, and WebP encoding. SAM (AI-detection) removal was deleted 2026-08-03 — removal is chroma-key only, with no default (unresolvable requests → HTTP 422). JWT-validated with the same HS256 secret as [[API-Service]], [[Worker-Service]], and [[Orchestrator-Service]]. CPU-bound; no database; same input → same output (pure pixel ops, no model inference).
Tags: #service #image-service #dotnet #processing #retired #atlasforge
---

# ImageService

> **Retired.** Deleted from the repo in retire-worker-and-image-service PR-4, along with its last callers: the asset-reprocess path (`POST /api/assets/:id/reprocess`, the worker's `AssetReprocessHandler`, the `atlas-asset-reprocess-*` provisioning), `ImageServiceProcessingClient`, `GeminiVisionBoundingBoxClient`, and the `bbox-crop` method and `boundingBox` field in prompt-store `ProcessingOptions`. AI-generated images are post-processed by [[ImageProcessing]] in [[Orchestrator-Service]]. The audit vocabulary key `imageService` (`'image-service'`) stays because stored audit rows carry it. Everything below describes the service as it was, and is kept because [[ImageProcessing]] cites its measured rationale.

## Stack & shape

`apps/image-service/` is a .NET 8 ASP.NET Core app — `mcr.microsoft.com/dotnet/aspnet:8.0-jammy` base image, `Dockerfile.image-service` build. Stack:

- **SixLabors.ImageSharp** 3.1.8 — pixel ops + encoding (WebP encoder is built in).
- **Microsoft.AspNetCore.Authentication.JwtBearer** — HS256 token validation.

No ML model is loaded (the SAM/ONNX model-builder Docker stage and MobileSAM/SAM-2 checkpoints were deleted 2026-08-03). `ImageService.csproj` still references `Microsoft.ML.OnnxRuntime` and `OpenCvSharp4` (SAM-era comments), but no `.cs` file uses them — dead package refs. Port 5100 (`ASPNETCORE_URLS`). `/health` (`MapHealthChecks`, anonymous) returns 200 immediately — pure CPU pixel service, no model warm-up; container healthcheck `curl -f http://localhost:5100/health` gates the `depends_on` of [[Worker-Service]] and [[Orchestrator-Service]].

## Auth

`Program.cs` configures `AddJwtBearer` with `ValidAlgorithms = ['HmacSha256']`, `ValidIssuer = "forgerealm-auth"`, `ValidateAudience = false`, 30-second `ClockSkew`. The single `JWT_SECRET_CURRENT` env var is shared across [[API-Service]], [[Worker-Service]], [[Orchestrator-Service]], [[RenderService]] (decommissioned), and this service — cross-service auth is just "we all trust the same HMAC secret". Every controller is `[Authorize]`.

`forgerealm-auth` is the only accepted issuer here (the `atlasforge-render` issuer is scope-bounded to [[API-Service]]'s asset-read endpoints; [[ImageService]] never sees those tokens).

## POST /api/process — the processing pipeline

`ImageProcessingController.Process(IFormFile image, [FromForm] string processingOptionsJson)`. Multipart form input:

- `image` — raw bytes (up to 50 MB; raw Gemini outputs can be large).
- `processingOptionsJson` — a JSON object (`ProcessImageRequest`) specifying the pipeline. Fields: `removeBackground`, `backgroundRemovalMethod`, `backgroundTargetColor`, `backgroundTolerance`, `boundingBox?`, `resolution?`, `category?`.

The pipeline routes on `backgroundRemovalMethod`:

| Method | Behavior |
|---|---|
| `chroma-key` | **Alias only.** Resolves to `chroma-key-flood`; the standalone pixel sweep is deleted. It removed every matching pixel with no connectivity check, which is how it ate asset detail. Accepted so persisted attempts naming it still process. Magenta `#FF00FF` is the production default (zero hue overlap with stone/iron/wood); see [[AgenticImageGenerationPipeline]] §generate. |
| `chroma-key-flood` | **Discover-then-flood.** Scans the *whole* image for seeds: a pixel seeds a BFS only inside a tight hue window (`SeedHueTolerance` 8 deg), and the flood then expands through the wide window (25 deg) to catch the anti-aliased fringe. Before flooding, `ChromaKeyMath.ClassifyBackground` decides from the pixels whether there is a background at all (260823, commit 21efcacf — **replaced four-corner sampling** and the caller-side category gate). It grids the image into ~16px cells, marks a cell FLAT at per-channel stddev <= 6, clusters flat cells (hue when chromatic, RGB when not), and requires the winning surface to OCCUPY the outer ring of cells, not merely touch it. A surface is keyable when it is **anchored** (within 45 deg `AssignedHueTolerance` of the assigned colour, ring share >= 25%) or **unanchored but dominant** (snaps to a supported chroma and holds >= 70% of the ring — Gemini ignoring the requested colour). Three verdicts: `Detected` → key on the colour **actually measured** (the palette snap is identity only, never the key — keying on the canonical hue was the 260815 defect: Gemini renders magenta 15-35 deg off 300, so the 8 deg seed window admitted nothing); `NoBackground` (no flat surface occupies the frame — a full-image texture) → return the image untouched with residual 0, no retry; `Refused` (achromatic assignment, an unkeyable surface >= 70% of the ring, or an **asset collision**: >= 5% of cells are flat non-member cells within the fixed 25 deg `CentreGuardHueWindow` of the background) → fall back to the assigned colour so the failure surfaces through the residual gate. The collision guard replaced the old centre-patch check, which assumed the asset holds the centre (false for off-centre assets and assets with holes). The 25 deg window is deliberately NOT the request's `backgroundTolerance`: that field is a per-caller recall knob (production sends 20 on generate, 45 on reprocess), and a safety bound must not move when someone tunes recall. Every refusal names its reason in the log, because refusals cost a generation and are the only evidence for tuning these bounds. Getting any of this wrong floods the asset instead of the background, which nothing downstream detects (see the over-removal note below). |
| `bbox-crop` | Crop to the provided bbox without removal; trivial pass-through after framing. Uses the `boundingBox` field (supplied by [[Worker-Service]]'s `GeminiVisionBoundingBoxClient`); the only remaining consumer of that client. |

> **Seeding changed from four-corner to whole-image (this reverses 260502-iyj).**
> Corner seeding could only reach background connected to the frame, so an
> enclosed pocket — chroma through lantern glass, between chainmail links,
> behind a torch bracket — survived as a leak. Seeds are now found by scanning.
>
> The old rationale was that interior bg-matching pixels must be preserved
> ("magenta lampshade gets eaten"). That protection is now the **tight seed
> window** plus the refiner's `BG_COLOR` retry
> (`packages/asset-forge-core/src/backgroundColor.ts`), not connectivity — the
> two cases are indistinguishable by connectivity, and the keyed colour is
> chosen precisely so assets do not contain it.
>
> Consequence: the two chroma methods converged completely — `chroma-key` is now
> an alias that `PostProcessingPipelineFactory` resolves to `chroma-key-flood`.
>
> Gating asymmetry worth knowing: chroma-leak (what this fixes) is caught
> deterministically by `ResidualRatio` -> `isHardReject` (`RESIDUAL_FAIL_WEIGHT
> = 100`). Over-removal (what this permits) has **no** deterministic metric —
> `completeness` is advisory-only and does not gate retry.

> **There is now exactly ONE background-removal algorithm.** Scan the whole image
> for pixels inside a tight hue window around the keyed colour; each match seeds a
> 4-connectivity flood that expands through a wider window. Nothing else.
>
> Deleted with it: the standalone pixel-scan processor, and both of the flood's
> escapes into an RGB tolerance scan (the achromatic-target branch and the
> low-removal-ratio fallback). Those were the pixel scan under another name.
>
> A background that cannot be keyed is now a **failure, not a degraded success**:
> nothing is removed and `ResidualRatio` reports 1, so `isHardReject` fires and the
> refiner retries the background COLOUR. `MinChromaKeyRemovalRatio` changed meaning
> — it was the fallback trigger, it is now the failure threshold.

There is **no default method**. `removeBackground:true` with no resolvable method (Decals falls back to `chroma-key`), or a chroma-key method with no `backgroundTargetColor`, throws `PostProcessingValidationException` → **HTTP 422** (`PostProcessingPipelineFactory` + `ImageProcessingController`). This replaced the old silent `else → sam` default when SAM was removed.

Post-removal stages (apply to all methods). There is no denoise stage — the pipeline is removal processor (if any) → resize → encode:

1. **Resize** (`ResizePostProcessor`) — if `resolution` is set and the longest edge exceeds it, resize the longest edge to that value preserving aspect (used for the `DOWNSCALE_CATEGORIES` in `packages/asset-forge-core/src/backgroundColor.ts`: walls, objects, doors, windows, tileableobjects, stairs).
2. **WebP encode** — lossless at quality 90 when background removal ran (alpha), lossy at quality 85 otherwise — returned as `image/webp` binary response.

## POST /api/generate — legacy

`ImageGenerationController` routes on a `Provider` field to one of `OpenAiImageGenerator`, `ReplicateImageGenerator`, `GeminiImageGenerator`, or `StubImageGenerationService`. Phase 8 (260430-lx3) moved active generation to `DirectGeminiImageGenerator` (now in `packages/image-clients`), which calls Gemini directly; it runs in [[Orchestrator-Service]]'s `generateAndProcess` activity. This endpoint is kept for backwards compatibility with the older asset-forge flow but is **not on the AgenticPipeline hot path**.

## Statelessness

No database connection. No on-disk cache that survives restart. Identical input → identical output — the pipeline is pure pixel ops with no model inference (deterministic since SAM's ONNX path was removed).

This is what makes the service trivial to scale. Cloud Run sets concurrency based on CPU; horizontal scaling is unrestricted because there's no shared state. Cold starts are fast — there is no model to load; a warm instance handles a `/api/process` call in under a second for typical 1024px inputs.

## Callers

None (PR-4). History: [[Orchestrator-Service]] stopped calling it in PR-2 (in-process post-processing), [[API-Service]] in PR-3 (reject promotion deleted), and [[Worker-Service]]'s asset reprocess (`AssetReprocessHandler`, with `bbox-crop` for Walls/Doors via `GeminiVisionBoundingBoxClient`) was deleted with the service in PR-4.

## What this service is NOT

It is **not** the only image-processing surface — [[Orchestrator-Service]] also runs a Node `sharp` pipeline inside `AssetIngestionService` (the `ingestAsset` activity, moved from [[Worker-Service]] in retire-worker PR-5) for generating thumb/preview WebPs from uploaded files (no BG removal needed for user uploads). The split: **AI-generated** images are chroma-keyed by [[ImageProcessing]] in the orchestrator; **user-uploaded** images go through `ImageProcessorSharp` (now in [[ImageProcessing]]) for resize-only.
