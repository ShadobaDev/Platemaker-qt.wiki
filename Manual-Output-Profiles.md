# Output profiles

An output profile describes what comes out of a render — how wide, how tall each slice,
in what file format, and with what encoding settings.

![The Output tab](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-projects/Project_Output.png)

<!-- IMAGE STALE: predates 1.2.0 — the output tiles still show ▲/▼ buttons (now hidden on
     output tiles) and the log shows "skipped" pages (unmatched pages now render cyan). Re-capture
     from a 1.2.0 build. -->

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

## The profile dialog

**Output → Manage output profiles → Edit…** opens the profile itself, where everything above
lives in one place:

![The Output Profile dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-output-profiles/Output_Profiles_Edit_Profile.png)

**Slicing** holds Target width, Slice height and Start index; **Output format** holds the format
and its options; **Last slice** is the tail policy below.

## Last slice — if shorter than slice height

The final slice is rarely exactly the full height. This setting decides what happens to it.

| Policy | Result |
|---|---|
| **Keep as-is** | Saved at its natural, shorter height |
| **Pad with white** | Extended to the full slice height with white |
| **Crop** | The tail is discarded entirely |

**Use Keep as-is.** It publishes the tail at its real height, which is what you almost always
want. Pad with white only adds blank space at the end of your chapter, and Crop silently throws
away the last piece of artwork — there is no known case where that is the right answer.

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

## Managing output profiles

**Output → Manage output profiles** opens the workspace-wide list, with the same
New / Edit / Duplicate / Set active / Delete controls as canvas profiles, and a ★ marking the
active profile.

![The Output Profiles dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-output-profiles/Output_Profiles_Edit.png)

<!-- IMAGE STALE: this shot predates 1.2.0 and shows two "Webtoon Standard" entries. Since
     presets are no longer persisted, the list now shows a single "Webtoon Standard (preset)".
     Re-capture from a 1.2.0 build. -->

## Presets

Some profiles ship with the application rather than belonging to your workspace. **Webtoon
Standard** is one — 800 px wide, 1280 px slices, **JPEG** at quality 90, 4:4:4. It is listed
with a `(preset)` marker, and its **Edit** and **Delete** buttons are disabled; hovering either
explains why.

> A preset is shared by every workspace, so it has to mean the same thing everywhere. That is
> why it cannot be edited.

The same guard applies to the other way in: **Output → Edit active output profile** on a preset
tells you it is built-in and cannot be edited, rather than opening the dialog.

To get a version you can change, select the preset and press **Duplicate**. The copy is an
ordinary profile — fully editable, belonging to your workspace, and free to diverge.

### How presets are stored

Since 1.2.0 a preset is **never saved into your workspace**. It lives in the application, and the
workspace only references it by a stable id. This has two useful consequences:

- You will not end up with a stray copy of a preset cluttering your profile list, or two entries
  of the same name — a problem older versions could produce.
- Opening a workspace made by an older build **migrates** it: a stored copy of a preset is
  dropped and anything pointing at it is relinked to the built-in; a profile that had diverged
  from the preset keeps its own settings under a fresh identity; a profile of yours that merely
  resembles a preset is left untouched.

Nothing is lost in migration — a profile you customised stays exactly as you set it.

## Targeting a different platform

<!-- TODO: how to build a profile for another platform from its published specs — set width, slice height, format and a size ceiling. Note that Platemaker cannot guarantee acceptance; always check the platform's current requirements. -->

## File size is not checked

Platemaker cares that the files exist and match the profile's settings. It does **not** check
how much they weigh.

That matters because publishing platforms cap file size — the first chapter behind this project
was shipped as JPEG specifically to stay under a 20 MB per-chapter limit. Until size reporting
exists, check the output folder yourself before uploading, and if it is too heavy, lower the
JPEG quality or switch format and re-render.

→ [[Publishing|Comic-Production-Publishing]]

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
