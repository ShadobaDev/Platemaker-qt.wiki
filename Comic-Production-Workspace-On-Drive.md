# Workspace on Drive

Keeping the Platemaker workspace inside a synced folder — what works, and the rules that
keep it from breaking.

## Where the workspace file lives

<!-- TODO: the exact location of the .platemaker.json and why it sits there -->

Remember that the folder holding the workspace file also becomes the home for generated
templates — see [[Templates|Manual-Templates]].

## Where inputs and outputs live

<!-- TODO: relative to the workspace file; whether outputs are synced or kept local, and the reasoning -->

## Keeping paths stable

<!-- TODO: the workspace stores absolute paths to input images. Anything that changes those paths — a different drive letter, a renamed folder, a second machine with a different account language — makes inputs show as missing. -->

→ [[File statuses|Manual-File-Statuses]]

## One machine at a time

<!-- TODO: state the rule plainly. The workspace is a single JSON file; two machines editing it produces a conflict copy rather than a merge. -->

## Waiting for sync

<!-- TODO: before a render, confirm the inputs are fully downloaded; after a render, confirm the outputs finished uploading before touching them elsewhere. Note how to tell from Drive's status icons. -->

<!-- IMAGE: images/comic-production-workspace-on-drive/sync-status.png — Explorer showing Drive's per-file sync status icons on a chapter folder -->

> A render started while files are still syncing can read an incomplete image. If a chapter
> renders oddly, check sync status first, then press **Refresh**.

## Recovering from a conflict

<!-- TODO: what a Drive conflict copy of the workspace looks like, how to tell which one is current, and how to recover without losing chapter records -->

## Backups and version history

<!-- TODO: Drive keeps file versions — how far back, and how to restore a previous workspace. Note that the workspace is plain JSON, so it is also a good candidate for git. -->

---

**See also:** [[Google Drive setup|Comic-Production-Google-Drive-Setup]] · [[Workspaces|Manual-Workspaces]] · [[Troubleshooting|Manual-Troubleshooting]]
