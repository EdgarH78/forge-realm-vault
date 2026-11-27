---
Summary: The core immutable domain entity in `packages/schema/src/domain/Asset.ts`. Carries identity (`id`, `versionRootId`, `version`), classification (`category`, `facets`, `categoryData`), ownership (`visibility`, `ownerUserId`, `packId`), file linkage (`assetFileSha256` + optional embedded `AssetFile`), lifecycle status, and non-destructive transforms. Every state change returns a new instance via `with…`-style builders. The single source of truth for asset metadata; the file bytes live elsewhere (see [[AssetStorage]]).
Tags: #asset #domain-entity #immutability #atlasforge
---

# Asset

## Identity & shape

`Asset` is an immutable class with ~30 readonly fields. Identity is the tuple `(id, versionRootId, version)` — see [[AssetVersioning-and-Relationships]] for the chain semantics. Classification is `category: AssetCategory` plus a flexible `facets: Facets` JSONB record (see [[AssetFacets-and-Search]]). File linkage is `assetFileSha256: string` referencing an `AssetFile` row, with an optional embedded `file?: AssetFile` populated by JOINs. Non-destructive transforms — `scaleX`, `scaleY`, `flipX`, `flipY` — defer their effects to render time; the underlying file bytes never change.

The class has no setters. Every mutator returns a new `Asset` with the same `id` (or, for `createNewVersion`, a fresh `id` + same `versionRootId`).

## The category enum

```
'Objects' | 'Walls' | 'TileableObjects' | 'Doors' | 'Windows' | 'FloorTiles'
'Terrain' | 'Material' | 'Brushes' | 'Roofs' | 'Stairs' | 'Roads'
'Decals' | 'LightsFX' | 'Water' | 'Icons' | 'ConceptArt' | 'Intermediate'
```

`'ConceptArt'` and `'Intermediate'` are the map-forge **intermediate-image** categories — generation artifacts, not library assets. `ConceptArt` = per-level hero images; `Intermediate` = top-down room references + render snapshots. Both are **default-excluded from library search** (callers must opt in by passing the category explicitly to the repository search method — exclusion is keyed on **category**, not `mapId`), and `Intermediate` is pruned by retention. `mapId` is **`null` at mint in practice**: the ADK+Temporal orchestrator mints these before the `maps` row exists (`genHeroImage` passes no `mapId`; `renderRoom` passes `input.mapId ?? null`), and `commitMap` (Phase 2f) creates the map row/version/label but does **not** back-fill `assets.map_id`. (The worker `MapForgeAgent` that minted with `mapId` set was deleted in #613.) Treat `mapId` as nullable for ConceptArt/Intermediate; never assume it is set.

## Source

`source: AssetSource = InternalSource { kind: 'internal' } | ExternalSource { kind: 'external', externalId, packVersion }` (Dungeondraft Pack Imports PR-3, last constructor parameter, default `INTERNAL_SOURCE`). External assets were imported from a third-party pack: `externalId` is the reader's opaque entry id, `packVersion` the pack version the asset was last seen in. Columns `assets.external_id` / `pack_version` store `'internal'` for internal assets; only `asset-infra/src/assetSourceRow.ts` knows the sentinel, and `chk_assets_source_sentinels` keeps the two columns in step. Every builder forwards `source` (and, since PR-3, `mapId`); `createNewVersion` keeps it unless `newData.source` re-stamps it.

## Status & lifecycle

`AssetStatus = 'Active' | 'Archived' | 'Drafted' | 'Rejected'`. The three status setters are no-op-when-already-there; `markAsDeleted()` always re-stamps:

- `archive()` — set status `'Archived'`, bump `updatedAt`.
- `activate()` — set status `'Active'`.
- `draft()` — set status `'Drafted'`.
- `markAsDeleted()` — set `deletedAt` to now; soft delete. Never visible afterwards.

All builders forward `mapId` and `source` (the four status builders dropped `mapId` until Dungeondraft Pack Imports PR-3).

Newly-uploaded assets default to `'Active'`; AI-generated assets default to `'Drafted'` until the user accepts. Phase 8 added `'Rejected'` for hard-rejected candidates from [[AgenticImageGenerationPipeline]], persisted with a `rejected_candidate_for` relationship to the accepted asset. Since retire-worker-and-image-service PR-3 asset generation is single pass and **no longer produces Rejected rows**; the status, enum value and existing rows stay for history (DF2), read-only. `POST /api/assets/:id/promote` (Drafted→Active, owner only — a non-owner gets 404) returns 422 for a Rejected row; there is no reject-promotion path any more.

## Visibility & authorization

`Visibility = 'Global' | 'User' | 'PackGranted'`. The authorization rule is ownership: an asset is reachable only by its owner.

`canBeEditedBy(userId) = ownerUserId === userId`. `canBeDeletedBy(userId) = ownerUserId === userId`.

**Every asset belongs to one user (orchestrator-jwt-trust PR-1).** Migration 043 deleted rows with no `owner_user_id` or with `visibility = 'Global'` and made `owner_user_id` NOT NULL. `search()` always filters `owner_user_id = userId` (see [[AssetFacets-and-Search]]), and `GET /api/assets/:id` returns 404 for another user's asset, the same as a missing one. `Global` and `PackGranted` stay in the `Visibility` type but grant nothing; the old `isVisibleTo` (which made Global public) was deleted in PR-1. The domain field is still typed `string | null`.

## Non-file builders

- `withFile(file?: AssetFile): Asset` — swap the embedded file reference. Used after the ingestion pipeline JOINs file data in (see [[AssetStorage]]).
- `createNewVersion(newData, versionNotes?): Asset` — see [[AssetVersioning-and-Relationships]] for the full semantics; the short version is a new `id`, same `versionRootId`, incremented `version`, `parentVersionId = this.id`, merged facets + categoryData, and **file-related fields must come from `newData` if the file changed** (no auto-detection).
- `getParentAssets(relRepo, assetRepo)`, `getChildAssets(relRepo, assetRepo)`, `decompose(relRepo, assetRepo)` — lineage walks; relationships point at specific version UUIDs, not roots, so historical reproducibility is preserved. See [[AssetVersioning-and-Relationships]].

## Derived getters

- `getUrls(): { original, preview, thumb }` — prefers embedded `file`, falls back to deprecated `urls`. Throws if neither present.
- `getDimensions(): { widthPx, heightPx }` — same fall-through.
- `getContentType()` — `'image/png'`, `'image/webp'`, etc.
- `getDisplaySize(): "{w}×{h}px"`, `getWorldSize(): "{worldW}×{worldH}" | null`.
- `isAIGenerated(): boolean` — `generationPrompt !== undefined`.

## Where Asset shows up

- **[[MapItem-Hierarchy]]**: `ISemanticItem` tags a vector with an `asset: MapAsset` reference — a serializable projection of this entity (`packages/shared/src/map-core/foundation/MapAsset.ts`, facets incl. `placement`), not the `Asset` class itself.
- **[[MapForgeAgent]]**: the orchestrator's `genHeroImage` activity mints one `ConceptArt` row per level; references/render-snapshots are `Intermediate`. Both go through the shared `IntermediateAssetPersister` (`packages/asset-infra`) with `mapId = null` (see above).
- **[[AgenticImageGenerationPipeline]]**: every accepted generation lands as a new `Asset` row via `AssetPersister.finalizeAsset` (status `targetStatus`, default `'Drafted'` until the user accepts; map-forge children pass `'Active'`).
- **AssetManagerModule** (system_module): the UI grid renders rows of `Asset` straight from `search()`; per-asset inspectors use the builders above.

Bytes never live on the `Asset`. The class is a pure record of metadata, identity, and policy.
