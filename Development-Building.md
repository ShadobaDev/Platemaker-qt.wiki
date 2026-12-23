# Building

Configuring and building the Qt GUI, and pointing it at `libplatemaker`.

## Opening the project

Open `CMakeLists.txt` in Qt Creator as a project, select the kit, and let it configure. That is
the supported path — the Windows runtime DLL handling below is wired into the build, so running
from Qt Creator needs no further setup.

Command line, if you prefer:

```bash
cmake -B build/<kit-name> -S .
cmake --build build/<kit-name>
```

## Obtaining libplatemaker

`CMakeLists.txt` resolves the library in three steps, in order:

1. **`LIBPLATEMAKER_DIR` cache variable** — an explicit local dev package, preferred during
   development
2. **`find_package`** — a system install, or anything on `CMAKE_PREFIX_PATH`
3. **Automatic download** — a pre-built package from GitHub Releases, pinned by
   `LIBPLATEMAKER_VERSION` in `CMakeLists.txt`

<!-- TODO: say when each path is the right one. Step 3 makes a clean checkout build with no setup, which is what a first-time contributor wants. -->

## Setting `LIBPLATEMAKER_DIR` in Qt Creator

1. **Projects** in the left sidebar → select your kit → the **CMake** tab
2. **Add → String**
3. Name `LIBPLATEMAKER_DIR`, value the path to an installed dev package, e.g.
   `D:/…/PlateMaker/install/mingw-release`
4. **Apply Configuration Changes**, then build

The value is cached in the build directory's `CMakeCache.txt` and survives reconfigures.

## Building the library from source

<!-- TODO: only needed when working on both repos at once — link to the PlateMaker README rather than duplicating the preset list -->

```powershell
# in the PlateMaker repository
cmake --preset mingw-release
cmake --build --preset mingw-release
cmake --install build/mingw-release
# → install/mingw-release/  ← use this path as LIBPLATEMAKER_DIR
```

## Windows runtime DLLs

A post-build step copies `platemaker.dll` and the whole libvips runtime next to the executable,
so running from Qt Creator works without any `PATH` setup. Nothing to configure.

Qt's own DLLs are not copied: Qt Creator puts Qt on the `PATH` of what it runs. Started any other
way (from Explorer, or by an AI assistant's MCP client), the build's `Platemaker.exe` needs
`windeployqt` run once in that build directory: see [[AI assistant (MCP)|Development-AI-Assistant]].

## Building the installer

```bash
cmake --build build/<kit-name> --target installer
```

Requires Inno Setup, and produces `Platemaker-<version>-Setup.exe` in `installer-output/`.

## Building the Linux packages

```bash
sudo apt install -y dpkg-dev squashfs-tools desktop-file-utils
python3 scripts/make_linux.py build/<release-build>
```

Makes the `.deb`, the AppImage and the `.tar.gz` in `installer-output/` from one Release build. Run it on
the oldest Ubuntu to be supported (24.04): the packages run there and on newer releases, not on older ones.
They differ in where the libraries other than Qt and `libplatemaker` come from:

| Package | libvips and what it needs | The rest |
|---|---|---|
| `.deb` | apt installs it | apt installs it |
| `.tar.gz` | bundled | the system's; `linux/install.sh` says what is missing |
| AppImage | bundled | the system's, but for what Qt needs on X11 and not every desktop has: bundled |

A library that the system's own libraries load must stay the system's (glib does not start with an older
`libmount` beside the program), and the two halves of `libxkbcommon` must come from one place. The lists are
at the top of the script. After changing them, try the packages on the newest release, not only on the one
they were built on.

→ [[Releasing|Development-Releasing]]

## Keeping up with library API changes

When `libplatemaker` changes its public API — new model fields, renamed methods — repoint
`LIBPLATEMAKER_DIR` at the freshly installed dev package, press **Apply Configuration Changes**,
and rebuild. The compiler surfaces every break at once, which is the intended workflow rather
than an inconvenience.

Since 1.1.0 the GUI enforces a **minimum** library version at configure time, so an out-of-date
package fails early with a clear message instead of a wall of compile errors. As of
libplatemaker 0.3.0 the pin is tighter still: while the library is pre-1.0 the config accepts
only the same `0.MINOR.*`, because a `0.x` minor bump is exactly where a breaking change lives —
so a GUI built against 0.3.0 rejects a 0.4.0 package rather than silently accepting it.

## Common build failures

| Symptom | Cause | Fix |
|---|---|---|
| `find_package` fails naming two compilers | Library package built with a different toolchain than the GUI (MSVC vs MinGW) — caught at configure time since 0.3.0 | Use the matching per-toolchain dev package the message points to |
| `gcc` / `ninja` not found | MSYS2 `bin` missing from `PATH` | See [Environment](Development-Environment) |
| Configure downloads a library you did not expect | `LIBPLATEMAKER_DIR` unset or wrong, so the FetchContent fallback ran | Set the cache variable and reconfigure |
| Compile errors after a library update | Stale `LIBPLATEMAKER_DIR` pointing at the old package | Repoint it, apply, rebuild |

<!-- TODO: add real symptoms as they come up; the table above is reasoned from the build
     configuration rather than collected from actual failures. -->

---

**See also:** [[Environment|Development-Environment]] · [[Architecture|Development-Architecture]] · [[Releasing|Development-Releasing]]
