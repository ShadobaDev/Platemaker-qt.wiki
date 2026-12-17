# Comic production

How a chapter actually gets made, from the iPad to the published episode.

> These pages describe **one way of working** — the author's. Platemaker imposes very little of
> it: folder layout, naming and where things live are your choice. What is written down here is
> the reasoning behind the choices, and the few places where the tool genuinely does care.

## The short version

```
Drawing app (iPad)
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

Because the drawing app will not let you. Procreate, for example, caps a canvas at 16 384 px, so
a chapter-length roll is not possible even in principle. Layer count is the tighter limit in
practice: on an iPad Pro 5th generation, a 1600 × 7680 canvas allows about 53 layers, and at the
maximum 1600 × 16 384 that drops to roughly 36.

So you draw in page-sized chunks and let Platemaker do the joining. That is the whole reason the
virtual strip exists — see [[Concepts|Manual-Concepts]].

## The loop

1. Define your **canvas profiles** — one per page size you intend to draw at
2. **Generate templates** from them, once per workspace
3. Put the templates where the iPad can reach them
4. In your drawing app, create a canvas at the profile's **absolute size** and import the template
5. Draw; export each finished page as PNG to Drive
6. Import into Platemaker whenever you like — the chapter does not have to be finished
7. Render, and look at the result
8. When the chapter is complete, render it one more time and upload

Steps 6 and 7 are worth repeating early and often. A render is cheap once the first one is done
— only what changed is redone — so there is no reason to wait until the end to find out that
pages are slicing badly.

## Watch the process

Short recordings of the whole thing, in order — not screenshots, but each step run start to
finish. The setup happens in **Platemaker**; the drawing happens in your **drawing app** on the
iPad.

<!-- Video spots marked "ATTACH →" below have no URL yet. In the GitHub wiki web editor, put the
     cursor on the blank line under each ATTACH comment, drag the named file in, and GitHub
     uploads it and inserts the video URL (same as the clips above). The two render screenshots
     are already embedded and need no attachment. -->

### In Platemaker — set up

Create a workspace and a project:

<!-- images/manual-quick-start/Create_Workspace_And_Project.mp4 -->
https://github.com/user-attachments/assets/39e5ee12-e559-4cc2-92a7-299346d78b5d

Create a canvas profile:

<!-- images/manual-quick-start/Create_Canvas_Profile.mp4 -->
https://github.com/user-attachments/assets/c151967e-91b5-454e-bfc4-db315f7b539a

Generate a template from the profile:

<!-- images/manual-quick-start/Create_Template.mp4 -->
https://github.com/user-attachments/assets/0d0eeccb-60e4-4117-aeb1-2bec0b84afa7

Assign canvas profile to the project

<!-- images/manual-quick-start/Assign_Canvas_Profile.mp4 -->
https://github.com/user-attachments/assets/412f249a-4bfe-48ca-a3c9-43ee8fe35755



### In the drawing app (iPad) — draw

Create the canvas at the profile's absolute size:

<!-- images/manual-quick-start/Create_Project.mov -->
https://github.com/user-attachments/assets/c9512ff5-8332-4fd7-834f-047393f4a97c

Import the template:

<!-- images/manual-quick-start/Apply_Template.mov -->
https://github.com/user-attachments/assets/b7fecce9-0820-4d07-90fd-ed5c03e0108b

Duplicate the canvas-with-template for each further page:

<!-- images/manual-quick-start/Making_Projects.mov -->
https://github.com/user-attachments/assets/acd0731f-8376-47fd-9d82-d7c1e8d2df86

Draw underneath the template:

<!-- images/manual-quick-start/Drawing.mov -->
https://github.com/user-attachments/assets/5693c8e7-4329-44c4-95d8-fbde8258bc57

Export the finished page:

<!-- images/manual-quick-start/Saving.mov -->
https://github.com/user-attachments/assets/fce72354-6fb6-4aaf-8a59-eb0cb1c7f179

### In Platemaker — render

Import the exported pages:

<!-- images/manual-quick-start/Import_Inputs.mp4 -->
https://github.com/user-attachments/assets/4eeb89e5-e4a6-4e25-8035-3f22a6bf0958

In the Output control box of the Pages tab, choose the output profile — the built-in preset is enough:

<!-- images/manual-quick-start/Select_Output_Profile.mp4 -->
https://github.com/user-attachments/assets/3527155b-2ca1-4233-9f70-4e6427775700

Set the output directory:

<!-- images/manual-quick-start/Select_Output_Directory.mp4 -->
https://github.com/user-attachments/assets/be1bcf1e-7873-42bb-a31a-fd67ab526923

Render:

<!-- images/manual-quick-start/Render.mp4 -->
https://github.com/user-attachments/assets/96f597b8-bd60-4911-ab2f-c2829b85dd7f

The output folder fills with numbered slices:

![The output folder after a render](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Populated_Output_Directory.png)

Each slice is the output profile's slice size — 800 × 1280 here:

![A slice's dimensions, 800 × 1280](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-quick-start/Output_Properties.png)

Delete a slice on disk and it shows red (**Missing**) when you reopen the project; rendering
again recreates it:

<!-- images/manual-quick-start/Delete_And_Rerender_Missing.mp4 -->
https://github.com/user-attachments/assets/384896bb-b1cb-4297-8d23-fd1a70ba4595

## Where the effort actually goes

The recurring fight is **file size**, not layout. Individual JPEG slices rarely trouble the
2 MB per-slice cap, but the ~20 MB per-chapter budget can take several passes at different
compression settings before a chapter fits.

Platemaker does not cap or warn, but since 1.4.0 the **render summary** reports the total output
size and the heaviest slice, so the loop is render, read the summary, adjust the profile, render
again — no adding up the folder by hand. See [[Output profiles|Manual-Output-Profiles]].

<!-- TODO: add rough timings once you have run enough chapters to be confident in them. -->

## Publishing to more than one platform

Since 1.4.0 this is a first-class workflow. Render a chapter for one platform, then right-click
its project and choose **New from this…**: the copy carries the same input pages and profile
links but none of the output, so you point it at a different output directory, switch its output
profile to another preset — Tapas, GlobalComix, and so on — and render again. The pages are drawn
once; each platform gets its own project, its own output profile and its own folder.

See [[Projects|Manual-Projects]] and [[Output profiles|Manual-Output-Profiles]].

## Pages in this section

| Page | Covers |
|---|---|
| [Drawing & export](Comic-Production-Drawing-Export) | Canvas setup, layers, export settings, naming |
| [Google Drive setup](Comic-Production-Google-Drive-Setup) | Drive for desktop, and the drive-letter trap |
| [Workspace on Drive](Comic-Production-Workspace-On-Drive) | Keeping the workspace in a synced folder |
| [Chapter checklist](Comic-Production-Chapter-Checklist) | The routine, start to finish |
| [Publishing](Comic-Production-Publishing) | Getting slices onto the platform |

---

**See also:** [[Manual|Manual]] · [[Quick start|Manual-Quick-Start]] · [[Templates|Manual-Templates]]
