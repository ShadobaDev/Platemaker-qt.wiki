# AI assistant (MCP server)

How an AI assistant reaches the running application, and how a tool is added. What the author sees
is in the manual: [[AI assistant|Manual-AI-Assistant]].

> **Status — built:** reading, a picture of a window, the script, the strip's objects and their
> styles, presets, fonts, pages, render, profiles, and the control session, on Windows and Linux.

## The way in

```
MCP client ──stdio──▶ Platemaker.exe mcp ──LocalPipe──▶ the open Platemaker ──▶ McpTools
 (Claude Code…)        (McpBridge)          (named pipe)      (McpServer)          (the tools)
```

- **The bridge** is the same executable started with the word `mcp` (`McpBridge::k_option`; a word,
  not `--mcp`: PowerShell drops a bare `--` before a `.ps1` shim). `app/main.cpp` hands it over
  before any `QApplication`. It forwards newline-delimited JSON-RPC (the MCP stdio transport) both
  ways, answers an error and exits when the application is not reachable, and exits with its
  connection, so it never holds `Platemaker.exe` open.
- **`LocalPipe`** (`mcp/localpipe*.cpp`) is the socket, not Qt Network, so the application links
  no network library. Windows: a named pipe whose DACL holds the current user's SID alone,
  `PIPE_REJECT_REMOTE_CLIENTS`, `FILE_FLAG_FIRST_PIPE_INSTANCE`; elsewhere a Unix socket, 0600, in
  `$XDG_RUNTIME_DIR`.
- **`McpServer`** listens only while **Preferences → AI assistant** has it on (`McpSettings`, in
  `QSettings` under `assistant/`), one line one message, answered on the GUI thread, so a tool may
  touch widgets. A connection's lines are queued and answered in order; a Write
  (`McpTools::changes()`) waits on a timer until `McpSettings::paceMs` has passed since the last one
  ended, so the window keeps drawing and HALT works meanwhile.
- **`McpTools`** is the protocol (`initialize`, `ping`, `tools/list`, `tools/call`) and the list of
  tools. It has no widgets and is tested in `tests/gui-unit-tests/test_mcp.cpp`.

## The tools, and who owns them

**`mcp/tools.json`** is everything the assistant is told: the instructions `initialize` gives, and
each tool's name, title (what the main window's bar says it did), kind, description and arguments, in the
order `tools/list` gives them. It is a resource of the executable (`:/mcp/tools.json`). The work of
a tool is bound to its name (`McpTools::bind()`) by whoever owns what it touches: `take_control`,
`release_control` and `screenshot` by `McpControl`, the rest by `MainWindow`, one file per group:
`assistant.cpp` (reading, showing, and what the groups share), `assistant_script.cpp`,
`assistant_objects.cpp`, `assistant_styles.cpp` (styles, presets and fonts), `assistant_pages.cpp`
(pages and render: a render runs as *Refresh all*'s batch, so nothing stops to ask),
`assistant_profiles.cpp` (profiles in the library's bundle form, a project's choice of them, templates). A tool declared with no work
is not offered; at start-up every mismatch between the manifest and the code is logged, and a debug
build stops on it.

A place on the strip is told in **fractions of its page**, 0 to 1 across and down, the grid
`page_picture` draws: the `project` outline, `object_move`, `tail_set`, `script_place`. An object's
placement is stored in fractions of the strip's width; `MainWindow::assistantPageAreas()` turns
one into the other, from the render's page sizes (`layoutPagesFromHeaders()`), so no strip has to
be open. `object` and `object_write` keep the file's own form, but for the elements' ids: they are
told as text in hex (`ElementId::toHex()`, as a script has them), since many clients read JSON's
numbers as doubles and would round them. `object_write` lays what it is given over the object
(`Assistant::withParts()`), so a part left out stays.

A file a tool could not write shows the author a message that blocks nothing, and makes the tool's
answer an error (`Project::filesUnwritten()`, `McpTools::setProblems()`).

A tool that writes a file names it by a path, a relative one from the workspace's folder
(`MainWindow::assistantPath()`): read from anywhere, written only inside that folder unless the
author ticks *Let it write files outside the workspace folder* (`McpSettings::writeAnywhere`).

A tool is **read**, **write** or **control** (`McpTools::Kind`). Read-only hides and refuses all but
Read. A Write runs only where the write gate (`McpControl::refusal()`) lets it: in the asking
assistant's session, with no modal dialog open. The assistant's own windows never count: it opens
them non-modally (`show()`, not `exec()`), so its answer is not held up and they do not refuse its
next write; a modal one can only be the author's, or one a tool raised, which carries the bar.

**The map** (`mcp/mcpplaces.*`, the `places` tool) is read from the live widgets, so it is always
what the application is: each menu entry, tab, button and field by its object name and the text the
author sees. A layout's own boxes are left out. A name is unique inside the place it stands in:
**every widget and menu entry made in code gets a `setObjectName()`**, and a part that stands several
times in a window (a tile, a card, a section) an accessible name too, which makes it a place with its
own buttons. `tests/mcp/check.py` fails on a place with no name and on a name given twice.

**Going and pressing.** `go_to` brings a place into view and uses it only when its maker marked it
`goesSomewhere()` (`widgets/placename`): it opens a window or a page of Platemaker's own and changes
nothing. Mark a new entry so when that is true of it. `press` uses any place, and is `"staged"` in the
manifest: offered only by a **stage**. A press is made after the tool's answer is sent, since a dialog
it opens waits in a loop of its own, and passes the lock alone (`McpControl::send()`).

**A stage** is a Platemaker started with `PLATEMAKER_MCP_STAGE` naming a folder: its settings are
kept there, its own data apart from yours, the assistant's access is on, and Qt's file and colour
dialogs stand in for the system's, which can be neither pictured nor pressed. Its `screenshot` is drawn
at twice the logical size, whatever the screen.

## The control session

`McpControl` is what the author sees and can do while an assistant changes something:

- **The lock:** an application-wide event filter swallows input; window-level events pass, so Qt
  keeps working. A Close the system sends (the author's X, Alt+F4) halts; one the application sends
  itself does not.
- **The frame and the bar:** each window on screen (`windowsOnScreen()`: by window type, since
  `Qt::Popup`'s flag holds `Qt::Window`'s bit), and each one shown during the session
  (`QEvent::Show`), is `dress()`ed in the agent's colour: a `Frame` inside it, and a bar
  (`Agent::describe()`, a ✕ that is HALT) over its title bar. The system draws the title bar, so
  the bar is a frameless `Qt::Tool` window the window owns, laid over it (`placeBar()`: from
  `frameGeometry()` to `geometry()`, kept on the screen, as a maximised window's frame starts above
  it) and moved with it. A window with no title bar has the bar across its top instead. The main
  window's bar also says what the assistant did last, and how long ago.
- **One step:** `History::beginGroup()` on every timeline makes the session's changes one undo
  step, *AI: <agent>*. HALT or a dropped connection ends the session first, then asks keep or undo.
- **Who it is:** only what the assistant tells — the client's name (`initialize`), else the
  optional `application` and `model` of `take_control`. No other process is looked at.

## Adding a tool

1. Declare it in `mcp/tools.json`, one argument per line, as the others are.
2. Bind its work where its owner is: a tool that reads or changes the workspace in its group's
   `mainwindow/assistant*.cpp`; one about the windows themselves, in `McpControl`.
3. Call what a hand edit calls: the same `History::edit`, the same refresh. A tool never writes a
   second way into the model.
4. Answer what the assistant needs, not the whole model: `project` is an outline and `object` one
   object, because a chapter's JSON is about 1 MB, mostly mask geometry.
5. A write shows its change: bring its view forward and light up what changed in
   `McpControl::sessionColour()`, framed for `McpSettings::markSeconds` (`showScriptChange()`).
6. Write the description for a model that has read nothing else: what it gives, what to call
   first, what it must not write (a script text's `id` is Platemaker's).
7. Check it in `tests/mcp/check.py` (what it changed, read back), and give it a prompt in
   `tests/mcp/prompts` when a model has to find it or use it well.

## Running it from a build directory

A client starts `Platemaker.exe` itself, outside Qt Creator, so the build directory needs the Qt
DLLs beside the executable. Once per build directory:

```
windeployqt --release --no-compiler-runtime --no-translations --skip-plugin-types generic,tls,networkinformation Platemaker.exe
```

(`--debug` for a Debug build.) While a client or the application runs, the linker cannot replace
`Platemaker.exe` (LNK1104): close Platemaker; the bridge goes with it.

## A second instance, for a test

`PLATEMAKER_MCP_SOCKET` names the socket instead of the per-user default, for the application and
its bridge alike: a Platemaker started with it listens beside the author's, and an MCP client whose
server entry sets it in `env` talks to that one only.

`tests/mcp` uses it, as a stage. Each run copies the demo (`tests/mcp/demo`: three pages, no objects, never
rendered; its workspace file is a template whose paths the copy fills in), starts the build given by
`--exe` (or `PLATEMAKER_EXE`) on it, and stops it by its process at the end. The copy and the
results go to `--work`, by default `mcp-test` beside the executable.

- **`check.py`**: the tools called as a client calls them, no model, and what they changed read back
  (placements within a named tolerance). Exits 1 on a failure. Run it after a change to a tool.
- **`prompts.py`**: the lists in `tests/mcp/prompts` through Claude Code (`claude -p`, Haiku by
  default) with Platemaker's tools only, on the demo opened and rendered first. Each prompt carries
  an `Expect:` line for the person reading the result; a model answers differently each time, so it
  passes or fails nothing. `--deferred` has the model find the tools by a tool search, as a client
  with many servers does: a tool it cannot find by its description shows up there. The tools'
  pictures (`screenshot`, `page_picture`) are written beside each transcript.

- **`digest.py`**: checksums of the balloon files and slices a fixed set of balloons (`balloons.json`)
  gives. Run on two systems, the outputs should be the same: a project must not change with where it
  is edited.

**The manual's pictures** are three of those lists, `manual-windows`, `manual-chapter` and
`manual-strip`: each prompt asks for one screen by what is written on it, and its `Picture:` line names
the file its last picture is kept under, in `<work>/<list>/pictures`. `--only NAME` makes one again.
Which go into the wiki's `images/` is the author's choice: look at each, a model may miss.
