# Troubleshooting

Symptoms, causes and fixes. If nothing here matches, open an
[issue](https://github.com/ShadobaDev/Platemaker-qt/issues).

## The application will not start

<!-- TODO: missing runtime DLLs on Windows; what the error dialog looks like; that a proper install should never hit this, so it usually means a copied or partially extracted folder -->

## If you are running an older version

These three are fixed. They are listed because an older build still shows them — check
**About → Version** first, and upgrade if you are behind.

**A workspace saves but will not reopen** *(fixed in libplatemaker 0.2.1)* — caused by
non-ASCII characters in the path.

> This looked like a Google Drive restriction, because Drive gives the folder a localised name —
> "Mój dysk" on a Polish account, for example. The cause was path encoding, not Drive.
> Non-ASCII paths have been supported since 0.2.1.

**Inputs stay amber after a successful render** *(fixed in libplatemaker 0.2.1)* — the same
cause. Statuses failed to update, so every render redid all the work and overwrote the output,
indefinitely.

**Duplicate profile identifiers** *(handled since 1.1.0)* — profiles created together in one
pass of the manage dialog could end up sharing an internal identifier. Platemaker now detects
this when loading a workspace, repairs it, and explains what changed. Afterwards some projects
may show as out of sync; render them or press `F6` to settle it.

**Camera photos render sideways, upside-down, or with a black band** *(fixed in 1.4.2)* — a
rotated phone/camera photo used to ignore its rotation tag and render wrong, sometimes split
across two files. Photos now render upright. See [[Rendering|Manual-Rendering]].

**A render aborts when the folder mixes photos and screenshots** *(fixed in 1.4.2)* — mixing
plain photos (RGB) with images that carry transparency (RGBA) used to kill the whole render. Such
a mix now renders through.

**Re-rendering fails with "unable to open for write" (Windows)** *(fixed in 1.4.2)* — an
intermittent read/write race, most visible on the Webtoon profile, aborted a re-render. Fixed.

**Windows 10: the window is a light/dark mix** *(fixed in 1.4.2)* — the forced dark theme left the
menu bar, docks and tabs light while dialogs stayed dark. The whole window now renders dark on
Windows 10.

→ [[Workspaces|Manual-Workspaces]]

## A canvas profile will not assign to a project

<!-- TODO: two causes. Either the conflict guard is refusing a profile whose dimensions match one already assigned, or the workspace has duplicate identifiers and needs the repair above. -->

→ [[Canvas profiles|Manual-Canvas-Profiles]]

## A page is missing from the finished chapter

Since 1.2.0 a size mismatch no longer drops a page, so a genuinely missing page means the file
itself could not be used. The tile is **violet** ("Skipped") and the render finishes in
**Require action**; the log names the file.

Check, in order:

1. **Is the file still there?** A Skipped tile means the file is missing or unreadable — moved,
   renamed, or not finished syncing from the cloud.
2. **Did the drive letter change?** If the workspace lives on Google Drive, a changed mount
   letter breaks every stored path at once — see
   [[Workspace on Drive|Comic-Production-Workspace-On-Drive]].

If instead a page came out **without its margins** — tile **cyan**, "Processed (no canvas
profile)" — that is not a missing page; it rendered, just uncropped. Assign a matching profile
and re-render. See [[Canvas profiles|Manual-Canvas-Profiles]].

→ [[File statuses|Manual-File-Statuses]]

## A render produces no output

<!-- TODO: checklist — no output directory set, no output profile selected, no inputs, or every input already up to date -->

## Output looks stale after changing the format

<!-- TODO: the old files still exist and still hash-match, so nothing looks wrong. Press Refresh; still-Done outputs are flagged out of sync. Then re-render. -->

→ [[File statuses|Manual-File-Statuses]]

## Files changed outside the application

<!-- TODO: press Refresh to re-scan; explain how Modified and Missing arise -->

## Cloud-sync problems

<!-- TODO: files not downloaded yet appear missing; a render started mid-sync reads incomplete files; two machines editing one workspace produces conflict copies -->

→ [[Workspace on Drive|Comic-Production-Workspace-On-Drive]]

## macOS

Not supported and not tested. Building from source may work but nothing is verified.

## Reporting a bug

<!-- TODO: what to include — the version from About → Version, your OS, the contents of the log panel, and the steps that reproduce it -->

---

**See also:** [[File statuses|Manual-File-Statuses]] · [[Rendering|Manual-Rendering]] · [[Installation|Manual-Installation]] · [[About|About]]
