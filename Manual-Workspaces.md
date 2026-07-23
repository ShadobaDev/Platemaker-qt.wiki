# Workspaces

A workspace is a single `.platemaker.json` file holding everything about one comic —
its chapters, profiles and settings. All of it is reached from the **Workspace** menu.

![The Workspace menu](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Menu_Workspace.png)

## What a workspace holds

- The **projects** (chapters), with their input files, ordering and per-project settings
- The **canvas profiles** and **output profiles** shared across the whole workspace
- Each project's selected output profile and output directory

It does **not** hold your images. It stores their paths, not their pixels.

**Use one workspace per series, not per chapter.** That is what the design assumes. The one
caveat is scale: the workspace is a single JSON file, so a series of a thousand chapters may
eventually load and save slowly. If it ever starts to drag, split it into a second workspace —
where the practical limit sits has not been measured yet.

## New workspace

**Workspace → New workspace** (`Ctrl+N`). You choose where the `.platemaker.json` goes, and
that location matters: any templates you generate are written in a `templates` folder next to
it. See [[Templates|Manual-Templates]].

## Open

**Workspace → Open workspace** (`Ctrl+O`), then pick a `.platemaker.json`.

## Open recent

**Workspace → Open recent workspace…** lists workspaces you have opened before.

> How many entries are kept, and what happens when a listed workspace has been moved or
> deleted, is still to be tested.

## Save and Save As

**Save** is `Ctrl+S`; **Save as** is `Ctrl+Shift+S`.

<!-- TODO: confirm what a save writes, and note that a successful render updates stored hashes,
     so saving after a render matters -->

## Close

**Workspace → Close workspace** prompts you if there are unsaved changes.

<!-- TODO: confirm what closing does to open project tabs -->

## Reveal in Explorer

**Workspace → Reveal workspace in Explorer** opens the folder containing the `.platemaker.json`.

## The `.platemaker.json` file

The workspace is plain-text JSON. It is safe to back up and to keep in version control, and it
holds paths to your images rather than the images themselves.

Deleting a workspace means deleting this file (and its thumbnail cache) — neither of which is
your artwork. Your drawings and rendered output are never inside it.

> Moving or renaming your source image folders breaks the stored paths. Inputs will show
> as missing — see [[File statuses|Manual-File-Statuses]].

## Unsaved changes

Unsaved changes are shown by a `*` after the workspace filename in the title bar. There is no
status bar. See [[Main window|Manual-Main-Window]].

<!-- TODO: confirm the full list of actions that mark a workspace dirty — profile edits,
     reordering inputs, a completed render -->

## Workspace repair notice

Introduced in 1.1.0. When Platemaker finds two profiles sharing an internal identifier on
load, it gives one of them a new identifier and shows a dialog explaining what changed.
Nothing is lost — your profiles, their settings and their project assignments are unchanged.
Afterwards some projects may show as out of sync; render them, or run
**Refresh all projects** (`F6`), to settle it. See [[Rendering|Manual-Rendering]].

<!-- IMAGE: images/manual-workspaces/repair-notice.png — the repair dialog. Hard to trigger on
     purpose; capture opportunistically. -->

---

**See also:** [[Concepts|Manual-Concepts]] · [[Projects|Manual-Projects]] · [[Workspace on Drive|Comic-Production-Workspace-On-Drive]]
