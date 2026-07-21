# About Platemaker

What Platemaker is, who it is for, and how its pieces fit together.

## What Platemaker is

<!-- TODO: two or three paragraphs. A desktop tool that handles both ends of the vertical-scroll comic workflow: canvas templates with margin guides before drawing, and scaling + slicing after. -->

## Who it is for

<!-- TODO: comic artists publishing in the vertical-scroll format, working solo or in a small team -->

## The problem it solves

<!-- TODO: describe the manual alternative — exporting pages, resizing by hand, slicing in an image editor, renaming files so they upload in order — and what Platemaker replaces -->

## How the pieces fit

Platemaker is split across two repositories:

| Component | Repository | Role |
|---|---|---|
| Platemaker GUI | [Platemaker-qt](https://github.com/ShadobaDev/Platemaker-qt) | The Qt 6 desktop application — this wiki documents it |
| `libplatemaker` | [PlateMaker](https://github.com/ShadobaDev/PlateMaker) | The processing library: pipeline, data models, serialisation |
| `platemaker-cli` | [PlateMaker](https://github.com/ShadobaDev/PlateMaker) | Command-line front end to the same library |

<!-- TODO: one paragraph on the split — the GUI holds no domain logic, everything happens in the library, which is why the two can be versioned separately -->

> The library and the CLI have their own documentation in the
> [PlateMaker](https://github.com/ShadobaDev/PlateMaker) repository. This wiki covers the
> desktop application only.

## Licensing

<!-- TODO: expand into a short table -->

- **Platemaker GUI** — GPL-3.0
- **libplatemaker** — LGPL-3.0-or-later, dynamically linked
- **Qt 6** — LGPL-3.0, dynamically linked
- **libvips** — LGPL-2.1-or-later, dynamically linked via libplatemaker
- **nlohmann/json** — MIT, compiled into libplatemaker

## Trademarks

WEBTOON is a trademark of WEBTOON Entertainment Inc. Platemaker is an independent tool and
is not affiliated with, sponsored by, or endorsed by any publishing platform.

Platform names appear in this wiki and in the application for one reason only: to identify
whose published specifications a given preset targets. The built-in **Webtoon Standard**
output profile is named that way because it encodes the dimensions that platform accepts —
it is a statement of intended purpose, not a claim of association. Platemaker does not
guarantee that any platform will accept a given file.

<!-- TODO: if presets for further platforms are ever added, list them here too -->

## Reporting a bug

<!-- TODO: what to include — version from Help → Version, OS, the log panel contents, a workspace file if shareable -->

Issues go to the [issue tracker](https://github.com/ShadobaDev/Platemaker-qt/issues).

---

**See also:** [[Home]] · [[Manual|Manual]] · [[Troubleshooting|Manual-Troubleshooting]] · [[Contributing|Development-Contributing]]
