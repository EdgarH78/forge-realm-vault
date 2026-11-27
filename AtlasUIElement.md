---
Summary: The framework-neutral element shape (a `type`-tagged base interface plus one subtype per primitive) that describes every UI primitive AtlasForge can render. Plain data — no React, no PixiJS, no behavior beyond event callbacks — so the same tree can render through [[AtlasUIElementRenderer]] to React DOM today and any other backend tomorrow. Layouts compose primitives into trees; the multi-pass renderer in [[FunctionalComponent-and-Renderer]] flattens functional components into pure-primitive trees before render.
Tags: #ui #atlas-ui #primitives #data-shape #atlasforge
---

# AtlasUIElement

## The base shape

Every element is `{ id, type, visible?, disabled?, animation?, onPointerEnter?, onPointerLeave?, onPointerDown?, onPointerUp?, onClick? }` (`apps/ui/src/atlasforge/ui/AtlasUIElement.ts`). In code this is a base interface with `type: string`, extended by one interface per primitive that narrows `type` to a literal (`'label' | 'button' | 'panel' | 'slider' | ...`) — an open set, not a closed TS union, which is what lets functional-component `type` strings ride in the same tree. `id` is mandatory. `assertUniqueSiblingIds` (`ui/runtime/key.ts`) throws on duplicate sibling ids, but it runs only inside `buildVNode`, which the production `renderUITree` path does not call — duplicate ids are not caught at paint today. `animation` carries CSS keyframe metadata (`name`, `duration`, `timing`, `iteration`, `delay`) that [[AtlasUIElementRenderer]] converts into CSS animations.

## The primitive catalog

| Type discriminator | Interface | Purpose |
|---|---|---|
| `'label'` | `AtlasLabel` | Text. `fontSize`, `color`, `fontWeight`, `textTransform`, `letterSpacing`, `lineHeight`, `wordWrap`, `maxWidth`. |
| `'image'` | `AtlasImage` | `src`, `alt`, `width`, `height`, `aspectRatio`, `objectFit`, `title`, optional `placeholder { text, backgroundColor?, textColor? }`. |
| `'button'` | `AtlasUIButton` / `AtlasUIClickButton` | `label`, `glyph`, `tooltip`, `buttonType: 'standard' | 'toggle' | 'checkbox'`, `toggled`, `variant: 'default' | 'primary'`, `badgeText`, and `creditCost { actionType, costLabel? }` for auto-disable on insufficient balance. |
| `'slider'` / `'range-slider'` | `AtlasSlider` / `AtlasRangeSlider` | Bounded value selection; `min`, `max`, `value(s)`, `step`, callbacks. |
| `'text-input'` | `AtlasTextInput` | `placeholder`, `value`, `multiline`, `maxLength`, `inputType: 'text' | 'number' | 'color'`, `step/min/max` for numbers, `onSubmit / onChange / onKeyPress`. |
| `'file-input'` | `AtlasFileInput` | `accept`, `multiple`, `onChange`. |
| `'select'` | `AtlasUISelect` | Dropdown of `AtlasUISelectOption`s. |
| `'select-button-group'` | `AtlasUISelectButtonGroup` | Segmented buttons. |
| `'panel'` | `AtlasUIPanel` | A `layout` (see below) + optional `border`, `padding`, `width`, `height`, `maxHeight`, `backgroundColor`, `fillWidth`, `fillHeight`, and a `hoverOverlay { children, position }` for slide-up reveals. |
| `'accordion'` | `AtlasAccordion` | Collapsible. Items carry `expanded?`, optional `statusElement` (e.g. a status dot), optional `onHeaderClick` side effect. |
| `'scroll-container'` | `AtlasScrollContainer` | A scrollable wrapper. |
| `'rich-text'` | `AtlasRichText` | An ordered `RichTextContent[]` where each segment is `'text' | 'bold' | 'italic' | 'code' | 'link' | 'emoji'`. |
| `'message-bubble'`, `'typing-indicator'`, `'status-indicator'` | Chat primitives | Wire the AI Assistant's message timeline. (`'chat-ui'` is not a primitive: it is a CoreUI functional component, `ChatUIComponent`, registered by `CoreUILibrary`.) |
| `'progress-bar'`, `'stage-list'` | Progress UI | Long-running operations (export tiling, asset generation). |
| `'dialog'` | `AtlasDialog` | Modal — managed by `DialogManager`. |

`AtlasUIPadding` and `AtlasUIBorder` are non-rendering helpers composed onto `AtlasUIPanel`. Padding accepts either `all` or independent `top/right/bottom/left`. Borders carry `width`, `color`, `style: 'solid' | 'dashed' | 'dotted' | 'beveled'`, plus full + per-corner radius.

## Layouts

`AtlasUILayout` is its own discriminated union — the inner shape of an `AtlasUIPanel`:

- `'vertical'` — flex column; `padding`, `gap`, `align`, `justify`, optional `columns: N` (renders as CSS grid instead of flex), `children: AtlasUIElement[]`.
- `'horizontal'` — flex row; same fields minus `columns`, plus `wrap`, `scroll`, and `justify: 'between'`.
- `'border'` — five-slot region layout: `top`, `left`, `right`, `bottom`, `center`.
- `'horizontal-tri'` — three slots: `left`, `center`, `right` (top-bar style).
- `'vertical-tri'` — three slots: `top`, `center`, `bottom`.

(The two `-tri` layouts are typed and walked by the multi-pass renderer, but `renderLayout` in [[AtlasUIElementRenderer]] has no case for them and renders `Unknown layout`.)

Every layout type carries `id`, `visible?`, `disabled?`, `padding?`, and its specific children/slots. Layouts nest freely — a panel can contain a panel can contain an accordion can contain a panel.

## Plain-data discipline

The single hard rule: an `AtlasUIElement` value contains **no closures over rendering state, no React refs, no PIXI display objects**. The only function-typed fields are event callbacks (`onClick`, `onChange`, etc.), which the renderer wires to native DOM events. Functional components themselves are referenced by their `type` string — registered through DI and resolved by the multi-pass renderer in [[FunctionalComponent-and-Renderer]]. This is what makes the tree printable, serializable in tests, and renderable through any backend that knows the catalog.

## Who produces these trees

[[AtlasModule-and-AtlasLibrary]] modes carry `panelUI?: AtlasUIElement` (their floating canvas overlay); modules contribute top-bar UI via `getTopBarUI(): AtlasUIElement | undefined`. `createEditorSession(...)` returns an `EditorSession` whose core is `{ panel: AtlasUIElement, canvasTool?, dispose }`. Functional components composed in those panels are themselves `AtlasForgeFC<Props>` functions returning `AtlasUIElement`. Map Forge planning panels, the asset manager's grid, the wall inspector, and every dialog in the app are this same data structure all the way down.
