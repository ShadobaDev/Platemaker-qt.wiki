# Main window — the application shell

The main window, the project view, the image tile, the profile dialogs, the application state,
thumbnails and threads.

## The shell — `MainWindow`

Dock-based host window. Holds:

| Area | Widget | Purpose |
|---|---|---|
| Workspace panel | Left dock | A grid of `ProjectTile`s (`widgets/projecttile/`), one per project, each an item widget of the project list; `refreshProjectTiles()` re-reads their facts after every project edit, workspace edit and render |
| Project docks | `QDockWidget` per open project | Each holds a `Project` widget, tabbed with the workspace panel (opened via `openProjectDock()`); the project's strip and script are pages of it |
| Action dock | Right column | Pipeline log, project status, progress bar, *Stop* |
| Menu bar | File / Edit / View / Profiles / Tools / Render / Help | All application actions (below) |
| Status bar | — | Advisories ([[Advisories|Development-Advisories]]) and short notices |

The window title names the workspace file, with an asterisk while it has unsaved changes.

One `MainWindow` instance = one open workspace.  Switching workspace closes the
current one (with save prompt) and re-opens with the new file.

**The menu bar follows the standard categories** (Microsoft's menu guidelines: File, Edit and View on the
left, Tools and Help on the right, single-word names, flyouts one level deep):

```
File    New workspace… · Open workspace… · Open recent ▸ │ Save · Save as… │ Open package… ·
        Export package… │
        Reveal in Explorer │
        Close workspace · Exit
Edit    Undo · Redo
View    Workspace panel · Action panel
Profiles  New canvas profile… · New output profile… · Manage profiles… │
          Import canvas profiles ▸ · Export canvas profiles ▸ · Import output profiles ▸ ·
          Export output profiles ▸ │ Templates… · Open templates folder
Tools   Import bubble presets… · Export bubble presets… │ Fonts…
Render  Render current project (F5) · Refresh all projects (F6) │ Stop (Esc)
Help    Help │ Authors · Version
```

Templates sit under Profiles because a template *is* a canvas profile's file. *Manage profiles…* opens one
window, `MainWindow::manageProfiles()`, whose Canvas and Output tabs are the two managers, each
`embed()`ded (no frame or Close of its own; Esc closes the window). *Exit* goes through
`close()`, so it asks about unsaved changes as the title bar does.

**One `PresetStore` for the application.** `MainWindow` owns the bubble presets and hands the same store
to every strip editor (`StripEdit::Editor(PresetStore&, …)`), so a preset saved, deleted or imported in
one is offered in all at once — every picker follows the store's `changed()`. Presets follow the artist,
not the chapter: they live in the application's settings, and opening or closing a workspace does not
touch them. Importing and exporting a pack moves a file, so it is in *Tools*, not in the editor's panel,
whose `⋯` holds only *Delete preset*.

Every dock — Workspace, project **and Action** — wears the same **custom title bar**, the
reusable `DockTitleBar` widget (`widgets/docktitlebar/`), installed via
`MainWindow::installDockTitleBar()` (`setTitleBarWidget`): a live title label plus **minimise**,
**maximise** and **close** buttons styled after the native window controls. `DockTitleBar` handles
**maximise ⇄ restore** (fill the screen) itself — identical for every dock — and leaves the
dock-specific actions to the owner via signals: **minimise** toggles dock ⇄ detach (docking tabs it
beside the Workspace, except the Workspace anchor and the Right-only Action column, which just re-dock),
**close** routes to `closeDock()` (Workspace / Action close — reopened via the *Show … panel* menu
items; a project dock hides, reopened from the project list). **Only a floating dock wears the bar**: docked,
`installDockTitleBar()` swaps in an empty title widget, so no dock repeats the window's own buttons and
its tab names it. Tabs sit on top (`setTabPosition(…, North)`); a docked dock is detached by
double-clicking its tab. The Action dock is the exception and always keeps the bar, which holds its
collapse button; its fixed-width grip content sits underneath. See
[[the strip editor's shell|Development-Strip-Editor-Shell]] for the shared dock tab-bar handling.

## The project view — `Project`

A dock widget, tabbed alongside the workspace panel (one dock per open project). Its pages are a `QTabWidget`
(`Project::pages()`) whose tab bar is hidden while the dock is docked: the menu bar's corner holds a `PageSwitcher`
(`widgets/pageswitcher/`), the five pages (the project's own: Storyboard, Pages, Workflow, then Strip and Script, opened or not: a click on one
not opened yet opens it as `openStripEditorDock()` / `openScriptEditorDock()` do) as one segmented switch, kept clear
of the collapsed Action column (`collapsedActionWidth()`), bound by `MainWindow::refreshPageSwitcher()` to the docked
project dock in front (its tab group's current tab, from `dockForTabBarTab()`: a dock behind its group's front
tab still reports itself visible) (on a dock's visibility or float change, or `Project::pagesChanged()`, after the
event loop settles). Floating, the dock shows its own tab bar again (`Project::setPageTabsShown()`). Represents one
`ProjectItem` — created lazily by `MainWindow::openProjectDock()`, holding a `Workspace&` reference.

- The **Storyboard** page is a `StoryboardPage` (`widgets/storyboard/`) that `MainWindow::addStoryboardPage()` makes and gives the script
  (`refreshStoryboard()`) whenever it changes and the page is in front: `storyboard.*` (pure, `test_storyboard.cpp`) lays the script's
  panels out and edits their frames, kept in `Script::Text::meta`; `StoryboardStrip` draws and drags them; beside it a
  script editor of its own. `cutting.*` (pure, `Cutting.*` in the same test) deals the panels to pages: the cheapest pages by how far each is from the
  wanted height, how much its gaps change and what a new size costs; a cut is `Script::k_cut` on its page-box. `StoryboardColumn`, on the left, holds the forms and the list of pages and says what a cut would give; the page drawn on (`Storyboard::Shape`) is kept in the script's root.
  `pagefiles.*` (`PageFiles.*` in the same test) names the pages' PSD files, tells what changed since one was made (`made-from.json` beside them holds what each shows) and draws the guide with `PanelPainter`, as the strip does;
  `MainWindow::makePageFiles()` (`mainwindow/pagetemplates.cpp`) makes them with the library's `TemplateOptions::layers` on a worker (`behindProgress()`), then adds the canvas profiles and notes each file on its page-box (`Script::k_template`).
  Its edits go through `editShownScript()`, as the Script page's.
- Scrollable grid of `ImageTile` widgets, one per `InputFile` in the project.
- Tiles are ordered by `InputFile::order`, which is also the sequence the render builds the strip in
  (`ProjectItem::inputsInOrder()`).
- Drag-and-drop and the ▲/▼ buttons reorder through `Infrastructure::ProjectEditor`
  (`setInputOrder` / `moveInput`), which rewrites only the `order` field — the stored input vector is
  never physically moved. A reorder marks the affected outputs out of sync via the lib's
  input-composition staleness axis (derived when asked for, by `ProjectItem::detectStaleness()`), and marks the workspace dirty.
- A toolbar row above the grid shows: project name, input directory, link/unlink
  canvas profile button, output profile selector.
- A **Workflow** tab renders the pipeline as a read-only map of `StageCard`s
  (`widgets/stagecard/`), built from the live `ProjectItem`: Inputs → Margin crop → **Colour
  correction** → Resize → Slice → **Text & bubbles** → Output. The two optional stages draw greyed with
  a dashed border until active, and carry their actions on the right: a green **+** on hover where a
  step can be activated in place, *Edit* (or a double-click) to open the strip editor
  ([[shell|Development-Strip-Editor-Shell]]) on the step's tool — Grade with the strip selected, or
  Bubble — and **−** to clear it. It is an
  honest map of a **fixed, non-reorderable** pipeline — deliberately not a node graph, because the
  library's steps are typed and ordered by design, and a draggable canvas would imply a freedom that
  does not exist.

## The image tile — `ImageTile`

Single card in the project grid.  Shows:

- Thumbnail (loaded asynchronously via `ThumbnailCache` + `QtConcurrent`)
- Filename
- Processing status badge with a colour-coded left border, keyed on `FileStatus` plus, for a Processed
  input, whether a canvas profile was applied:
  Pending (grey) / Processed / Done (green) / Modified (orange) / Missing (red) /
  Desynchronized "Out of sync" (amber) / **Skipped (violet)** — the render did not include this page
  (missing / load error) / **Unverified (rose)** — `FileStatus::Error`, rendered but its hash could not
  be checked / **"Processed (no canvas profile)" (cyan)** — the page was rendered
  implicitly, without a matching canvas profile (no margins). The cyan state is not a `FileStatus`: it
  is derived from `InputFile::canvasProfileId` being empty on a Processed input, so it persists across
  reopen

`ImageTile::setStatus(FileStatus, bool renderedWithoutProfile)` repaints only the badge + border (no
thumbnail reload), so the tile can be updated live during a render (see *Run Pipeline* in [[Workflows|Development-Workflows]]) without re-running the
async thumbnail load. The `renderedWithoutProfile` flag drives the cyan "Processed (no canvas profile)"
state.

## Profile dialogs

| Dialog | Library type | Trigger |
|---|---|---|
| `CanvasProfileDialog` | `CanvasProfile` | Add / Edit in ManageCanvasProfilesDialog |
| `OutputProfileDialog` | `OutputProfile` | Add / Edit in ManageOutputProfilesDialog |
| `ManageCanvasProfilesDialog` | `Workspace::canvasProfiles()` | *Profiles → Manage profiles…*, Canvas tab |
| `ManageOutputProfilesDialog` | `Workspace::outputProfiles()` | *Profiles → Manage profiles…*, Output tab |

`ManageCanvasProfilesDialog` also emits `generateTemplatesRequested(CanvasProfile)` when the user asks
for the selected profile's template PNG.

The dialogs edit **copies**; the workspace is mutated only on accept, and only through the lib's
`Infrastructure::WorkspaceEditor` (the palettes are private in the model — see the library's [Canvas Profiles](https://github.com/ShadobaDev/PlateMaker/wiki/Canvas-Profiles) page). The
GUI does not mint ids, deduplicate, preserve `templateInfo`, or strip presets itself; the editor does.

## Application state

All persistent state is stored in `Platemaker::Models::Workspace` — the GUI
never has its own parallel data model.  `MainWindow` owns the single live `m_workspace` (the whole
model is loaded at open); each `Project` widget holds a **reference** to it and is a live view over
`m_workspace.projectItems[m_projectIndex]`, not a copy.  Project widgets are created lazily, one per
open dock.

```
MainWindow
  └── m_workspace : Workspace          // loaded from .platemaker.json; the source of truth
  └── m_workspacePath : QString        // current file path
  └── m_dirty : bool                   // unsaved changes
  └── m_overlayCompositions : CompositionStore   // parsed cache of the overlays' content, as compositions

Project (one per open project dock)
  └── m_workspace : Workspace&         // reference to MainWindow's workspace
  └── m_projectIndex : int             // index into m_workspace.projectItems
  └── m_compositions : Composition::Map         // this project's slice of the store
  └── m_workspacePath : QString        // overlays/ lives beside this file
```

**Bubble compositions are a cache of the overlays' content.** What a bubble *says* — shape, text, font,
colours — is saved in the workspace file with the overlay it belongs to (`StripOverlay::content`, a JSON
object the library stores and never reads), written from its composition by `Project::storeContents()` at every
commit. `MainWindow::m_overlayCompositions` holds the *parsed* form (`Composition`), keyed by project uid then overlay uid, so a
`populate()` does not re-parse the whole chapter; it is filled by `Svg::readOverlays()` when a workspace opens,
from the content, or, for an overlay saved before it carried one, from its file once. The bubble's SVG is
derived from the content, written again whenever it changes.

The assets live in an `overlays/` folder beside the workspace file, which follows the storage split the
rest of the app runs on (the library is a complete, OS-path-agnostic tool; the GUI decides where things
live), so a folder holding the workspace and its `overlays/` copies as one — a folder holds one
workspace ([[Workspace folder ownership|Development-Workspace-Ownership]]). Deliberately **not** in
`.platemaker-cache/`, which is regenerable and safe to delete. Each `Project` holds its own slice and
pushes changes back via `Project::compositionsChanged`.

**Undo covers both halves.** A lettering step records `OverlayState` — the project's `stripOverlays`, the
`overlayGroups` they are gathered in, *and* these authoring compositions, together — so undoing a text edit restores what a bubble said and not merely
where it sat. Without it the composition would come back pointing at the *new* file, and the strip would show
text the render does not bake. A project step (the Project scope) is the other kind and leaves both alone;
see [[History and undo|Development-Strip-Editor-History]].

**Mutation goes through the library.** The workspace's profile palettes and the projects' profile-link
fields are private in the model; the GUI edits them only through `Infrastructure::WorkspaceEditor`
(`replaceCanvasProfiles` / `replaceOutputProfiles`, `addCanvasProfileToProject` / `removeCanvasProfileFromProject`,
`setProjectOutputProfile`, `setCanvasProfileTemplates`).  It reads through the const accessors
(`canvasProfiles()`, `outputProfileId()`, …).

**Keeping open views in sync.** Every workspace-level change ends in one signal,
`MainWindow::workspaceChanged`, wherever it was made (a menu dialog or a project dock) and on every
undo or redo of one. It is emitted where the change lands: `commitWorkspaceEdit()`, the handler of a
dock's `Project::workspaceEdited`, and `applyWorkspaceSnapshot()`. Every view derived from the workspace
listens to it once:
- each open dock's `Project::refreshProfileViews()`, connected in `openProjectDock()`;
- every strip editor, through `refreshStripEditor()`, because its layout uses the canvas margins and
  the output width and slice height;
- the advisories.

So a profile edit made anywhere reaches all of them at once, without a manual refresh.

**Dirty tracking rules:**
- Any profile edit → `m_dirty = true` → asterisk in title bar
- Any image tile reorder → `ProjectEditor::setInputOrder`/`moveInput` (rewrites `order`) + `m_dirty = true`
- Successful pipeline run → `m_dirty = true` (hashes updated)
- File → Save → `WorkspaceSerializer::save()` → `m_dirty = false`

## Thumbnail loading

- Thumbnails are **never** loaded on the main thread.
- Each `ImageTile` requests its thumbnail via `QtConcurrent::run()` as soon as it is given its file
  (`setFileInfo()`).
- `ThumbnailCache::getOrGenerate(filePath)` is the only call made in the worker.
- A `QFutureWatcher` brings the result back to the GUI thread, where the tile sets its pixmap.
- A thumbnail that fails leaves the tile without one; the tile remains interactive.
- **During a render, output thumbnails are pre-warmed by the library, not read from the output file.**
  The pipeline writes each slice's thumbnail into the same cache from the in-RAM slice before `sliceSaved`
  ([[Workflows|Development-Workflows]]), so the output tile's `getOrGenerate()` is a cache hit. File-reading generation (`getOrGenerate`
  opening the source) is therefore only for **input** tiles and **at-rest** output tiles (reopening a
  workspace) — never for an output while a render is writing it, which is what avoids the read/write race.
- **The strip editor ([[shell|Development-Strip-Editor-Shell]]) reuses the input tiles' thumbnails as
  low-res proxies** — an instant blurry fill drawn for each page while its full-resolution decode runs,
  so scrolling never shows a gap.

---

## Background threads

| Operation | Mechanism | Thread safety notes |
|---|---|---|
| Thumbnail loading | `QtConcurrent::run()` per tile | `ThumbnailCache` is thread-safe |
| Strip-editor page build | `QtConcurrent::run()` per page (proxy + sharp) | The sharp tier runs the library's page domain (`decodePageToRgba`); the proxy tier reads `ThumbnailCache`. Both are thread-safe; `QPixmap` is built on the GUI thread in the watcher, and a generation counter drops results from a superseded rebuild |
| Writing a bubble's file | GUI thread | `Svg::write()` on a settled edit, not per keystroke; a textured (Rough) bubble's preview is rasterised by the library (`rasterizeSvgRgba()`), cached by document — a bubble is a few hundred pixels, not worth a thread |
| Pipeline run | `RenderWorker` moved to its own `QThread` | `CancellationToken` is atomic |
| Package export / unpack | `QtConcurrent::run()` behind a `QProgressDialog` | Cancellable; nothing in the open workspace is touched |
| Template generation | GUI thread | One PNG per request, generated in `TemplatesDialog` |
| All UI updates | `QMetaObject::invokeMethod()` or signal/slot | Never touch widgets from worker |

---

**See also:** [[Architecture|Development-Architecture]] · [[Workflows|Development-Workflows]] · [[Main window (manual)|Manual-Main-Window]]
