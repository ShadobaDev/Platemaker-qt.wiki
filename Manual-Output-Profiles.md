# Output profiles

An output profile describes what comes out of a render — how wide, how tall each slice,
in what file format, and with what encoding settings.

![The Output tab](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-output-profiles/output-tab.png)

## What an output profile defines

<!-- TODO: overview sentence, then the sections below cover each setting -->

Output profiles live in the workspace and are shared by every project in it. Each project
selects one.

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

## Output format

<!-- TODO: PNG, JPEG, WebP — when each makes sense for line art versus painted work, and the file-size trade-off -->

## Format options

<!-- TODO: these controls change with the selected format; document each group -->

**JPEG** — quality (1–95), chroma subsampling (4:4:4, 4:2:2, 4:2:0), optimise, progressive.

<!-- TODO: explain subsampling in one line: 4:4:4 preserves colour detail and is safer for line art -->

**PNG** — compression level (0–9), interlaced.

**WebP** — quality (0–100), lossless, effort (0–6).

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

<!-- TODO: per project, on the Output tab — Select, Clear and Open buttons; the last used directory is remembered as the starting point -->

---

**See also:** [[Rendering|Manual-Rendering]] · [[Concepts|Manual-Concepts]] · [[File statuses|Manual-File-Statuses]] · [[Publishing|Comic-Production-Publishing]]
