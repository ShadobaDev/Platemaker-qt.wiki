# Main window

A tour of the application shell — what each panel is for and how to rearrange them.

## Layout overview

The window has three regions plus the menu bar across the top.

<!-- IMAGE: images/manual-main-window/layout.png — the full window with a project open, all panels populated, ideally annotated with callouts -->

| Region | Contains |
|---|---|
| Menu bar | Workspace · Canvas Profiles · Output · Process · Templates · About |
| Left dock | The **Workspace** panel — the list of projects |
| Centre | The open project, with its Input and Output tabs |
| Right dock | The **Action** panel and the **Project Status** panel |

The workspace's filename sits in the window title bar, with a trailing `*` while there are
unsaved changes.

The interface is always dark. Since 1.3.0 it forces its own dark scheme regardless of your
operating system's light/dark setting — before that, a light OS theme could leave text
unreadable.

![The title bar with the unsaved-changes asterisk](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_Dirty.png)

## Workspace panel

The left dock, titled **Workspace**, lists the projects in the open workspace. Double-click a
project to open it in the centre.

This is also where projects are managed — there is no project menu on the menu bar.
Right-click empty space for **New**; right-click a project for **Rename**, **Delete** and
**New**. See [[Projects|Manual-Projects]].

<!-- TODO: confirm how the currently open project is indicated in the list -->

→ [[Workspaces|Manual-Workspaces]], [[Projects|Manual-Projects]]

## Project area

The centre shows the open project as **Input** and **Output** tabs. Switching projects in the
workspace panel switches what this area shows.

→ [[Projects|Manual-Projects]]

## Action and Project Status panels

The right dock holds two groups:

- **Action** — a status line ("No job is currently done" when idle), a progress bar showing
  percent complete (red if a render fails or is stopped), and a scrolling log that fills with
  per-slice detail, any warnings, and a summary when the render finishes. Right-click the log for
  copy / save / clear and to open the output or log folder.
- **Project Status** — a one-line status for the open project ("No project is loaded" when
  none is), and the **Stop** button, which is enabled only while a render is running.

![The Action and Project Status panels after a render](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/Action_Dock.png)

→ [[Rendering|Manual-Rendering]]

## Unsaved changes

There is no status bar. The only unsaved-changes indicator is the `*` after the filename in
the title bar.

<!-- TODO: confirm the full list of actions that mark a workspace dirty — profile edits,
     reordering inputs, a completed render. -->

## Panels and session state

**Workspace panel** in the View menu brings the left dock back if you have closed it.

A workspace reopens the way you left it: the project panels and strip editors that were open come
back, docked, tabbed or floating where they were. This is remembered on this computer for each
workspace file, for your recent workspaces; a workspace that was moved or renamed opens with the
default layout. **Save As** carries the layout to the new file.

The main window opens at the size and place you left it, whichever workspace you open in it. It
cannot be made smaller than a project panel and its strip editor need, so opening a project never
resizes it; panels set side by side may widen it.

<!-- TODO: docks can be dragged, floated and re-docked (standard Qt behaviour) — confirm this
     is left at defaults and worth mentioning -->

---

**See also:** [[Menu reference|Manual-Menu-Reference]] · [[Projects|Manual-Projects]] · [[Rendering|Manual-Rendering]]
