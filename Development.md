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
| Qt | 6.5+ |
| CMake | 3.21+ |
| Compiler | MSVC 2022 or MinGW via MSYS2 (Windows), GCC/Clang (Linux) |
| libplatemaker | 0.2.1+ |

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

<!-- TODO: point at the specific PlateMaker docs — SPECIFICATION.md for the domain model, CHEATSHEET.md for build commands, CODING_STYLE.md for conventions shared by both repos -->

---

**See also:** [[About|About]] · [[Architecture|Development-Architecture]] · [[Contributing|Development-Contributing]]
