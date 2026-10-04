# Architecture

How the GUI code is organised, and the rules that keep it that way.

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
| `mainwindow/render.cpp` | Starting, monitoring and cancelling renders |
| `mainwindow/profiles.cpp` | Canvas and output profile actions |
| `mainwindow/templates.cpp` | Template generation actions |

## Widgets

Each folder under `widgets/` holds one widget or dialog, with its `.h`, `.cpp` and `.ui`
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
| Cancellation | `CancellationToken` | Atomic; checked between slices, so cancelling is cooperative rather than immediate |

Two rules hold the threading model together:

- **A worker never touches a widget.** Everything crosses back to the GUI thread as a queued
  signal.
- **A worker never touches the live workspace.** `RenderWorker` is constructed with copies of
  everything it needs — inputs, profiles, output directory — so a render cannot race against the
  user editing the project underneath it. Its result is read back on the main thread when it
  finishes.

## Signals and slots

Slots that respond to a control are named for the event: `onAddFiles()`, `onRenderClicked()`,
`onOutputProfileChanged()`. Signals are named for what happened, in the past tense:
`projectModified()`, `sliceSaved()`, `renderToggleRequested()`.

Connections use the pointer-to-member form (`&Class::signal`), never the string-based `SIGNAL`/
`SLOT` macros, so that a mismatch is a compile error rather than a silent runtime no-op.

<!-- moved from docs/SPECIFICATION.md, lines 13-42 -->
## 1. Overview

**Platemaker GUI** is a cross-platform Qt 6 desktop application for comic artists.
It exposes all capabilities of `libplatemaker` through a visual interface:

- Managing workspaces (`.platemaker.json` files)
- Managing projects (chapters) within a workspace
- Visualising source image sets as scrollable tile grids
- Running the strip-processing pipeline with live progress
- Managing canvas profiles and generating margin-overlay templates
- Managing output profiles (format, slice size, JPEG options)
- Authoring the pipeline's two **optional** steps on a continuous strip of the chapter — a project-wide
  colour grade and text/bubble overlays ([[strip editor|Development-Strip-Editor]])

The application follows a strict separation of concerns:

```
Qt GUI layer  (this project)
  └── views / widgets / dialogs  — all Qt types, QWidget-derived
  └── background workers          — QtConcurrent::run() wrappers
  └── no domain logic             — domain lives in libplatemaker

libplatemaker  (shared library)
  └── WorkspaceSerializer, CanvasProfileMatcher, CanvasProfileMatcher
  └── Scaler, ScaledStrip, Slicer, MarginCropper, TemplateGenerator
  └── ThumbnailCache, ImageIO, CancellationToken
```

<!-- moved from docs/SPECIFICATION.md, lines 1434-1453 -->
## 7. Cross-Platform Notes

- Tested on Windows 10/11 (MSVC + MSYS2 MinGW) and Ubuntu 22.04.
- `libplatemaker.dll` and libvips runtime DLLs are copied next to the executable
  by the CMake post-build step — no manual PATH setup needed.
- Linux: RPATH embedded in the installed binary; no `LD_LIBRARY_PATH` needed after install.
- macOS: not tested yet.

---

## 8. UI Style Conventions

- **No custom QSS** unless strictly necessary — rely on the platform native style.
- Dialog buttons: standard `QDialogButtonBox` with Ok / Cancel.
- Destructive actions (delete profile, remove project): require a `QMessageBox::question` confirmation.
- Errors from libplatemaker (pipeline, serialiser): shown as `QMessageBox::critical`.
- Progress: `QProgressBar` in the bottom dock, range 0–100 (percent of output slices written).

---

**See also:** [[Building|Development-Building]] · [[Contributing|Development-Contributing]] · [[Concepts|Manual-Concepts]]
