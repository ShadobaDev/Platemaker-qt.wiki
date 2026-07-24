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

The **Action** panel tracks the run. The progress bar counts **slices**: how many have been
written against how many the run plans to write, as a percentage. The log records each slice as
it is saved, along with any warnings from the library, and output tiles appear in the Panels
list live rather than all at once at the end.

> The bar measures slices, not total work. Building the strip — loading, cropping and scaling
> every page — happens **before** the first slice exists, so a large chapter can sit at 0% for a
> while at the start. That is not a hang.

→ [[Main window|Manual-Main-Window]]

## Stopping a render

While a render runs, the **Render** button becomes **Stop**; **Process → Stop** and `Esc` do the
same thing.

Cancellation is cooperative — the run checks between slices rather than aborting mid-write — so
Stop takes effect at the next slice boundary rather than instantly. No file is left half-written.

## Partial output

Slices already written stay on disk; the run reports *Cancelled (partial output kept)*.

Nothing is wasted. Press **Render** again and Platemaker works out what is still missing, the
same way it does for any other re-render — see *Re-rendering only what changed* below.

## Re-rendering only what changed

Platemaker does not blindly redo everything. When you render a project that has been rendered
before, it works out how little it can get away with:

| What changed | What gets re-rendered |
|---|---|
| Nothing | Nothing — see below |
| An input's **content**, same pixel size | Only the slices that page feeds into |
| An input's **pixel size** | Everything downstream of it |
| Inputs added, removed or reordered | Everything downstream of the first change |
| The **configuration** — format, size, quality | Every slice |

The size rule is the one worth understanding: pages are joined into one strip before it is cut,
so changing a page's height shifts every slice after it. Redrawing a page at the same size only
disturbs the slices that page touches.

This is what makes [Render all projects (F6)](#render-all-projects-f6) cheap to run: most
projects in a sweep either skip entirely or rewrite a handful of files.

### Nothing to render

If nothing has changed, Platemaker says so and stops rather than redoing the work:

![Pressing Render on an up-to-date project](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/Action_Dock_Click_Render_After_Render.png)

> **Project is up to date — nothing to render.**

## Settings changed since the last render

When the configuration has moved on from what the existing output was rendered with,
Platemaker asks before doing the work, because the work is destructive:

![The settings-changed warning](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-rendering/out-of-sync-warning.png)

The dialog is titled **Settings changed since the last render** and tells you which project no
longer matches, plus what will happen to the files already in the output directory:

- **After a format or size change** — all slices are regenerated, **and previous output files
  that the new settings no longer produce are deleted**. Changing PNG to JPEG leaves the old
  `.png` files orphaned under names the new run never writes, so they are cleaned up.
- **After a canvas-only change** — all slices are regenerated in place; the filenames are the
  same, so nothing is deleted.

Answer **Yes** to proceed or **No** to leave the output alone; declining reports
*Render cancelled*. During a `F6` sweep you are asked **once**, and that answer applies to every
project in the run.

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

Slices are written to the project's output directory, named `output_001`, `output_002` and so
on, with the extension of the chosen format. The stem is fixed and cannot be changed; only the
**Start index** in the output profile moves the first number.

The numbering exists so that sorting the folder by filename gives you the upload order.

A completed render updates what the workspace records about your files, so **save** afterwards.

<!-- TODO: mention checking output against the target platform's size limits before uploading -->

→ [[Output profiles|Manual-Output-Profiles]], [[Publishing|Comic-Production-Publishing]]

<!-- TODO: mention checking output against the target platform's size limits before uploading -->

→ [[Publishing|Comic-Production-Publishing]]

---

**See also:** [[Output profiles|Manual-Output-Profiles]] · [[File statuses|Manual-File-Statuses]] · [[Projects|Manual-Projects]] · [[Troubleshooting|Manual-Troubleshooting]]
