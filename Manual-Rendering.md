# Rendering

Running the pipeline: turning your ordered input images into upload-ready slices.

![A render in progress](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/processing.png)

## Before rendering

<!-- TODO: turn into a short checklist the reader can actually run through -->

- Inputs are in the right order
- Every input matches an assigned canvas profile
- An output profile is selected
- An output directory is set

## Render current project

<!-- TODO: the Render button on the Output tab, or Process → Render current project (F5) -->

<!-- TODO: describe what gets locked during a render — output profile, output directory and image options are disabled until it finishes -->

## Render all projects (F6)

**Process → Refresh all projects**, or `F6`, renders every project in the workspace in one
sweep. The name says "refresh" but it renders — it is the closest thing to a render-all
button.

It is incremental, which is what makes it safe to run often:

- A project that is already up to date is **skipped**.
- A project where only some slices are affected re-renders **only those slices**.
- A project where a shared change touches everything — a title page added to the front, say —
  is re-rendered in full.

So the typical use is exactly that shared-change case: change something across every chapter,
press `F6` once, and Platemaker works out per project how much actually has to be redone.

You are asked to confirm any configuration change **once** for the whole sweep rather than
per project. The run is sequential — one project at a time, never in parallel — and finishes
with a summary: *N rendered, M skipped, K failed*.

> Do not confuse this with the per-project **Refresh** button on the Output tab. That one
> only re-scans files and repaints statuses; it renders nothing. See
> [[File statuses|Manual-File-Statuses]].

## Progress and the log

<!-- TODO: the progress bar counts output slices; the log records per-slice detail and any warnings from the library; output tiles appear live as each slice is written -->

→ [[Main window|Manual-Main-Window]]

## Stopping a render

<!-- TODO: the Stop button (the Render button becomes Stop), or Process → Stop (Esc) -->

<!-- TODO: describe cancellation behaviour — the run stops between slices rather than instantly -->

## Partial output

<!-- TODO: what remains on disk after a cancelled render, what status those slices carry, and what to do next -->

## Re-rendering only what changed

Platemaker does not blindly redo everything. When you render a project that has been rendered
before, it works out how little it can get away with:

- **Nothing changed** — the project is up to date, and the render is skipped with "nothing to
  render".
- **Some inputs changed, configuration did not** — only the slices affected by those inputs
  are re-rendered. Add a page near the end and just the last few output files are rewritten.
- **The configuration changed** — output format, size or quality — every slice has to be
  redone, so the whole project re-renders. This is also when the
  [out-of-sync warning](#the-out-of-sync-warning) appears.

This is what makes [Render all projects (F6)](#render-all-projects-f6) cheap to run: most
projects in a sweep either skip or touch only a handful of slices.

<!-- TODO: confirm the exact trigger boundary — this is drawn from render.cpp:186 (skip when
     up to date) and :270-289 (partial-slice filter when inputs all processed and config
     unchanged). Verify against real runs before treating it as settled. -->

## The out-of-sync warning

![The out-of-sync warning before a render](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/out-of-sync-warning.png)

<!-- TODO: when this dialog appears, what it is telling you, and what each button does -->

→ [[File statuses|Manual-File-Statuses]]

## Skipped pages

A render can finish successfully and still have left pages out. When that happens the project
ends in the **Require action** state with "Finished with N skipped page(s)", and the log names
each one:

```
[warn] Skipping (no matching canvas profile for 1600x5120): …/001_2.png
```

![The Action panel after a render with skipped pages](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/Action_Dock.png)

Here four pages were skipped for want of a matching profile; the render still saved every
other page and finished in the **Require action** state.

The usual cause is a page whose dimensions match no canvas profile —
see [[Canvas profiles|Manual-Canvas-Profiles]] for why, and
[[Troubleshooting|Manual-Troubleshooting]] for what to do. Pages are also skipped when the
file cannot be found or cannot be read.

> Check the summary line, not just the progress bar. Output numbering is continuous, so a
> chapter that is missing a page looks perfectly ordinary in the output folder.

This is the behaviour today. It is due to change — unmatched pages are intended to be
rendered rather than dropped, and flagged on the tile instead. See
[[Canvas profiles|Manual-Canvas-Profiles]].

## After the render

<!-- TODO: where files land, how they are named and numbered, and that the workspace is now modified and should be saved -->

<!-- TODO: mention checking output against the target platform's size limits before uploading -->

→ [[Publishing|Comic-Production-Publishing]]

---

**See also:** [[Output profiles|Manual-Output-Profiles]] · [[File statuses|Manual-File-Statuses]] · [[Projects|Manual-Projects]] · [[Troubleshooting|Manual-Troubleshooting]]
