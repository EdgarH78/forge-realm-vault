---
Summary: Composite immutable vector — an ordered chain of child IVectors whose discretization emits multiple contours so gaps survive round-trips. The canonical multi-segment shape; rectangles, wall paths, and stroke-outline polygons all reduce to this type.
Tags: #vector #immutability #composite #map-geometry #atlasforge
---

# PolyPathVector

## Identity & shape

`PolyPathVector` is the concrete `ICompositeVector` with `type: 'polyline'`. It carries:

- `id: string` — stable identifier, used by [[AtlasForgePixiCanvas]] as the cache key.
- a private readonly `IVector[]` of children (lines, arcs, beziers, or further composites), exposed only as `ReadonlyArray<IVector>`,
- a connectivity graph, built lazily in O(N) by indexing children by exact `"x,y"` endpoint key (`WorldCoordinate.equals` is `===`), and a private `PathStorage` all-pairs shortest-path map. `PathStorage` is O(N³) and is built only on a path query (`isConnectedPath`, `getPathBetweenVectors`, so subsection edits), never for `isClosed` or `discretize`,
- an immutable `VectorRuntimePolicy` reference (the singleton from DI; see [[Vector-Math-Extensions]]),
- a derived `_isClosed: boolean` (protected, on the `Vector` base) — set lazily when the connectivity graph is built; true when the children form a single undirected cycle (connected, every node degree 2), or when 3+ children chain end-to-start in array order and the last ends where the first starts (a closed stroke or outline that passes through its own vertices).

All domain fields are `readonly`; the only mutable fields are lazy memo caches (`_cachedBoundingBox`, `_cachedSnapPoints`, `_cachedEndpoints`, the connectivity graph). The constructor is **protected**; production code may only construct via `VectorFactory.createPolyPathVector(id, vectors)` or the internal `createPolyPathVectorInternal(policy, vectors, id)` factory. The `vector-constructor-lockdown.test.ts` invariant test enforces this; `scripts/guard-vectors.mjs` separately bans bare `q()`/`nearInt()`/trig outside `geometry/` in `packages/shared/src/map-core/vectors/`.

## Data exposed via the interface

`PolyPathVector` implements `IPolyPathVector`:

- `getVectors(): ReadonlyArray<IVector>` — ordered children.
- `withNewVector(v: IVector): IPolyPathVector` — append; returns a fresh instance.
- `withUpdatedVector(v: IVector): IPolyPathVector` — replace by `v.id`; returns a fresh instance.

Plus the base `IVector` surface (see [[Vector-Math-Extensions]] for the math behind these):

- `discretize(policy): SegmentPath` — children that already chain end-to-start in array order (drawn strokes, stroke outlines) become **one** contour in array order, `closed` equal to `isClosed`, even if they revisit a vertex. Otherwise a closed loop or connected open chain becomes **one** contour (children ordered and reversed as needed); a branching graph (degree 3+ nodes) is decomposed into chains; disconnected components each become their own open `SegmentContour`. Never null segments.
- `getBoundingBox(policy)`, `getLength(policy)`, `getHitBoxes(policy)`, `containsPoint(p, t, policy)` — delegate to `pathBBox` / `pathLengthRounded` (via the `Vector` base) / `pathHitBoxes` / `pathContains` from `geometry/kernel-path.ts`. `getInteractionPoints(policy)` instead collects each child's snap points and dedupes by `policy.quant.eq` (endpoint > grid > segment).
- `getSubsection(start, end, threshold, policy)` — projects the two picks onto the child chain via the `PathStorage` shortest-path map and returns an `IPolyPathSubsection`.
- `withSubsectionRemoved(sub, policy)` — yields `EmptyVector`, the lone surviving child, or a trimmed `PolyPathVector` (same `id`) of the remaining children, which may be disconnected; non-`polyPath` subsections return `this` unchanged.
- `withTranslation(dx, dy, policy)` — maps `withTranslation` over every child; returns a new `PolyPathVector` with the same `id`.
- `equals(other)` — structural: same type, same child count, each child `equals` in order. Used by [[AtlasForgePixiCanvas]] for cache dirty-checks.
- `equalsShape(other, policy)` — defers to the base `Vector.equalsShape` which compares normalized `SegmentPath`s via `equalsSegmentPath`.

## Immutability guarantees

1. **No in-place mutation.** Every `with…()` returns a new instance; the original is untouched.
2. **Children are immutable too.** `withUpdatedVector` and `withNewVector` rebuild the array via spread; they never push or splice the existing slot.
3. **Policy is captured once.** The singleton is bound at construction and re-used for every derived computation. Two `PolyPathVector`s constructed against the same policy share the policy by reference.
4. **Same `id` across builders.** `withTranslation`, `withNewVector`, `withUpdatedVector` all preserve `id` so caches treat them as the same logical entity for the dirty-check fast path while still failing the slow-path `equals(other)` check (which compares children).

## Interface boundaries

- **Upward** — domain code consumes only `IPolyPathVector`. Map items (`Wall`, `Tile`, `Contour`, `Shadow`, `ObjectPath`, `StairPath`) hold the abstract `IVector` and never reach for `PolyPathVector` directly.
- **Downward** — `PolyPathVector` calls into pure kernels from [[Vector-Math-Extensions]] for every analytic operation. It never touches PixiJS.
- **Sideways** — render is delegated: map items call `canvas.drawVector(v, options)`, and the shared `dispatchDrawVector` (`packages/shared/src/map-core/canvas/AtlasCanvas.ts`) switches on `type: 'polyline'` to `canvas.drawPolyPath(this, options)`, so [[AtlasForgePixiCanvas]] (the only renderer) decides how the shape becomes pixels. Source: `packages/shared/src/map-core/vectors/PolyPathVector.ts`.
