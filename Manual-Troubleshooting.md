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

→ [[Workspaces|Manual-Workspaces]]

## A canvas profile will not assign to a project

<!-- TODO: two causes. Either the conflict guard is refusing a profile whose dimensions match one already assigned, or the workspace has duplicate identifiers and needs the repair above. -->

→ [[Canvas profiles|Manual-Canvas-Profiles]]

## A page is missing from the finished chapter

The render reported **Require action** and "Finished with N skipped page(s)".

A page is skipped when the workspace has at least one canvas profile and that page's pixel
dimensions match none of the profiles available to the project. The log line reads
`[warn] Skipping (no matching canvas profile for W×H): …` and names the file.

Three things to check, in order:

1. **Is the page the size you think it is?** The match is exact — a canvas a few pixels off
   will not match.
2. **Is the matching profile assigned to this project?** A profile of the right size that is
   not assigned does not count.
3. **Did you recently add your first canvas profile?** Before that, every page was accepted
   regardless of size.

→ [[Canvas profiles|Manual-Canvas-Profiles]]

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
