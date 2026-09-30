# Templates

A template is a transparent PNG generated from a canvas profile, at that profile's full
absolute size, with the margins filled in semi-transparently.

It is a margin overlay, nothing more. You import it into a canvas you have already created
at the profile's absolute size, and it shows you where the margins begin.

![The template manager](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-templates/template-manager.png)

## When you need one

**Only if your canvas profile defines margins.** A template generated from a profile with no
margins is an empty transparent image the size of the canvas — correct, but of no use to
anybody.

If you do draw with margins, the template is what tells you where they are. Without it you
would be guessing at the boundary of the area that survives the render, and anything you
place inside a margin is cropped away.

The usual sequence:

1. Define the canvas profile in Platemaker, with its margins
2. Generate its template
3. In your drawing app, create a canvas at the profile's **absolute size**
4. Import the template into that canvas and keep it on its own layer
5. Draw underneath it, keeping anything that matters clear of the shaded margins

<!-- TODO: add the practical note about hiding or deleting the template layer before export -->

> Templates play no part in matching. Platemaker matches your exported page to a canvas
> profile by the page's own pixel dimensions — whether or not a template was ever generated.
> See [[Canvas profiles|Manual-Canvas-Profiles]].

## The template manager

<!-- TODO: Canvas → Templates…; one row per canvas profile in the workspace; the three columns -->

| Column | Shows |
|---|---|
| Canvas profile | The profile this template belongs to |
| Status | Whether the template is current — see below |
| Generated | When it was last written |

## Status column

| Status | Meaning | What to do |
|---|---|---|
| **Not generated** | No template exists for this profile yet | Generate it |
| **Up to date** | The template matches the profile's current canvas | Nothing |
| **Outdated** | The profile's canvas changed after the template was made | Regenerate |
| **File missing** | The template was recorded but the file is gone from disk | Regenerate |

Status tracks the **canvas only** — its dimensions and margins. Nothing in your output profile
affects it, because a template contains nothing derived from the output profile.

## Generating a template

Select a row and press **Generate**. There is a second way in that skips this dialog
entirely: **Generate template from selected…** in **Canvas → Manage profiles…**.

<!-- TODO: confirm the exact button label in the template manager and the confirmation message -->

> A template shows your margins and nothing else. It carries no slice guides — that was an
> early idea that was dropped, so where the strip gets cut is not represented on the template.

## Generating all

<!-- TODO: skips anything already up to date; reports how many were generated and lists failures -->

## Regenerating

<!-- TODO: the overwrite confirmation, and how its wording differs for an up-to-date versus an outdated template -->

## Deleting a template

Clears the record — the profile itself is untouched — but the file is not removed immediately, so
the delete stays undoable. Platemaker removes unused template files (and unused overlay files)
the next time the workspace opens. See [[Workspaces|Manual-Workspaces]].

## Where templates are stored

Templates live in a `templates` folder next to your workspace file:

```
<folder containing your .platemaker.json>/
└── templates/
    └── <profile name>.png
```

<!-- TODO: note the filename is derived from the profile name with unsafe characters stripped -->

The **Open folder** button opens this directory in your file manager.

## Using a template in your drawing app

<!-- TODO: generic guidance here; the Procreate specifics belong on the Comic production page -->

→ [[Drawing & export|Comic-Production-Drawing-Export]]

---

**See also:** [[Canvas profiles|Manual-Canvas-Profiles]] · [[Concepts|Manual-Concepts]] · [[Menu reference|Manual-Menu-Reference]]
