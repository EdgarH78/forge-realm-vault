---
Summary: Physical files live in cloud storage, deduplicated by content. `AssetFile` rows are keyed by SHA-256 hash; multiple `Asset` entities can reference the same file. Storage paths shard on the first 4 hash chars, files cap at 50 MB by CHECK constraint (regular uploads at 5 MB in code), and the `IStorageService` interface (see [[Architecture-Decoupling]]) swaps GCS and MinIO implementations at the DI seam. The ingestion lifecycle (init-upload → staging → Pub/Sub → orchestrator `assetIngestWorkflow`) decouples client uploads from processing.
Tags: #asset #storage #files #deduplication #atlasforge
---

# AssetStorage

## AssetFile — the deduplicated row

`AssetFile` (`packages/schema/src/domain/AssetFile.ts`) is the physical-file metadata record. One row per unique file content:

```ts
interface AssetFile {
  sha256Hash: string;       // PK — 64-char hex
  gcsPath: string;          // asset_files/{first4}/{sha256}
  originalFilename: string;
  originalUrl: string;      // {gcsPath}/original/{filename}
  previewUrl: string;       // {gcsPath}/preview.webp   (1024px)
  thumbUrl: string;         // {gcsPath}/thumb.webp     (256×256)
  contentType: string;      // image/png | image/webp
  widthPx, heightPx: number;
  fileSizeBytes: number;    // CHECK <= 52_428_800 (50MB, migration 037)
  firstUploadedAt, createdAt: ISO string;
}
```

The PK is the content hash, so the same image uploaded twice collapses to one row. Multiple `Asset` rows may set `assetFileSha256` to the same hash — versions of the "same" image, or two separate assets that happen to share bytes. The `Asset → AssetFile` JOIN at fetch time is `LEFT JOIN asset_files af ON a.asset_file_sha256 = af.sha256_hash`. Limit: `uq_assets_owner_pack_external_version_file` (migration 037, Dungeondraft Pack Imports E6; replaced migration 007's `idx_assets_owner_file_unique`) — `UNIQUE (owner_user_id, pack_id, external_id, version, asset_file_sha256) WHERE deleted_at IS NULL AND owner_user_id IS NOT NULL`. One owner may hold the same file in several packs, under several external pack entries, or as several versions; not as two internal v1 assets in one pack. `IntermediateAssetPersister` recovers from that 23505 via `findIdByOwnerAndFileSha256(owner, packId, sha)` (internal assets in that pack, lowest version; find-or-create on Temporal retry). `external_id` / `pack_version` hold the sentinel `'internal'` for non-imported assets; the domain sees `Asset.source: InternalSource | ExternalSource` (see [[Asset]]).

## Path layout

`constructAssetFilePath(sha256)` returns `asset_files/{first4}/{sha256}`. Sharding by the first 4 hex chars caps any one bucket directory at ~65k entries even at scale. `constructAssetFileUrls(sha256, filename)` returns the canonical `{ gcsPath, originalUrl, previewUrl, thumbUrl }` triple — these are the only paths the application ever generates. Image bytes outside these paths are by definition stale. `parseAssetFilePath(path)` is the inverse: it recognizes a file under `asset_files/<first4>/<sha256>/` (matching shard, no empty/`.`/`..`/backslash segments). The API reads a storage path for a user only through that rule: `media/sign` and `wall-thumb` serve a path when the user owns a live asset whose `asset_file_sha256` is that hash (shared files count for every owner); every other path is refused.

Where the 5 MB upload cap is actually enforced:

1. **Database** — no longer: `CHECK file_size_limit` on `asset_files` rose to 50 MB (`52428800`, migration 037) for Dungeondraft pack imports (AD7). `IntermediateAssetPersister` has no size check of its own, so it now accepts up to 50 MB.
2. **Ingest activity** — `imageProcessor.validateImage(fileBuffer, 5, 8192)` (5 MB, 8192 px) after downloading from staging.
3. **Generated assets** — `AssetPersister` calls `userLimitsRepository.checkCanUpload` (per-user `user_storage_limits.max_file_size_bytes`, default 5 MB, plus total-storage quota).

Storage quota (`user_storage_limits`, default 15 GB since migration 040, Dungeondraft Pack Imports PR-5): the ingest activity refuses an upload that `fitsStorageQuota` (`packages/schema/src/domain/StorageQuota.ts`) says exceeds the owner's quota (non-retryable `IngestValidationError`, staging deleted) and counts the original file's bytes after the asset row exists (a failed count is logged, not retried: the quota errs low, never double). Imports are charged once per import, for the files new to the GM (`IPackImportRepository.newFileBytes`, E24), by the orchestrator's `finalizePackImport` through `POST /api/service/pack-imports/:importId/quota-charge` (`ApiClient.chargeQuota`, service token for the import's user; `IPackImportRepository.charge`, idempotent on `pack_imports.charged_at`, overage allowed, E23). The API refuses another user's import with 404 before charging (Orchestrator JWT Trust PR-4). Deletes release nothing (backlog).

Not enforced: `/api/assets/upload/init` has no body/size limit, and the signed PUT URL (`generateSignedUploadUrl`, v4, 600 s TTL) carries no content-length condition — oversize bytes land in staging and are rejected only by the ingest activity.

## IAssetFileRepository

```ts
findBySha256(hash): Promise<AssetFile | null>
upsert(data): Promise<AssetFile>         // race-safe; idempotent
create(data): Promise<AssetFile>         // non-idempotent (will fail on conflict)
```

`upsert()` is the production path: `INSERT … ON CONFLICT (sha256_hash) DO NOTHING RETURNING *`, then a follow-up `SELECT` if zero rows came back (conflict happened — another concurrent uploader won the race). Two browsers uploading the same image from two tabs both succeed and both end up referencing the same row.

## IStorageService — the abstraction

A thin interface from `@atlasforge/schema/domain/repositories/IStorageService`:

```ts
generateSignedUploadUrl(path, contentType, expiresIn?): Promise<string>
generateSignedReadUrl(path, expiresIn?) / generateSignedReadUrls(paths, expiresIn?)
uploadFile(path, content, contentType): Promise<void>
downloadFile(path): Promise<Buffer>
moveFile(src, dst) / copyFile(src, dst): Promise<void>
deleteFile(path) / deleteFiles(paths): Promise<void>
fileExists(path), getFileMetadata(path), listFiles(prefix)
readRange(path, offset, length): Promise<Buffer>          // exact bytes or StorageError
createResumableUpload(path, sizeBytes, contentType, origin): Promise<ResumableUpload>
getResumableUploadOffset(path, upload) / completeResumableUpload(path, upload)
```

Ranged reads and resumable uploads (Dungeondraft Pack Imports PR-6, AD3/K5): `ResumableUpload` is plain data, `GcsResumableSession { sessionUrl, sizeBytes, partSize }` (client PUTs chunks with `Content-Range`; last chunk finalizes; session answers CORS only for the `origin` it was created with) or `S3MultipartUpload { uploadId, sizeBytes, partSize, partUrls }` (MinIO; 7-day presigned part URLs signed against the public endpoint; `complete` lists parts and assembles). Offset = bytes committed contiguously from the start; `complete` is idempotent. `@atlasforge/pack-import`'s `StorageRangeSource` reads packs through a one-method `RangeReader` that `IStorageService` satisfies structurally, keeping the reader browser-safe. Bucket CORS and lifecycle live in `infra/storage/` (applied by `apply-bucket-config.sh`); the older 1-day `staging/` rule also covers `staging/imports/`.

Implementations: `StorageServiceGCS`, `StorageServiceMinIO` (no S3 impl) — in `packages/asset-infra/src/` (used by api + orchestrator). (The worker's duplicate copy in `apps/worker/src/infrastructure/` was deleted with the worker in retire-worker PR-7.) `createStorageService()` reads `STORAGE_PROVIDER` from env (`gcs` default | `minio`) and constructs the right one. See [[Architecture-Decoupling]] §3 for the repository / storage decoupling rule — domain code never imports `@google-cloud/storage` or the MinIO client directly.

## The ingestion lifecycle

The path from "client has bytes" to "row in `atlasforge.assets`":

1. **Init upload**. Client `POST /api/assets/upload/init { filename, contentType }`. `AssetService.initUpload` validates content type (`image/png | image/webp` only), returns `{ uploadId, putUrl, stagingPath }` with `stagingPath = staging/{uploadId}/{filename}`. The `putUrl` is a 10-minute signed PUT URL into the staging prefix.
2. **Upload bytes**. Client `PUT`s the bytes directly to the signed URL. Server stays out of the bytes path entirely.
3. **Request ingest**. Client `POST /api/assets/ingest { uploadId, stagingPath, declared }` (`userId` comes from the JWT, not the body). `AssetService.startIngest()` checks the staging file exists, publishes one Pub/Sub message (carrying the caller's raw `token`) to the `atlas-asset-ingest-requests` topic and returns `{ ingestId, traceId, status: 'processing' }` synchronously. The HTTP roundtrip is now done.
4. **Orchestrator processes** (moved from the worker in retire-worker-and-image-service PR-5). `AssetIngestIngress` verifies the token and starts `assetIngestWorkflow` (`asset-ingest-<ingestId>`, owner = the token's `sub`; no `TEST_USER_ID` fallback). The workflow publishes `processing`, runs the `ingestAsset` activity (idempotency key `ingest:<ingestId>`), then publishes `complete` or `error`. Inside, `AssetIngestionService.ingest` (`apps/orchestrator/src/activities/ingest/`) runs:
   - **Re-entry guard**: if the `uploadId` asset already exists for this user (a retry after `create`), return it.
   - **Download** from staging via `storageService.downloadFile(stagingPath)`.
   - **Validate** the image (`validateImage`, 5 MB / 8192 px), extract metadata, **hash** bytes → `sha256`. There is no `findBySha256` pre-check — dedup happens at the `upsert` below.
   - **Process** with `ImageProcessorSharp`: `thumb.webp` (256) and `preview.webp` (1024) in parallel.
   - **Validate** the declared category/facets/`categoryData` against AJV schemas. Reject if invalid.
   - **Copy** the original from staging (`copyFile`, so a retry after a DB failure still has its source) and upload the derivatives to the permanent path under `asset_files/{first4}/{sha256}/`.
   - Seed `facets.color_palette` with the average color if empty.
   - **Upsert** the `asset_files` row.
   - **Create** the `atlasforge.assets` row (id = `uploadId`, `visibility 'User'`, status `'Active'`) referencing `assetFileSha256`. The `search_text` trigger fires automatically; see [[AssetFacets-and-Search]].
   - **Delete** the staging file once the row exists.
   - **Publish progress** events at 0.1 (workflow), 0.4 and 0.6 (activity, idempotent per seq), then a `complete` (or `error`) event (workflow), to `atlas-asset-ingest-events`. Validation failures are non-retryable and delete staging; storage/DB failures retry (5 attempts) and leave staging in place. The API subscribes (`atlas-asset-ingest-events-sub`) and re-emits as SSE — the same Pub/Sub decoupling pattern as [[PhaseOrchestrator]].
5. **Client observes**. The SSE stream tied to `ingestId` carries `processing → thumbnails_generated → validation_complete → complete` (or `error`). The client updates its asset grid when the `complete` event arrives.

## Reprocess endpoint (removed)

`POST /api/assets/:id/reprocess`, which re-ran background removal on a source version through the worker's `AssetReprocessHandler` and the [[ImageService]], was deleted with the image-service in retire-worker-and-image-service PR-4.

## Concept-hero assets

[[MapForgeAgent]]'s hero (`genHeroImage`) and render-snapshot/reference images go through `IntermediateAssetPersister` (`packages/asset-infra`), not the ingest pipeline: it uploads the original straight to the permanent `constructAssetFileUrls` path (no staging, no worker), generates **no** preview/thumb (`previewUrl`/`thumbUrl` = `originalUrl`, `widthPx`/`heightPx` = 0), upserts `asset_files`, and creates an `'Active'` row with `mapId = opts.mapId ?? null` (column from migration 025; null in practice — see [[Asset]]). The dedup and the JOIN work identically.
