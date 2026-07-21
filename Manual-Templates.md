# Templates

A template is a PNG generated from a canvas profile, showing the canvas at full size with
its margin guides drawn on. Import it into your drawing app and draw on top.

![The template manager](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-templates/template-manager.png)

## Why generate one

<!-- TODO: it guarantees you draw at exactly the dimensions the canvas profile expects, and shows where the margins are so nothing important lands in the crop -->

## The template manager

<!-- TODO: Templates → Manage templates; one row per canvas profile in the workspace; the three columns -->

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

<!-- TODO: note that the status tracks canvas dimensions and margins only — cosmetic slice-guide lines come from the output profile and do not make a template outdated -->

## Generating a template

<!-- TODO: select a row, press Generate; where the file is written; the confirmation message -->

## Generating all

<!-- TODO: skips anything already up to date; reports how many were generated and lists failures -->

## Regenerating

<!-- TODO: the overwrite confirmation, and how its wording differs for an up-to-date versus an outdated template -->

## Deleting a template

<!-- TODO: confirmation showing the full path; removes the file and clears the record; the profile itself is untouched -->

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

→ [[Procreate export|Comic-Production-Procreate-Export]]

---

**See also:** [[Canvas profiles|Manual-Canvas-Profiles]] · [[Concepts|Manual-Concepts]] · [[Menu reference|Manual-Menu-Reference]]
