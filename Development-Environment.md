# Development environment

Everything to install before the first build.

## Requirements

| Tool | Version | Notes |
|---|---|---|
| Qt | 6.8+ | Widgets module required |
| CMake | 3.21+ | Presets format v6 |
| MSVC 2022 or MinGW (MSYS2) | — | Windows |
| GCC / Clang | — | Linux |
| libplatemaker | 0.4.1+ | See [Building](Development-Building) |

> **Toolchains cannot be mixed.** C++ has no standard ABI, so a library built with MSVC is not
> usable from a MinGW-built GUI and vice versa. Whichever you choose, `libplatemaker` must be
> built with the same one. The GUI is developed against MinGW.

## Windows — MSVC

Install [Visual Studio 2022](https://visualstudio.microsoft.com/) with the **Desktop development
with C++** workload, which brings the compiler, CMake, Ninja and the Windows SDK.

Then install Qt through the Qt online installer, selecting the matching MSVC kit.

## Windows — MinGW via MSYS2

Install [MSYS2](https://www.msys2.org/), then from the **MinGW64** terminal install just the
toolchain:

```bash
pacman -S \
  mingw-w64-x86_64-gcc \
  mingw-w64-x86_64-ninja
```

Since libplatemaker 0.3.1 the MinGW build **fetches its own libvips** (the same pinned "web"
build the MSVC branch uses), so you no longer need the `mingw-w64-x86_64-libvips` package or a
`PKG_CONFIG_PATH` variable. The one requirement is the `PATH` entry:

| Setting | Value |
|---|---|
| `PATH` entry | `C:\msys64\mingw64\bin` |

That makes `gcc`, `g++` and `ninja` available in any terminal, not only inside an MSYS2 shell.

## Linux

Tested on Ubuntu 24.04 and 26.04. Ubuntu 24.04 is the oldest that works: libvips has to be 8.15 or newer.

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build pkg-config git libvips-dev \
    libgl1-mesa-dev libxkbcommon-dev libxkbcommon-x11-0 libxcb-cursor0
```

Qt comes from the Qt online installer, or from your distribution when it has 6.8 or newer (Ubuntu 24.04 has 6.4).

## Qt Creator

The GUI is developed and run from Qt Creator, which handles the Windows runtime DLL setup for
you. Open `CMakeLists.txt` as a project and select the kit matching your toolchain.

<!-- IMAGE: images/development-building/qt-creator-kit.png — the CMake tab with LIBPLATEMAKER_DIR set -->

Pointing the build at a local `libplatemaker` is the one piece of per-machine configuration —
see [[Building|Development-Building]].

## Debugger

Optional, but useful for crashes and hangs. Match the debugger to the toolchain, because the two
symbol formats are not interchangeable:

| Toolchain | Debugger | Install |
|---|---|---|
| MinGW (MSYS2) | GDB — reads DWARF | `pacman -S mingw-w64-x86_64-gdb` |
| Linux | GDB | `sudo apt install gdb` |
| MSVC | Visual Studio debugger — reads PDB | ships with VS |

To dump every thread's stack of an already-running process:

```bash
gdb -p <pid> -batch -ex "thread apply all bt"
```

---

**See also:** [[Building|Development-Building]] · [[Development|Development]] · [[Contributing|Development-Contributing]]
