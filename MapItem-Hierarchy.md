---
Summary: The interface tree for everything authorable in a [[Map]]. `IMapItem` is the universal contract; `IVectorBoundMapItem` adds vector backing; `IClosedVectorBoundMapItem` enforces a closed-vector precondition at construction. Concrete kinds (Wall, Tile, Contour, Shadow, Door, Window, Prop, MapObject, ObjectPath, StairPath, StairPlaceholder, ArchPlaceholder, SemanticItem, plus deprecated Portal) all inherit through these three rungs. Construction is gated through `MapItemFactory`; type guards are the only legal way to branch on `kind`.
Tags: #map-item #interface #immutability #atlasforge
---

# MapItem-Hierarchy

## The base contract

`IMapItem` (`packages/shared/src/map-core/foundation/interfaces/map-item-contract.ts`, exported from `@atlasforge/shared/map-core`) defines:

- `id: string`, `kind: string` (the discriminator), `persistence: MapItemPersistence` (enum: persisted / transient),
- `isSelectable: boolean`, `isSnappable: boolean` (only `Wall` returns `true` — the snap heuristic is intentionally architecture-focused),
- `equals(other)` — used by cache layers in [[AtlasForgePixiCanvas]],
- `render(canvas, selectionState?)`, `withPosition(p)`, `getPosition()`, `getBounds()`, `getHitBoxes()`,
- `getHitTargets(): ReadonlyArray<HitTarget>` where `HitTarget = { item, hitBoxes }`. A `Wall` returns targets for its doors and windows *before* its own target so child clicks beat parent clicks.

## The three abstract base classes

In `foundation/map-item-base.ts`:

1. **`MapItem`** — for non-vector kinds (`Prop`, `Door`, `Window`, `Layer`, legacy `Portal`).
2. **`VectorBoundMapItem<T extends VectorBoundMapItem<T>>`** — F-bounded generic so `withVector` / `withPosition` return the concrete subtype. Owns `vector: IVector`, `policy: VectorRuntimePolicy`, `colors: CanvasColors`. Implements `getBounds`, `getPosition`, `getHitBoxes` (delegating to `vector.hitBoxes`), `containsPoint`, and `withPosition` (which converts a target position into a `vector.withTranslation(...)` delta call). Subclasses must implement `withVector(v): T`. This is what every shape-bearing kind extends.
3. **`ClosedVectorBoundMapItem<T>`** — refinement that throws if the supplied vector is not closed. The docstring explicitly acknowledges the LSP trade and the reasoning ("explicit type-system constraint beats scattered runtime checks"). Floor `Tile`s and `StairPlaceholder`s are recognized as `isClosedVectorBoundMapItem`. `isFloorTile` stays tile-only. Only `StairPlaceholderMapItem` actually extends this class; `Tile` extends `VectorBoundMapItem` and checks closure itself.

## The concrete-kind catalog

- **`Wall`** — `kind:'wall'`. Open or closed vector; `thickness`, `outside`, `doors[]`, `windows[]` (`portals` is a derived getter over both), `height`, optional `image`, `inverted`, shadow params + a derived `shadow: IShadow | null`. `getRenderedVector()` returns the centerline with door/window subsections removed — that's what gets drawn as the tiled ribbon. **Only kind with `isSnappable = true`.**
- **`Tile`** — `kind:'tile'`. `tileType: 'floor' | 'terrain' | 'terrain-background'`. Floor tiles must be closed (the `Tile` constructor throws `InvalidGeometryError` otherwise; terrain tiles may be composites). Optional image, `fillMode` (default `'tiled'`), intensity samples (terrain brush alpha), softness, tapers, feather.
- **`Contour`** — `kind:'contour'`. Elevation lines with an `elevation: number`.
- **`Shadow`** — `kind:'shadow'`. Vector-bound; `renderMode: fill | gradient | radial | stepped | drop`; `direction`, `intensity`, `width`, optional softness strokes, optional tapers, `rotation` (drop-shadow companions inherit their owner's rotation). `clip: ObjectClip` (default `none`; set only on a MapObject's drop-shadow companion, see below); structural `equals` includes it, `render` passes it to `drawShadow`.
- **`Door` / `Window`** — `kind:'door'` / `'window'`. Live inside walls. Carry `segment: IVector` — a subsection of the wall centerline produced via [[Vector-Math-Extensions]]'s `getSubsection`. `Door` has `leafCount: 1 | 2` and takes the `VectorRuntimePolicy` in its constructor (threaded by `Wall`, `MapItemFactory` and `DoorSerializer`). With no image, `Door` fills a rectangle with `colors.doorFill`: `buildPortalRectangle` (in `door-geometry.ts`) builds it along the straight chord between the segment's endpoints, `doorThickness(wallThickness)` deep. On a curved wall the rectangle stays straight by design. Preview draws at half opacity, and selected or hovered doors add a stroke over the segment.
- **`MapObject`** — `kind:'object'`. **Required, immutable** texture (no `withImage` / `withoutImage`), `rotation` in radians, opacity, drop-shadow settings, derived `shadow` companion. The vector is always a closed rectangle defining the footprint. `subType: 'generic' | 'stair'` (default `'generic'`) tags what the object stands for. The serializer writes it only when it is not `'generic'`. `clip: ObjectClip` is derived wall-clip state (below), never saved.
- **`ObjectPath`** — `kind:'object-path'`. Tileable texture along a path (fences, hedges, cliffs). Offset, opacity, width, `followPath`, `inverted`, tapers.
- **`StairPath`** — `kind:'stair-path'`. Texture + perpendicular thickness; no doors, no windows, no snap, no miter joints.
- **`StairPlaceholder`** (class `StairPlaceholderMapItem`) — `kind:'stair-placeholder'`. Closed vector filled with `colors.stairFill`, no texture. Wireframe stand-in for a stair before an asset is chosen. Routes to the OBJECTS layer. Has no serializer, so saving a map that holds one throws `SerializerNotFoundError`.
- **`ArchPlaceholder`** (class `ArchPlaceholderMapItem`) — `kind:'arch-placeholder'`. Open vector: the archway's opening along the wall. Fills a door-sized rectangle (`buildPortalRectangle`, `doorThickness()`) in `colors.archFill`, green in the wireframe palette. Wireframe-only mark for an archway, which otherwise draws as nothing. Routes to the WALLS layer. No serializer, so it can't be saved either.
- **`SemanticItem`** — `kind:'semantic'`. Vector tagged with an `Asset` reference. Map Forge attaches domain meaning ("this rectangle is a *dining table*") to a footprint without committing a texture yet.
- **`WaterStroke`** — `kind:'water'` (water ERD D1–D5, D8). Extends `MapItem` (no vector): spine `samples` (`StrokeSample { x, y, radius }`), `softness` 0–1 and a `WaterOperation` (`dig { texture, clarity 1–10 } | fill | clear`). Not selectable: empty hit boxes and hit targets. `render()` is a no-op; `Map.render` passes every stroke on a layer to `AtlasCanvas.drawWater?` as `WaterPass`es (`toPass()`, built once per stroke), because depth is the clamped sum of strokes and no single stroke can draw it. Depth is never stored. Layer order is replay order.
- **`Prop`** — `kind:'prop'`. Point-only (`x, y, scale, rotation`); no vector.
- **`Layer`** — `kind:'layer'`. Container; see [[Layer-and-Level]].
- **`Portal`** — DEPRECATED. Use `Door` / `Window`.

## Derived wall clip (`ObjectClip`)

`ObjectClip` (`foundation/object-clip.ts`) is `{ kind:'none' } | { kind:'region', polygon: ReadonlyArray<WorldCoordinate> }`: the part of a MapObject its center can see past the level's walls, a world-space polygon that does not rotate with the object. `ObjectClip.equals` compares point by point.

- **Only MapObjects on OBJECTS get one** (wall-clipped assets D2/D3). Tiles, terrain, object paths, stairs and WALLS-layer items (torches, door leaves) carry no clip.
- **Derived, never saved.** `MapObjectSerializer` writes explicit fields, so the clip never reaches the file and `SERIALIZED_MAP_VERSION` did not change. A loaded object starts at `none` and the `Level` constructor computes it ([[Layer-and-Level]]).
- **Only `WallClipResolver` calls `withClip`.** `MapObject.withClip` / `Shadow.withClip` are public but `@internal`. `withClip` returns `this` when the clip is equal, so unchanged objects keep their reference and the editor's layer bake (reference `equals`) does not rebake; otherwise it returns a new object whose drop-shadow companion carries the same clip.
- **`_clone` resets the clip to `none`** (move, resize, rotate); the `Level` recomputes it when the object is inserted. Consequence: `map.withItem(obj)` can hand back a clipped copy, not `obj` itself. Tools select by id.
- **`render` passes it through**: `MapObject.render` gives `{ clip }` to `drawAssetFill`, the shadow gives it to `drawShadow`. The renderers only clip ([[AtlasForgePixiCanvas]]); they know nothing about walls.
- `clipFootprint()` (`@internal`) exposes the rect, the drop-shadow reach and the policy to the resolver, because `VectorBoundMapItem.policy` is protected.

## Type guards & construction

`isWall`, `isTile`, …, `isVectorBoundMapItem`, `isClosedVectorBoundMapItem` live alongside the interfaces and are the *only* legal way to branch on `kind`. Raw `.kind === 'wall'` comparisons widen the TS type incorrectly.

Construction is gated through `MapItemFactory` (DI key `map-item-factory`). The factory threads the singleton `VectorRuntimePolicy` and the resolved `IUIStyle.canvas` colors into every constructor, generates UUIDs when no `id` is supplied, and **builds the companion `Shadow` inline** for walls (with `shadows !== 'none'`, `shadowThickness > 0` and `shadowIntensity > 0`) and map objects (with `shadows === 'on'` and `shadowIntensity > 0`). The companion is a derived field — never serialized as a nested child; see [[MapSerializer]]'s Pitfall 5.
