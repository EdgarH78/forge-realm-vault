---
Summary: The plugin architecture. An `AtlasModule` is the unit of feature delivery — a self-contained bundle of modes, panels, services, and selection handlers registered through DI at boot. An `AtlasLibrary` is the same shape minus the UI/mode surface, used for cross-module utilities (CoreUI, Pen tools, VectorLibrary, UIStyle, Snap, ImageOps, I18n, AssetForge). The `ModuleRegistry` is the central index, and the selection-priority dispatch routes editor sessions to the module that best handles the current selection.
Tags: #ui #plugin #module #di #atlasforge
---

# AtlasModule-and-AtlasLibrary

## Two roles

**`AtlasModule`** (`apps/ui/src/atlasforge/api/ModuleDefinition.ts`) is the feature module. Required: `registerComponents(api, di)` to populate the DI container. Optional (the rest is opt-in):

- `id`, `name`, `description`, `icon`, `type: 'module' | 'library'`, `displayType: ModuleDisplayType.SINGLE_MODE | MULTI_MODE`, `showInLeftNavBar`.
- `getModes(): AtlasMode[]` and `getDefaultModeId(): string` for multi-mode modules.
- `getTopBarUI(): AtlasUIElement` — a persistent top-bar contribution that survives mode changes.
- `onActivate(api, di)` / `onDeactivate(api, di)` — module-level lifecycle hooks (declared, but no system module implements them and the platform invokes only the *mode*-level hooks, from `components/ModuleContext.tsx`).
- Selection trio: `canHandle(SelectionContext)` (cheap capability probe — no side effects, no allocation, no UI), `createEditorSession(ctx, api)`, `getSelectionPriority()`.

**`AtlasLibrary`** (`api/AtlasLibrary.ts`) is the pure DI extension — `{ id, name, register(api, di) }`. No modes, no UI, no selection handling. Used by `CoreUILibrary` (provides ChatUI, TabComponent, ListViewComponent, GridView, BrushSettingsPanel), the `PenLibrary` (circle/ellipse/rectangle/line/curved-line/polygon/freehand pen factories + the `multi-pen-tool` FC), and the `VectorLibrary` (the singleton policy + factory wiring from [[Vector-Math-Extensions]]). Also `I18nLibrary`, `UIStyleLibrary` (the `ui-style` theme singleton), `SnapLibrary`, `ImageOpsLibrary`, and `AssetForgeLibrary`.

The distinction matters at boot: libraries register first because modules depend on them.

## AtlasMode

`AtlasMode` (`api/AtlasMode.ts`) is what a multi-mode module returns from `getModes()`:

- `id`, `name`, `description`, `icon` — metadata.
- `panelUI?: AtlasUIElement` — a floating overlay panel rendered above the canvas while the mode is active.
- `topBarUI?: AtlasUIElement` — declared as a mode-specific top-bar contribution, but no platform code reads it today. Module top-bar UI is mounted once at boot from `getTopBarUI()` (MapName, MapResize via `mountTopBarComponent`; Export, Save via `mountTopBarAction`).
- `onActivate(api, di)` — wires up the canvas tool via `api.setActiveTool(tool)` and/or initializes mode state.
- `onDeactivate(api, di)` — cleans up canvas tools and mode state.
- `subModes?: AtlasMode[]` — reserved for future nested navigation.

The Buildings module, for example, returns a single `default` mode ("Architectural Forge") whose `panelUI` is the `building-panel` functional component; that panel switches its sub-tools (walls, doors/windows, floor tiles, stairs) internally, so the mode's `onActivate` is a no-op.

## Selection-driven editing

When the user selects items in the canvas, `SelectionStateMachine` (`system_modules/editing/`) asks `ModuleResolutionService.findModuleForSelection` (`api/ModuleResolutionService.ts`), which iterates registered modules:

```
for module in modules:
  if module.canHandle?(SelectionContext):
    candidates.push({ module, priority: module.getSelectionPriority?() ?? 0 })
winner = candidates.maxBy(priority)   // ties → first registered; a throwing canHandle counts as false
session = winner.createEditorSession(ctx, api)  // returns { panel, canvasTool?, dispose }
```

Today exactly two modules implement the trio, both at priority 10: `BuildingsModule` (walls, structures, doors, windows, and floor tiles unless an object is also selected) and `ObjectsModule` (map objects and object paths); the Buildings-vs-Objects tie resolves by registration order. Priorities follow a convention: higher (10+) for specialized modules, default (0) for general handlers, negative for last-resort fallbacks. Modules don't need to know about each other — the dispatch is by capability + priority.

The returned `EditorSession`:

- `panel: AtlasUIElement` — the inspector panel rendered into the right-side dock through [[FunctionalComponent-and-Renderer]] → [[AtlasUIElementRenderer]].
- `canvasTool?: CanvasTool` — the active canvas tool for the session (e.g. a `VectorEditingTool` for wall vertices).
- `dispose()` — called when the selection changes or clears; mandatory cleanup hook.
- Optional: `requestClose()`, `onCloseRequested(cb)`, `setEditorToolHost(host)` (`api/EditorSession.ts`).

## ModuleRegistry

`ModuleRegistry` (`api/ModuleRegistry.ts`, impl `ModuleRegistryImpl.ts`) is the central index. `registerModule(m)`, `registerLibrary(lib)`, `getModule(id)`, `getAllModules()`, `getAllLibraries()`, `getModesForModule(id)`. Exposed through the optional `AtlasForgeAPI.getModuleRegistry?()`. Boot registers modules into it once; the router and the selection dispatcher both query it. Not everything booted is listed: `MapForgeModule` is DI-registered only, and I18n/UIStyle/Vector/Snap libraries run `register(api, di)` without `registerLibrary`.

## The system_modules directory

`apps/ui/src/atlasforge/system_modules/` ships these out of the box:

| Module | Role |
|---|---|
| `core-ui` | Library — provides `ChatUIComponent`, `TabComponent`, `GridViewComponent`, `ListViewComponent`, `BrushSettingsPanel`, plus the canvas-controls subpackage (CanvasButton, CanvasPanel, CanvasEditPanel, VectorEditingTool, VectorEditingSession). |
| `editing` | The selection service + `SelectionCanvasTool`. |
| `pens` | `PenLibrary` (line, curved-line, polygon, circle, ellipse, rectangle, freehand pen factories, plus the `multi-pen-tool` FC); `TerrainBrushPen` lives here too but is not registered by the library. |
| `wall` | Wall/door/window tools, editor sessions, merge/split — no module of its own; consumed by `buildings`. |
| `terrain`, `shadow`, `objects`, `levels` | One module per [[MapItem-Hierarchy]] kind. |
| `floor_tiles`, `stairs` | Tools and selectors only — no module; registered by `buildings`. |
| `asset_manager`, `asset_forge` | `AssetManagerModule` (catalog) and `AssetForgeLibrary` (per-asset workspace). |
| `map_forge` | `MapForgeModule` — the AI map-generation UX wired to [[MapForgeAgent]]. |
| `ai_assistant` | `AIAssistantTool` + `BuildingAgent` — no module; used by `buildings`. |
| `buildings` | `BuildingsModule` — composite editor hosting the wall, floor-tile, stairs and AI-assistant tools in one `building-panel`. |
| `home`, `loading`, `save`, `export`, `settings`, `map_name`, `map_resize` | Platform UX. |

Most directories are one `AtlasModule`; `core-ui`, `pens`, `asset_forge` are `AtlasLibrary`s, and `wall`, `floor_tiles`, `stairs`, `ai_assistant` are module-less tool packages pulled in by `buildings`.

## The boot flow

```
   (components/WorldCanvasMVVM.tsx)
1. App start → register libraries first (I18n, CoreUI, Pen, UIStyle, Vector, Snap, ImageOps, AssetForge)
2. Register modules; each module.registerComponents(api, di) populates DI, then registerModule(m)
3. ModuleRegistry now holds the manifest; top-bar UIs from getTopBarUI() are mounted
4. Router resolves /map/:mapId/modules/:moduleId[/:modeId] (home: /modules/home/...) → ModuleContext picks the mode
5. ModuleContext calls previous mode.onDeactivate, then mode.onActivate (wires canvas tool)
6. mode.panelUI renders via [[FunctionalComponent-and-Renderer]] → [[AtlasUIElementRenderer]] → React DOM
7. Selection events → priority dispatch → createEditorSession → inspector panel
```

The hard rule: modules and libraries never import each other directly. Every cross-module dependency goes through DI by string key, and every UI contribution comes back through [[AtlasUIElement]].
