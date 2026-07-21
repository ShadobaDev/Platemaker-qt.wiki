# Canvas profiles

A canvas profile describes a page size you draw at, together with the margins Platemaker
should crop away.

![The canvas profile dialog](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-canvas-profiles/canvas-profile.png)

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

<!-- TODO: the Assign canvas profiles button; a project may use several; leaving none assigned means all workspace profiles are considered -->

## Why two profiles cannot share dimensions

<!-- TODO: explain the conflict guard. Matching is by dimensions, so two profiles of the same size would be ambiguous. Describe the error dialog and how to resolve it. -->

## Managing profiles

<!-- TODO: Canvas Profile → Manage profiles — the workspace-wide list, add / edit / delete -->

## Deleting a profile

<!-- TODO: confirmation; what happens to projects that had it assigned; what happens to its generated template -->

---

**See also:** [[Concepts|Manual-Concepts]] · [[Templates|Manual-Templates]] · [[Projects|Manual-Projects]] · [[Procreate export|Comic-Production-Procreate-Export]]
