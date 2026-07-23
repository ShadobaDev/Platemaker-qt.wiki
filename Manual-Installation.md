# Installation

How to get Platemaker running on your machine.

## System requirements

| | |
|---|---|
| Windows | 10 or 11, 64-bit |
| Linux | No package yet — build from source |
| macOS | Not supported |

Everything the application needs is inside the installer — `libplatemaker`, the libvips
runtime, Qt and its plugins. There is nothing to install separately and no `PATH` to
configure.

## Windows

Download the latest `Platemaker-<version>-Setup.exe` from the
[Releases page](https://github.com/ShadobaDev/Platemaker-qt/releases) and run it.

The installer asks for administrator rights, because it installs into Program Files, and
offers an optional desktop shortcut. It shows the licence — Platemaker is GPL-3.0 — which you
accept to continue. Beyond that and the Windows prompt there is nothing to decide. The
download is around 60 MB.

![The installer's licence step](https://raw.githubusercontent.com/wiki/ShadobaDev/Platemaker-qt/images/manual-installation/Installer.png)

### "Windows protected your PC"

Windows will show a blue SmartScreen warning the first time you run the installer. To get
past it: **More info → Run anyway**.

The warning appears because the installer is not code-signed. Signing certificates cost
money, and Platemaker does not earn any, so it stays unsigned for now. If that gives you
pause, the better reassurance is that the source is public: you can read exactly what the
application does, and build it yourself if you would rather not trust a binary. Platemaker
makes no network connections; the only links it contains point at GitHub.

## Linux

There is no Linux package. Building from source works — see
[[Development environment|Development-Environment]] and [[Building|Development-Building]].

## Updating

Run the new installer. It replaces the existing installation in place and closes Platemaker
first if it is running; there is no need to uninstall anything beforehand.

<!-- TODO: revisit once there is a second release and upgrade behaviour has actually been
     exercised. The intent is that workspaces from older versions keep working and preserve
     as much as possible; where something cannot be carried over, Platemaker says so and the
     affected projects may need a Refresh (F6). -->

## Uninstalling

Uninstall from **Settings → Apps** like any other Windows application.

Your workspaces, templates and rendered output are never touched — they live wherever you
put them, not in the installation directory.

---

**See also:** [[Quick start|Manual-Quick-Start]] · [[Troubleshooting|Manual-Troubleshooting]] · [[Building|Development-Building]]
