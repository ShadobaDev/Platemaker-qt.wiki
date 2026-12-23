# Architecture

How the GUI code is organised, and the rules that keep it that way.

**Platemaker GUI** is a cross-platform Qt 6 desktop application for comic artists. It puts what
`libplatemaker` does behind a visual interface:

- workspaces (`.platemaker.json` files) and the projects (chapters) in them;
- source pages as scrollable tile grids;
- the strip pipeline, with live progress;
- canvas profiles and margin-overlay templates; output profiles (format, slice size, JPEG options);
- the pipeline's two **optional** steps, authored on a continuous strip of the chapter: a project-wide
  colour grade, and text, balloons and artwork ([[strip editor|Development-Strip-Editor]]).

## Separation of concerns

The GUI is a thin shell. All domain logic — the pipeline, the data models, serialisation,
profile matching — lives in `libplatemaker`.

```
Qt GUI  (this repository)
  ├── views, widgets, dialogs      all QWidget-derived
  ├── background workers           render worker, thumbnail loading
  └── no domain logic

libplatemaker  (shared library)
  ├── WorkspaceSerializer, CanvasProfileMatcher
  ├── Scaler, ScaledStrip, Slicer, MarginCropper, TemplateGenerator
  └── ThumbnailCache, ImageIO, CancellationToken
```

<!-- TODO: state the rule as a rule — new domain behaviour goes in the library, not in a widget. Explain the payoff: the CLI and the GUI stay in agreement. -->

## The main window

<!-- TODO: MainWindow is split across files by concern rather than being one large class -->

| File | Holds |
|---|---|
| `mainwindow/mainwindow.cpp` | Construction, menu wiring, shortcuts |
| `mainwindow/workspace.cpp` | Open, save, close, recent files |
| `mainwindow/projects.cpp` | Creating, renaming, removing projects |
| `mainwindow/render.cpp` | Starting, monitoring and cancelling renders; the render gate |
| `mainwindow/renderbatch.cpp` | *Refresh all projects* (F6): one chapter after another |
| `mainwindow/profiles.cpp` | Canvas and output profile actions |
| `mainwindow/templates.cpp` | Template generation actions |
| `mainwindow/advisories.cpp` | The conditions this window observes, and the status bar that reports them |
| `mainwindow/fonts.cpp` | *Tools → Fonts…*: the workspace's own fonts and the ones its lettering misses |
| `mainwindow/package.cpp` | *File → Export package… / Open package…* |
| `mainwindow/about.cpp` | Version, authors and the manual, in one dialog |

## Widgets

Each folder under `widgets/` holds one widget or dialog, with its `.hpp`, `.cpp` and `.ui`
together. The names say what they are; `project/` is the only one large enough to be split, into
`input.cpp` and `output.cpp` for its two tabs.

<!-- TODO: this section deliberately does not enumerate every widget. A file-by-file catalogue
     is the first thing to rot, and the folder listing already answers the question. Add
     specifics only where a widget's role is genuinely non-obvious from its name. -->

## Application state

There is exactly **one** `Workspace`, held by `MainWindow`. Widgets do not keep copies — they
read it live.

`Project` therefore stores a **project index**, not a reference or pointer to a `ProjectItem`.
That is deliberate: the workspace holds projects in a vector, so removing a lower-indexed project
shifts everything after it and would leave any stored reference dangling. An index can be
corrected instead, which is what `setProjectIndex()` exists for.

The corollary is that no widget may cache workspace data across an operation that could
reallocate the vector.

Every workspace-level change, and every undo or redo of one, ends in one signal,
`MainWindow::workspaceChanged`, which every view derived from the workspace listens to: the
project docks, the strip editors and the advisories. There is no second path to keep in step;
[Development-Main-Window](Development-Main-Window), *Keeping open views in sync*, has the details.

**The window's layout is not workspace data.** The workspace file holds the comic only. Which project
docks and strip editors were open, each project's page in front, each open strip's zoom, and
`QMainWindow::saveState()`, are kept in QSettings on this
computer, per workspace file, under `workspaceLayouts/<SHA-1 of the case-folded absolute path>`, for
the recent workspaces only (`rememberWorkspaceLayout()` / `restoreWorkspaceLayout()`, in
`mainwindow/workspace.cpp`). The main window's own geometry is one app-wide key, `windowGeometry`.

## Dirty tracking

Anything that changes workspace data marks the workspace modified, which surfaces as a `*` after
the filename in the title bar and is cleared by saving.

Widgets do not set that flag directly — `Project` emits `projectModified()` and `MainWindow` owns
the consequence. Any new code path that mutates workspace data has to emit it too, or the change
will be silently lost on exit.

## Background threads

| Operation | Mechanism | Notes |
|---|---|---|
| Render | `RenderWorker` on its own thread | Owns **copies** of its inputs; never touches the live workspace |
| Thumbnails | Per-tile background load | `ThumbnailCache` is thread-safe |
| File checks | `QtConcurrent::mapped` over `ProjectEditor::checkOnDisk()`, every file at once | The threads get copied paths and return results; `applyDiskChecks()` applies them on the GUI thread and ignores any the project has moved on from. A project's window checks its files when it opens; a render checks them before it decides what to render |
| Cancellation | `CancellationToken` | Atomic; checked between slices, so cancelling is cooperative rather than immediate |

Two rules hold the threading model together:

- **A worker never touches a widget.** Everything crosses back to the GUI thread as a queued
  signal.
- **A worker never touches the live workspace.** `RenderWorker` is constructed with copies of
  everything it needs — inputs, profiles, output directory — so a render cannot race against the
  user editing the project underneath it. Its result is read back on the main thread when it
  finishes.

## Signals and slots

Slots that respond to a control are named for the event: `onAddFiles()`, `onSaveClicked()`,
`onOutputProfileChanged()`. Signals are named for what happened, in the past tense:
`projectModified()`, `sliceSaved()`, `renderToggleRequested()`.

Connections use the pointer-to-member form (`&Class::signal`), never the string-based `SIGNAL`/
`SLOT` macros, so that a mismatch is a compile error rather than a silent runtime no-op.

## Cross-platform notes

- Tested on Windows 10/11 (MSVC + MSYS2 MinGW) and Linux (Ubuntu 24.04 and 26.04, Debian 13).
- `platemaker.dll` and the libvips runtime DLLs are copied next to the executable by the CMake
  post-build step — no manual PATH setup needed.
- Linux: the installed binary carries an RPATH (`$ORIGIN`, `$ORIGIN/../lib`), which
  `qt_standard_project_setup()` adds; no `LD_LIBRARY_PATH` needed after install. It is a `DT_RPATH`, not the
  linker's default `DT_RUNPATH`: only that one is searched for the libraries of the bundled libraries too.
- macOS: not tested yet.

---

## UI style

- **The application is dark, whatever the OS is set to.** `AppTheme` (`app/apptheme/`) forces the dark colour scheme
  (`QStyleHints::setColorScheme`). Windows 11 keeps its native `windows11` style, which renders dark
  from that scheme; Windows 10 and Linux get **Fusion** with an explicit dark palette: Windows 10's native
  style has no dark theme and leaves controls, popups and menus light, and on Linux the scheme works only on
  some desktops. macOS keeps its default style with the scheme alone (not checked).
  `PM_FORCE_FUSION` (an environment variable) previews the Fusion path on Windows 11.
- **One application stylesheet**, `app/style.qss`, loaded at start over either style: titles — a group
  box's, an inspector section's, and a label with the property `heading` (a project tile's name, the inspector's subject, a
  workflow step) — are Alegreya Sans SC bold, a small-caps font bundled as a resource so it reads the same
  everywhere (a nested group's a size smaller; its OFL licence ships in `credits/` and the About dialog
  lists it);
  buttons have a soft fill, and the default one — or one marked `primary` (the screen's
  main action, *Render*) — wears the accent; the inspector's open sections have an accent mark. Its
  colours are palette roles or tints of white.
- **A group box's frame** is drawn by the application's proxy style (`AppStyle`,
  `PE_FrameGroupBox`): a thin rounded box broken by the title, fainter for a group inside another, drawn half a
  pixel inside its rect so a fractional scale cannot clip a side away. A stylesheet could only fake the break
  with a patch of background behind the title.
- **Two accents, both from the system's** (Windows' own accent colour, on the Fusion path too; on Linux the desktop's,
  asked of its settings portal, `org.freedesktop.portal.Settings`, since Qt does not read it):
  - *Accent* is that colour unchanged. It only breaks the grey and draws a light eye: a workflow step's frame,
    the inspector's open-section mark, a selected or edited script text-box, a dock's attention flash, a dock
    separator or a canvas-menu button under the pointer.
  - *Highlight* is it made to read, judged by WCAG luminance against the window: a dark accent is lifted until a
    fill of it stands out (3:1), a glaring one dimmed, its hue kept. The text on it (HighlightedText) is white
    while white reads there (4.5:1), black otherwise. It pulls the eye and contrasts: the primary and default
    button, a selected row, a page tile's frame, the strip editor's selection chrome and previews.
  Only the profile lists select in a fixed calm blue instead.
- **A widget's own stylesheet only adds** what is its alone (a danger button, a preview's backdrop); it repeats
  nothing of the application's, and takes its colours from the palette as well.
- Dialog buttons: standard `QDialogButtonBox` with Ok / Cancel.
- Destructive actions (delete profile, remove project): require a `QMessageBox::question` confirmation.
- Errors from libplatemaker (pipeline, serialiser): shown as `QMessageBox::critical`.
- Progress: `QProgressBar` in the Action dock, 0–100 (percent of output slices written).

## Interaction rules

- **What you see is what you act on.** A tool picks, paints or selects the object drawn under the
  pointer, as drawn — a colour picker reads the balloon and text too, not only the page beneath.
- **The cursor announces the action.** It follows the tool and what is under the pointer now, not what
  was last clicked.
- **Every edit can be undone**, through the project's one undo history.
- **A scroll stays on what it started on.** `WheelGuard`, installed on the application, treats wheel events less
  than 400 ms apart (or a touchpad's phases) as one gesture. Begun on a combo box, spin box or slider, it changes
  that value; begun anywhere else, a control that comes under the pointer is passed over, the scroll area around
  it scrolls, and the keyboard focus the control took (Qt gives it before any filter runs) goes back.
- **Nothing blocks the UI thread**: work that takes time runs on a worker and reports back by signal
  (see *Background threads*).
- When a behaviour is a matter of taste, compare with GIMP, Paint and the editors artists already use.

---

**See also:** [[Building|Development-Building]] · [[Contributing|Development-Contributing]] · [[Concepts|Manual-Concepts]]
