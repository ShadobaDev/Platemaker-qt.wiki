# Workspace folder ownership

How a workspace's folder is kept exclusive, safe to move, and free of files nobody references
any more.

> **Status — built.** One workspace per folder, the two-part lock with takeover, *Save As*
> collecting a workspace's own files, the sweep at open, relative overlay paths, and missing-font
> healing. All in `widgets/workspacefolder/` and `mainwindow/workspace.cpp` unless noted.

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
  (`artifactDefaultFamily()` — Segoe UI on Windows 11), never as whatever the platform happens to
  substitute, so "no font chosen" and "the chosen font is missing" read identically as a missing
  font on a machine with a different default. `PresetStore::matching()` treats an empty family and
  the default's name as the same font, so a bubble reloaded from its file still matches the preset
  it came from.
- **A stand-in bake says so.** When the record's family is not available, `artifactToSvg()` also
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

---

**See also:** [[Advisories and badges|Development-Advisories]] · [[Inputs and anchoring|Development-Anchoring]] · [[Workspaces|Manual-Workspaces]] · [[Architecture|Development-Architecture]]
