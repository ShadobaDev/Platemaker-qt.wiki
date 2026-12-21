# Development

Building Platemaker from source and contributing to it.

> **Scope.** These pages cover the Qt GUI. `libplatemaker` appears only where the GUI needs
> it — for the library's own build instructions, data models and CLI, see the
> [PlateMaker](https://github.com/ShadobaDev/PlateMaker) repository.

## Repository layout

<!-- TODO: keep this in step with README.md rather than duplicating it in full -->

```
Platemaker/
├── CMakeLists.txt
├── Platemaker.iss          Inno Setup installer script
├── app/                    main.cpp, the look (AppTheme, Accent), the menu-bar style
├── mainwindow/             application shell, split by concern
├── widgets/                one folder per widget or dialog
├── icons/
└── docs/                   SPECIFICATION.md, CHANGELOG.md, TODO.md
```

## Prerequisites at a glance

|Module|Description|
|---|---|
| Qt | 6.8+ |
| CMake | 3.21+ |
| Compiler | MSVC 2022 or MinGW via MSYS2 (Windows), GCC/Clang (Linux) |
| libplatemaker | 0.7.0+ |

Full setup: [[Environment|Development-Environment]].

## Pages in this section

| Page | Covers |
|---|---|
| [Environment](Development-Environment) | Toolchain install, Qt Creator kits |
| [Building](Development-Building) | Configuring, linking libplatemaker, running |
| [Architecture](Development-Architecture) | How the code is organised and why |
| [Main window](Development-Main-Window) | The shell, the project view, application state, thumbnails, threads |
| [Workflows](Development-Workflows) | Open, create, render, cancel, templates, canvas profiles, step by step |
| [Releasing](Development-Releasing) | Versioning, installer, publishing a release |
| [Contributing](Development-Contributing) | Branching, style, pull requests |
| [Windows hardening](Development-Windows-Hardening) | The DLL search path, and what is deferred |
| [AI assistant (MCP)](Development-AI-Assistant) | The bridge, the local pipe, the tools, the control session, adding a tool |

## Strip editor and the tool framework

A separate group of pages specifies the strip editor's tool framework — how tools, objects and property
groups relate, and which panel is allowed to talk about which.

| Page | Covers |
|---|---|
| [Tool framework](Development-Strip-Editor) | Vocabulary, layers, the regions |
| [Code map](Development-Strip-Editor-Code-Map) | Which folder holds which region, what may include what |
| [Shell](Development-Strip-Editor-Shell) | The dock, rail, columns, cursor, colour pair, rendering, the grade |
| [Objects](Development-Strip-Editor-Objects) | Bubbles, tails, placement, presets, imported artwork |
| [Property groups](Development-Strip-Editor-Properties) | The structs, ownership, roles, the write contract, the tests |
| [Object state and tool options](Development-Strip-Editor-Panels) | What each panel contains, presets and their badge |
| [History and undo](Development-Strip-Editor-History) | One undo history per project, and how a step shows itself |
| [Advisories and badges](Development-Advisories) | Status-bar advisories, `widgets/badge/` — application-wide |
| [Inputs and anchoring](Development-Anchoring) | Replacing a page, unanchored objects, the render gate |

## Workspace folder ownership

| Page | Covers |
|---|---|
| [Workspace folder ownership](Development-Workspace-Ownership) | One workspace per folder, the lock and takeover, Save As collecting files, the sweep at open, missing-font healing, the workspace's own fonts, the export/open package |

## Where the library documentation lives

These pages cover the GUI. For the library itself, the
[PlateMaker](https://github.com/ShadobaDev/PlateMaker) repository has:

| Document | Covers |
|---|---|
| [its wiki](https://github.com/ShadobaDev/PlateMaker/wiki) | The domain model, the pipeline, profile matching and its error semantics |
| `docs/CHEATSHEET.md` | Copy-paste build commands for every preset |
| `docs/CODING_STYLE.md` | Naming, Doxygen format and file layout — shared by both projects |
| `docs/TODO.md` | Planned library work, including anything the GUI is waiting on |

## Keeping this wiki in sync

The Development pages (this one, the strip-editor series, Advisories, Anchoring, Workspace folder
ownership) are synced against the application's source, not against the public GUI release — they
describe unreleased work in progress. When you next need to bring them up to date, diff from the
commit named in the footer of every page (also below) rather than from the last tagged release.

**Last synced to Platemaker GUI commit [`1296c1c`](https://github.com/ShadobaDev/Platemaker-qt/commit/1296c1c4fd4448d421b034b4c2455199e7b1b730), 2026-10-01.**

## Status of this project

There is **no build/test CI** — nothing compiles or exercises your change on push. The GUI has a
small unit-test target covering the property model (`tests/gui-unit-tests/`, off by default — see
[[Property groups|Development-Strip-Editor-Properties]]); everything involving a window is verified
manually. The project is also not currently seeking
contributors, which is not a rule against contributions — see [[Contributing|Development-Contributing]]
before starting work you would like merged, and
[*Extending the strip editor*](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/SPECIFICATION.md#extending-the-strip-editor) before
extending the strip editor.

---

**See also:** [[About|About]] · [[Architecture|Development-Architecture]] · [[Contributing|Development-Contributing]]
