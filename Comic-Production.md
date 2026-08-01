# Comic production

How a chapter actually gets made, from the iPad to the published episode.

> These pages describe **one way of working** — the author's. Platemaker imposes very little of
> it: folder layout, naming and where things live are your choice. What is written down here is
> the reasoning behind the choices, and the few places where the tool genuinely does care.

## The short version

```
Procreate (iPad)
    │  export pages as PNG
    ▼
Google Drive  ──sync──►  Google Drive for desktop (Windows)
    │
    ▼
Platemaker  ──render──►  output slices
    │
    ▼
Webtoon
```

## Why pages, not one long roll

The obvious question for a vertical-scroll comic is why draw separate pages at all instead of
one continuous strip — Platemaker joins them anyway.

Because the drawing app will not let you. Procreate caps a canvas at 16 384 px, so a
chapter-length roll is not possible even in principle. Layer count is the tighter limit in
practice: on an iPad Pro 5th generation, a 1600 × 7680 canvas allows about 53 layers, and at the
maximum 1600 × 16 384 that drops to roughly 36.

So you draw in page-sized chunks and let Platemaker do the joining. That is the whole reason the
virtual strip exists — see [[Concepts|Manual-Concepts]].

## The loop

1. Define your **canvas profiles** — one per page size you intend to draw at
2. **Generate templates** from them, once per workspace
3. Put the templates where the iPad can reach them
4. In Procreate, create a canvas at the profile's **absolute size** and import the template
5. Draw; export each finished page as PNG to Drive
6. Import into Platemaker whenever you like — the chapter does not have to be finished
7. Render, and look at the result
8. When the chapter is complete, render it one more time and upload

Steps 6 and 7 are worth repeating early and often. A render is cheap once the first one is done
— only what changed is redone — so there is no reason to wait until the end to find out that
pages are slicing badly.

## Watch the process

Short recordings of the whole thing, in order — not screenshots, but each step run start to
finish. The setup happens in **Platemaker**; the drawing happens in **Procreate**.

<!-- TODO: captions and order are inferred from filenames — correct any that are off. Import of
     inputs and the render are still to be recorded; add them to the "In Platemaker" group when
     ready. -->

### In Platemaker — set up

Create a workspace and a project:

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Create_Workspace_And_Project.mp4" controls width="100%"></video>

Create a canvas profile, then assign it to the project:

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Create_Canvas_Profile.mp4" controls width="100%"></video>

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Assign_Canvas_Profile.mp4" controls width="100%"></video>

Generate a template from the profile:

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Create_Template.mp4" controls width="100%"></video>

### In Procreate — draw

Create the canvas at the profile's absolute size:

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Create_Project.mov" controls width="100%"></video>

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Making_Projects.mov" controls width="100%"></video>

Import the template and draw underneath it:

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Apply_Template.mov" controls width="100%"></video>

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Drawing.mov" controls width="100%"></video>

Export the finished page:

<video src="https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Saving.mov" controls width="100%"></video>

> The **Platemaker** clips are `.mp4` and play everywhere. The **Procreate** clips are `.mov` and
> may not play in Firefox — worth re-exporting to `.mp4` (rename the `src` extension to match if
> you do).

## Where the effort actually goes

The recurring fight is **file size**, not layout. Individual JPEG slices rarely trouble the
2 MB per-slice cap, but the ~20 MB per-chapter budget can take several passes at different
compression settings before a chapter fits.

Platemaker does not measure this for you — see
[[Output profiles|Manual-Output-Profiles]] — so it is a render, check the folder, adjust,
render again loop.

<!-- TODO: add rough timings once you have run enough chapters to be confident in them. -->

## Pages in this section

| Page | Covers |
|---|---|
| [Procreate export](Comic-Production-Procreate-Export) | Canvas setup, layers, export settings, naming |
| [Google Drive setup](Comic-Production-Google-Drive-Setup) | Drive for desktop, and the drive-letter trap |
| [Workspace on Drive](Comic-Production-Workspace-On-Drive) | Keeping the workspace in a synced folder |
| [Chapter checklist](Comic-Production-Chapter-Checklist) | The routine, start to finish |
| [Publishing](Comic-Production-Publishing) | Getting slices onto the platform |

---

**See also:** [[Manual|Manual]] · [[Quick start|Manual-Quick-Start]] · [[Templates|Manual-Templates]]
