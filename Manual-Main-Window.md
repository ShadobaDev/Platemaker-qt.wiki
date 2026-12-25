# Main window

A tour of the application shell — what each panel is for and how to rearrange them.

## Layout overview

The window has a row of tabs under the menu bar, the Action panel on the right and a status bar
along the bottom.

<!-- IMAGE: images/manual-main-window/layout.png — the full window with a project open, all panels populated, ideally annotated with callouts -->

| Region | Contains |
|---|---|
| Menu bar | File · Edit · View · Profiles · Tools · Render · Help; on its right, the open project's pages |
| Tab row | **Workspace** first, then one tab per open project, named after it |
| Centre | What the selected tab shows: the project tiles, or one page of a project |
| Right | The **Action** panel and the **Project Status** panel, which fold into a narrow column |
| Status bar | Short notices, and the open chapter's warnings |

The workspace's filename sits in the window title bar, with a trailing `*` while there are
unsaved changes.

The interface is always dark. Since 1.3.0 it forces its own dark scheme regardless of your
operating system's light/dark setting — before that, a light OS theme could leave text
unreadable.

![The title bar with the unsaved-changes asterisk](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-main-window/Workspace_Dirty.png)

## Workspace tab

The **Workspace** tab, the first in the tab row, shows a tile for each project in the open workspace: its first
three pages fanned out like printed sheets, its name, and what is true of it — the page count and
whether it has a script, its canvas profiles, its output profile (**No output profile** in amber: the
project cannot render until one is chosen), and whether it is rendered, not rendered or out of date.
Double-click a tile to open the project: it gets a tab of its own, which comes to the front.

This is also where projects are managed — there is no project menu on the menu bar.
Right-click empty space for **New**; right-click a project for **Rename**, **Delete** and
**New**. See [[Projects|Manual-Projects]].

<!-- TODO: confirm how the currently open project is indicated in the list -->

→ [[Workspaces|Manual-Workspaces]], [[Projects|Manual-Projects]]

## Project area

Each open project is one tab in the tab row; click it to switch to that project. A project has pages, switched
from the right end of the menu bar, where the project's name stands before them: **Pages** (Input control, the
input list, the output list and Output control, side by side), **Workflow**, **Strip** and **Script**; **[[Storyboard|Manual-Storyboard]]** comes before them. The strip
and the script open the first time you pick them there, as from **View → Strip editor**, **View → Script editor**
or the Workflow map's **Text & bubbles** or **Script** card. With the Workspace tab in front the switch is not shown. A project taken
out into a window of its own (double-click its tab) shows its pages as tabs along its top instead.

→ [[Projects|Manual-Projects]]

## Action and Project Status panels

The panel on the right holds two groups:

- **Action** — a status line ("No job running" when idle), a progress bar showing
  percent complete (red if a render fails or is stopped), and a scrolling log that fills with
  per-slice detail, any warnings, and a summary when the render finishes. Right-click the log for
  copy / save / clear and to open the output or log folder.
- **Project Status** — a one-line status for the open project ("Ready" when
  there is nothing to report), and the **Stop** button, which is enabled only while a render is running.

The button in the panel's title bar folds it into a narrow column that still shows the job's status,
its progress, the project status and a stop button; the same button unfolds it. The panel comes back folded
or not as you left it.

![The Action and Project Status panels after a render](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/Action_Dock.png)

→ [[Rendering|Manual-Rendering]]

## Unsaved changes and the status bar

The only unsaved-changes indicator is the `*` after the filename in the title bar.

The status bar along the bottom shows short notices (a package exported, fonts added) for a few seconds, and on
its right the open chapter's warnings, such as a canvas profile that matches no page. **MCP enabled** there means
an [[AI assistant|Manual-AI-Assistant]] may connect.

<!-- TODO: confirm the full list of actions that mark a workspace dirty — profile edits,
     reordering inputs, a completed render. -->

## Panels and session state

**View → Workspace panel** and **View → Action panel** bring those panels back if you have closed them.

A workspace reopens the way you left it: the projects that were open come back, each with its strip
and script pages if they were open, the strip at the zoom you left it at, and with the page you left in
front, docked, tabbed or floating where
they were. This is remembered on
this computer for each workspace file, for your recent workspaces; a workspace that was moved or renamed opens with the
default layout. **Save As** carries the layout to the new file.

The main window opens at the size and place you left it, whichever workspace you open in it. It
cannot be made smaller than a project panel and its strip editor need, so opening a project never
resizes it; panels set side by side may widen it.

<!-- TODO: docks can be dragged, floated and re-docked (standard Qt behaviour) — confirm this
     is left at defaults and worth mentioning -->

---

**See also:** [[Menu reference|Manual-Menu-Reference]] · [[Projects|Manual-Projects]] · [[Rendering|Manual-Rendering]]
