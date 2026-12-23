# Releasing

Cutting a release of the Platemaker GUI.

## Where the version lives

**`CMakeLists.txt` in the GUI project root** is the single source of truth. Everything else
derives from it: `PLATEMAKER_GUI_VERSION` that the About dialog reports, and `MyAppVersion` that
the installer script stamps into `Platemaker-<version>-Setup.exe`.

Bump it there and nowhere else.

## When to bump

The working habit is to bump the **patch** number immediately after a release, in the first
commit that follows it, so the version in the repository is always ahead of the last published
one rather than equal to it.

If a change is more than a fix — a contract change, or anything that alters what the application
does rather than how well it does it — bump the **minor** (or **major**) at the point the change
lands, rather than waiting for release time.

The reasoning behind a given bump is recorded in the library's `docs/TODO.md` under *Releases*,
which tracks both projects' numbers together.

## Versioning against the library

The GUI pins a minimum `libplatemaker` version, and since 1.1.0 that minimum is enforced at
**configure** time rather than surfacing later as compile errors.

The consequence for releasing: the **library must be published first**. The GUI's pinned version
also builds the FetchContent download URL, so until that library release exists on GitHub
Releases, anyone configuring without a local `LIBPLATEMAKER_DIR` gets a 404.

Order is therefore: tag and upload the library, then the GUI.

→ [[Building|Development-Building]]

## The changelog

`docs/CHANGELOG.md`, organised as **Added / Changed / Fixed**, lists what changed for someone using
the application between two **published** releases — written from the user's point of view, not
the commit's.

- One bullet per change. The title is often enough; add one or two sentences only when it is not.
- A fix may take up to three sentences — how it was, what changed, how it is now — when it needs them.
- Never list a fix for a bug that no published release had.
- One feature serving several scenarios is one bullet.
- No rationale and no options considered: those belong in this wiki.
- No class names, files, tests or refactors unless a user sees or must act on them.

## Publishing a release (automated)

Releasing is driven by a GitHub Actions workflow (`.github/workflows/release.yml`). **Pushing a
bare version tag** (`1.4.0` — no `v` prefix; that is the tag pattern `*.*.*`) builds and publishes
the release end to end:

1. On a Windows runner, builds the installer and the portable ZIP (Qt 6.12.0 MSVC 2022 + Inno Setup).
2. On an Ubuntu 24.04 runner, builds the program, runs its unit tests, makes the
   [[Linux packages|Development-Building]], and drives the installed `.deb` and the AppImage through
   `tests/mcp/check.py`.
3. Attaches a **build-provenance attestation** to each file.
4. When both have succeeded, publishes a **GitHub Release** with the files and their `SHA256SUMS.txt`.
5. Scans the Windows installer on **VirusTotal**.

Both builds take `libplatemaker` from its own GitHub Release.

Running the workflow manually (**workflow_dispatch**) does a validation build and uploads the
files as run artifacts, but publishes no Release — the publish/scan steps are tag-only.

> Pushing tags and running the workflow are repo-owner actions, so this is not something a
> contributor performs. It is documented here as the release mechanism.

Order still holds: the **library must be released first** (see *Versioning against the library*),
or the GUI build's `libplatemaker` download 404s.

### Building the installer locally

For a local build without the workflow:

```bash
cmake --build build/<kit-name> --target installer
```

Produces `Platemaker-<version>-Setup.exe` in `installer-output/`. It requires Inno Setup, and the
script (`Platemaker.iss`) bundles the executable, `platemaker.dll`, the libvips runtime, Qt and
its plugins — the installed application has no external dependencies.

Installer behaviour, for reference: installs to Program Files, requires administrator rights,
shows the GPL-3.0 licence for acceptance, offers an optional desktop shortcut, and closes a
running `Platemaker.exe` before replacing it.

## Signing

The installer is **not** code-signed, so Windows shows a SmartScreen warning on first run. This
is a deliberate deferral rather than an oversight: certificates cost money, and the intention is
that Platemaker pays for its own signature if it ever earns anything.

Documented for users in [[Installation|Manual-Installation]].

## Testing before release

There are no automated GUI tests, so this step is entirely manual.

<!-- TODO: turn this into a real checklist. Candidates, given what has actually broken before:
     install on a clean machine; open a workspace from the previous version; render a chapter
     with mixed page sizes; confirm Help → Version reports the expected GUI and library
     versions; check a project with a page that matches no canvas profile still reports its
     skipped pages. -->

## Afterwards

- Bump the patch version in `CMakeLists.txt`
- Update the version block on the wiki's [[Home]] page and the footer

---

**See also:** [[Building|Development-Building]] · [[Contributing|Development-Contributing]] · [[Development|Development]]
