# File statuses

Every tile carries a status badge. This page is the reference for what each one means and
what it implies for your next render.

![Output tiles showing an out-of-sync state](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-file-statuses/out-of-sync.png)

## How statuses are computed

<!-- TODO: explain that statuses are derived, not stored decisions — Platemaker compares what is on disk against what it recorded at the last render, using content hashes rather than timestamps -->

<!-- TODO: note that they are recalculated on opening a project and on Refresh -->

## Input statuses

| Status | Meaning | What it implies |
|---|---|---|
| **Pending** | Added but never processed | Will be included in the next render |
| **Processed** | Rendered, and the file is unchanged since | Nothing to do |
| **Modified** | The file exists but its content changed since the last render | Re-render to pick up the change |
| **Missing** | Recorded, but not found on disk | Restore the file or remove it from the list |

<!-- TODO: for Missing, cross-reference the common causes: moved folders, cloud sync not finished, renamed files -->

## Output statuses

| Status | Meaning | What it implies |
|---|---|---|
| **Done** | Up to date with the current inputs and settings | Ready to upload |
| **Desynchronized** | No longer matches the current inputs or settings | Re-render |

## "Out of sync" after a configuration change

<!-- TODO: this is the subtle one. Changing the output format, size or quality leaves the old files on disk, matching their own hashes — nothing looks wrong. Refresh detects the mismatch and flags still-Done outputs as out of sync. -->

<!-- TODO: list what counts as a configuration change: output format, target width, slice height, quality settings -->

## Refresh

<!-- TODO: what Refresh does and when to press it — after editing images outside the app, after changing output settings, after a cloud sync completes -->

<!-- TODO: note it does not modify the workspace; it only recomputes what is displayed -->

→ [[Projects|Manual-Projects]]

## Deciding what to do next

<!-- TODO: a short decision guide — which combinations of statuses mean "render", which mean "fix the files first", which mean "nothing to do" -->

---

**See also:** [[Rendering|Manual-Rendering]] · [[Projects|Manual-Projects]] · [[Troubleshooting|Manual-Troubleshooting]] · [[Workspace on Drive|Comic-Production-Workspace-On-Drive]]
