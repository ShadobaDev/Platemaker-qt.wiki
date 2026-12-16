# Canvas profiles

A canvas profile describes a page size you draw at, together with the margins Platemaker
should crop away.

![The canvas profile dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/canvas-profile.png)

## Do you need one at all?

No. A render works with no canvas profiles defined — each page is simply scaled to the
output width as it is read.

You want one when you need either of these:

- **Margins.** A profile is the only way to tell Platemaker that a border should be cropped
  off each page before it joins the strip.
- **Determinism.** With profiles defined, every page is matched by its exact pixel size and
  treated identically on every run, and the profile is what tells you the canvas size to set
  up in your drawing app.

## What happens when a page matches no profile

A page that matches no canvas profile is **not dropped**. It is rendered anyway — scaled to the
output width with no margin crop, exactly as a page is handled when the workspace has no profiles
at all — and its tile turns **cyan**, reading **"Processed (no canvas profile)"**. That colour
is the whole point: it makes obvious, at a glance, which pages went through without a profile,
rather than letting a mismatch pass silently.

So the two cases behave the same way in the output, and differ only in what the tile tells you:

| Situation | What happens | Tile |
|---|---|---|
| Workspace has no canvas profiles | Every page scaled to output width, no crop | Cyan — "Processed (no canvas profile)" |
| Page matches none of the assigned profiles | Same — rendered without margins | Cyan — "Processed (no canvas profile)" |
| A same-size profile exists but is **not assigned** to the project | Same — rendered without margins | Cyan, **and** the log warns, naming the unlinked profile |

The third row is worth acting on: if a profile of the right size exists in the workspace but was
never assigned to this project, the page is rendered without its margins **and** a warning names
the profile you probably meant to link. Assign it and re-render to get the crop.

> Genuinely **skipped** pages — violet, "Skipped" — are a different thing entirely: a file that
> is missing or fails to load. A size mismatch is no longer a skip. See
> [[File statuses|Manual-File-Statuses]].

<!-- Behaviour changed in libplatemaker 0.3.0 / GUI 1.2.0: unmatched pages used to be skipped and
     left out of the strip; they are now rendered implicitly and flagged cyan. -->

> **Since 1.2.0, adding a canvas profile never loses a page.** Introducing profiles to a project
> that rendered without them only changes which pages get *cropped*, not which get *included* —
> an unmatched page still renders, just without margins and flagged cyan.

> **Since 1.4.2, adding a profile only marks the pages it actually affects.** Creating a profile
> that matches no page in a project leaves that project up to date, instead of turning every tile
> amber with a "state cannot be confirmed" prompt. When a canvas change *does* affect pages, the
> reopen dialog is titled **Canvas profiles changed** and names each project with the exact page
> count it touches. (A project last rendered by an older build shows *needs one re-render to
> confirm* until its next render records each page's size.)

## What a canvas profile defines

![The Canvas Profile dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/Canvas_Profile_2S.png)

| Field | Meaning |
|---|---|
| **Profile name** | A label; it also becomes the template's filename. Names may repeat — see below |
| **Canvas size** — Width / Height | The page size in pixels (see *Safe area mode* below) |
| **Margins** — Top / Bottom / Left / Right | The border cropped off before the page joins the strip |
| **Resolution (dpi)** | The resolution you draw at, 300 by default. The template records it, so your drawing app sizes the canvas as intended; rendering works in pixels and ignores it |
| **Visual / margin colour** | The colour the margins are drawn in on a generated template |
| **Background colour** | The template's background; leave it empty for transparent |

The **Preview** on the right shows the shape and the resulting absolute pixel size.

A profile stores exactly two things that matter to the render: an **absolute canvas size** and
**margins**. Everything else is presentation.

Platemaker matches each incoming page to a profile by that absolute size — the page's own pixel
dimensions, exactly — and then crops the margins away. That is why two profiles cannot share an
absolute size, and why a canvas that is a few pixels off will not match.

## Safe area mode

The same two numbers can mean two different things, and this toggle decides which.

| Safe area mode | The Width/Height you type is… | The dialog tells you… |
|---|---|---|
| **Off** | the **absolute** canvas | the resulting **work area** (margins subtracted) |
| **On** | the **work area** you want to draw in | the resulting **absolute size** (margins added) |

The profile itself always stores the absolute size — the toggle only changes how your input is
interpreted, which is why it is a convenience rather than a stored property.

The pair below is the same profile with the same numbers typed (1600 × 7680) and 300 px margins,
differing only in the toggle:

**Safe area mode on** — you want to draw in 1600 × 7680, so the canvas must be 2200 × 8280:

![Safe area mode enabled](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/Canvas_Profile_3S_margin.png)

**Safe area mode off** — the canvas is 1600 × 7680, leaving 1000 × 7080 to draw in:

![Safe area mode disabled](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/Canvas_Profile_3S_margin_AbsoluteArea.png)

> Use safe area mode when you know the size you want to *draw at*. If you have been working at
> 1600 × 7680 because it scales and slices cleanly, turn it on, type those numbers, add your
> margins, and Platemaker tells you the canvas to create in your drawing app.

## Creating a profile

**Canvas → New canvas profile**, or **New…** in the Manage profiles dialog.

## Canvas dimensions

<!-- TODO: enter the size you actually draw at; must match the exported image exactly, so describe how to check an export's dimensions -->

## Why draw with margins at all

Margins are the part of the canvas that gets cropped away, so the obvious question is why draw
on a canvas bigger than what you publish. Two reasons, both practical.

**Room for pasted artwork.** If you paste images in to trace over, or compose a page from panels
drawn in a separate file, some drawing apps — Procreate among them — rasterise the moment you
paste. Scaling that up afterwards blurs it; scaling it down usually works but can glitch,
particularly on hatching and cross-hatching. Extra canvas means more of the pasted image survives intact and stays editable —
you can still nudge it later instead of having painted yourself into the corner.

**Room to overshoot the panel edge.** The panel has to end somewhere, but a raw sketch is
usually a little wider than the final frame. Drawing the *edge* of a panel is hard without
running past it, and if the panel is flush against the wall of the project it becomes
impossible. Margins give you that overshoot.

A worked example — the profile behind the screenshots above: a work area of 1600 × 7680 with
300 px on every side, giving an absolute canvas of 2200 × 8280.

![A canvas profile with margins](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/canvas-profile-margins.png)

Everything inside the margin is discarded at render time, so keep anything that must survive
within the work area. A generated template shows you exactly where that boundary falls — see
[[Templates|Manual-Templates]].

## Editing a profile

Double-click an assigned profile in the project, or use **Canvas → Edit active
profile** / **Manage profiles**.

While you edit, a small note under each field you changed gives the value the profile has saved
(*saved: 300*). **Revert** puts every field back to it, after asking. A duplicate has nothing saved
yet, so it shows neither.

If the change would make rendered pages come out differently, Platemaker asks before it saves. The
question lists every project it reaches, including projects with no window open, and says what its pages
will render with: the same profile with its new margins, another profile, or no profile at all. A profile
fits a page only when its canvas size is exactly the page's size, so in **safe area mode**, where the
margins are added to the canvas size, changing a margin makes the profile stop fitting the pages drawn
on it. **Cancel** returns to the dialog with your edits kept. Deleting a profile asks the same.

Once saved, an edit takes effect **immediately in every open project**: the profile lists refresh,
open strip editors show the new margins, and the pages it reaches turn **Out of sync**, all without
**Refresh files**. **Undo** takes it all back.

> Changing a profile's dimensions makes any template generated from it outdated. See
> [[Templates|Manual-Templates]].

## Assigning profiles to a project

Use the **Assign Canvas Profiles** button on the Pages tab. A project may have several
assigned, and each assigned profile appears in the list with an × to unassign it.

Because a project can hold more than one profile, a single chapter can mix page sizes freely:
as long as every page matches an assigned profile, their different sizes and margins are all
handled in one render. This is a supported, intended workflow — draw some pages at one size
and some at another, assign both profiles, and render once.

<!-- TODO: confirm what "leaving none assigned" does in the current build — see the "Do you
     need one at all?" section above; with no profiles in the workspace, matching is skipped
     entirely -->

<!-- IMAGE: images/manual-canvas-profiles/assign.png — the Assign Canvas Profiles button and
     the assigned-profile list with its × remove control -->

## Why two profiles cannot share dimensions

<!-- TODO: explain the conflict guard. Matching is by dimensions, so two profiles of the same size would be ambiguous. Describe the error dialog and how to resolve it. -->

## Managing profiles

**Canvas → Manage profiles** opens the workspace-wide list. Each change in it is saved at once, as
its own step: **Ctrl+Z** and **Ctrl+Y** undo and redo it while the list is open, and **Close** only
closes.

![The Canvas Profiles dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/Canvas_Profile_Edit.png)

| Button | Does |
|---|---|
| **New…** | Creates a profile |
| **Edit…** | Opens the selected profile in the Canvas Profile dialog |
| **Duplicate** | Makes an independent copy, named `… (copy)` |
| **Set active** | Marks the selected profile as active (★) |
| **Delete** | Removes the selected profile |
| **Generate template from selected…** | Generates a template for the selected profile without going through the template manager |

### The active profile

### Profiles with the same name

Names may repeat. Wherever profiles are listed, one that shares its name with a different profile
shows a chip with what sets it apart — *2000×8080*, *72 dpi* — and the tooltip lists every difference.
A profile identical in every setting to another of its name is marked **Duplicate**: a page matches
either the same way, so one is enough. Saving a profile identical to another asks first; it does not
refuse.

One profile in the workspace is the **active** one, shown with a ★ and named under the list.
This is what **Canvas → Edit active profile** acts on, so it is a shortcut rather than
a setting that affects rendering — matching is always by size, never by which profile is active.

## Deleting a profile

<!-- TODO: confirm the confirmation wording, what happens to projects that had the profile
     assigned, and whether the generated template file is removed or left behind -->

---

**See also:** [[Concepts|Manual-Concepts]] · [[Templates|Manual-Templates]] · [[Projects|Manual-Projects]] · [[Drawing & export|Comic-Production-Drawing-Export]]
