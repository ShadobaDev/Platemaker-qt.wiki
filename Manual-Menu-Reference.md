# Menu reference

Every action in the menu bar, grouped by menu, in the order it appears. For a tour of the
window itself see [[Main window|Manual-Main-Window]].

## Workspace

![The Workspace menu](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Menu_Workspace.png)

| Action | Shortcut | Does |
|---|---|---|
| Open workspace | `Ctrl+O` | Opens an existing `.platemaker.json` |
| New workspace | `Ctrl+N` | Creates a new workspace |
| Open recent workspace… | | Submenu of recently opened workspaces |
| Save | `Ctrl+S` | Saves the workspace |
| Save as | `Ctrl+Shift+S` | Saves under a new name or location |
| Reveal workspace in Explorer | | Opens the folder containing the workspace file |
| Show workspace panel | | Brings the left dock back if it has been closed |
| Close workspace | | Closes the workspace, prompting if there are unsaved changes |
| Undo | `Ctrl+Z` | Reverses the last edit (new in 1.3.0) |
| Redo | `Ctrl+Y` | Re-applies an undone edit (also `Ctrl+Shift+Z` on Windows) |

**Undo / Redo** sit at the bottom of this menu. They act on **whichever tab is in front** — a
project has its own history, and the workspace has one of its own — and cover input edits
(add / remove / clear / reorder / sort, profile links, output profile and directory) and
workspace edits (rename a project; create, edit or delete canvas and output profiles; generate
or delete templates).

> Adding or removing a project is **not** undoable, and a render is never recorded. History goes
> back 10 steps per timeline. The Workspace menu screenshot above predates 1.3.0 and does not yet
> show the two items.

→ [[Workspaces|Manual-Workspaces]]

## Canvas Profiles

![The Canvas Profiles menu](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Menu_Canvas_Profiles.png)

| Action | Does |
|---|---|
| New canvas profile | Creates a canvas profile |
| Edit active profile | Edits the profile assigned to the open project |
| Manage profiles | Opens the workspace-wide list of canvas profiles |

→ [[Canvas profiles|Manual-Canvas-Profiles]]

## Output

![The Output menu](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Menu_Output.png)

| Action | Does |
|---|---|
| Edit active output profile | Edits the profile selected for the open project |
| New output profile | Creates an output profile |
| Manage output profiles | Opens the workspace-wide list of output profiles |

→ [[Output profiles|Manual-Output-Profiles]]

## Process

![The Process menu](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Menu_Process.png)

| Action | Shortcut | Does |
|---|---|---|
| Render current project | `F5` (or `Ctrl+R`) | Renders the open project |
| Refresh all projects | `F6` | Renders **every** project, but only what each one needs |
| Stop | `Esc` | Cancels the running render |

> **"Refresh all projects" is the render-everything action, despite the name.** It walks
> every project in the workspace and renders each one — but incrementally: a project that is
> already up to date is skipped, and a project where only a few slices changed re-renders only
> those. Swap a shared page (a new title page, say) into every chapter and one press brings
> the whole workspace up to date.
>
> Do not confuse it with the per-project **Refresh** button on the Output tab, which only
> re-scans files and repaints statuses — it renders nothing. Same word, very different weight.

→ [[Rendering|Manual-Rendering]], [[File statuses|Manual-File-Statuses]]

## Templates

![The Templates menu](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Menu_Templates.png)

| Action | Does |
|---|---|
| Manage templates | Opens the template manager |
| Open template directory | Opens the workspace's `templates` folder |

→ [[Templates|Manual-Templates]]

## About

![The About menu](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Menu_About.png)

| Action | Does |
|---|---|
| Help | Opens the About dialog on its manual tab, which links to this wiki |
| Authors | Opens the About dialog on its authors tab |
| Version | Opens the About dialog on its About tab — component versions and licences, the numbers to quote in a bug report |

→ [[About|About]]

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New workspace |
| `Ctrl+O` | Open workspace |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save as |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `F5` / `Ctrl+R` | Render current project |
| `F6` | Refresh all projects |
| `Esc` | Stop |

## Actions outside the menu bar

Several actions are **not** in the menu bar at all — the six menus above are the complete
set. These live elsewhere:

- **New**, **Rename**, **Delete** project — right-click menu in the Workspace panel
  (see [[Projects|Manual-Projects]])
- **Open input directory**, **Open output directory**, **Set output directory** — buttons on
  the project's Input and Output tabs

<!-- TODO: confirm the exact placement of the three directory buttons on the Input/Output
     tabs -->

---

**See also:** [[Main window|Manual-Main-Window]] · [[Manual|Manual]] · [[Troubleshooting|Manual-Troubleshooting]]
