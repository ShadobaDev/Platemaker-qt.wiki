# Concepts

The vocabulary the rest of the manual assumes. Read this once and the other pages will
make sense.

## The vertical-scroll format

<!-- TODO: define the format — a single continuous strip read by scrolling, rather than discrete pages. Commonly called a webtoon, after the platform that popularised it. -->

Platemaker's core model is the **virtual strip**: your ordered input images are treated as
one tall image, scaled to a single target width, and then cut into fixed-height slices.
Nothing is processed page by page.

<!-- TODO: explain why this matters — panels that span a page boundary stay intact, and the slice count is minimised so there are fewer files to upload and reorder -->

## Workspace

<!-- TODO: a .platemaker.json file holding projects, canvas profiles, output profiles and their settings -->

→ [[Workspaces|Manual-Workspaces]]

## Project (chapter)

<!-- TODO: one project = one chapter or episode; holds its input files, assigned canvas profiles, output profile and output directory -->

→ [[Projects|Manual-Projects]]

## Input files and ordering

<!-- TODO: the source images; each carries an order value that decides its position in the strip; ordering is explicit, not alphabetical -->

→ [[Projects|Manual-Projects]]

## Canvas profile

<!-- TODO: describes a page size you draw at, plus margins. Platemaker matches each input image to a profile by its dimensions, which is why two profiles cannot share the same size. -->

→ [[Canvas profiles|Manual-Canvas-Profiles]]

## Output profile

<!-- TODO: describes what comes out — target width, slice height, file format, encoding options, starting file number -->

→ [[Output profiles|Manual-Output-Profiles]]

## Template

<!-- TODO: a PNG generated from a canvas profile, showing the canvas with its margin guides drawn on, to import into your drawing app -->

→ [[Templates|Manual-Templates]]

## Slices and the render

<!-- TODO: walk the pipeline in plain language — match each input to a canvas profile, crop margins, scale to target width, append to the strip, slice at the configured height, encode and write -->

→ [[Rendering|Manual-Rendering]]

## How the pieces relate

<!-- TODO: replace with a diagram once the wording above is settled -->

```
Workspace  (.platemaker.json)
├── Canvas profiles ────── generate ──► Templates  (<workspace>/templates/*.psd|*.png)
├── Output profiles
└── Projects (chapters)
    ├── input files (ordered)  ──┐
    ├── assigned canvas profiles │
    ├── selected output profile  ├──► render ──► output slices
    └── output directory  ───────┘
```

## Where your data is stored

| What | Where |
|---|---|
| Workspace | The `.platemaker.json` file you chose |
| Templates | `<workspace folder>/templates/` |
| Workspace fonts | `<workspace folder>/fonts/` — active while this workspace is open, see [[Workspaces|Manual-Workspaces]] |
| Rendered slices | The output directory set per project |
| Source images | Wherever they already are — Platemaker never moves or modifies them |

<!-- TODO: note that the workspace stores paths to inputs, not the images themselves, so moving the source folder breaks the link -->

---

**See also:** [[Quick start|Manual-Quick-Start]] · [[File statuses|Manual-File-Statuses]] · [[Main window|Manual-Main-Window]]
