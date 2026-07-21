# Development environment

Everything to install before the first build.

## Requirements

| Tool | Version | Notes |
|---|---|---|
| Qt | 6.5+ | Widgets module required |
| CMake | 3.21+ | Presets format v6 |
| MSVC 2022 or MinGW (MSYS2) | — | Windows |
| GCC / Clang | — | Linux |
| libplatemaker | 0.2.1+ | See [Building](Development-Building) |

## Windows — MSVC

<!-- TODO: Visual Studio 2022 with the "Desktop development with C++" workload; Qt installed via the Qt online installer with the matching MSVC kit -->

## Windows — MinGW via MSYS2

<!-- TODO: install MSYS2, then the toolchain packages -->

```bash
pacman -S \
  mingw-w64-x86_64-gcc \
  mingw-w64-x86_64-ninja \
  mingw-w64-x86_64-pkg-config \
  mingw-w64-x86_64-libvips
```

Two environment settings are required:

| Setting | Value |
|---|---|
| `PKG_CONFIG_PATH` | `C:\msys64\mingw64\lib\pkgconfig` |
| `PATH` entry | `C:\msys64\mingw64\bin` |

<!-- TODO: note that the GUI links against a MinGW-built libplatemaker, so mixing toolchains between the library and the GUI will fail at link time on name mangling -->

## Linux

<!-- TODO: tested on Ubuntu 22.04; apt packages for the toolchain and libvips; Qt from the online installer or distro packages -->

## Qt Creator

<!-- TODO: opening CMakeLists.txt as a project, selecting the kit, and where the build directory ends up -->

<!-- IMAGE: images/development-building/qt-creator-kit.png — the kit selection screen -->

> The GUI is developed and run from Qt Creator, which handles the runtime DLL setup on
> Windows. See [[Building|Development-Building]].

## Debugger

<!-- TODO: optional. GDB for MinGW and Linux builds; the Visual Studio debugger for MSVC. GDB cannot read PDB and the VS debugger cannot read DWARF, so match the debugger to the toolchain. -->

---

**See also:** [[Building|Development-Building]] · [[Development|Development]] · [[Contributing|Development-Contributing]]
