# Installation

How to get Platemaker running on your machine.

## System requirements

<!-- TODO: fill in as a table — OS versions, disk space, anything about GPU/RAM for large chapters -->

|OS|Description|
|---|---|
| Windows | <!-- TODO: 10/11, 64-bit --> |
| Linux | <!-- TODO: tested on Ubuntu 22.04 --> |
| macOS | Not supported — see [Troubleshooting](Manual-Troubleshooting) |

Everything the application needs, including `libplatemaker` and the libvips runtime, ships
inside the installer. There is no separate dependency to install.

## Windows — installer

<!-- TODO: step-by-step. Download the .exe from Releases, run it, SmartScreen warning (unsigned build) and how to get past it, install location, Start menu entry. -->

<!-- IMAGE: images/manual-installation/installer.png — the Inno Setup installer welcome page -->

## Windows — portable

<!-- TODO: if a ZIP build is published, describe unpacking it and running the .exe directly. Delete this section if only the installer is shipped. -->

## Linux

<!-- TODO: no package is published yet — point at Development-Environment and Development-Building for a source build, and note the libvips dependency -->

Until a Linux package is published, build from source — see
[[Development environment|Development-Environment]] and [[Building|Development-Building]].

## Verifying the installation

<!-- TODO: launch the app, check Help → Version shows the expected GUI and library versions, create a scratch workspace -->

## Updating

<!-- TODO: does the installer upgrade in place? Are workspaces forward-compatible? Note anything about the workspace repair notice appearing after an upgrade. -->

## Uninstalling

<!-- TODO: Windows Apps & Features entry; note that workspaces, templates and rendered output are never removed -->

---

**See also:** [[Quick start|Manual-Quick-Start]] · [[Troubleshooting|Manual-Troubleshooting]] · [[Building|Development-Building]]
