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
├── app/                    main.cpp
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
| libplatemaker | 0.4.0+ |

Full setup: [[Environment|Development-Environment]].

## Pages in this section

| Page | Covers |
|---|---|
| [Environment](Development-Environment) | Toolchain install, Qt Creator kits |
| [Building](Development-Building) | Configuring, linking libplatemaker, running |
| [Architecture](Development-Architecture) | How the code is organised and why |
| [Releasing](Development-Releasing) | Versioning, installer, publishing a release |
| [Contributing](Development-Contributing) | Branching, style, pull requests |

## Where the library documentation lives

These pages cover the GUI. For the library itself, the
[PlateMaker](https://github.com/ShadobaDev/PlateMaker) repository has:

| Document | Covers |
|---|---|
| `docs/SPECIFICATION.md` | The domain model, the pipeline, profile matching and its error semantics |
| `docs/CHEATSHEET.md` | Copy-paste build commands for every preset |
| `docs/CODING_STYLE.md` | Naming, Doxygen format and file layout — shared by both projects |
| `docs/TODO.md` | Planned library work, including anything the GUI is waiting on |

## Status of this project

There is **no build/test CI** — nothing compiles or exercises your change on push — and the GUI
has **no automated tests**; verification is manual. The project is also not currently seeking
contributors — see [[Contributing|Development-Contributing]] before starting work you would like
merged.

---

**See also:** [[About|About]] · [[Architecture|Development-Architecture]] · [[Contributing|Development-Contributing]]
