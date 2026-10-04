# Workspace folder ownership

How a workspace's folder is kept exclusive, safe to move or hand to someone else, and free of
files nobody references any more.

> **Status — built.** One workspace per folder, the two-part lock with takeover, *Save As*
> collecting a workspace's own files, the sweep at open, relative overlay paths, missing-font
> healing, the workspace's own `fonts/`, and the export/open package. Mostly in
> `widgets/workspacefolder/` and `mainwindow/workspace.cpp`; fonts in `mainwindow/fonts.cpp`, the
> package in `mainwindow/package.cpp` and the lib's `WorkspacePackager`.

## A folder holds one workspace

Everything a workspace writes for itself — `overlays/`, `templates/`, `.platemaker-cache/` — sits
beside its `.platemaker.json`. A second workspace file in the same folder would share all of that,
and anything that later tidies one workspace's unused files would delete the other's.

`workspacesInFolder()` counts `*.platemaker.json` files directly in a folder — not a profile
bundle, not the retired sidecar, not a subfolder. Two places enforce it:

- **New and Save As** (`MainWindow::askWorkspaceFile()`) refuse a folder that already holds a
  *different* workspace — including Save As into the same folder under another name — and offer to
  create a subfolder named after the file instead.
- **Open** (`MainWindow::resolveSharedFolder()`, the first thing `loadWorkspace()` does, before the
  currently open workspace is closed) refuses to open a folder holding **more than one**. It lists
  them — file name, last saved, projects, objects, so a synced drive's conflict copy can be told
  from the original — and asks which one to keep; the others go to the Recycle Bin. Cancelling
  changes nothing and leaves whatever was already open alone.

## The lock

A folder is written by one Platemaker at a time. `WorkspaceLock` is taken before anything loads or
moves — before the shared-folder check above, too, so a folder in use elsewhere is never tidied —
and released when the workspace closes or the application quits.

It is **two files**, because one cannot do both jobs:

| | What | Where | Answers |
|---|---|---|---|
| **Process lock** | a `QLockFile`, named by a hash of the folder | the application's local data (`locks/`), never synced | "is this open in another window on this machine?" |
| **Marker** | `.platemaker.lock` — host, pid, since | inside the workspace folder, visible | "is this open on another computer?", and — re-read before every write — "is it still mine?" |

A held `QLockFile` keeps its file open, and an open file can be neither written nor deleted by
anyone else — measured on a local disk and on a Google Drive letter alike. Putting the lock itself
in the workspace folder would therefore stop a synced drive from ever delivering a takeover: the
holder would keep reading its own, unchanged file. The marker is the file that actually travels
between computers; the `QLockFile` only ever answers "here, now".

| The marker says | Outcome | The dialog |
|---|---|---|
| nobody, or a dead process on this machine | `Acquired` | none |
| a live process on this machine | `OpenHere` | *"Already open in another Platemaker window."* → OK |
| another computer | `OpenElsewhere` | *"Open on \<host\> since \<time\>. Take it over?"* → **Take over** / Cancel |
| the folder cannot be marked (read-only media, full disk) | `Unavailable` | none — opens unguarded for the session |

`stillOurs()` is asked again **before every write to the folder** (saving, an overlay file, a
template, a render) and **whenever the application is activated**. Once the marker names someone
else, nothing more is written — `Project` asks through a write guard `MainWindow` hands it, and
refuses an overlay edit whole rather than applying it with no file to hold it — and the artist is
offered *Save As…* or *Close workspace*. A marker deleted by hand is written again rather than read
as a takeover. The CLI never takes the lock.

## Moving the folder is safe

An overlay's path is written twice: absolute, and relative to the workspace file when it lies
inside its folder (`WorkspaceSerializer`, lib 0.6.0). Loading prefers the relative path when it
resolves to a file that exists. The model the GUI works with holds absolute paths either way, so
nothing above the codec resolves anything — a folder moved, renamed, zipped and unzipped elsewhere
simply loads with every overlay found, because the relative form travelled with it.

## Save As collects the workspace's own files

Before a byte is written in the new location, `MainWindow::collectWorkspaceFiles()` copies in every
project's overlay files and every canvas profile's template, and points the model at the copies —
so the new workspace references only its own folder and the old one can be moved, zipped or
deleted without breaking it.

- `collectOverlayFiles()` (`widgets/workspacefolder/`) also carries **the picture behind a lettered
  picture** — named only by its record's `artwork`, beside the generated wrapper, so following
  `assetPath` alone would leave it behind.
- A name already taken by a *different* file in the target is never overwritten: an overlay's own
  file is copied under its content hash instead; a picture, whose name its record depends on, fails
  the Save As outright.
- **All or nothing.** Every file is copied before the model changes; a failure names the file and
  leaves the workspace exactly where it was.
- Open strip editors are re-fed afterwards — each keeps its own copy of the overlays, and its next
  edit would otherwise write the old paths straight back.
- Input pages are never copied; they are the artist's own files.
- **Undo follows.** A history step recorded before the Save As still names the old folder, so
  `Project::restoreOverlayState()` runs the same collect before restoring it — undo never points the
  workspace back at the old folder, nor writes into it through `rewriteOverlayAssets()`. A balloon
  whose file is missing is pointed at the new folder anyway and regenerated there from its record.

## Nothing is deleted mid-session; the sweep runs at open

Deleting an object, re-lettering a picture, forking a shared file, discarding unsaved work,
removing a chapter and deleting a template all leave their files behind while a workspace is open —
the undo history may still need them, and a picture's `art-*` file is its only copy.
`MainWindow::sweepWorkspaceFolder()` clears what turned out unused, but only **at open**: that is
the one moment the in-memory model *is* the file on disk and no undo history exists. At close, or
after *Discard*, memory is not what is on disk — a sweep from memory could delete a picture the
saved file still points to.

- **Referenced** (`referencedWorkspaceFiles()`): every overlay's `assetPath`, the picture behind
  every lettered picture, and every canvas profile's template.
- **Candidates** (`unusedWorkspaceFiles()`): only Platemaker's own names — `overlays/ovl-*.svg`,
  `overlays/art-*`, and everything under `templates/`. A file the artist placed there by hand,
  `fonts/`, the lock and the cache are never touched.
- Runs only with **both** the folder locked by this process **and** holding exactly this one
  workspace; otherwise it is skipped and the Action log says why.
- **To the Recycle Bin** (`QFile::moveToTrash()`), restorable — measured on a Google Drive letter
  too. Each file is listed in the Action log, the status bar reports a count, and the log's context
  menu offers *Show Recycle Bin*. It is an **event**, not a standing condition, so it is not an
  advisory (see [[Advisories and badges|Development-Advisories]]). Where there is no trash (a
  network share, removable media), the artist is asked once per open whether to delete permanently;
  declining asks again next time.
- *Delete template* no longer deletes the file — it only clears the reference, keeping the edit
  undoable, and the next open's sweep removes the file if it stayed unused.

## Missing fonts never change lettering silently

Outlining text goes through `QFont`, which substitutes a stand-in for a family that is not
installed — silently, every time.

- **The record keeps the family it was meant to have.** `TextEditor` writes a family only when the
  artist picks one.
- **A file always names a font.** An empty family is written as the application's own default
  (`Painter::defaultFamily()` — Segoe UI on Windows 11), never as whatever the platform happens to
  substitute, so "no font chosen" and "the chosen font is missing" read identically as a missing
  font on a machine with a different default. `PresetStore::matching()` treats an empty family and
  the default's name as the same font, so a bubble reloaded from its file still matches the preset
  it came from.
- **A stand-in bake says so.** When the record's family is not available, `Svg::write()` also
  writes `pm:fontFallback` naming the family Qt actually used (`QFontInfo`) — without it, a stand-in
  bake and a real one would carry the same `pm:fontFamily` and be indistinguishable.
- **Only what a step changed is re-emitted.** `rewriteOverlayAssets(uids)` takes the uids an undo
  step actually touched, plus any overlay whose file is missing — re-emitting every bubble on every
  undo used to re-set the lettering of bubbles the step never touched.
- **Healed at open**, before the sweep, with the folder held: `MainWindow::healFontFallbacks()`
  re-writes, from its record, every file carrying `pm:fontFallback` whose font is now available,
  updates its hash and marks the workspace modified — saving is still the artist's call. This is not
  an undo step; it repairs a file to match what its record already says.
- **Reported as a condition, not per edit.** Each project with lettering in a missing font carries a
  *font(s) missing* advisory (Warning) naming the families, with *Show them*; editing such a bubble
  does not ask, because the stand-in is recorded and the next open with the font undoes it.

## The workspace's own fonts

A workspace can carry fonts that are active only while it is open — InDesign's *Document Fonts*,
not a system install. Every `.ttf`, `.otf` and `.ttc` directly in `<folder>/fonts/`
(`workspaceFontFiles()`) is registered with `QFontDatabase::addApplicationFont()` right after the
model loads — before anything is drawn or checked, and before the missing-fonts advisory can fire
— and unregistered when the workspace closes. Nothing is installed and nothing needs administrator
rights.

- **Wins over an installed copy of the same family** (measured on Qt 6.11/Windows): once
  registered, `QFont(family)` draws with the workspace's file, and falls back the moment it is
  unregistered. A family stays listed once, with no foundry suffix.
- **`fonts/` is a workspace folder like any other**: the one-workspace-per-folder rule protects it,
  and it is carried whole by *Save As* — but it is **never a sweep candidate** (`unusedWorkspaceFiles()`
  only looks at `overlays/` and `templates/`), because it is the artist's own, not something
  Platemaker generated.
- **Files dropped in by hand count from the next open**, not while running — Qt's font database has
  no watcher for it.
- **`ObjectController` listens to `QGuiApplication::fontDatabaseChanged`** (emitted synchronously by
  `add`/`removeApplicationFont()`) and rebuilds every bubble's outline and rasterisation, so adding
  or removing a font changes what is drawn without touching any record.

*Tools → Fonts…* (`mainwindow/fonts.cpp`, `MainWindow::onFonts()`) is the one dialog onto all of
this:

- **The workspace's own files** — family, style, file name, whether each is active now or "active
  from the next open" (added by hand while the workspace was open), and whether the *same* family is
  *also* installed on this machine — "installed" meaning the font database as it stood at start-up,
  before any workspace added to it, so this never claims to know which copy is actually drawn (the
  workspace's always wins).
- **The families bubbles use but that are missing** — the same set `missingFonts/` advisories report
  (`objectsInStandIns()`), with how many objects each.
- ***Add font…*** asks the write guard (`canWriteWorkspace()`) first, copies the files into `fonts/`
  (never overwriting a different file of the same name), activates them at once, and runs
  `healFontFallbacks()` immediately — not as an undo step, since it repairs files to match records
  they already hold rather than editing anything.
- ***Install*** copies the selected, not-yet-installed fonts into the per-user font location with no
  admin rights (`%LOCALAPPDATA%\Microsoft\Windows\Fonts` + a `HKCU` value + `AddFontResource` on
  Windows; `QStandardPaths::FontsLocation` + `fc-cache` elsewhere) — Explorer's own *Install*, not
  *Install for all users*. Measured: a process already running, Platemaker included, does not see a
  per-user install until it restarts, so the dialog says so; the open workspace keeps using its own
  copy regardless.

## Export and Open package

*File → Export package…* hands a workspace to another machine or person as one
`<name>.platemaker.zip` that opens there with nothing to fix — pages included. *File → Open
package…* is the other end. Both are GUI (`mainwindow/package.cpp`) wrapped around the lib's
`WorkspacePackager`.

**The package mirrors the workspace folder.** `WorkspacePackager::plan()` builds the copy the
library already knows how to make — every path the model references, rewritten and rootless, uids
and `sha256` kept (the bytes are copied, not re-encoded), no output directory and no render trace.
`overlays/`, `templates/` and `fonts/` keep their places in the zip because that is where the GUI
put them; the library knows none of them by name. Only files from *outside* the workspace folder —
pages — come in under `inputs/`. The GUI then appends what the model alone cannot name:

- **the picture behind every lettered picture**, beside its wrapper, under the name its own record
  gives it (the same rule `collectOverlayFiles()` already follows for *Save As*);
- **fonts**: the workspace's `fonts/` folder whole, plus — for every family a bubble names
  explicitly — the installed files of every style of it (`installedFontFiles()`, via DirectWrite on
  Windows; not yet resolved on Linux, where such a family is simply reported as not packed). The
  platform default (a record with an empty family) is **never** packed: it was not chosen, so a
  machine without it is already handled by the missing-fonts advisory.

**Nothing is blocked; gaps are declared.** Before a byte is written, whatever cannot go in —
missing pages, a lettered picture's missing source, a font no file could be found for — is listed,
and the artist can still choose *Export anyway*: missing pages travel as declared and *Replace
file…* fixes them after opening. The manifest (`package.json`, written last) records what the GUI
packed and what it could not, plus `editable` (false when anything is missing) and the exporting
Platemaker/libplatemaker versions.

**The archive is the lib's job.** `WorkspacePackager::write()`/`unpack()` stream through libarchive
— already linked for libvips, so only its headers needed fetching — with ZIP64, a cancellable
progress callback, and unpacking that refuses any entry trying to escape the target folder.
*Export* writes on a worker behind a cancellable `QProgressDialog`; nothing in the workspace is
touched, so it needs no lock. *Open* unpacks into a **new** folder named after the package, in a
location the artist picks, and refuses a location where that folder already exists — so the
one-workspace-per-folder rule holds by construction, without needing its own check. The unpacked
result is then opened through `loadWorkspace()` exactly like any other workspace: the lock, font
activation, the font heal and the sweep all run as usual, and the zip itself is never touched
again.

**Afterwards, once:** a version mismatch between the exporting and the opening Platemaker (or
libplatemaker) is logged — informational, renders may differ slightly, nothing is blocked; a
package whose manifest says it is not fully editable says so; and fonts the package brought that
are not installed on this machine are named, with an offer straight into *Tools → Fonts…* to
install them.

<!-- moved from docs/SPECIFICATION.md, lines 968-1207 -->
##### Where a bubble lives, and when it becomes pixels

**Two** layers, each with exactly one owner. For a workspace at `D:\Comic\Chapter_002.platemaker.json`:

| layer | what it holds | where | written by |
|---|---|---|---|
| library record | uid, `assetPath`, `sha256`, `anchorInputUid`, `xFrac`/`yFrac`/`wFrac`, enabled, blend | `Chapter_002.platemaker.json` → `projectItems[].stripOverlays[]` | lib |
| the asset | resolved artwork **plus** the editor's `pm:` parameters | `D:\Comic\overlays\ovl-<sha16>.svg` | GUI |
| an imported picture | the file as imported, byte for byte | `D:\Comic\overlays\art-<sha16>.<ext>` | GUI (copied, never rewritten) |

**Two and not three**, because what a bubble *says* and what it *looks like* belong in one file. Holding
shapes, fills, strokes and glyphs in a bespoke schema beside a bitmap is inventing a worse SVG; here the
artwork every renderer can draw carries, in a private `pm:` namespace every renderer ignores, the
parameters the editor re-solves from. Losing those attributes degrades a bubble to
flat-but-still-rendering art rather than to nothing.

**Only the GUI ever rasterises; the library draws nothing.** It happens in two places through **one**
function, `Painter::paint()`:

- **Preview** — `BubbleObject::paintContent()` calls it on every scene repaint, so typing updates the strip with
  no file I/O at all.
- **The file** — `Painter::render()` calls it into an ARGB32 `QImage` when an edit *settles* (the panel
  debounces typing by 300 ms; a drag reports on mouse release), never per keystroke.

Because the scene is the strip at 1:1, both run at the same scale over the same numbers — so the preview
is not *consistent with* the render, it is the same drawing. The shape-picker tiles are a third caller of
the same function, which is why a tile cannot show a shape that placing it does not give you.

**A bubble owns one file for its lifetime.** `Svg::writeFile()` names a *new* overlay by the content
hash of the bytes about to be written (so identical bubbles share one file, matching the library's own
dedup), and thereafter overwrites that same path. Naming every revision by its content instead would
leave one file per settled edit — a dozen in a single lettering session. Undo does not need them: an
overlay step's `OverlayState` carries the complete authoring record, and `restoreOverlayState()` calls
`Project::rewriteOverlayAssets()` to re-emit the files of the overlays the step changed (and any whose
file is missing) from the restored records — not every bubble, since re-emitting re-outlines the lettering
and a bubble whose font is not installed would be re-set in a stand-in. An overlay sharing a path
with another (`addOverlay()` dedups identical content at creation) forks to a fresh file rather than
re-lettering its twin. A lettered picture is the exception: its wrapper is named by content on every
write, so each settled edit to its words leaves a new `ovl-*.svg`.

**Nothing is deleted during a session; what is unused is tidied at the next open.** Deleting an object,
re-lettering a picture, forking a shared file, discarding unsaved work, removing a chapter and deleting a
template all leave their files behind while the workspace is open — the undo history may still need
them, and an `art-*` picture is the only copy. `MainWindow::sweepWorkspaceFolder()` collects them when a
workspace **opens**, the one moment the model *is* the file and no history exists: at close, after
*Discard*, memory is not what is on disk, and a sweep from memory would delete a picture the saved file
still uses.
- **What counts as used** (`referencedWorkspaceFiles()`): every overlay's `assetPath`, the picture behind
  every lettered picture (its record's `artwork`, beside the wrapper), and every canvas profile's template.
- **What may go** (`unusedWorkspaceFiles()`, `widgets/workspacefolder/`): only our own names —
  `overlays/ovl-*.svg`, `overlays/art-*`, and the files in `templates/`. A file the user put there,
  `fonts/`, the lock and the cache are never candidates.
- **Only with both guarantees:** the folder held (the lock, and still ours) and holding this workspace
  alone. Otherwise nothing is swept, and the Action log says why.
- **To the Recycle Bin** (`QFile::moveToTrash`), from which it can be restored — measured on the Google
  Drive `G:` as well, where the files land in the ordinary Windows Recycle Bin. Each file is listed in the
  Action log, the status bar says how many, and the log's context menu offers *Show Recycle Bin*. It is an
  event, not a standing condition, so it is not an advisory. Where there is no trash (a network share,
  removable media) the user is asked once per open whether to delete permanently; *No* asks again next
  time.
- *Delete template* clears the reference and leaves the file, so the edit stays undoable; the next open
  sweeps it.

**Save As takes the workspace's files along.** Before a byte is saved in another folder,
`MainWindow::collectWorkspaceFiles()` copies in every project's overlay files, every canvas profile's
template and every file in `fonts/`, and points the model at the copies, so the new workspace references only its own folder and
the old one can be moved, zipped or deleted without breaking it. The overlays go through
`collectOverlayFiles()` (`widgets/workspacefolder/`), which also carries **the picture behind a lettered
picture** — named only by its record's `artwork`, beside the wrapper, so following `assetPath` alone would
leave it behind. A name already taken by a different file is never overwritten: an overlay's own file is
copied under its content hash instead, and a picture — whose name its record depends on — fails the Save
As. It is all or nothing: the model changes only once every file has made it, a failure names the file,
and the workspace stays where it was, holding its own folder. Open strip editors are re-fed afterwards,
since each keeps its own copy of the overlays and its next edit would otherwise write the old paths back.
Input pages stay where they are — they are the user's files.
- **Undo follows.** A history recorded before the Save As still names the old folder, so
  `Project::restoreOverlayState()` runs the same collect before restoring a step: undo never points the
  workspace back there, nor — through `rewriteOverlayAssets()` — writes into it. A balloon whose file is
  missing is pointed into the new folder anyway, where it is regenerated from its record.

**The workspace's own fonts.** Every `.ttf`, `.otf` and `.ttc` directly in the workspace's `fonts/`
(`workspaceFontFiles()`) is registered with `QFontDatabase::addApplicationFont()` when the workspace
opens — right after the model loads, before anything is drawn or checked — and removed when it closes.
Nothing is installed and no rights are needed (InDesign's *Document Fonts*). A family the folder brings is
then simply there: bubbles draw with it, the missing-fonts advisory does not report it, and the heal at
open sets back what was set in a stand-in. Measured on Qt 6.11 (Windows): the registered copy wins over an
installed copy of the same family, and the family is listed once. Files added while the workspace is open
count from the next open; a file that will not load is named in the Action log. The folder is the
user's: never swept, and carried whole — licence files included — by Save As.
- ***Tools → Fonts…*** (`mainwindow/fonts.cpp`) lists the files in `fonts/` — family, style, file, whether
  each is active (or active from the next open, when it was put there by hand meanwhile, or not a usable
  font), and whether the same family is also installed. "Installed" is the font database as it stood
  before any workspace's fonts were added, taken once at start-up. Below that, the families the bubbles
  use that are missing, with how many objects each — the same answer as the missing-fonts advisory
  (`objectsInStandIns()`). ***Add font…*** asks the lock (`canWriteWorkspace()`), copies the files into
  `fonts/` (a different file under the same name is refused, never overwritten), activates them at once
  and re-evaluates the advisories. Objects already baked in a stand-in are re-set at once by the same heal
  that runs at open — not an undo step, since it repairs files to match their records; a step recorded
  before it still names the stand-in's bytes, which the next open heals again. *Show folder* opens
  `fonts/` in Explorer. ***Install*** installs the selected fonts that are usable and not installed
  yet for this user only, with no administrator rights, the way Explorer's *Install* does: on Windows a
  copy in `%LOCALAPPDATA%\Microsoft\Windows\Fonts`, a value under `HKCU\…\CurrentVersion\Fonts`,
  `AddFontResource` and a `WM_FONTCHANGE` broadcast; elsewhere a copy in the user's font folder
  (`QStandardPaths::FontsLocation`) and `fc-cache`. A different file already installed under the same
  name is never overwritten. Measured: a program already running does not see a per-user install — nor
  does Platemaker, whose font database was read at start-up — so the dialog says it takes a restart;
  meanwhile the workspace keeps using its own copy.
- **The strip editor follows the font database.** A font added or removed changes what a bubble's words
  are set in without changing its record, so `ObjectController` listens to
  `QGuiApplication::fontDatabaseChanged` (emitted synchronously by `addApplicationFont()` and
  `removeApplicationFont()`, measured) and rebuilds every bubble's outline and rasterisation.

**Moving the folder is safe.** The library writes each overlay's path twice — absolute, and relative to
the workspace file when it lies inside its folder — and prefers the relative one on load when it names a
file that exists (`WorkspaceSerializer`, lib 0.6.0). The model the GUI receives holds absolute paths
either way, so nothing here resolves anything; a folder moved, renamed or unzipped elsewhere simply loads
with every overlay found.

**Export package…** (`mainwindow/package.cpp`) hands the workspace to another machine or person: one
`<name>.platemaker.zip` that opens there with nothing to fix, pages included. The library plans and writes
it (`WorkspacePackager`, lib 0.6.0 — the copy with its paths rewritten, uids kept, no outputs and no trace
of the last render, `package.json` last). **The package mirrors the workspace folder**: `overlays/`,
`templates/` and `fonts/` keep their places because they are where the GUI put them — the library knows none
of them by name — and only pages and files from outside the folder come in, under `inputs/` and `external/`.
An unpacked package is therefore the GUI's own layout again. The GUI adds what the model does not name:
- **the picture behind every lettered picture**, beside its wrapper under the name its record gives;
- **fonts:** the workspace's `fonts/`, whole, and the installed files of every family a bubble names
  explicitly — every style of it (`installedFontFiles()`, DirectWrite; on Linux not yet, so such a family
  is reported as not packed). A font belongs to the family when any name it carries says so — its Win32
  family, its DirectWrite family or its typographic one — because Qt lists a font by its Win32 family, which
  DirectWrite's own family lookup does not know (measured: Wieynk Fraktur's five files share the Win32
  family "Wieynk Fraktur", which DirectWrite splits into "WieynkFraktur", "WieynkFrakturZier", …). The platform default — a record with no family — is not packed: it was not
  chosen, and a machine without it says so through the missing-fonts advisory.

The GUI's part of the manifest records the fonts packed, the families that could not be, the pictures that
were missing, and `editable` — false when any of those is not empty. Before anything is written, what
cannot go in (missing pages, pictures, unresolvable fonts) is listed and the export can be cancelled;
missing pages still travel as declared, so *Replace file…* fixes them after opening. The zip is written
on a worker behind a cancellable progress dialog; the default location is beside the workspace's folder,
not in it. Nothing in the workspace is written, so no lock is needed.

**Open package…** unpacks a package into **a new folder named after it**, in a place the user picks; a
place where that folder already exists is refused and asked again, so nothing is overwritten and the folder
holds one workspace by construction. The library unpacks (`WorkspacePackager::unpack()`: whole or not at
all through `<folder>.partial`, no entry outside the folder, the manifest must name a workspace file at the
root), behind the same cancellable progress dialog as the export. The result is then opened through
`loadWorkspace()` like any workspace — the lock, its `fonts/`, the heal and the sweep all follow — and the
zip is left alone. Afterwards, once:
- a package from another Platemaker or libplatemaker version says so in the Action log and the status bar
  (renders may differ slightly; nothing is blocked);
- a package whose manifest says it is not fully editable (a CLI export, a font that could not be packed)
  says so in the Action log;
- fonts the package brought that are not installed here are named, with an offer to open *Tools →
  Fonts…* to install them.

Missing pages arrive declared at their place in `inputs/`, so the Input tab shows them missing and
*Replace file…* — or dropping the file there — fixes them.

**A folder holds one workspace.** Everything written for a workspace — `overlays/`, `templates/`,
`.platemaker-cache/` — sits beside its file, so a second workspace file in the same folder would share
all of it, and anything that tidies one would delete the other's files: the failure Cubase documents
for *Remove unused media*, and the reason Cubase and Ableton both ask for one project per folder. The
rule is `workspacesInFolder()` (`widgets/workspacefolder/`), which counts `*.platemaker.json` directly in
the folder — a profile bundle and the retired sidecar end differently, and a workspace in a subfolder
owns that subfolder. It is enforced where a folder is *chosen* and where one is *found*:
- **New and Save As** (`MainWindow::askWorkspaceFile()`) refuse a folder that holds a different
  workspace — which includes Save As into the same folder under another name — and offer a subfolder
  named after the file.
- **Open** (`MainWindow::resolveSharedFolder()`, the first thing `loadWorkspace()` does, before the
  current workspace is closed) does not open a folder holding several. It lists them, with last-saved
  time, projects and objects so a synced drive's conflict copy can be told from the original, and asks
  which to keep; the others go to the Recycle Bin. Cancelling leaves both files and the workspace that
  was already open untouched. The folder is never opened as it is — a warning the user could dismiss
  would leave every later cleanup unsafe.

**A folder is written by one Platemaker at a time.** `WorkspaceLock` (`widgets/workspacefolder/`) is
taken before anything is loaded or moved — before the shared-folder wizard too, so a folder in use
elsewhere is never tidied — and let go when the workspace closes or the application quits. It is **two
files**, because one cannot do both jobs:
- a **process lock** — a `QLockFile` in the application's local data (`locks/`, named by a hash of the
  folder), never in the workspace. It tells a live holder from a dead one on this machine, so a lock left
  by a crash or a reset clears itself, and a second window here is told the workspace is already open.
  It cannot live in the workspace folder: a held `QLockFile` keeps its file open, and an open lock file
  can be neither written nor deleted by anyone else (measured, on a local disk and on the Google Drive
  `G:`), so a synced drive could never deliver a takeover to the holder;
- a **marker** — `.platemaker.lock` in the workspace folder, visible: the holder's machine, process and
  the time it took the folder, written and closed at once so a synced drive carries it both ways. A
  marker naming another computer is offered for **takeover** — the one case nothing here can detect is
  that computer being off or Platemaker there having crashed.

The holder reads the marker again **before every write to the folder** (saving, writing an overlay
file, templates, a render) and **whenever the application is activated**. Once it names someone else,
nothing more is written — `Project` asks through a write guard `MainWindow` hands it, and refuses an
overlay edit whole rather than applying it without its file — and the user is offered *Save As…* (to
another folder) or *Close workspace*, which discards. A marker deleted by hand is written again rather
than read as a takeover; a folder that cannot be marked at all (read-only media) is opened unguarded
rather than refused. The CLI does not take the lock.

A text or styling edit therefore rewrites the asset **and** the record's `sha256`; a move or a reorder
rewrites neither, only the placement. `Project::applyOverlays()` re-emits exactly the overlays whose
authoring record actually changed.

**A missing font never changes the render behind the artist's back.** The lettering is outlined through
`QFont`, which never fails on a family that is not installed — it substitutes a stand-in, silently. So:
- **The record keeps the family it was meant to have.** `TextEditor` writes a family only when the
  artist picks one; the file's `pm:fontFamily` is always that.
- **A file always names its font.** An empty family means "the application's default font", which is a
  property of the machine, not of the file. So the SVG writes the default's name in its place
  (`Painter::defaultFamily()` — Segoe UI on Windows 11): a file drawn here, opened where the default
  differs, then reads as a missing font like any other, instead of being re-set silently. A missing
  family is drawn in that same default, never in the platform's own substitution (Tahoma on Windows),
  so "no font chosen" and "chosen font missing" look alike. Presets keep an empty family — a preset that
  picks no font means *the default*, wherever it is used — and `PresetStore::matching()` treats an empty
  family and the default's name as the same font (`setDefaultFamily()`, handed in by `MainWindow`), so a
  bubble reloaded from its file still reads as the preset it came from.
- **A file baked in a stand-in says so.** `Painter::fontFallback()` names the family Qt actually used
  (`QFontInfo`) when the record's is not available, and `Svg::write()` writes it as
  `pm:fontFallback` — without it, a stand-in bake and a real one would carry the same `pm:fontFamily`
  and could not be told apart.
- **Only what an undo step changed is re-emitted** (`rewriteOverlayAssets(uids)`, plus any overlay whose
  file is missing). Re-emitting every bubble on every undo used to re-set the lettering of bubbles the
  step never touched.
- **Healed at open.** `MainWindow::healFontFallbacks()` re-writes, from its record, every file in the
  workspace folder that carries `pm:fontFallback` and whose font is now available — installed, or
  brought by the workspace — updating its hash and marking the workspace modified, so saving is the
  artist's call. Not an undo step: it repairs files to match their records. It runs before the sweep,
  with the folder held, since a lettered picture's re-set wrapper gets a new name and the old one is
  then unused.
- **Warned as a condition, not per edit.** Each project with lettering in a missing font carries a
  *font(s) missing* advisory (Warning) naming the families, with *Show them* selecting those objects —
  in the status bar, and in the strip editor's own bar for that project. Editing does not ask: the
  stand-in is recorded, so the next open with the font undoes it. The render itself is unaffected until
  an edit, since the file holds outlines, not text.

**A styled bubble is previewed by the library.** Marker and Ink are SVG filters, which Qt cannot draw at
all, so `BubbleObject` shows an `OverlayRaster` obtained from `StripOverlayCompositor::rasterizeSvgRgba()`
while at rest, falling back to its own paths mid-drag. It renders from the **document in hand**, not from
the file just written: on a synced drive a file read back immediately after a write may still return the
previous content, which would pin pre-edit artwork on screen for a whole session.

---

**See also:** [[Advisories and badges|Development-Advisories]] · [[Inputs and anchoring|Development-Anchoring]] · [[Workspaces|Manual-Workspaces]] · [[Architecture|Development-Architecture]]
