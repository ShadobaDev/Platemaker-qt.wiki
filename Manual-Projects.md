# Projects

A project is one chapter or episode. It holds the input images, the profiles it uses, and
where its output goes.

![The Pages tab: Input control, the input and output lists, Output control](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/input-tab.png)

## Creating a project

Projects are created from the **Workspace** tab, not the menu bar. Right-click an empty
part of it, between or beside the project tiles, and choose **New**.

![Right-clicking empty space in the Workspace tab](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_New_Project.png)

The project name is purely a label. It does not affect output filenames, folder names or
anything else downstream, so name chapters however helps you find them. Two projects cannot
share a name: if the one you type is taken, Platemaker says so and asks again. A workspace that
already has two projects of one name renames the later one to `<name> (2)` when it is opened,
and tells you.

<!-- TODO: confirm whether New prompts for a name or creates an untitled project to rename -->

## Renaming and deleting

Right-click an **existing** project's tile in the Workspace tab. The menu offers **Rename**,
**Delete** and **New from this…** for the project you clicked, plus **New**.

![The context menu on an existing project](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_New_Project_On_Existing.png)

<!-- IMAGE STALE: this shot predates 1.4.0 and does not show the "New from this…" item. -->


**Rename** opens a small dialog with the current name filled in. Type the new one and press
**OK**.

![The Rename Project dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_Rename_Project.png)

**Delete** asks you to confirm, then drops the project from the workspace only — nothing on
disk is removed. Your input images and any rendered output stay where they are.

![The Delete Project confirmation](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_Delete_Project.png)

## New from this… — duplicating a project

New in 1.4.0. **New from this…** seeds a fresh project from the one you right-clicked, copying its
**input files** and **profile links** (canvas profiles + the selected output profile) — but **not**
its rendered output, output directory, or render state. The copy starts clean: its inputs are
*Pending* and it renders into a directory you set for it.

It prompts for the new project's name, then creates the copy.

It exists for the multi-publisher case: two projects over the same pages that differ only in their
output profile — one Webtoon Standard, one Tapas, say. See
[[Comic production|Comic-Production]] and [[Output profiles|Manual-Output-Profiles]].

## The Pages tab: input

The left half of the **Pages** tab is where a chapter's pages live. The **Input** list shows
one tile per input image — thumbnail, filename and status badge — displayed top to bottom in
**strip order**, which is the order they will be joined and sliced. The **Input control** box on the left
adds, sorts and clears them.

→ [[File statuses|Manual-File-Statuses]]

## Adding input files

| Button | Does |
|---|---|
| **Add all files from directory** | Adds every supported image in a chosen folder |
| **Add Files** | Adds only the files you pick |

Supported formats: `.jpg`, `.jpeg`, `.png`, `.webp`, `.tif`, `.tiff`.

Adding is **additive and de-duplicating.** Re-adding a folder after exporting a few more pages
keeps the pages you already have — with their statuses intact — and appends only the new ones.
You do not need to clear the list first, and duplicates are ignored (path matching is
case-insensitive on Windows).

Since 1.2.0, **Add all files from directory** re-opens at the folder you last scanned, so
re-scanning or adding a sibling file no longer means navigating the tree from scratch.

Since 1.3.0 you can also **drag files, or a whole folder, onto the project** — and since 1.4.1
anywhere on the panel counts, not just the tile list. A dropped folder is scanned the same way as
*Add all files from directory* (top level, image files only). Dropping is additive and
de-duplicating like the buttons, and counts as one undoable step (**Undo** is `Ctrl+Z`, in the
Workspace menu — see [[Menu reference|Manual-Menu-Reference]]).

## Ordering

Order is the most consequential thing on this tab and the least visible. Each page carries an
explicit position. Adding pages appends them; **sorting** rewrites the order in one shot;
**dragging** or the tile **arrows** rewrite it by hand. The last thing you did wins — sorting
does not lock anything.

Order feeds straight into the render: the strip is built in this sequence, so changing it
changes where every later slice falls. A reorder therefore marks the affected output **out of
sync**, and that survives a save and reopen — see [[File statuses|Manual-File-Statuses]].

### Sorting

The **Sort By** control offers **Name**, **Date created** and **Date modified**; **Apply**
rewrites the order to match. Name sorting is numeric-aware, so `page2` comes before `page10`.

> Sorting is a one-shot helper, not a rule. Once applied, dragging still overrides it.

### Auto-sort rules

Input control also has an **Auto-sort rules** box — a file-name convention, plus prepended and
appended file lists. It is not implemented yet and, since 1.3.0, is **greyed out with a "Coming
soon" label** so it no longer looks usable. Order your pages with **Sort By** and drag-and-drop
for now.

<!-- TODO: replace this with real usage once the feature lands (GUI TODO → "Auto-sort rules"). -->

### Reordering by hand

Two ways, both live since 1.2.0:

- **Drag** a tile up or down in the Input list.
- **The ▲ / ▼ buttons** on a tile move it one step.

Below, `002_3.png` sat before `001_2.png`; moving `001_2.png` above it fixes the sequence:

![Panels in the wrong order](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/Project_Wrong_Order.png)
![Panels in the correct order after dragging](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/Project_Correct_Order.png)

<!-- TODO: multi-select with Ctrl and Shift for dragging several at once — confirm this works
     and document it; remove this note if it does not. -->

## Removing pages

Right-click a tile. If it is not already selected, right-clicking selects it first. The menu
offers **Remove N file(s) from list**; after a confirmation, the selected pages are dropped
from the project. Files on disk are untouched — only the list changes, and existing output
becomes out of sync.

## Clearing inputs

The **Clear** button empties the whole list after a confirmation. As with removing, nothing on
disk is deleted and existing output goes out of sync.

## Refresh files

The **Refresh files** button lives on the **Output** tab. It re-scans the project against disk
and repaints the status badges — use it after editing images outside the app, or after
changing output settings.

It does not mark the workspace as modified, and — unlike **Refresh all projects** (`F6`) — it
does **not** render anything.

> Today this button is in the Output control box and is aimed at output statuses; there is no separate
> refresh for the input yet.

→ [[File statuses|Manual-File-Statuses]], [[Output profiles|Manual-Output-Profiles]], [[Rendering|Manual-Rendering]]

## One view for input and output

The **Pages** tab shows both halves of a project side by side: the Input control box and the input
list on the left, the output list and the Output control box on the right. Nothing needs switching to
go from adding pages to rendering them.

See [[Output profiles|Manual-Output-Profiles]] and [[Rendering|Manual-Rendering]].

---

**See also:** [[Concepts|Manual-Concepts]] · [[Canvas profiles|Manual-Canvas-Profiles]] · [[Rendering|Manual-Rendering]] · [[File statuses|Manual-File-Statuses]]
