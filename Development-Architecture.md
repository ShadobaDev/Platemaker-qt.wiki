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

## Widget catalogue

<!-- TODO: one line per folder under widgets/ — what it is and when it is shown -->

| Widget | Role |
|---|---|
| `project/` | The per-chapter view; split into `input.cpp` and `output.cpp` |
| `imagetile/` | One image card in the grid |
| `canvasprofiledialog/` | Add / edit a canvas profile |
| `managecanvasprofilesdialog/` | Workspace-wide canvas profile list |
| `outputprofiledialog/` | Add / edit an output profile |
| `manageoutputprofilesdialog/` | Workspace-wide output profile list |
| `outputformatoptionswidget/` | Format-specific encoding controls, shared between views |
| `templatesdialog/` | The template manager |
| `renderworker/` | Runs the pipeline off the main thread |
| `aboutdialog/` | Version and credits |

## Application state

<!-- TODO: there is one Workspace, held by MainWindow, and widgets read it live by index rather than keeping copies. Explain why Project holds an index and not a reference to a ProjectItem, and what setProjectIndex is for. -->

## Dirty tracking

<!-- TODO: what sets the modified flag, how it reaches the title bar, and what clears it -->

## Background threads

| Operation | Mechanism | Notes |
|---|---|---|
| Render | `RenderWorker` on its own thread | Owns copies of its inputs; never touches the live workspace |
| Thumbnails | Per-tile background load | `ThumbnailCache` is thread-safe |
| Cancellation | `CancellationToken` | Atomic; checked between slices |

<!-- TODO: state the rule — worker threads never touch widgets; everything crosses back via queued signals -->

## Signals and slots

<!-- TODO: naming conventions for signals and slots, and the rule about emitting projectModified whenever workspace data changes -->

---

**See also:** [[Building|Development-Building]] · [[Contributing|Development-Contributing]] · [[Concepts|Manual-Concepts]]
