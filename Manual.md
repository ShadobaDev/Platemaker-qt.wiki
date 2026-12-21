# Manual

The complete reference for the Platemaker desktop application — what every window, dialog
and control does.

## What this manual covers

<!-- TODO: scope statement. This manual documents the application. It does not teach comic craft, and it does not document libplatemaker or the CLI — those live in the PlateMaker repository. -->

For the author's own end-to-end process — iPad to published chapter — see
[[Comic production|Comic-Production]] instead.

## Start here

If you are new, read these three in order:

1. **[[Installation|Manual-Installation]]** — get the app running
2. **[[Quick start|Manual-Quick-Start]]** — first workspace to first render
3. **[[Concepts|Manual-Concepts]]** — the vocabulary the rest of the manual assumes

## Reference

| Page | Covers |
|---|---|
| [Main window](Manual-Main-Window) | Layout, panels, docks, status bar |
| [Workspaces](Manual-Workspaces) | Creating, opening and saving `.platemaker.json` |
| [Packages](Manual-Packages) | Exporting and opening a self-contained `.platemaker.zip` |
| [Projects](Manual-Projects) | Chapters, input files, ordering and sorting |
| [Canvas profiles](Manual-Canvas-Profiles) | Canvas dimensions, margins, assignment |
| [Templates](Manual-Templates) | Generating margin-guide PNGs to draw on |
| [Output profiles](Manual-Output-Profiles) | Slice size, format, encoding options |
| [Lettering](Manual-Lettering) | Line spacing, letter spacing, kerning, vertical text and a warp in the strip editor's Text panel |
| [Script](Manual-Script) | The chapter's text beside the strip: its file, importing, comparing, arrows and balloons made from it |
| [Script file format](Manual-Script-Format) | Every element and attribute of a script file, its schema, and how to write one by hand or with a language model |
| [AI assistant](Manual-AI-Assistant) | Letting an AI assistant on this computer read the workspace and write a script while you watch |
| [Rendering](Manual-Rendering) | Running, stopping and re-running the pipeline |
| [File statuses](Manual-File-Statuses) | What each tile badge means |
| [Menu reference](Manual-Menu-Reference) | Every menu action and keyboard shortcut |
| [Troubleshooting](Manual-Troubleshooting) | When something does not work |

## Conventions used in this manual

- Menu paths are written as **Menu → Action**.
- Control names are in **bold** and match the on-screen label exactly.
- File and folder paths are in `code`.
- The format is called a *vertical-scroll comic*; "webtoon" is used as the everyday name
  for it. Platform names appear only where a preset targets a specific platform's
  published specifications — see [[Trademarks|About]].
- Spelling is British throughout, matching the codebase.

**Who this is written for.** Someone who draws. It assumes you are comfortable with pixel
dimensions and image file formats, and it does not assume you know what chroma subsampling or a
compression effort level is — those get a line of explanation where they come up, not a lecture.

**What is described.** Current behaviour, always. Anything not yet working, or known to be
changing, is marked as such where it appears rather than quietly left out. Facts that come from
outside Platemaker — a publishing platform's size limits, say — carry the date they were last
checked, because they go stale without anyone touching this wiki.

---

**See also:** [[Home]] · [[About|About]] · [[Comic production|Comic-Production]]
