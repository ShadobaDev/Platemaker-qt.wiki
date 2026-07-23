# Projects

A project is one chapter or episode. It holds the input images, the profiles it uses, and
where its output goes.

![The Input tab](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/input-tab.png)

## Creating a project

Projects are created from the **Workspace** panel, not the menu bar. Right-click an empty
part of the project list and choose **New**.

![Right-clicking empty space in the Workspace panel](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_New_Project.png)

The project name is purely a label. It does not affect output filenames, folder names or
anything else downstream, so name chapters however helps you find them.

<!-- TODO: confirm whether New prompts for a name or creates an untitled project to rename -->

## Renaming and deleting

Right-click an **existing** project in the Workspace panel. The menu offers **Rename** and
**Delete** for the project you clicked, plus **New**.

![The context menu on an existing project](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_New_Project_On_Existing.png)

**Rename** opens a small dialog with the current name filled in. Type the new one and press
**OK**.

![The Rename Project dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_Rename_Project.png)

**Delete** asks you to confirm, then drops the project from the workspace only — nothing on
disk is removed. Your input images and any rendered output stay where they are.

![The Delete Project confirmation](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_Delete_Project.png)

## The Input tab

The **Input** tab is where a chapter's pages live. The **Panels** list in the centre shows
one tile per input image — thumbnail, filename and status badge — displayed top to bottom in
**strip order**, which is the order they will be joined and sliced. The **Toolbox** on the left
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

## Ordering

Order is the most consequential thing on this tab and the least visible. Each page carries an
explicit position. Adding pages appends them; **sorting** rewrites the order in one shot;
**dragging** rewrites it by hand. The last thing you did wins — sorting does not lock anything.

### Sorting

The **Sort By** control offers **Name**, **Date created** and **Date modified**; **Apply**
rewrites the order to match. Name sorting is numeric-aware, so `page2` comes before `page10`.

> Sorting is a one-shot helper, not a rule. Once applied, dragging still overrides it.

<!-- TODO: the "Auto-sort rules" box (file-name convention / prepended / appended) is present
     in the UI but not yet implemented — see the GUI TODO "Auto-sort rules". Decide whether to
     mention it as upcoming or omit until it works. Omitted for now. -->

### Reordering by hand

Drag a tile up or down in the Panels list to move it. This is the way to reorder.

Below, `002_3.png` sat before `001_2.png`; dragging `001_2.png` above it fixes the sequence:

![Panels in the wrong order](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/Project_Wrong_Order.png)
![Panels in the correct order after dragging](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/Project_Correct_Order.png)

> Each tile also shows ▲ and ▼ buttons, but they do not currently work — use drag-and-drop.
> This is a known issue, tracked for a fix.

<!-- TODO: multi-select with Ctrl and Shift for dragging several at once — confirm this works
     and document it; remove this note if it does not. -->

<!-- TODO: once the ▲/▼ fix lands (GUI TODO → Bugs), replace the known-issue note above. -->

## Removing pages

Right-click a tile. If it is not already selected, right-clicking selects it first. The menu
offers **Remove N file(s) from list**; after a confirmation, the selected pages are dropped
from the project. Files on disk are untouched — only the list changes, and existing output
becomes out of sync.

## Clearing inputs

The **Clear** button empties the whole list after a confirmation. As with removing, nothing on
disk is deleted and existing output goes out of sync.

## Refresh

<!-- TODO: locate the per-project Refresh button in the UI (Output tab?) and confirm placement.
     Behaviour is known from the code: re-scans inputs and outputs against disk and repaints
     the badges; use it after editing images outside the app or changing output settings; it
     does not mark the workspace modified and does not render. -->

The per-project **Refresh** button re-scans inputs and outputs against disk and repaints the
status badges. Use it after editing images outside the app, or after changing output settings.
It does not mark the workspace as modified, and — unlike **Refresh all projects** (`F6`) — it
does **not** render anything.

→ [[File statuses|Manual-File-Statuses]], [[Rendering|Manual-Rendering]]

## Moving to the Output tab

The **Go to rendering** button at the bottom of the Toolbox switches to the project's
**Output** tab. See [[Output profiles|Manual-Output-Profiles]] and [[Rendering|Manual-Rendering]].

---

**See also:** [[Concepts|Manual-Concepts]] · [[Canvas profiles|Manual-Canvas-Profiles]] · [[Rendering|Manual-Rendering]] · [[File statuses|Manual-File-Statuses]]
