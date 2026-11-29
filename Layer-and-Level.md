---
Summary: The two container shapes that organize a [[Map]]. `Layer` is an ordered, named, visible/lockable bucket of `IMapItem`s. `Level` is a vertical slice (Ground Floor, Basement) holding a full layer stack plus an elevation range. `ILayerPolicy` routes incoming items to their semantic home — walls to WALLS, floors to FLOORS, objects to OBJECTS, etc. Below-level previews are ephemeral runtime UI state and never serialize.
Tags: #layer #level #container #immutability #atlasforge
---

# Layer-and-Level

## ILayer

`ILayer` (in `map-item-contract.ts`) extends `IMapItem` with `kind:'layer'`, `items: ReadonlyArray<IMapItem>`, `name`, `visible`, `locked`. The `Layer` class in `packages/shared/src/map-core/foundation/layer.ts` implements it.

Immutability-preserving builders (every one returns a new `Layer`):

- `withVisible(v)`, `withLocked(v)`, `withName(n)`, `withItems(items)` — last throws `DuplicateIdError` on intra-batch id collisions.
- `withReplacedItem(originalId, newItem)` — pre-checks for id collision against the rest of the layer.
- `addItem(item)` — throws `DuplicateIdError` on collision.
- `removeItem(itemId)`.
- `moveItemToFront / ToBack / Forward / Backward(itemId)` — z-order shuffles. No-ops if the item is already at the end of the move direction.

Spatial queries delegate to `IVectorRuntimeOps` (see [[Vector-Math-Extensions]]):

- `getClosestMapItem(world, kind, ops): { item, segment, distance } | null`
- `getClosestSegment(world, kind, ops): { segment, distance } | null`
- `getClosestWall(world, ops): { wall, segment, distance } | null`

`Layer.render(canvas, _, selection?: SelectionLookup, mapBounds)` iterates `items`, culls persisted items entirely outside `mapBounds` (transient items always render), resolves each item's `SelectionState` via `getSelectionState(item, selection)`, and dispatches `item.render(canvas, state)`. After the primary render, it does an overlay pass over `item.getHitTargets()` so nested selectables (door / window within a wall) get their hover/select highlight drawn even when the parent's render did not handle it.

## The standard layer stack

From `packages/shared/src/map-core/serialized/layers.ts` — index → name and routing role.
The indices **and** the routing rule live in `@atlasforge/shared/map-core` (`serialized/layers.ts`) so producers outside the UI share them: `map-core/foundation/layers.ts` is a re-export, `DefaultLayerPolicy` delegates to `resolveLayerIndex`, and `DungeonIRCompiler` (map-ir) imports the same constants from `@atlasforge/shared/map-core`.

| Index | Constant | Role |
|---|---|---|
| 0 | `TERRAIN_BACKGROUND` | Holds the terrain-background tile whose bounds define export crop (see [[Map]].`getMapBounds`) |
| 1 | Terrain | Terrain brush strokes |
| 2 | `WATER` | `water` strokes by default (water ERD D7). `Map.withWaterStroke(stroke, placement)` puts a stroke on TERRAIN, WATER or FLOOR instead; placement never maps higher than FLOOR |
| 3 | `FLOOR` | Floor tiles (closed) — **surface fill only** |
| 4 | `BASE_SHADOWS` | Base-level cast shadows |
| 5 | `OBJECTS` | `MapObject` instances — all content, whatever plane it depicts |
| 6 | `WALLS` | Walls (default editing layer in `Map.createDefault`) |
| 7 | `TOP_SHADOWS` | Above-wall shadows |
| 8 | `MISC` | Catch-all for transient editing items |
| 9 | `ROOFS` | Top-most decorative layer (no kind routes here by default) |
| 10 | `LIGHTS` | `light` items (lighting AD8). Appended after ROOFS in map format v4 so no saved item was renumbered. `Map.render` runs its lighting step between TOP_SHADOWS and MISC, then draws MISC, ROOFS and the light handles undimmed |

### A layer holds either surface fill or content, never both

Layer is a function of item **kind**, never of what the item depicts. Within a layer the only z-order is array index, so anything sharing `FLOOR` with the per-room floor tiles can be painted over by a tile emitted later. A rug and a wardrobe are both `kind: 'object'` and both belong on `OBJECTS`; that a rug lies flat is sort order *within* the layer, not a different layer.

`DungeonIRCompiler` violated this before 2026-08-11 by routing `elevation_role: 'floor'` furnishings to `FLOOR`. Because it emits room-by-room as `[tile, ...items]`, a later room's floor tile buried an earlier room's objects — a live crypt run silently lost a staircase and four bone piles. The compiler now treats elevation role as a plane *within* `OBJECTS` (floor → table → ceiling, bottom to top), which is how `'ceiling'` always worked.

**Sanctioned exception:** wall-attached objects (torches, brackets, door leaves) route to `WALLS`, not `OBJECTS`. `OBJECTS` (5) sits *below* `WALLS` (6), so conforming them to the kind rule would render every wall torch behind the wall image. This is the same carve-out `withItemInPlace` exists for, below.

## ILayerPolicy

`ILayerPolicy.resolveLayerIndex(item)` returns the target layer index for newly-added items. `defaultLayerPolicy` (in `DefaultLayerPolicy.ts`) narrows the live map item to its discriminators (`kind`, plus `tileType`/`shadowType`) and delegates to `resolveLayerIndex` in `@atlasforge/shared/map-core` — the shared rule, not a UI-local one. It routes `stair-placeholder` to OBJECTS and `arch-placeholder` to WALLS; a tile with no/unknown `tileType` goes to MISC. `[[Map]].withItem(item)` consults the policy; `withItemInPlace(item)` deliberately bypasses it to preserve cross-policy item placements (e.g. wall-attached objects — see the sanctioned exception above).

Producers outside the UI mirror the rule rather than calling it when they also own intra-layer ordering: `DungeonIRCompiler` imports the indices but routes by hand, because it decides the floor/table/ceiling plane order that a kind-only rule cannot express. It warns (never throws — map generation charges credits along the way) if a non-tile reaches `FLOOR`.

Custom policies are pluggable through the `Map` constructor's `layerPolicy` parameter, but the default is what production uses and what every test fixture assumes.

## ILevel

`ILevel` is a vertical slice. Fields:

- `id: string`
- `bottomElevation: number`, `topElevation: number` (in world units)
- `layers: ReadonlyArray<ILayer>` — a full layer stack per level
- `alias?: string` — display label ("Ground Floor", "Basement")
- `belowLevelPreview?: { enabled, intensity }` — **ephemeral, runtime-only, never serialized**
- derived `height = topElevation - bottomElevation`

`Level` class (`foundation/level.ts`) exposes `withBottomElevation`, `withTopElevation`, `withLayers`, `withAlias`, `withBelowLevelPreview`, `withAmbientDarkness` — all immutable. `ambientDarkness` (0–1, default 0, saved from v4) is the level's darkness with no light; map-core always carries the true value and any editor cap is UI-only. `Level.createDefault()` returns bottom=0, top=10, with the full 11-layer default stack (`DEFAULT_LAYER_COUNT`), each `Layer` named and id'd (`'terrain-background'`, `'floor'`, `'walls'`, …).

## Wall clipping: the `Level` computes it

Each MapObject on OBJECTS carries a derived `ObjectClip` ([[MapItem-Hierarchy]]). The **`Level` constructor is the only place it is computed**: it runs the pure `WallClipResolver.resolve(layers)` (`foundation/wall-clip-resolver.ts`), so every path that builds a `Level` (editor withers, Map Forge's compiler, map loads, `LevelPanel`) gets clips without remembering to ask.

- **The AD7 skip.** `withLayers` compares every persisted wall and the OBJECTS layer with the old layers by reference (`WallClipResolver.clipsStillValid`). If all are unchanged it reuses the layers as they are. MISC churn (marquee, hover, previews) therefore costs nothing. Constructor paths always run the full pass.
- **Unchanged objects keep their reference**, and the resolver returns the same layers array when nothing changed (immutability + reference equality drive the editor bake).
- **Blocking edges**: every *persisted* wall on any layer of the level (transient preview walls never clip) via `wall-occluders` with `windows: 'wall'` (closed doors and windows block; open door gaps don't). Lighting uses the same module with `windows: 'open'`, so light still passes through windows. Occluders are discretized with `occlusionPolicy(object policy)` and cached per wall and mode.
- **Per object**: center = exact bounds center; radius = half the exact diagonal + the policy's `maxError` (so the visibility polygon's chords don't cut free corners) + `shadowOffset + DROP_SHADOW_REACH_MARGIN` when the object has a drop shadow. `DROP_SHADOW_REACH_MARGIN = 8` world units; renderers must keep their drop-shadow blur inside it. Exact bounds come from `createRenderVectorRuntimePolicy()`, not the model policy, because the model rounds boxes to whole units while renderers draw the exact rectangle. A reach box that meets no blocking edge gives `none`; otherwise `region(visibilityPolygon(center, radius, edges))`.
- **Only full stacks are clipped**: levels with at least `DEFAULT_LAYER_COUNT` (11) layers, where index 5 is OBJECTS. Legacy short stacks keep the old behavior.
- **Placement preview**: `Map.objectClipAt(rect, shadow, policy)` returns one clip for a footprint that isn't on the map yet. Dragging, rotating or resizing an existing object needs no query: each move replaces the real object (`withItemInPlace`) and goes through the recompute. Wall edits commit once, on release.
- Cost on the 3-level Mansion fixture: an edit adds about 1 ms, a load about 6 ms (benchmark `server-core/src/export/__tests__/wallClipBenchmark.test.ts`).

## Indexing convention

The `levels` array is **topmost-first**: `levels[0]` is the highest level, `currentLevelIndex + 1` is the level directly below. `[[Map]].render()` uses this to ask its `LevelPreviewCache` (the UI's `ILevelCacheManager` extends it) for the below-level preview image when `belowLevelPreview.enabled` is true. The preview render is layered *under* the current level at reduced alpha so the user can trace stairs / vertical alignments. Reset on load — the deserializer never restores this field.

## Round-trip

Layer + Level state participates in [[MapSerializer]]: each `Level` writes its layers, each `Layer` writes its items via the per-kind item-serializer registry. Transient items are stripped via `[[Map]].filterTransientItems()` first, then layer visibility / locked state is persisted as-is.
