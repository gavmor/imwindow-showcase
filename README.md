# imwindow-showcase

Interactive dockable workspace demo built on [`gavmor/cljn-cosmo`](https://github.com/gavmor/cljn-cosmo) (Kit `0.5.6`, opt-in `:ui/imwindow` capability) and the forked [`gavmor/ImWindow`](https://github.com/gavmor/ImWindow) (upstream: [`thennequin/ImWindow`](https://github.com/thennequin/ImWindow)) over Dear ImGui 1.91.5.

Ships as single portable Cosmopolitan APE binaries for Linux, macOS, and Windows (`imwindow-showcase.com` GUI + `imwindow-showcase-cli.com` console CLI).

![Studio layout in Light Paper theme with Chrome-style shadowed tabs](docs/screenshots/studio-light-chrome.png)

## What It Demonstrates

- **Dockable / splittable / tabbed `ImwContainer` trees**: drag any tab onto another pane's edge to split, drop onto another tab bar to group, drag split dividers to resize, middle-click or right-click tabs for ImWindow's `Dock to` and `Close` menus.
- **4 declarative layout presets** (validated by `kit.imwindow-logic/validate-layout-spec`):
  - **Studio** — Outliner left, tabbed Overview / Tab & Style Editor / Interactive Canvas center, Inspector right, Event Console / Layout Metrics bottom.
  - **IDE Split** — Left Outliner, center Style Editor & Overview, bottom Console, right Inspector.
  - **Focus Dual** — 55/45 split of Interactive Canvas and live Tab & Style Editor.
  - **4-Pane Mosaic** — 2×2 quad split showing Overview, Tab & Style Editor, Event Console, and Inspector simultaneously.
- **Live `ImWindow::Config` Tab & Style Editor**: switch between **Default** (bezier-sloped), **Chrome** (sloped with drop shadows), and **Square** tab geometries, toggle tab borders/shadows/split draggers, switch tab color modes (`Title`, `Background`, `Custom`), and adjust curve, shadow, separator, and drag-margin sliders in real time.
- **Full ImWindow workspace chrome**:
  - `ImwMenu` bar (`File`, `View`, `Layouts`, `Theme`)
  - Top horizontal `ImwToolBar` (layout presets, tab presets, `+ New Note`, theme cycle)
  - Left vertical `ImwToolBar` (quick panel jump & dynamic tab launcher)
  - 3-column `ImwStatusBar` (layout & open panel count, tab/theme/dragger state, latest event & uptime)
- **Dynamic closable tabs (`+ New Note`)** and a docked **Interactive Canvas** demonstrating Kit 0.5.5 pointer drawing + color picker inside a resizable `ImwWindow`.

| Focus Dual (Warm Slate + Chrome tabs + Canvas) | 4-Pane Mosaic (Dark Obsidian + Square tabs) |
|---|---|
| ![Focus Dual in Warm Slate](docs/screenshots/focus-slate-canvas.png) | ![4-Pane Mosaic in Dark Obsidian](docs/screenshots/mosaic-dark-square.png) |

## Usage

- **GUI**: `./target/imwindow-showcase.com` (supports `KIT_WINDOW_W`/`KIT_WINDOW_H`, `--null-backend`, and `--test-driver` for headless `kit.test-driver` automation).
- **CLI**:
  - `./target/imwindow-showcase-cli.com list` — list all layout presets and built-in panels
  - `./target/imwindow-showcase-cli.com inspect <preset>` — inspect a layout preset's dock tree (`studio`, `ide`, `focus`, `mosaic`)
  - `./target/imwindow-showcase-cli.com checks` — validate all layout specs and pure state transitions

## Upstream Fork Updates (`gavmor/ImWindow`)

To run `thennequin/ImWindow` cleanly inside `cljn-cosmo`'s cross-platform Sokol / Dear ImGui 1.91.5 host and headless test driver, [`gavmor/ImWindow`](https://github.com/gavmor/ImWindow) was forked and updated with:

1. Dear ImGui 1.91+ compatibility (`ImGuiPlatformIO` clipboard/IME callbacks, `ImGuiWindow::MenuBarHeight` field, `ImGui::Shortcut` `ImGuiInputFlags` argument).
2. Opt-in `IMW_USE_LAYOUT_SERIALIZATION` (`JsonStthm.h`) in `ImwConfig.h` so core builds with zero external JSON dependencies under `-fno-rtti -fno-exceptions`.
3. External-context single-window hosting (`ImwWindowManager::Init(bool bUseExternalContext = false)`) so `ImWindow` runs inside an existing ImGui context/frame (`sokol_imgui` or null backend).
4. Single-window bug fixes: rendering when no custom titlebar/menus are active, delegating `CENTER` docks on split root containers to `DockToBest`, null-guarding `m_pDragPlatformWindow` in `RegenFontTexture`, guarding top-toolbar separator and empty-container tab width division, and exposing tab titles before `###` in `ImwContainer::Tab` for Dear ImGui test engine hooks.
