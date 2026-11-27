---
Summary: `@atlasforge/image-processing` — the server-only package that replaces the .NET [[ImageService]]. Buffers in, buffers out: chroma-key background removal (flat-cell classification + discover-then-flood + edge feathering), longest-edge downscale, WebP encode, and export transcoding. sharp is an internal detail — no exported type references it and `package.json` exports only the root entry, so internals cannot be deep-imported. Ported line-for-line from the C# and pinned by a visual-equivalence suite captured from the live service. The UI may never import it.
Tags: #package #server #image #sharp #background-removal #atlasforge
---

# ImageProcessing

`packages/image-processing/` (retire-worker-and-image-service refactor, PR-1; PR-2 added the worker-thread pool and the `IImageProcessor` move and made [[Orchestrator-Service]]'s `generateAndProcess` its first consumer). Server-only, like [[VectorCanvas]]'s `server-core`.

## Public surface

| Export | Role |
|---|---|
| `IAssetImagePostProcessor.process(raw: Buffer, options)` → `{ image, originalSize, background }` | Generated-asset post-processing: decode → remove background → downscale → WebP. Replaces `POST /api/process`. |
| `IImageTranscoder.transcode(source: Buffer, target: 'png'\|'webp'\|'jpeg')` | Map-export format conversion with the old worker settings (PNG passthrough, WEBP q90, JPEG q90). |
| `IImageProcessor` (+ `ImageMetadata`, `ValidationResult`, `ThumbnailOptions`) | Thumbnail, preview, metadata, hash, validation, average colour. Moved from `schema` in PR-2 (ERD AD4); consumed by `AssetPersister` and the orchestrator's ingest activity (the reprocess consumer was deleted in PR-4). |
| `ImageProcessorSharp` (+ `SlicedImagePiece`) | The `IImageProcessor` implementation, moved unchanged from `asset-infra` (which no longer depends on sharp). Exported as a class because the API's slicing route uses `sliceImage`, which is not on the interface; no sharp type is in its signatures. |
| `createImageProcessing({ postProcessThreads? })` → `{ postProcessor, transcoder, imageProcessor, close() }` | Composition root. `postProcessThreads` sizes the pool (default 1); `close()` terminates its threads for orderly shutdown. |
| `parseHexColor`, value types, `ImageDecodeError` / `ImageEncodeError` / `ImageResizeError` / `InvalidColorError` / `ImageProcessingWorkerError` | Plain data and [[Type-Discipline]]-shaped errors. |

`PostProcessOptions` is two discriminated unions — `background: { kind: 'remove', assignedColor, tolerance } | { kind: 'keep' }`, `resize: { kind: 'fit', maxPx } | { kind: 'none' }` — never optional fields. There is no removal-method enum: discover-then-flood is the only algorithm.

`BackgroundVerdict` is the audit record of what happened: `detected { keyedColor, key }` where `key` is `measured` or `assigned { declinedReason }` (detection declined — e.g. `[asset-collision]` — but keying on the assigned colour still cut; the reason is kept because it is the only tuning evidence) · `noBackground { reason }` (full-image texture, returned untouched) · `refused { reason }` (unsafe, achromatic, or removed < 10% of pixels) · `notRequested`. The residual ratio the C# reported is gone — only the retry loop consumed it.

## Layering (internal)

- `BackgroundClassifier` and `FloodFillRemover` are pure functions on `RasterImage { width, height, rgba }` — testable without an image library.
- `IRasterCodec` / `SharpRasterCodec` is the one pixel-I/O seam (decode, resize, encode, detect, transcode). Resize uses sharp's `cubic` kernel to match ImageSharp's bicubic default; lanczos doubles the soft-alpha fringe after a downscale.
- `AssetImagePostProcessor` and `ImageTranscoder` compose them.
- `PostProcessPool` is what `createImageProcessing` returns as `postProcessor` (ERD AD6): a fixed pool of `worker_threads`, spawned lazily, FIFO queue beyond the pool size, one job per thread. Each thread (`postProcessWorker`) runs the same `AssetImagePostProcessor`, so output is byte-identical to in-process. The caller's input buffer is copied, not transferred (the orchestrator persists the raw afterwards); the encoded result is transferred back. Errors cross as `{ code, message, details }` and are rebuilt into the package's classes (`instanceof ImageDecodeError` still works); a crashed thread rejects its job with `ImageProcessingWorkerError` and is replaced. Idle threads are unref'd, so an idle pool never keeps a process alive. sharp is loaded on the main thread before any thread spawns (sharp's worker-thread guidance). Threads start with an empty `execArgv` (inheriting `--inspect` or `--input-type` breaks them); run from source (vitest), the `.ts` worker boots through tsx's `register()`, because `--import tsx` does not install tsx's resolver in a worker thread.
- The package does no network or storage I/O. The post-processing path does not log (callers log the verdict and reason); the moved `ImageProcessorSharp` keeps its existing `logger` calls.

## Behaviour carried over from the C#

All detection/removal constants keep their C# names and values (see `src/internal/constants.ts`); the [[ImageService]] atom holds the measured rationale. Fidelity details that matter: .NET banker's rounding (`roundHalfEven`) wherever a mean is narrowed to a byte; LINQ first-wins ordering in surface grouping and selection; on a refused classification the flood still runs on the assigned colour, exactly as the C# did.

Behaviour deliberately changed: a malformed hex colour throws `InvalidColorError` instead of silently keying on white.

## Verification

`test-fixtures/` holds real Gemini outputs (lossless WebP), the C# output for the same decoded pixels, and the C# verdict. Both sides process identical pixels — Gemini returns JPEG and ImageSharp's and libjpeg's decoders disagree, which would otherwise mix a decoder difference into an algorithm comparison. Per fixture it asserts the same verdict and keyed colour, lossless WebP, ±2px dimensions, and tight bounds on mask difference, mean alpha difference, and mean/p99 colour difference (native-size fixtures: mask ≤0.02%, alpha MAE ≤0.05; downscaled: mask ≤0.05%, alpha MAE ≤0.03). Measured: 14 of 17 fixtures pixel-identical; terracotta differs by one crop row; the two 2048px fixtures differ by ≤0.013% of the mask after the bicubic downscale. The bounds were validated by mutation: removing dilation, feathering, 8-neighbour edge marking, the tight seed window, the alpha-25 crop, lossless encoding, or the bicubic kernel each fails the suite.

The fixtures are frozen: `scripts/capture-image-processing-fixtures.ts`, which captured them against the image-service, was deleted with the service in retire-worker-and-image-service PR-4 (recoverable from git history). `scripts/measure-image-processing.ts` reports per-image time and peak RSS by concurrency.

## Operational note

The flood fill is synchronous JS: ~1s per 1024px image on a dev machine, throughput flat at ~1.7 images/s beyond concurrency 4. Since PR-2 it runs on the pool, off the caller's event loop (a pool test pins that a timer keeps firing during a 2048px job). Concurrency in the orchestrator is bounded by `GEMINI_IMAGE_MAX_CONCURRENT` on the `gemini-image-gen` queue (4 in prod); with one thread, jobs beyond the first queue inside the pool. See the retire-worker-and-image-service ERD (AD6, N1/N2).
