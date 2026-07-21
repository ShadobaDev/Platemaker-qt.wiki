# Building

Configuring and building the Qt GUI, and pointing it at `libplatemaker`.

## Opening the project

<!-- TODO: open CMakeLists.txt in Qt Creator, pick the kit, configure -->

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

<!-- TODO: Projects → kit → CMake tab → Add → String; name LIBPLATEMAKER_DIR; value is the path to an installed dev package; Apply Configuration Changes, then build -->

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

<!-- TODO: a post-build step copies platemaker.dll and the libvips runtime next to the executable, so running from Qt Creator or the build tree needs no PATH setup -->

## Building the installer

<!-- TODO: the installer target and what it produces; requires Inno Setup -->

```bash
cmake --build build/<kit-name> --target installer
```

→ [[Releasing|Development-Releasing]]

## Keeping up with library API changes

<!-- TODO: when libplatemaker changes its public API — repoint LIBPLATEMAKER_DIR at the fresh dev package, Apply Configuration Changes, rebuild, and let the compiler surface the breaks -->

## Common build failures

<!-- TODO: table of symptom → cause → fix. Candidates: mixed MSVC/MinGW toolchains, stale LIBPLATEMAKER_DIR pointing at an old package, missing PKG_CONFIG_PATH, libvips not found. -->

| Symptom | Cause | Fix |
|---|---|---|
| <!-- TODO --> | | |

---

**See also:** [[Environment|Development-Environment]] · [[Architecture|Development-Architecture]] · [[Releasing|Development-Releasing]]
