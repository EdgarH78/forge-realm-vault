---
Summary: The component runtime under `apps/ui/src/atlasforge/ui/`. `AtlasForgeFC<Props>` is a pure function returning an [[AtlasUIElement]]; the `MultiPassRenderer` resolves a tree pass-by-pass until only primitives remain; a global `KeyedHooksRuntime` gives each component per-instance state keyed by its element `id`. The output flows into [[AtlasUIElementRenderer]] for React translation.
Tags: #ui #components #state #renderer #atlasforge
---

# FunctionalComponent-and-Renderer

## The component contract

```ts
type AtlasForgeFC<Props> = (
  props: Props,
  api: AtlasForgeAPI,
  container: AtlasDIContainer,
) => AtlasUIElement
```

A functional component is a pure-ish function that receives its props, the [[AtlasModule-and-AtlasLibrary]] root API, and the DI container, and returns an `AtlasUIElement` tree (often itself containing further functional-component references by `type` string). Side effects belong in event callbacks emitted by the returned element or in module-level `onActivate`/`onDeactivate` hooks, *not* in the render body.

## Registration

`di.registerFunctionalComponent(type, factory)` registers a component under a string `type`. The DI factory is `{ isSingleton: boolean, create(container): unknown }` (`api/AtlasDI.ts`); the typical registration is inline — `{ isSingleton: false, create: () => SomeFC }` — and the `createSingletonFactory` / `createTransientFactory` helpers in `ui/FunctionalComponent.ts` have no production call sites. At render time, the multi-pass renderer checks `container.hasComponent(element.type)`, calls `factory.create(container)` to obtain the FC, then invokes it as `fc(element, api, container)` — the element itself is the props — and substitutes the returned `AtlasUIElement` into the tree. A throwing component is replaced by an `Error: Failed to render <type>` label rather than aborting the render.

## MultiPassRenderer

`MultiPassRenderer.render(rootElement)` (`ui/runtime/multi-pass-renderer.ts`) loops:

```
currentTree = rootElement
for pass = 0..maxPasses (class default 10; renderUITree passes 50):
  { resolvedTree, hasFunctionalComponents } = resolvePass(currentTree)
  currentTree = resolvedTree
  if !hasFunctionalComponents: break
warn if maxPasses exhausted
return currentTree
```

`resolvePass` recurses through these nesting points: panel `layout.children` (vertical/horizontal), the `border` / `horizontal-tri` / `vertical-tri` slots (inside a panel layout or standalone), `select-button-group` `buttons`, accordion `items[].content`, and scroll-container `content`. It does **not** descend into dialog `content`, panel `hoverOverlay.children`, or accordion `statusElement` — the dialog renderer resolves the dialog body with its own `renderUITree` call. When it hits an element whose `type` is registered in DI as a functional component, it calls the factory and replaces the element with the result. The "pass" loop exists because a component can return *another* component-typed element. `MultiPassRenderer`'s constructor default is 10 passes, but production callers go through `renderUITree(...)` (default 50, and `DialogRenderer`, `ModePanel`, `SidePanel`, `TopBarRenderer` all pass 50 explicitly); exhausting the budget only `console.warn`s.

The result is a tree of **pure primitives** — only the discriminators in [[AtlasUIElement]]'s catalog appear in the final output. That tree is what [[AtlasUIElementRenderer]] then translates into React JSX.

## Keyed state — the load-bearing pattern

The naive "useState by call order" trick breaks under conditional rendering. AtlasUI keys state by element `id` instead.

`KeyedHooksRuntime` (`ui/runtime/hooks.ts`) owns a `Map<key, ComponentStateBucket>`; each bucket is `{ localKey, hooks: HookSlot[], onStateChange? }`. For every functional component it resolves, `MultiPassRenderer.resolveFunctionalComponent` runs against the one global runtime:

```
beginComponent(element.id)      // sets the cursor to this component's bucket
  useState(initial)             // reads next HookSlot in order, or creates one
  useState(initial)             // ...next slot
endComponent()                  // clears the cursor
registerReRenderCallback(element.id, …)   // setState pings the platform to re-render
```

Hook order **within** a component still matters — that's the in-bucket rule — but cross-component identity is the element `id`, not render order or call position. Same `id` ⇒ same bucket ⇒ same state.

The behavioral implications:

- **Reorder-safe and reparent-safe**: a component keeps its state when it moves among siblings or under a different parent, because its `id` doesn't change.
- **`id` is the identity**: two stateful components with the same `id` anywhere in the app share a bucket, so stateful component ids must be globally unique. Nothing checks this at render time.
- **No disposal**: buckets are never released when a component unmounts; a component that remounts with the same `id` gets its old state back.

This is the design (decided 2026-10-18 with Edgar: it works as is). An earlier path-keyed design — `LocalKey = mangle(parent, id)` (`ui/runtime/key.ts`), `buildVNode` with `assertUniqueSiblingIds` (`ui/runtime/vnode.ts`), and `KeyedReconciler` disposing buckets of removed keys (`ui/runtime/reconciler.ts`) — is still in the tree but used only by `ui/examples/KeyedStateExample.ts` and tests. Don't build on it.

## What lives where

The component runtime knows only [[AtlasUIElement]] and DI. It does **not** know about React, PIXI, or any rendering backend. The same component graph could power a different renderer tomorrow by swapping [[AtlasUIElementRenderer]] for another adapter — the function signatures and state buckets stay put.
