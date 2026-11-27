---
Summary: The React boundary. A single 1,375-line dispatcher (`apps/ui/src/components/AtlasUIElementRenderer.tsx`) that consumes a pure-primitive [[AtlasUIElement]] tree and emits React JSX. Theme tokens come from an `IUIStyle` singleton (DI, resolved from versioned JSON) that functional components read and bake into element props; the renderer itself does not consume it. This file is the only place React knows about AtlasUI primitives — exactly mirroring [[AtlasForgePixiCanvas]]'s role on the canvas side. React version bumps must not cascade past it.
Tags: #ui #react #renderer #adapter #atlasforge
---

# AtlasUIElementRenderer

## Role: the one and only React boundary

`AtlasUIElementRenderer.tsx` is *the* place AtlasUI crosses into React. Sibling files `DialogRenderer.tsx`, `ModePanel.tsx` (wrapped by `ModePanelRenderer.tsx`), `TopBarRenderer.tsx`, and `SidePanel.tsx` (editor-session inspector) are the parents that run `renderUITree(...)` and mount `<AtlasUIElementRenderer>` at the right point in the platform layout (modal stack, floating mode-panel slot, top-bar slot, right-side dock); the actual primitive→JSX translation only lives here. Domain code (modules, modes, panels, dialogs from [[AtlasModule-and-AtlasLibrary]]) describes UI as plain [[AtlasUIElement]] data — no `import React`, no JSX, no refs. The renderer translates.

This mirrors the canvas side exactly: see [[AtlasForgePixiCanvas]] for the equivalent PixiJS boundary. Same data-in / pixels-out pattern, different backend.

## The dispatch

The render entrypoint takes a single primitive-only `AtlasUIElement` (produced by [[FunctionalComponent-and-Renderer]]'s multi-pass renderer) and walks it via a large `switch (element.type)`:

```
'label' | 'image' | 'slider' | 'range-slider' | 'button' |
'select-button-group' | 'panel' | 'rich-text' | 'select' |
'text-input' | 'file-input' | 'message-bubble' | 'typing-indicator' |
'status-indicator' | 'scroll-container' | 'chat-ui' | 'accordion' |
'progress-bar' | 'stage-list' | 'horizontal' | 'vertical' |
'border' | 'horizontal-tri' | 'vertical-tri'
```

Anything outside the catalog renders as a debug placeholder (`Unknown UI element: <type>`) — the renderer **never throws on an unknown type**. `'chat-ui'` also has a case here (rendered as a panel-like layout), though in practice `CoreUILibrary` registers `chat-ui` as a functional component, so the multi-pass renderer replaces it first. New primitives are added by extending the [[AtlasUIElement]] types and adding a `case` here; a primitive that *contains* other elements also needs a nesting case in `multi-pass-renderer.ts` (`hasChildren` / `getChildren` / `updateElementChildren`) or functional components inside it won't resolve.

Layout types are handled by a parallel `switch (layout.type)` in the exported `renderLayout` that converts the abstract slot model into CSS flex / CSS grid. `'vertical'` with `columns: N` produces a CSS grid with `grid-template-columns: repeat(N, 1fr)` (otherwise a flex column); `'horizontal'` is a flex row; `'border'` is nested flex rows/columns (top row, left/center/right row, bottom row), not CSS grid. `'horizontal-tri'` and `'vertical-tri'` have **no** case in `renderLayout` and fall through to an `Unknown layout` placeholder.

## Style resolution — IUIStyle

Theme tokens come from a single DI singleton, key `ui-style`, type `IUIStyle` (`apps/ui/src/atlasforge/ui/style/IUIStyle.ts`). Foundation token groups: `surface { base, raised, overlay, selected }`, `border { default, subtle, focus, selected }`, `text { primary, secondary, muted, link, linkHover, inverse }`, `accent { primary, primaryHover, primaryLight }`, `status { error, warning, success, info }`, `fontSize`, `fontWeight`, `canvas`. Component-level token groups reference foundation through `{token.path}` syntax.

`resolveTheme(rawJson)` (`style/UIStyleResolver.ts`, called by `UIStyleLibrary`, which registers the result as the `ui-style` singleton) makes two passes: pass 1 lifts the foundation groups verbatim; pass 2 walks every other key and substitutes `{path}` references against the foundation map. Themes ship as JSON (`style/dark.json` today). Swap the JSON file at bootstrap and the entire app re-themes — no component code changes.

The renderer does **not** resolve `ui-style`. Functional components call `resolveUIStyle(container)` (`style/ui-style-di.ts`) and write token values into element props (`color`, `backgroundColor`, `border`, …); the renderer applies those props and otherwise falls back to Tailwind classes and hard-coded defaults (e.g. button `bg-gray-700` / `bg-blue-500`, image placeholder `#e2e8f0`).

## React-specific behavior that does NOT leak into AtlasUIElement

The renderer is the only place these concerns live:

- **Credit-gated buttons** — when `AtlasUIButton.creditCost` is set, the renderer subscribes to `useCreditStore`, reads the user's balance, looks up the action's cost from `atlasforge.action_costs`, and auto-disables the button when the balance is insufficient. The `AtlasUIButton` element doesn't know about the credit store — it only declares its `creditCost.actionType`.
- **CSS conversion** — `getPaddingStyles`, `getBorderStyles`, animation translation from the `animation` record to `animation: name duration timing iteration delay`. None of this leaks back into the data type.
- **DOM event wiring** — `onPointerEnter/Leave/Down/Up/Click` map to React's pointer / mouse handlers; `AtlasTextInput`'s `onChange / onKeyPress / onSubmit` map to React's input event surface.
- **Image placeholders** — `AtlasImage.placeholder` renders a styled div when `src` is absent (there is no `onError` fallback for a `src` that fails to load). The element only carries the placeholder text + colors.

## One-way projection

Inputs into the renderer:

- A pure-primitive `AtlasUIElement` tree from [[FunctionalComponent-and-Renderer]]'s multi-pass output.
- Callbacks attached to the element by upstream functional components.

Outputs:

- React JSX rendered into a single mount point (the parent `DialogRenderer`, `ModePanel`, `TopBarRenderer`, or `SidePanel`).

Nothing flows back from React to the AtlasUI domain. If a component needs to hold state, the state lives in [[FunctionalComponent-and-Renderer]]'s `KeyedHooksRuntime` keyed by `LocalKey` — *not* in React's hook table. React is the projection target; AtlasUI is the source of truth.

## Why this boundary matters

Three concrete payoffs:

1. **React version upgrades don't cascade.** When React 19 changes a hook contract, only this file gets touched.
2. **Renderer alternates are possible.** A hypothetical React Native renderer or a server-side HTML emitter would be a second file matching this dispatch surface — domain code wouldn't know the difference.
3. **Tests can render without React.** The multi-pass renderer's output is plain JSON-ish data; assertions ("the panel contains a button with label 'Save'") can run without spinning up a DOM. Tests of [[AtlasModule-and-AtlasLibrary]] modules' panels do exactly this (~15 test files run `renderUITree` / `MultiPassRenderer` and assert on the plain-data output, e.g. `GridViewComponent.test.ts`, `TerrainTool.test.ts`; none use snapshot matchers).

The boundary rule is the same one that protects the canvas: domain code describes shape + effect, the adapter renders generic primitives, and backend version bumps stop at this file.
