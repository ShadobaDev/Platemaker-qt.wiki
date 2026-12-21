# AI assistant (MCP server)

How an AI assistant reaches the running application, and how a tool is added. What the author sees
is in the manual: [[AI assistant|Manual-AI-Assistant]].

> **Status — built:** reading, a picture of a window, writing the script, the control session.
> Balloons and the rest of the strip are not written yet (`docs/TODO.md`).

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
  `$XDG_RUNTIME_DIR` (written, not yet run on Linux).
- **`McpServer`** listens only while **Preferences → AI assistant** has it on (`McpSettings`, in
  `QSettings` under `assistant/`), one line one message, answered on the GUI thread, so a tool may
  touch widgets.
- **`McpTools`** is the protocol (`initialize`, `ping`, `tools/list`, `tools/call`) and the list of
  tools. It has no widgets and is tested in `tests/gui-unit-tests/test_mcp.cpp`.

## The tools, and who owns them

| Where | Tools |
|---|---|
| `mcp/mcpcontrol.cpp` | `take_control`, `release_control`, `screenshot` |
| `mainwindow/assistant.cpp` | `workspace`, `project`, `object`, `script_read`, `script_write`, `script_schema` |

A tool is **Read**, **Write** or **Control** (`McpTools::Kind`). Read-only hides and refuses all but
Read. A Write runs only where the write gate (`McpControl::refusal()`) lets it: in the asking
assistant's session, with no modal dialog open.

## The control session

`McpControl` is what the author sees and can do while an assistant changes something:

- **The lock:** an application-wide event filter swallows input; window-level events pass, so Qt
  keeps working. A Close the system sends (the author's X, Alt+F4) halts; one the application sends
  itself does not.
- **The frame and the banner:** a `Frame` on each window (`windowsOnScreen()`: by window type, since
  `Qt::Popup`'s flag holds `Qt::Window`'s bit), the banner with HALT, in the agent's colour.
- **One step:** `History::beginGroup()` on every timeline makes the session's changes one undo
  step, *AI: <agent>*. HALT or a dropped connection ends the session first, then asks keep or undo.
- **Who it is:** only what the assistant tells — the client's name (`initialize`), else the
  optional `application` and `model` of `take_control`. No other process is looked at.

## Adding a tool

1. Pick the owner: a tool that reads or changes the workspace goes in `mainwindow/assistant.cpp`; one
   about the windows themselves, in `McpControl`.
2. Call what a hand edit calls: the same `History::edit`, the same refresh. A tool never writes a
   second way into the model.
3. Answer what the assistant needs, not the whole model: `project` is an outline and `object` one
   object, because a chapter's JSON is about 1 MB, mostly mask geometry.
4. A Write shows its change: bring its view forward and light up what changed in
   `McpControl::sessionColour()`, framed for `McpSettings::markSeconds` (`showScriptChange()`).
5. Write the description for a model that has read nothing else: what it gives, what to call
   first, what it must not write (a script text's `id` is Platemaker's).

## Running it from a build directory

A client starts `Platemaker.exe` itself, outside Qt Creator, so the build directory needs the Qt
DLLs beside the executable. Once per build directory:

```
windeployqt --release --no-compiler-runtime --no-translations --skip-plugin-types generic,tls,networkinformation Platemaker.exe
```

(`--debug` for a Debug build.) While a client or the application runs, the linker cannot replace
`Platemaker.exe` (LNK1104): close Platemaker; the bridge goes with it.
