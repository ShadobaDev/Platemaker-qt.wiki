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

---

**See also:** [[Building|Development-Building]] · [[Contributing|Development-Contributing]] · [[Concepts|Manual-Concepts]]
