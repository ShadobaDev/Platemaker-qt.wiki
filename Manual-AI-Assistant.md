# AI assistant

An AI assistant on your computer, such as Claude Code, Gemini CLI or Codex, can work in the open
Platemaker: read the workspace, look at a window, and write a chapter's script while you watch. It
uses the **Model Context Protocol** (MCP), which these assistants speak. Platemaker is the MCP
server; the assistant is its client.

It is off until you turn it on, and it stays on this computer: Platemaker opens no network
connection. The assistant starts Platemaker with the word `mcp`, and that small process passes its
messages to the open window through a local pipe only your Windows account can open.

## Turning it on

**Edit → Preferences…**, tab **AI assistant**:

- **Let an AI assistant on this computer connect to Platemaker** turns it on. The status bar then
  shows **MCP enabled**.
- **Read only: it may look, not change** lets the assistant read and look, never change anything.
- **Frame around its changes** is how long what the assistant changed stays framed in its colour
  (5 s by default; **None** for no frame).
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
| `script_read` | A project's script, as its [[file format|Manual-Script-Format]] |
| `script_schema` | The schema a script follows |
| `screenshot` | A picture of the main window, or of another open window named by its title, as it is on screen |

Changing, only while it is in control (below):

| Tool | Does |
|---|---|
| `script_write` | Replaces a project's script with the one it gives |

Balloons and the rest of the strip are not written yet.

## While the assistant is in control

Before changing anything, the assistant **takes control**:

- Each window gets a frame in the assistant's colour, and a banner names it and the last thing it did:
  *Claude is controlling Platemaker — last wrote the script, 3 s ago*.
- **You cannot use Platemaker meanwhile**: clicks, keys and shortcuts do nothing. The **HALT** button
  on the banner always works.
- What it changes comes into view: after a script is written, the project's **Script** page opens
  (or the script beside the strip, if *Sync strip* shows it there), the text-boxes it added or
  changed light up in its colour, fade, and stay framed for the time set in Preferences. The ones it
  removed are named in its answer.

The colour is the assistant's: Claude orange, Gemini light blue, ChatGPT and Codex green, Copilot
cyan, Hermes blue, one Platemaker does not know violet. It comes from what the assistant says it is,
so it is a courtesy, not a check.

When it is done, the assistant **releases control**. Everything it changed is one step in
**Edit → Undo**, named *AI: Claude* (or its name).

## Stopping it

- **HALT** stops it at once and gives Platemaker back.
- Closing a window does the same, and closes nothing.
- If the assistant's connection drops, it is stopped as if you had pressed HALT.

When it is stopped this way and had changed something, Platemaker asks: **Keep the changes**, or
**Undo them**. A normal release asks nothing: undo it as any other step.

## When it is refused

- **Call take_control first**: it tried to change something without taking control.
- **Another assistant … is in control of Platemaker**: one assistant at a time.
- **Platemaker is busy: a dialog is open**: close the dialog, then ask again.
- **The author is reviewing an import into this script**: finish the [[import|Manual-Script]] first.
- In **Read only**, the changing tools are not offered at all.
