# Projects

A project is one chapter or episode. It holds the input images, the profiles it uses, and
where its output goes.

![The Input tab](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/input-tab.png)

## Creating a project

Projects are created from the **Workspace** panel, not the menu bar. Right-click an empty
part of the project list and choose **New**.

![Right-clicking empty space in the Workspace panel](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_New_Project.png)

<!-- TODO: naming conventions worth suggesting; confirm whether New prompts for a name -->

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

<!-- TODO: the tile grid — one tile per input image, showing thumbnail, filename and status badge; that tiles are displayed in strip order, top to bottom -->

→ [[File statuses|Manual-File-Statuses]]

## Adding input files

<!-- TODO: two actions, and when to use each -->

| Action | Does |
|---|---|
| **Add inputs from directory** | Adds every supported image in a chosen folder |
| **Add input files** | Adds only the files you pick |

Supported formats: `.jpg`, `.jpeg`, `.png`, `.webp`, `.tif`, `.tiff`.

<!-- TODO: note that adding is additive and de-duplicating — re-adding a folder keeps existing files with their statuses and appends only what is new -->

## Sorting

<!-- TODO: the sort combo offers Name, Date created, Date modified; Apply Sort rewrites the order; name sorting is numeric-aware so page2 comes before page10 -->

> Sorting is a one-shot helper, not a rule. Once applied, manual reordering wins.

## Reordering by hand

<!-- TODO: drag and drop within the grid; the up/down buttons on each tile; multi-select with Ctrl and Shift for dragging several at once -->

## Right-click menu

<!-- TODO: right-clicking a tile selects it if it is outside the current selection; the menu offers removing the selected files from the list -->

## Clearing inputs

<!-- TODO: removes every input after a confirmation; files on disk are untouched; existing outputs become out of sync -->

## Refresh

<!-- TODO: re-scans inputs and outputs against disk and repaints the badges. Use it after editing images outside the app, or after changing the output configuration. It does not mark the workspace as modified. -->

→ [[File statuses|Manual-File-Statuses]]

## Opening the input directory

<!-- TODO: Platemaker → Open input directory -->

## Jumping to Output

<!-- TODO: the Go to output button and the Jump to input button on the Output tab -->

---

**See also:** [[Concepts|Manual-Concepts]] · [[Canvas profiles|Manual-Canvas-Profiles]] · [[Rendering|Manual-Rendering]] · [[File statuses|Manual-File-Statuses]]
