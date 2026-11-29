---
Summary: The single PixiJS adapter. A one-way projection layer that consumes immutable IVector and IMapItem state and writes PixiJS display objects. The core of the UI's PIXI layer: module code and map-core never import `pixi.js` and only see the `AtlasCanvas` interface, so PIXI can be replaced without touching core business logic ([[Architecture-Determinism]]).
Tags: #renderer #projection #pixi #adapter #atlasforge
---

# AtlasForgePixiCanvas

## Role: dumb projection layer

`AtlasForgePixiCanvas` (`apps/ui/src/app/canvas/AtlasForgePixiCanvas.ts`) implements the `AtlasCanvas` interface — a shape-in, pixels-out surface. It computes no geometry. It receives an immutable vector (typically a [[PolyPathVector]] or one of its analytic siblings), asks the vector for its already-deterministic `discretize(policy)` output (see [[Vector-Math-Extensions]]), and translates that into a `Graphics`, `TilingSprite`, `Mesh`, or `Sprite`. The data flow is strictly one-way: domain state → PIXI display tree. Nothing observed in PIXI flows back into the vector model.

## What it owns

- A PIXI `Application`, a root `Container`, and the active `ICacheManager` (defaulting to `DirectCacheManager`; the main editor, `WorldCanvasMVVM`, swaps in a `ShadowCacheManager` wrapping `FlattenedCacheManagerImpl` with layer-baked `RenderTexture` caches).
- The captured model `VectorRuntimePolicy` (singleton, sourced via DI) — used for bounding boxes. Display tessellation (asset path meshes, contour tracing for glow/drop shadow/ephemeral fill, curved masks, stepped and fill shadows) uses a private `_renderPolicy` from `createRenderVectorRuntimePolicy()`: no integer snapping, 0.01 world-unit chord error. Hit-testing, snapping, and export never see it; vector caches store only model-policy results.
- A `ViewPort` reference for `_scale = baseScale * zoom`. This scale is *divided into* every world-space stroke width so a 1-pixel stroke at 100% remains 1 pixel at any zoom.
- A `_textureCache: Map<assetId, Texture>` of decoded base64 images, with a `_pendingTextureCount` + callback list so async decodes notify the level cache when ready.
- Parameter caches keyed by `id` + parameter fingerprint: `_assetFillShadow`, `_intensityMaskCache`, `_softnessMaskCache`, `_baseShadowRTCache`, `_steppedGradientCache`, plus a single reused `_dropShadowBlurFilter`.
- Per-layer `WaterCompositor`s (`drawWater`, water PR-2): three render textures (depth, clarity, surface) and a composite shader mesh per water-bearing layer, released when a frame draws no water for the layer and on `clearRenderingCaches`. The brush's in-progress stroke (`WaterDrawParams.preview`, water PR-3) is never baked: its mask goes into a fourth *overlay* texture and the composite shader applies that one pass over the bake (same depth change and newest-over-oldest lerp a baked pass gets). Moving the brush re-stamps only the overlay, so committing the stroke is an append (one pass). Keep the shader's overlay math in step with `_drawPass`; `e2e/stack/water-compositor.spec.ts` pins preview = committed pixels.
- An overlay path: `_overlayTarget` and `_overlayCache` for edit handles drawn outside the masked map bounds.

## The projection rules

1. **No mutation flows back.** PIXI display objects are leaves of the tree; the canvas never reads positions off a `Graphics` to update a vector. Vectors only change through `with…()` builders called by tools above the renderer.
2. **Equality decides the hit.** `_submitGraphics(id, vector, options, execute)` routes to the cache manager, which compares `vector` via `vector.equals(other)` (structural; `ShadowCacheManager._resolveGraphics` has no reference fast path) plus options equality. Identical references ⇒ guaranteed cache hit ⇒ no `execute()` callback. This is the load-bearing reason that [[PolyPathVector]] and every other vector are immutable: same reference *is* same shape.
3. **`AtlasCanvas` is dumb.** Every method takes already-meaningful state (an `IStraightLineVector` for `drawLine`, an `IArcVector` for `drawArc`, a closed `IVector` for `drawAssetFill`, a `CanvasImage` for textures). The canvas does no snapping, no hit testing, no subsection cutting, no map-item-kind branching.
4. **Transforms are rendering-only.** When `VectorDrawOptions.transform` carries a 2D affine `Matrix` (object rotation, asset rotation, mirror), `_applyTransform` decomposes it into a PIXI `pivot` + `position` + `rotation`. The underlying vector's analytic identity is unchanged — it is the *display* that rotates.
5. **The viewport, not the canvas, owns world↔screen.** The `ViewPort` provides `worldToScreen` / `screenToWorld`; the canvas only consumes `_scale` to compensate stroke widths. Pan and zoom updates publish through `ViewPortController.onChanged`; `EditorViewModel` only bumps a viewport counter, so pan/zoom applies a container transform without re-running `map.render()`.

## The submission protocol

`WorldCanvasMVVM` brackets the frame: `atlasCanvas.beginFrame()` → `Map.render(canvas, selection, cacheManager, levelCacheManager)` (which first draws any cached below-level preview) → `commitFrame()` → `flush()`:

1. `cacheManager.renderStart()` runs LRU eviction and clears per-frame display children.
2. For each visible layer: `beginLayer()` → map items call canvas methods, which call `cacheManager.submit({ id, kind, vector, options, execute })` → `endLayer()` resolves hits vs. misses for this layer's regions.
3. `atlasCanvas.commitFrame()` (after `Map.render` returns) commits the cache manager's frame and evicts unused overlay entries.
4. `levelCacheManager.flush()` runs *after* commit so below-level previews survive the per-frame child clear.

## Caching has two tiers, and they compare different things

This distinction is load-bearing and easy to get wrong — a whole class of "why won't my draw call run?" bugs lives here.

**Inner tier — the submission.** `cacheManager.submit({ id, kind, vector, options, execute })` decides whether to re-run one draw call. Keyed on `id` + `vector` (`.equals()`) + **`options` equality** + asset reference. The canvas's own parameter shadows (`_assetFillShadow` et al.) implement this. Fine-grained.

**Outer tier — the layer bake.** Before any of that, the cache manager decides whether the layer needs re-drawing *at all*. Its unit is the layer's non-transient map items — **no `options`, no appearance/selection state.** Validity (`FlattenedCacheManagerImpl._endFlattenAllLayer`) is `bakedItem.itemRef.equals(item)` across those items (the `CacheCheckItem = { id, vector, asset }` shape belongs only to the dormant `check()` path below); if nothing changed, the baked texture is reused and **the miss functions never run**, so no submission is ever reached.

The consequence that bites: anything that changes only *how* an item draws — hover, selection, any per-frame decoration passed as a `render()` argument rather than stored on the item — is **invisible to the outer tier**. `item.equals(item)` stays true, the layer stays cached, and the extra draw call silently never executes. This is why hover decoration historically routed through the unmasked `_overlayTarget`: the overlay sidesteps the cache entirely.

Two escape hatches exist for content that must draw every frame:

- **`MapItemPersistence.Transient` items** are excluded from bake validity and drawn live. Note `ShadowCacheManager.endLayer` appends live draws *after* the flattened sprite, so they composite **above** the baked texture. This is what makes pen previews and object placement previews work. But transient carries persistence semantics ([[Map]]`.filterTransientItems` strips it on save/export) and kind-based routing (`resolveLayerIndex`) sends their bespoke kinds (`preview`, `marquee`, …) to the `MISC` layer, so it is the wrong tool for in-layer decoration.
- **Ephemeral submissions** — always executed live, never baked. `RenderSubmission.ephemeral` marks them, and `ShadowCacheManager.submit` routes them past the flatten-all bake decision, which would otherwise only run its deferred miss functions when the bake is *invalid* — silently dropping the draw on every frame a cached layer stays valid. This is how in-layer decoration is drawn without teaching either the caller or the cache about the other: callers stay cache-unaware and just issue a fill.

  Two rules govern where an ephemeral draw lands. **Across layers** it obeys the normal stack, which is what lets a floor-tile hover highlight render *beneath* the objects resting on it (`FLOOR` 3 → `BASE_SHADOWS` 4 → `OBJECTS` 5). **Within** its own layer it always sorts **last**, after every non-ephemeral submission, preserving `drawOrder` within each group. Without that rule the same highlight rendered below an overlapping sibling while a bake was invalid and above it once baked — the z-order flipped on a ~200 ms debounce. Consequence to keep in mind: a decoration on an item in a layer whose members *do* overlap (e.g. `OBJECTS`) draws above all of its siblings, including ones visually in front of it.

  **The frame-clear contract, and the test trap it sets.** Every frame clears the display tree before rebuilding it: `FlattenedCacheManagerImpl.renderStart` calls `removeChildren()` on *every* layer container, and `AtlasForgePixiCanvas.beginFrame` does the same for the overlay target. Nothing can therefore be "stranded" from a previous frame by construction. The consequence for tests: an assertion that a decoration is *absent* after clearing hover is a **canary, not eviction coverage** — it merely re-pins "this frame submitted no decoration", and it would pass identically against an implementation with no eviction logic at all. Worse, the one stranding that is plausible — a hover tint captured into the flattened bake — removes the live display object too, so such an assertion passes while the tint persists on screen. This has been mis-stated three times in one test file's comments; state what the assertion actually pins.

  **Second use: content drawn outside `item.render` (water, PR-2).** `drawWater` is called by `Map.render`/`renderLevel` once per layer, never by an item's `render`, and a `WaterStroke` draws nothing itself. The flattened bake re-renders a layer through `item.render` only, so an ordinary submission would show until the 200 ms bake and then vanish. Water therefore submits ephemeral (`water-<layerId>`, sprite container), lands above the baked sprite, and keeps its own bake (`WaterCompositor`'s render textures, keyed on the pass list by reference). The invariant that keeps this safe: **nothing that bakes a layer may call `Map.render`/`renderLevel`** on a flattening cache manager, or the water would be baked and drawn live. Consequence to know: a water stroke is still a stable layer item, so adding one invalidates the Terrain/Floor bake and the layer rebakes in full though the stroke contributes nothing to it.

  **Precondition, currently enforced only by documentation:** an ephemeral draw must be conditional on transient view state. It is safe today because the bake builds a separate canvas and re-renders every item with `SelectionState.None`, so a selection-gated draw is simply absent at bake time. An *unconditional* ephemeral draw would be issued during the bake through a canvas whose cache manager ignores the flag — baked into the texture *and* drawn live above it, doubling its alpha permanently.

Beyond those, there is no other dirty signal. Touching a vector in place would silently poison the cache by claiming "same" when the shape changed; this is why [[Vector-Math-Extensions]] kernels never mutate input and [[PolyPathVector]] builders always return new instances.

**Canvas-side caches keyed by item id grow with every new id.** `_steppedGradientCache` (stepped shadows) is keyed by shadow id and cleared only by `clearRenderingCaches`, not by per-frame eviction. A preview that mints a new item id on every update leaks one entry (RenderTextures included) per update. Pens therefore pass a stable preview id through `MapItemCreateFn(vector, id)`.

**Pixi 8 `Graphics.destroy(options)` keeps its owned `GraphicsContext` unless `context: true` is passed.** `destroy()` with no argument frees it, but `destroy({ children: true })` does not, and the context's geometry stays alive. The stepped-shadow ring builder hit this, leaking about 20 MB per curved-wall preview update. Pass `context: true` when destroying Graphics that own their context.

**PIXI's GC never frees RenderTextures or canvas-backed textures** (`Texture.from(canvas)`, `RenderTexture.create`). `GCSystem` only collects sources with `autoGarbageCollect`, and these set it to false. A cache that drops such a texture leaks it for the session. Hand dropped textures to the per-app retirement queue (`textureRetirementFor(app).retire(tex)` in `disposal.ts`), which destroys them after 1 s; the delay covers pooled AlphaMaskEffect references. Graphics contexts and geometry, by contrast, are reclaimed by PIXI's GC after about 60 s. Pixi must stay at 8.23 or later: 8.17's `BatcherPipe` kept a batcher and its GL buffers for every render group ever drawn, and every offscreen render to a RenderTexture creates one.

**PIXI ignores the blend mode of the container passed as the render root.** `renderer.render({ container: g, target })` with `g.blendMode = 'max'` blends `normal`; wrap the node in a plain `Container` so its blend applies. The water mask stamp hit this (soft edges came out hard). PIXI's WebGL blend map also has no subtract; `water-compositor.ts`'s `ensureSubtractBlend` registers a reverse-subtract `subtract` entry for fill passes (WebGL only, which every app renderer is).

**Region tiling is currently dormant.** `FlattenedCacheManagerImpl` implements per-region 2048×2048 `RenderTexture` tiles keyed `layerIdx:tileX:tileY`, but that path is driven by `check()`, whose only caller delegates downward from `ShadowCacheManager` — nothing above ever calls it. So `_pendingChecks` stays empty, `_endItemTrackingLayer` is inert, and every layer takes the flatten-all path against a single pseudo-region covering the whole layer. Invalidation therefore re-bakes an entire layer, not a tile. Treat the region machinery as built-but-unwired until a caller appears.

## Wall clip (`clip?: ObjectClip`)

`AssetFillOptions.clip?` and `ShadowDrawParams.clip?` carry a MapObject's wall clip from map-core ([[MapItem-Hierarchy]], [[Layer-and-Level]]). Absent or `none` means draw as before, so every other caller and canvas is unchanged. The canvas only clips to the given world-space polygon; it never sees walls.

- **PIXI.** `_buildAssetFillContainer` returns an *unrotated* parent `Container` holding a polygon `Graphics` mask and the (possibly rotated) fill container, whose image and own rectangle mask are unchanged. Masking the rotated container directly would turn the world-space polygon with it. `drawShadow` wraps the built shadow the same way (`_withShadowClip`; clip parents are tracked in a private `WeakSet`, and emptying one never destroys the shared `_dropShadowBlurFilter`). The per-draw cache compares the clip with `ObjectClip.equals`, so a fill rebuilds when only its clip changes. A clipped object costs two stencil masks; unclipped objects pay nothing.
- **Skia (`server-core` `SkiaAtlasCanvas`, exports).** `clipToObjectClip(ctx, clip)` applies an aliased `clipPath(polygon, Intersect)` under the current matrix. `drawAssetFill` calls it inside its existing `save`, before the rotation transform; `drawShadow` wraps every mode in `save` / clip / draw / `restore`. Aliased to match PIXI's stencil mask, so exports match the editor (regression fixture `test-fixtures/skia-render/wall-clip`).
- **Blur reach.** Drop-shadow blur must stay within map-core's `DROP_SHADOW_REACH_MARGIN` (8 world units), or the clip cuts the blur where no wall is. Measured: PIXI about 24 px, Skia 30 px (3 sigma).
- Canvases without `drawShadow` ([[VectorCanvas]], wrapper canvases) fall back to `drawGlow`/`drawVector`, whose options have no clip; no textured render takes that path.

## Extension boundary

To add a new render mode: extend `AtlasCanvas` with the new method, implement it here, route it through `_cacheManager.submit` for free caching, and implement or no-op it in [[VectorCanvas]], the server-side implementation. Then stop. Never import `pixi.js` from module code or map-core.

If the new mode is *decoration* rather than content — it depends on transient view state like hover or selection, and must redraw every frame — make it an ephemeral submission (above) instead of a plain one. Do not push the problem outward: callers must never spawn transient items, thread cache keys, or reason about bake scheduling to make a draw call land. The canvas decides; the caller just draws.
