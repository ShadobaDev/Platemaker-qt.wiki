# Platemaker

Platemaker prepares and slices artwork for vertical-scroll comics — the format commonly
called a webtoon.

You describe the page sizes you draw at as canvas profiles. Platemaker then matches each
exported page to a profile by its pixel size, crops the margins away, joins the pages into
one continuous strip and slices that into upload-ready panels.

If you draw with margins, it will also generate a transparent template from a profile so you
can see, in your drawing app, exactly where those margins begin.

<!-- IMAGE: images/home/hero.png — the main window with a project open, tiles visible, ideally mid-render -->

---

## Where to go

| If you want to… | Start at |
|---|---|
| Install the app and learn what every control does | [Manual](Manual) |
| See how the author actually makes a chapter, end to end | [Comic production](Comic-Production) |
| Build Platemaker from source or contribute | [Development](Development) |
| Understand what Platemaker is and how it relates to `libplatemaker` | [About](About) |

## New here?

Three pages, in order, and you will have rendered your first chapter:

1. [[Installation|Manual-Installation]]
2. [[Quick start|Manual-Quick-Start]]
3. [[Concepts|Manual-Concepts]]

---

## Current version

<!-- TODO: keep this block in step with docs/CHANGELOG.md on every release -->

| Item | Value |
|---|---|
| Application | Platemaker GUI **1.1.0** |
| Requires | libplatemaker **0.2.1** or newer |
| Downloads | [Releases](https://github.com/ShadobaDev/Platemaker-qt/releases) |

---

**See also:** [[About|About]] · [[Manual|Manual]] · [[Troubleshooting|Manual-Troubleshooting]]
