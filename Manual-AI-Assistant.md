# AI assistant

An AI assistant on your computer, such as Claude Code, Gemini CLI or Codex, can work in the open
Platemaker while you watch: read the workspace, look at a window, write a chapter's script, letter and
style its balloons, manage presets, fonts, pages and profiles, and render. It
uses the **Model Context Protocol** (MCP), which these assistants speak. Platemaker is the MCP
server; the assistant is its client.

It is off until you turn it on, and it stays on this computer: Platemaker opens no network
connection. The assistant starts Platemaker with the word `mcp`, and that small process passes its
messages to the open window through a local pipe only your account can open.

## Turning it on

**Edit → Preferences…**, tab **AI assistant**:

- **Let an AI assistant on this computer connect to Platemaker** turns it on. The status bar then
  shows **MCP enabled**.
- **Read only: it may look, not change** lets the assistant read and look, never change anything.
- **Let it write files outside the workspace folder**, off by default, lets it write a file (a preset
  pack it exports, say) anywhere; off, it writes only inside the folder the workspace file is in. It
  reads files from anywhere either way.
- **Frame around its changes** is how long what the assistant changed stays framed in its colour
  (5 s by default; **None** for no frame).
- **Pause between its changes** is the least time between two of its changes, so you can follow
  them one by one (**None** by default: as fast as it sends them). It reads and looks without waiting.
- **Assistant** picks your assistant and shows how to connect it: a command for **PowerShell**, a
  command for **Bash**, and what to put in its **configuration file**, each with **Copy**. Paste one
  of them; you do not need all three. For an assistant not in the list, **Another MCP client** gives
  the program and the argument to enter in its own settings.

The commands name the Platemaker you are running. If you move or reinstall it, copy the command
again.

Some assistants remember the tools from the first connection: after updating Platemaker, reconnect
the assistant (in Claude Code, `/mcp`; in Hermes, `/reload mcp`).

## What the assistant can do

Reading, at any time, even while you work:

| Tool | Gives |
|---|---|
| `workspace` | The open workspace as Platemaker holds it now, unsaved changes included: its projects, their pages and objects, the profiles |
| `project` | One project's outline: its pages in order, and each page's objects (kind, place, text) |
| `object` | One object whole: a balloon's shape, tails, style and words, a picture, a mask |
| `view` | Where you are: the chapter in front, its page, and the objects selected on its strip, so *this balloon* means something |
| `page_picture` | A picture of one page with its objects, over a grid in tenths of the page, for finding where something is drawn (a page of a strip that is open) |
| `script_read` | A project's script, as its [[file format|Manual-Script-Format]] |
| `script_schema` | The schema a script follows |
| `presets` | The presets, yours and the built-in ones, and one preset's look |
| `fonts` | The workspace's own fonts, the ones the objects use, and those missing |
| `profiles` | The canvas and output profiles, and which ones each project uses |
| `render_status` | Whether a render runs and how far it is, and how the last one ended |
| `places` | The map of the application: the windows open, or every menu, tab, button and field of one, by the text you see on it |
| `screenshot` | A picture of the main window, or of another open window named by its title, as it is on screen |

`workspace_open` opens another workspace file, as **File → Open Workspace…** does. It needs no control,
but it is refused while an assistant is in control, and when the open workspace has unsaved changes
unless the assistant was told to discard them.

Changing, only while it is in control (below):

| Group | Tools | Does |
|---|---|---|
| Script | `script_write`, `strip_from_script`, `script_from_strip`, `script_bind`, `script_place` | Replaces a script; letters the strip from it, or brings it up to the strip, as **Sync strip** does; binds a script page to a strip page, and puts one text on the strip as dragging its text-box does: a balloon of its own where it is asked, or said in a balloon beside its other texts |
| Balloons and objects | `balloon_add`, `tail_set`, `words_set`, `balloon_fit`, `object_move`, `text_set`, `object_order`, `object_delete`, `object_write` | Adds a balloon fitted to its words; adds, aims or removes its tails; adds, moves, resizes or removes its text areas; fits it to its words, with room to spare if asked; moves, rewords, reorders, deletes an object; writes one whole (a shape, a style) |
| Styling | `style_set`, `preset_apply` | Changes part of a look on many objects at once; gives objects a preset's look |
| Presets | `preset_save`, `preset_delete`, `preset_rename`, `preset_pack_import`, `preset_pack_export` | Manages your presets and preset packs |
| Fonts | `font_add` | Adds font files to the workspace |
| Pages and render | `pages_add`, `pages_remove`, `pages_order`, `render` | Adds, removes and reorders a project's pages; starts a render, which stops to ask nothing |
| Profiles | `profiles_write`, `profile_delete`, `project_profiles`, `template_generate` | Writes and deletes canvas and output profiles, sets the ones a project uses, generates a template |
| Going to places | `go_to`, `window` | Opens a menu, a window or a page, or scrolls to a button, to show it to you or to make a picture of it: it presses nothing that changes anything; sizes, maximizes or closes a window |
| Showing | `show` | Brings a chapter's page forward, points at objects on the strip, or opens **Profiles**, **Manage presets** or **Fonts** |

Presets are Platemaker's, not the workspace's: a change to them is not undone with the assistant's
step, and it says so in its answer.

## While the assistant is in control

Before changing anything, the assistant **takes control**:

- Every window, the ones open and the ones that open meanwhile, gets a frame in the assistant's colour,
  and a bar in that colour over its title bar, naming the assistant and its process, with a **✕** that
  is HALT. The main window's bar has a larger **✕ HALT** button, and says the last thing it did:
  *Claude is controlling Platemaker — last wrote the script, 3 s ago*.
- **You cannot use Platemaker meanwhile**: clicks, keys and shortcuts do nothing. **HALT** and the
  **✕** on a window's bar always work.
- A window the assistant opens to show you something (**Profiles**, **Manage presets**, **Fonts**) stays
  open when it is done, for you to look at or carry on in.
- What it changes comes into view: the page it changed opens (the **Script** page, or the script beside
  the strip if *Sync strip* shows it there; the strip; the **Pages** page), and what it added or changed
  (text-boxes, objects, pages) lights up in its colour, fades, and stays framed for the time set in
  Preferences. What it removed is named in its answer. A profile, a preset or a font it changed is
  selected in its window.

The colour is the assistant's: Claude orange, Gemini light blue, ChatGPT and Codex green, Copilot
cyan, Hermes blue, one Platemaker does not know violet. It comes from what the assistant says it is,
so it is a courtesy, not a check.

When it is done, the assistant **releases control**. Everything it changed is one step in
**Edit → Undo**, named *AI: Claude* (or its name).

## Stopping it

- **HALT**, the **✕** on a window's bar, stops it at once and gives Platemaker back.
- Closing a window does the same, and closes nothing.
- If the assistant's connection drops, it is stopped as if you had pressed HALT.

When it is stopped this way and had changed something, Platemaker asks: **Keep the changes**, or
**Undo them**. A normal release asks nothing: undo it as any other step.

## When it is refused

- **Call take_control first**: it tried to change something without taking control.
- **Another assistant … is in control of Platemaker**: one assistant at a time.
- **Platemaker is busy: a dialog is open**: close the dialog, then ask again.
- **Opening a workspace** asks you nothing on the assistant's behalf: a file Platemaker cannot read, a folder open
  in another window or on another computer, or a folder holding several workspaces is refused, with why. Taking a
  folder over, or choosing which workspace to keep, you do yourself, with **File → Open Workspace…**.
- **The author is reviewing an import into this script**: finish the [[import|Manual-Script]] first.
- In **Read only**, the changing tools are not offered at all.
