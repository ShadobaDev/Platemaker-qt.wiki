# Output profiles

An output profile describes what comes out of a render — how wide, how tall each slice,
in what file format, and with what encoding settings.

![The Output tab](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/Project_Output.png)

## What an output profile defines

Output profiles live in the workspace and are shared by every project in it. Each project
picks one from the **Output Profile** dropdown on its Output tab.

The profile controls the target width, the slice height, the file format and its encoding
options. The output *directory* is set per project, not stored in the profile — see
*Setting the output directory* below.

## Target width and slice height

<!-- TODO: target width — every input is scaled to this before joining the strip; slice height — where the strip is cut -->

The built-in **Webtoon Standard** preset uses **800 px** wide and **1280 px** tall,
matching the specifications published by that platform. Other platforms publish different
numbers — see *Targeting a different platform* below.

<!-- TODO: explain why fewer, taller slices are usually better: fewer files to upload and reorder -->

## Last-slice policy

The final slice is rarely exactly the full height. This setting decides what happens to it.

| Policy | Result |
|---|---|
| **Keep as is** | Saved at its natural, shorter height |
| **Pad white** | Extended to the full slice height with white |
| **Crop** | Discarded entirely |

<!-- TODO: recommend one and say why -->

## Output format and its options

The **Image format** dropdown in the Output tab's **Image options** box chooses the container,
and the controls beneath it change to match:

| Format | Options |
|---|---|
| **JPEG** | Quality (1–95), Subsampling (4:4:4 / 4:2:2 / 4:2:0), Optimize, Progressive |
| **PNG** | Compression (0–9), Interlaced |
| **WebP** | Quality (0–100), Lossless, Effort (0–6) |

<!-- TODO (temp/05): which format you actually ship and why (JPEG for painted work vs PNG for
     flat line art), the quality value you settle on, and a one-line explanation of subsampling
     — 4:4:4 keeps full colour detail and is safer for line art. -->

The same options are also editable through **Manage output profiles** — the Output tab's box
edits whichever profile the project has selected.

## Output file numbering

<!-- TODO: startIndex sets the first number, e.g. 1 gives output_001; useful when a chapter continues a numbering scheme -->

## Presets

<!-- TODO: what a preset is — shipped with the app, shared by every workspace, marked "(preset)" in the manage dialog, with Edit and Delete disabled -->

> A preset means the same thing in every workspace, so it cannot be edited. To change its
> settings, duplicate it first.

## Duplicating a preset

<!-- TODO: Duplicate makes an ordinary, fully editable copy -->

## Targeting a different platform

<!-- TODO: how to build a profile for another platform from its published specs — set width, slice height, format and a size ceiling. Note that Platemaker cannot guarantee acceptance; always check the platform's current requirements. -->

## Managing output profiles

<!-- TODO: Output Settings → Manage output profiles; add, edit, duplicate, delete -->

## Setting the output directory

The output directory is set per project, in the **Output directory** box on the Output tab:

- **Select directory** — pick where this project's slices are written; the chosen path is
  shown below the button
- **Open in explorer** — open that folder in the file manager
- **Clear** — forget the directory

<!-- TODO: confirm the last-used directory is remembered as the starting point for the next
     Select (the code reads a "lastOutputDir" setting) -->

## The rest of the Output tab

Below Image options the Toolbox has three buttons:

- **Go to input settings** — switch back to the Input tab
- **Refresh files** — re-scan and repaint statuses (see [[Projects|Manual-Projects]])
- **Render** — render this project (see [[Rendering|Manual-Rendering]])

---

**See also:** [[Rendering|Manual-Rendering]] · [[Concepts|Manual-Concepts]] · [[File statuses|Manual-File-Statuses]] · [[Publishing|Comic-Production-Publishing]]
