---
Summary: The aggregate root for an authored map. An immutable record of `size`, `renderingMode`, an array of `Level`s (vertical slices), a `currentLevel`/`currentLayer` cursor, and an `ILayerPolicy` that routes new items to their semantic home. Every mutation returns a fresh `Map`. Its `render()` method is the only place the model crosses into [[AtlasForgePixiCanvas]].
Tags: #map #aggregate #immutability #atlasforge
---

# Map

## Identity & shape

`Map` (`packages/shared/src/map-core/foundation/map.ts`, exported from `@atlasforge/shared/map-core`) implements `Renderable`. Construction takes `(size, renderingMode='basic', layers, currentLayerIndex?, name?, id?, layerPolicy?, levels?, currentLevelIndex?, mapForge?)`. If `levels` is non-empty it wins; otherwise the constructor wraps `layers` in a single `Level` (elevation 0..10). `mapForge` is generator provenance (`SerializedMapForgeMetadata`) carried verbatim: the Map never interprets it, and every copy method must pass it on so an autosave does not destroy it. The cursor pair `(currentLevelIndex, currentLayerIndex)` is the editor's "where am I right now" pointer.

Derived getters:

- `layers` — `levels[currentLevelIndex].layers`
- `currentLayer` — `layers[currentLayerIndex]`

See [[Layer-and-Level]] for the container shapes.

## The mutation surface

Every method below returns a *new* `Map`. The originals are untouched, the same way [[PolyPathVector]] vectors evolve through builders.

- `withLayers(layers)` — replace current level's layers.
- `withItem(item)` — route through `layerPolicy.resolveLayerIndex(item)`; if the resolved layer is out-of-range, fall back to `currentLayerIndex`. Existing same-id replaces; new id appends.
- `withItemInPlace(item)` — preserve the item's current layer even if the policy says otherwise (used for wall-attached objects pinned to WALLS). Searches every layer for the id, updates on the topmost match, removes duplicates from lower layers. Falls back to `withItem` when the id is on no layer.
- `withItems(items)` — calls `layer.withItems(items)` on every layer of the current level, which *replaces* each layer's items with `items`.
- `withWaterStroke(stroke, placement)` — put a water stroke on TERRAIN, WATER or FLOOR (`WaterPlacement`, converted inside map-core); same id is replaced in place and removed from other layers; throws `InvalidWaterError` for an unknown placement or a level with fewer than the standard `DEFAULT_LAYER_COUNT` layers (on a legacy stack the placement index can name a layer above Floor).
- `withItemRemoved(itemId)` — search all layers and remove.
- `addItem(item)` — throws `DuplicateIdError` if any layer already holds that id.
- `withName`, `withId`, `withCurrentLayerIndex`, `withSize`, `withRenderingMode`, `withLevels`, `withCurrentLevelIndex` — trivial field swaps.
- `addLayer(layer)`, `removeLayer(layerName)` (clamps `currentLayerIndex` if it falls off the end), `updateLayer(layerName, updatedLayer)` (throws `LayerNotFoundError` for an unknown name; cross-layer dup-id check before swap).

## Spatial queries & bounds

`getItemsNear(layerIndex, point, radius)` is the broadphase: every item whose hitbox intersects a circle at `point`. Precision refinement is the caller's job (typically using `IVectorRuntimeOps.distanceToVector`).

`objectClipAt(rect, shadow, policy)` returns the wall clip an object with that footprint would get on the current level (the Objects tool's placement preview). Placed objects get theirs from the `Level` constructor ([[Layer-and-Level]]), so `withItem(obj)` may hand back a clipped copy of `obj`.

`getMapBounds()` reads the `TERRAIN_BACKGROUND_TILE_ID` tile in the `TERRAIN_BACKGROUND` layer and returns `{minX,minY,maxX,maxY}` or `null`. This is the **export crop window** — a missing or undersized terrain-background tile will crop the export. The dependency is intentional but fragile (tracked as `project_export_bounds_bg_tile_dependency`).

## The render orchestration

```
render(canvas, selection?, layerCache?, levelCache?):
  bounds = getMapBounds()
  current = levels[currentLevelIndex]
  if current.belowLevelPreview?.enabled && levelCache && levels[currentLevelIndex+1]:
    handle = levelCache.getCachedLevel(levels[currentLevelIndex+1],
              c => renderLevel(currentLevelIndex+1, c))
    if handle: levelCache.drawCachedLevel(handle, intensity)
  layerCache?.renderStart()
  for each layer in current.layers:
    try: layerCache?.beginLayer()
         if layer.visible && !layer.locked:
           layer.render(canvas, SelectionState.None, selection, bounds)
    try: layerCache?.endLayer()      // own guard: must run even if render threw
```

After a visible layer's items, `render` and `renderLevel` run the **water step** (water ERD D4): if the canvas implements `drawWater?` and the layer holds water strokes, one `drawWater({ layerId, maxDepth: 10, passes, preview })` call: `passes` are the persisted strokes oldest first, `preview` the transient ones (the brush's in-progress stroke, water PR-3), which the canvas draws over its cached water without rebaking. In `render` it sits inside the layer's `beginLayer`/`endLayer` bracket, so water lands in that layer's cache container and before the lighting step.

`layerCache` is a `LayerRenderCache` and `levelCache` a `LevelPreviewCache` (both in `foundation/interfaces/render-cache.ts`); the UI's `ILevelCacheManager` extends the latter. `renderLevel(levelIndex, canvas)` is the no-selection variant used by the level cache for background bakes (it checks only `visible`). Errors per layer are caught + logged; one bad layer must not crash a frame. `endLayer` gets its own try because skipping it would blank the layer's cached sprites for the frame.

## Persistence boundary

`filterTransientItems()` returns a new `Map` with every `MapItemPersistence.Transient` item stripped across every level. Called once by [[MapSerializer]] before save and once before export. Anything ephemeral (preview brushes, cursor ghosts, drag overlays) dies here.

`createDefault()` produces an Untitled 1000×1000 map with a single Level and `currentLayer = WALLS` (the canonical authoring entry point).
