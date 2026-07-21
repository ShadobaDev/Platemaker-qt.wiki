# Workspaces

A workspace is a single `.platemaker.json` file holding everything about one comic —
its chapters, profiles and settings.

## What a workspace holds

<!-- TODO: list it out — projects (chapters), canvas profiles, output profiles, per-project output directories and file statuses -->

<!-- TODO: state the recommendation explicitly: one workspace per series, not per chapter -->

## New workspace

<!-- TODO: Platemaker → New workspace; choosing where the file goes; why that location matters (templates are written next to it) -->

## Open

<!-- TODO: Platemaker → Open workspace; the file filter -->

## Open recent

<!-- TODO: how many entries are kept, and what happens when a recent file has moved or been deleted -->

## Save and Save As

<!-- TODO: Ctrl+S and Ctrl+Shift+S; what is written; that a successful render also updates stored hashes so saving afterwards matters -->

## Close

<!-- TODO: the unsaved-changes prompt; what closing does to open projects -->

## Reveal in Explorer

<!-- TODO: opens the folder containing the workspace file -->

## The `.platemaker.json` file

<!-- TODO: plain-text JSON, safe to back up and to keep in version control; that it stores paths to your images rather than the images themselves -->

> Moving or renaming your source image folders breaks the stored paths. Inputs will show
> as missing — see [[File statuses|Manual-File-Statuses]].

## Unsaved changes

<!-- TODO: what marks a workspace dirty — profile edits, reordering tiles, a completed render — and where the indicator appears -->

## Workspace repair notice

<!-- TODO: introduced in 1.1.0. When two profiles are found sharing an internal identifier, one is given a new one and a dialog explains what changed. Describe what the user should do afterwards: re-check affected projects and refresh. -->

<!-- IMAGE: images/manual-workspaces/repair-notice.png — the repair dialog -->

---

**See also:** [[Concepts|Manual-Concepts]] · [[Projects|Manual-Projects]] · [[Workspace on Drive|Comic-Production-Workspace-On-Drive]]
