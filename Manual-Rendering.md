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

## Rendering several chapters

There is no render-everything action. Each project is rendered on its own.

> **`F6` is not "render all".** Despite its position in the Process menu, **Refresh all
> projects** (`F6`) only re-scans every project against disk and updates its statuses. It
> starts no render. See [[Menu reference|Manual-Menu-Reference]].

<!-- TODO: describe the practical routine for a batch — open each chapter, check statuses, render, move on -->

## Progress and the log

<!-- TODO: the progress bar counts output slices; the log records per-slice detail and any warnings from the library; output tiles appear live as each slice is written -->

→ [[Main window|Manual-Main-Window]]

## Stopping a render

<!-- TODO: the Stop button (the Render button becomes Stop), or Process → Stop (Esc) -->

<!-- TODO: describe cancellation behaviour — the run stops between slices rather than instantly -->

## Partial output

<!-- TODO: what remains on disk after a cancelled render, what status those slices carry, and what to do next -->

## Re-rendering only what changed

<!-- TODO: Platemaker can restrict a run to specific slices rather than redoing everything. Explain when this happens and what triggers a full render instead. -->

## The out-of-sync warning

![The out-of-sync warning before a render](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/out-of-sync-warning.png)

<!-- TODO: when this dialog appears, what it is telling you, and what each button does -->

→ [[File statuses|Manual-File-Statuses]]

## Skipped pages

A render can finish successfully and still have left pages out. When that happens the project
ends in the **Require action** state with "Finished with N skipped page(s)", and each skipped
file is named in the log.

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
