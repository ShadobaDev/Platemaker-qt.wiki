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

This depends entirely on whether the workspace has **any** canvas profiles, and the two
cases behave very differently.

| Workspace | A page whose size matches no profile |
|---|---|
| No canvas profiles at all | Matching is never attempted. Every page is scaled to the output width and included. |
| One or more canvas profiles | The page is **skipped** — left out of the strip entirely. |

A skipped page is not a silent failure, but it is not an error either. The render runs to
completion, the log records `Skipping (no matching canvas profile for W×H)`, and the project
finishes in the **Require action** state with a "Finished with N skipped page(s)" message.
Your output is complete-looking and numbered continuously — it is simply missing a page.

> **Adding your first canvas profile changes how every page is treated.** Until a workspace
> has one, everything is accepted. From the moment it has one, any page that does not match a
> profile is dropped. If you introduce profiles to an existing project, check the render
> summary rather than assuming it behaved as before.

There is a second way to hit this. A profile of exactly the right size can exist in the
workspace and still not match, if it has not been **assigned to this project**. Assigned
profiles are searched first and are final; an unassigned one of the right dimensions does not
rescue the page. If a page is being skipped and you are certain a profile matches its size,
check the assignment before anything else.

### Planned change

Dropping the page is being reconsidered, because a chapter published with a page missing is a
worse outcome than a page published without its margins cropped.

| | Today | Intended |
|---|---|---|
| Unmatched page | Skipped — left out of the strip | Rendered *implicitly*: scaled to the output width, no margin crop |
| How you find out | A count in the render summary, and a line in the log | The input tile itself is flagged, so it is visible in the grid |
| Profile exists but is unassigned | Skipped, same as any other miss | Likely to stay prominent — it is a one-click fix, and worth telling you about plainly |

Until that lands, the behaviour described above is what you get. Tracked in the library's
`docs/TODO.md`; the change also amends the specification, which currently defines skipping as
the intended outcome.

## What a canvas profile defines

<!-- TODO: name, canvas width and height, margins per side, and the safe-area hint -->

<!-- TODO: explain the matching model — Platemaker looks at each input image's pixel dimensions and finds the profile with those dimensions. This is how it knows what to crop. -->

## Creating a profile

<!-- TODO: Canvas Profile → New canvas profile -->

## Canvas dimensions

<!-- TODO: enter the size you actually draw at; must match the exported image exactly, so describe how to check an export's dimensions -->

## Margins and the safe area

<!-- TODO: what the four margin values do — the border cropped off before the page joins the strip; why you draw with margins (bleed, guides, notes outside the live area) -->

![Margin guides on a canvas profile](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/canvas-profile-margins.png)

## Editing a profile

<!-- TODO: double-click an assigned profile in the project, or use Canvas Profile → Edit active profile / Manage profiles -->

> Changing a profile's dimensions makes any template generated from it outdated, and can
> make already-rendered output stale. See [[Templates|Manual-Templates]].

## Assigning profiles to a project

Use the **Assign Canvas Profiles** button on the Input tab. A project may have several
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

<!-- TODO: Canvas Profile → Manage profiles — the workspace-wide list, add / edit / delete -->

## Deleting a profile

<!-- TODO: confirmation; what happens to projects that had it assigned; what happens to its generated template -->

---

**See also:** [[Concepts|Manual-Concepts]] · [[Templates|Manual-Templates]] · [[Projects|Manual-Projects]] · [[Procreate export|Comic-Production-Procreate-Export]]
