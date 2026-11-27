---
Summary: The pure-function math layer under `packages/shared/src/map-core/vectors/geometry/`. Total, deterministic, policy-parameterized kernels that compute discretization, bounds, length, hit boxes, snap points, subsection projection, stroke offsetting, and bezier fitting. No throws on hot paths; no PIXI; no mutation.
Tags: #geometry #pure-functions #determinism #kernel #atlasforge
---

# Vector-Math-Extensions

## The contract every kernel honors

Each function under `vectors/geometry/` obeys five rules:

1. **Stateless.** No module-level mutable state; nothing is memoized outside the caller.
2. **Policy-parameterized.** Quantization, equality tolerance, grid step, max-error, and segment caps all flow in via the `VectorRuntimePolicy` singleton. Two kernels called with the same policy on the same input return bit-identical output.
3. **Total.** No `throw` on hot paths. Degenerate inputs (zero-length segments, collinear control points, empty contours) return a typed `KernelResult<T>` ∈ `{ status: 'ok', value } | { status: 'empty' } | { status: 'invalid', reason }` or a `RemovalResult<T>` ∈ `{ status: 'empty' } | { status: 'unchanged' } | { status: 'single', value } | { status: 'split', values: [a,b] }`. Both unions live in `packages/shared/src/vector-kernel-types.ts`.
4. **Deterministic.** Same inputs ⇒ same outputs across calls, processes, and machines. No `Date.now`, no `Math.random`, no iteration over `Set` insertion order without sorting.
5. **No allocation of domain objects.** Kernels return plain records (`SegmentPath`, `BoundingBox`, `HitBox`, `SnapPoint`). Concrete vectors are constructed only via `VectorFactory` (see [[PolyPathVector]] for an example consumer).

## The canonical discretization

`SegmentPath = { contours: ReadonlyArray<SegmentContour> }` is the single canonical discrete form. Every analytic vector (`StraightLineVector`, `ArcVector`, `QuadraticVector`, `CubicVector`, `CurvedLineVector`, `AnnulusVector`, and the composite [[PolyPathVector]]) implements `discretize(policy)` and *every* other math operation derives from that path. There are no parallel discretizations — the snap service, hit tester, brush mesher, asset tiler, and length integrator all walk the same `SegmentContour`s.

Path invariants: coordinates quantized through `policy.quant.q`; no zero-length segments; deterministic ordering; closed contours imply semantic wrap, not an explicit closing segment.

## The kernel inventory

- **`kernel-path.ts`** — the universal post-discretization layer. `pathBBox`, `pathLength`, `pathLengthRounded`, `pathContains(path, point, threshold)`, `pathSnapPoints(path, endpoints, policy)`, `pathHitBoxes(path, fallback, opts)` with default width 8 and chunk length 8. This is what every vector calls for its `IVector` surface implementations.
- **`flatten-kernel.ts`** — the hand-rolled `Kernel` object (`segment` / `bezier` / `arc` / `ellipse` bbox, pointAt, split, project, ellipse flattening); bezier ops backed by `bezier-js`.
- **`kernel-bezier.ts`** — cubic bbox, `tForPoint`, `subsectionByPoints` / `removeSubsectionByPoints` returning `KernelResult` / `RemovalResult`; built on `Kernel`.
- **`kernel-arc-by-points.ts`** — discretize an arc from `{center, rx, ry, start, end, isFullShape}`; respects `policy.discretize.minSegments` so circles never look polygonal at low zoom.
- **`bezier-fit.ts`** — `fitCubicBeziers`, least-squares fit of a smooth bezier through a polyline; consumed by `stroke-fit-pipeline.ts`.
- **`corner-split.ts`** — corner detection at `cornerAngleDeg` (default 135°) for the stroke-fit pipeline.
- **`reflex-fan.ts`** — `findReflexFans`, reflex-corner fan-out; consumed by [[AtlasForgePixiCanvas]] for offset/glow ribbons.
- **`snap-intersection.ts`** — segment/segment intersection for snap heuristics.
- **`stroke-outline.ts`** — centerline → closed outline at radius `r`, with semicircular end caps; emits either a smooth `CurvedLineVector` or a closed [[PolyPathVector]] (`asPolygon: true`) for stable preview rendering.
- **`stroke-fit-pipeline.ts`** — `fitStroke` / `refitTail`, orchestrates corner-split → bezier-fit for `FreehandPen`.
- **`segment-path.ts`** — `equalsSegmentPath(a, b, policy)`, the workhorse behind `Vector.equalsShape`. Direction-insensitive for open paths.
- **`distance.ts`** — `distanceFromPointToSegment`, `projectPointOntoSegment`.
- **`quantize.ts`** — global integer-rounding helpers (`q`, `nearInt`, `quantizePoint`, `quantizeBBox`) for kernels without policy access; `scripts/guard-vectors.mjs` bans bare `q()` / `nearInt()` outside `geometry/`.
- **`index.ts`** / **`kernel.ts`** — barrels re-exporting the above.

## How it plugs in

`VectorRuntimeOps` wraps the kernels for ergonomic call sites: `ops.discretize(v)`, `ops.bbox(v)`, `ops.length(v)`, `ops.interactionPoints(v)`, `ops.projectPoint(p, v)`, `ops.distanceToVector(p, v)`, `ops.snapToGrid(p, r)`. The snap service, pens, wall/door placement tools, and vector-editing tools go through `ops` (DI'd via `VectorLibrary`); [[AtlasForgePixiCanvas]] calls `vector.discretize(policy)` directly when it needs raw segments for tiling and glow paths.
