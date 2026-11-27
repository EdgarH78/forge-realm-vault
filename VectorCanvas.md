---
Summary: The server-side `AtlasCanvas`. Lives in the backend-only `@atlasforge/server-core` package, draws map vectors to SVG, rasterises with Sharp, and skips every texture call. Built for machine-read wireframes (Map Forge), so output is palette-only and byte-deterministic. The UI may never import it.
Tags: #renderer #server #svg #sharp #adapter #atlasforge
---

# VectorCanvas

## Role

`VectorCanvas` (`packages/server-core/src/canvas/VectorCanvas.ts`) is the second implementation of `AtlasCanvas`, next to [[AtlasForgePixiCanvas]]. Map items don't know which one they draw to: `map.render(canvas)` is the same call in the editor and on the server. That is the payoff of keeping PIXI behind the adapter ([[Architecture-Determinism]]) and the map model in `@atlasforge/shared/map-core`.

Its job is wireframes for the Map Forge: walls black, imageless doors red, arch placeholders green, stair placeholders blue, on white (`WIREFRAME_BACKGROUND`). The colours come from the items' `CanvasColors` (`WIREFRAME_CANVAS_COLORS`), not from the canvas.

## The package rule

`@atlasforge/server-core` depends on Sharp, which can't ship to the browser. A root `.eslintrc.cjs` override on `apps/ui/**` forbids importing it, by package name or by relative path. server-core depends on `@atlasforge/shared`, never the reverse.

## Contract

- `new VectorCanvas({ bounds, pixelsPerGridSquare, background, policy })`. `bounds` is the world region to draw. Output pixels are `pixelsPerGridSquare / GRID_SIZE` per world unit. The Map Forge uses 64 px per grid square (4 px per world unit). Empty or non-finite bounds and non-positive scales throw `InvalidCanvasOptionsError`.
- `drawMapAsSvg(map: Renderable): string` and `drawMapAsImage(map: Renderable): Promise<Buffer>`. They take `Renderable`, because `Map` implements no map interface. Each call starts from an empty drawing. Sharp failures become `RasterizationError`. Both errors extend `ServerCoreError`, which extends `AtlasForgeError`.

## Projection rules

1. **Every vector goes through `discretize(policy)`.** Each contour becomes an `M … L … [Z]` subpath in one `<path>`. There is no per-type SVG code, so curved fills and annuli (`fill-rule="evenodd"`) work. The editor can't draw either today.
2. **Fill only closed vectors.** An open vector gets `fill="none"`, because SVG fills paths black by default. A call with no stroke and no usable fill adds nothing.
3. **Geometry is in world units, and stroke width is in output pixels.** The SVG writes `stroke-width = width / pixelsPerWorldUnit`. This matches the editor, which divides stroke width by zoom so lines stay constant on screen. It is a known exception to "every map dimension is world units". Edgar kept it because a 2 px wall reads right.
4. **`shape-rendering="crispEdges"`.** With opaque fills, the PNG holds only palette colours, which suits the model that reads it. A translucent fill breaks this, so wireframe inputs must stay opaque.
5. **Ignored inputs.** Texture, text, glow and ephemeral calls do nothing, and so do stroke dash, cap, join and `overlay`. The optional `drawFittedStroke` and `drawShadow` aren't implemented. `transform` is written as a full SVG matrix, while the editor applies only its rotation. The two agree for rotations, which is all callers pass.

## Determinism

The same map and options give the same PNG bytes for a given Sharp version. Tests compare two renders made in the same run, not a stored golden file, so a Sharp upgrade doesn't break them.

## Caveats for callers

`Map.render` skips locked layers, culls items outside the terrain-background bounds, and swallows layer errors with `console.error`. A failing item can therefore give a partial wireframe with no error. Imageless tiles and wall shadows still draw, so a wireframe compile should build only what it wants drawn.

Related: [[AtlasForgePixiCanvas]], [[Map]], [[MapItem-Hierarchy]], [[Vector-Math-Extensions]], [[Architecture-Decoupling]].
