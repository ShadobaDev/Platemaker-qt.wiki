# Installation

How to get Platemaker running on your machine.

## System requirements

| | |
|---|---|
| Windows | 10 or 11, 64-bit |
| Linux | Ubuntu 24.04 or newer, Debian 13 or newer, 64-bit — experimental |
| macOS | Not supported |

Everything the application needs is inside the Windows installer — `libplatemaker`, the libvips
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

Windows will show a blue SmartScreen warning the first time you run the installer. To get past it:
**More info → Run anyway** (or right-click the downloaded file → **Properties → Unblock → OK**
before running).

The warning appears because the installer is not code-signed — a signing certificate costs money,
and this is a free open-source project, so it stays unsigned. That is expected for an unsigned
installer, not a sign the file is unsafe. And a low download count is not a reason to distrust it:
you do not have to take that on faith, because each release is verifiable.

### Verifying your download

Three independent checks, strongest last. None requires trusting Platemaker's word.

**1. Checksum (SHA-256)** — confirms the file is byte-for-byte what was published. Every release
ships a `SHA256SUMS.txt`; compare it with your file's hash:

```powershell
Get-FileHash .\Platemaker-<version>-Setup.exe -Algorithm SHA256
```

**2. Provenance — proof GitHub itself built it from this repository.** Every release carries a
GitHub **build-provenance attestation**: GitHub vouches that the file came out of this repo's
release workflow, and records the exact source commit it was built from. This is stronger than a
checksum, because you are not trusting a hash *we* published — GitHub is the witness.

- **In a browser, nothing to install:** open the
  [Attestations](https://github.com/ShadobaDev/Platemaker-qt/attestations) page. Each entry shows
  the file it covers (name + SHA-256), the **source commit**, and the **workflow** that produced
  it. If its SHA-256 matches your download's (from step 1), the attestation is about your file.
- **On the command line** with the [GitHub CLI](https://cli.github.com/) — one check for integrity
  and origin together:

  ```powershell
  gh attestation verify .\Platemaker-<version>-Setup.exe --repo ShadobaDev/Platemaker-qt
  ```

  `✓ Verification succeeded!` means the digest matches **and** the file was built by this repo's
  `release.yml`.

**3. Malware scan** — each installer is scanned on VirusTotal by the release workflow.

Beyond the binary: the source is public, so you can read exactly what the app does or build it
yourself, and Platemaker makes no network connections — the only links it contains point at GitHub. An
[[AI assistant|Manual-AI-Assistant]], if you let one in, reaches it through a local pipe on this computer.

Since 1.4.1 the executable and the bundled `libplatemaker.dll` also carry proper Windows version
metadata, so Explorer's **Details** tab shows a real product name, version and publisher rather
than blanks; and the app restricts its DLL search path at startup (application folder + System32
only), which closes a DLL-planting vector for an unsigned, DLL-heavy app. Neither changes the
SmartScreen prompt — they are defence-in-depth beneath it.

## Linux

> **Experimental.** The look and behaviour on Linux have had less use than on Windows. One thing is
> missing: *Export package…* does not pack a font installed only in the system, so add it to the
> workspace in **Tools → Fonts…** first. Tell us what is off in an [issue](https://github.com/ShadobaDev/Platemaker-qt/issues).

The [Releases page](https://github.com/ShadobaDev/Platemaker-qt/releases) has three packages. On Ubuntu and
Debian take the `.deb`; elsewhere, or to try Platemaker without installing it, the AppImage.

**`.deb`** — installs the program with an entry in the applications menu; apt adds the libraries it needs:

```bash
sudo apt install ./platemaker_<version>_amd64.deb
```

The `./` matters: without it apt looks for a package of that name in its repositories.

**AppImage** — one file, nothing to install. Allow it to run (right-click → **Properties → Executable as
Program**, or `chmod +x`), then double-click it.

**`.tar.gz`** — unpack it and run `./install.sh` in its folder. It installs for your user, into `~/.local`,
with a menu entry. If the system lacks a library, it says which package to install and changes nothing.

To verify a download, `sha256sum -c Platemaker-<version>-linux-SHA256SUMS.txt --ignore-missing` in its folder,
and `gh attestation verify` as on Windows.

## Updating

Run the new installer. It replaces the existing installation in place and closes Platemaker
first if it is running; there is no need to uninstall anything beforehand.

On Linux, install the new `.deb` or run the new `install.sh` the same way, or replace the AppImage file.

<!-- TODO: revisit once there is a second release and upgrade behaviour has actually been
     exercised. The intent is that workspaces from older versions keep working and preserve
     as much as possible; where something cannot be carried over, Platemaker says so and the
     affected projects may need a Refresh (F6). -->

## Uninstalling

Uninstall from **Settings → Apps** like any other Windows application. On Linux: `sudo apt remove platemaker`,
delete the AppImage, or delete what `install.sh` listed when it finished.

Your workspaces, templates and rendered output are never touched — they live wherever you
put them, not in the installation directory.

---

**See also:** [[Quick start|Manual-Quick-Start]] · [[Troubleshooting|Manual-Troubleshooting]] · [[Building|Development-Building]]
