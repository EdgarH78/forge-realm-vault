---
Summary: The boundary between in-memory immutable [[Map]] state and its persisted JSON form. Transient items are stripped before save; companion shadows are NOT nested children but rebuilt inline on deserialize from parent fields (Pitfall 5); canvas image bytes are NEVER persisted — only asset id references. Versioned migrations chain `N → N+1` and run automatically on load.
Tags: #serialization #persistence #map #atlasforge
---

# MapSerializer

## Identity

`MapSerializer` (`packages/shared/src/map-core/serialization/MapSerializer.ts`, exported from `@atlasforge/shared/map-core`) is constructed with `{ mapItemRegistry: IMapItemSerializerRegistry, vectorRegistry: IVectorSerializerRegistry, appVersion? }`. The two registries are the type-discriminated dispatch surface — every concrete `IMapItem` kind has one registered serializer, every concrete `IVector` type has another. The registries come from the factories `createMapItemSerializerRegistry` / `createVectorSerializerRegistry`, so the serializer never needs to branch on `kind` itself. Two callers build one: the UI's `apps/ui/src/atlasforge/api/map-serialization/index.ts` and map-ir's `serializeCompiledMap` (so a generated map is written exactly as an edited one).

## serialize(map)

```
serialize(map: Map): SerializedMap
  persisted = map.filterTransientItems()                  // strip every Transient
  levels = persisted.levels.map(serializeLevel)
  metadata = { name, size, renderingMode,
               currentLayerIndex, createdAt, appVersion,
               mapForge? }                                // carried verbatim, never regenerated
  return { version: SERIALIZED_MAP_VERSION, metadata, levels }
```

Each `serializeLevel` writes `{ id, bottomElevation, topElevation, alias?, ambientDarkness, layers }` (`ambientDarkness` required from v4). `belowLevelPreview` is **never** written — it's runtime UI state (see [[Layer-and-Level]]). Each `serializeLayer` writes `{ id, name, visible, locked, items }`. Each item passes through `mapItemRegistry.serialize(item, serializeVector)`, where `serializeVector` is bound to `vectorRegistry.serialize` so every nested vector round-trips through its own dedicated serializer (one per concrete type from [[Vector-Math-Extensions]] — `LineVectorSerializer`, `ArcVectorSerializer`, `PolyPathVectorSerializer`, etc.).

## deserialize(data, { context })

```
deserialize(data, { context }): Promise<Map>
  if needsMigration(data): data = migrateToCurrentVersion(data)
  assert data.version === SERIALIZED_MAP_VERSION
  levels = await Promise.all(data.levels.map(deserializeLevel))
  return new Map(metadata.size, metadata.renderingMode,
                 levels[0]?.layers ?? [], metadata.currentLayerIndex,
                 metadata.name, undefined, undefined, levels,
                 undefined, metadata.mapForge)
```

Per-level / per-layer deserialization runs in `Promise.all` for I/O concurrency — items often need async image loads. `context.deserializeMapItem` and `context.deserializeVector` are the dispatch primitives the per-kind serializers call back into.

## Versioned migrations

`serialization/migrations/index.ts` maintains a registry of `N → N+1` `MigrationFn`s. `migrateToCurrentVersion` walks from the data's declared version up to `SERIALIZED_MAP_VERSION` (6), throwing `UnsupportedMapVersionError` if any step is unregistered. Five migrations ship today:

- **v1 → v2** — remap a 6-layer stack to the 10-layer scheme; adds empty Terrain Background, Base Shadows, Objects and Top Shadows layers, and the old Reserved layer becomes Misc.
- **v2 → v3** — wrap a flat `layers` array into a single default `Level` with elevation 0..10.
- **v3 → v4** — (lighting AD15) append an empty Lights layer to every level (index 10 on a standard stack, the end of a non-standard one) and set `ambientDarkness: 0`. An older build cannot open v4 maps, so the UI and orchestrator deploy from one commit.
- **v4 → v5** — (water ERD D9) version bump only. v5 adds the `water` item kind; a v4 map holds none, but the bump makes an older build refuse a map that may.
- **v5 → v6** — (lighting reveal D1) every `light` item gains `data.colorEnabled: true`, so saved lights keep their colored look. New lights default to `false` (reveal lights, which only lift darkness); `LightSerializer` requires the boolean.

New persisted shape changes append a `v(N) → v(N+1)` function; older saves migrate forward transparently.

## DeserializationContext — image bytes never persist

`DeserializationContext` (`packages/shared/src/map-core/serialized/IMapItemSerializer.ts`) exposes `deserializeVector`, `deserializeMapItem`, and an *optional* `loadCanvasImage?(assetId): Promise<CanvasImage | null>` (item serializers skip the image when it is absent). The serializer writes `CanvasImage` references as `{ assetId, widthPx, heightPx, contentType }` — **the base64 image data is never persisted in the map**. `loadCanvasImage` is the indirection that lets the UI's `AtlasImageManager` and the worker's headless equivalent resolve assets through their respective storage backends.

Water strokes (`WaterStrokeSerializer`) follow the same rule: a dig stroke's texture is saved as `{ assetId, widthPx, heightPx, contentType }` and reloaded through `loadCanvasImage`. A dig texture that can't be loaded throws `AssetNotLoadedError`, like `MapObject`, so the load fails rather than dropping the stroke on the next autosave.

## Pitfall 5 — companion shadows are rebuilt, not nested

Walls and `MapObject` items each carry a derived `shadow: IShadow | null` companion (constructed by `MapItemFactory` from the parent's shadow params). If we serialized that companion as a *child item*, every round trip would create a duplicate (the parent writes it once, the layer's items list would write it again). Instead:

- **`MapObjectSerializer`** and **`WallSerializer`** persist only the parent's shadow *fields* (`shadows`, `shadowIntensity`, `shadowOffset`, etc.).
- On deserialize, the parent's serializer **rebuilds the companion `Shadow` inline** from those fields (both go through `MapItemFactory`), applying backfill defaults for older saves; `MapObjectSerializer` also clamps values to safe ranges (T-05-10 STRIDE mitigation against tampered payloads).

This is the "Pitfall 5" pattern referenced throughout the serialization layer.

## collectAssetIds(map)

`collectAssetIds(data: SerializedMap): string[]` (`apps/ui/src/atlasforge/api/map-serialization/collectAssetIds.ts`) scans the *serialized* JSON recursively for any `assetId` string, structure-agnostic. The UI's `prefetchAssets` / `preloadMapAssets` use it to batch-fetch assets and image bytes before deserialization runs, so by the time `loadCanvasImage(assetId)` is called the byte cache is already warm.

## The persistence boundary in one sentence

Anything that must survive save and reload lives in the [[Map]] (vectors, kinds, shadow parameters, layer state, level structure). Anything that lives only in PixiJS display objects, the cache hierarchy, the controller stack, or `belowLevelPreview` does not — and `filterTransientItems` enforces it at the boundary.
