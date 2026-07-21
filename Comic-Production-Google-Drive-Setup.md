# Google Drive setup

Configuring Google Drive for desktop on Windows so Platemaker can work on synced files
without surprises.

## Install and sign in

<!-- TODO: Google Drive for desktop, not the old Backup and Sync; where to download; signing in with the account that holds the comic folders -->

<!-- IMAGE: images/comic-production-google-drive-setup/drive-preferences.png — the Drive for desktop preferences window -->

## Mirror or stream

This is the setting that matters most for Platemaker.

| Mode | Files are | Consequence |
|---|---|---|
| **Stream** | Kept in the cloud, downloaded on demand | <!-- TODO --> |
| **Mirror** | Kept as real local files, synced up | <!-- TODO --> |

<!-- TODO: state which one is used and why. Platemaker reads image data and computes hashes, so a file that has not been materialised locally behaves differently from one that has. -->

## The drive letter and the localised folder name

<!-- TODO: Drive mounts as a drive letter; the "My Drive" folder is localised by account language, so on a Polish account it is "Mój dysk" -->

> Paths containing non-ASCII characters — including `Mój dysk` — needed libplatemaker
> 0.2.1. On older builds this looked like a Drive restriction but was really path
> encoding. See [[Troubleshooting|Manual-Troubleshooting]].

<!-- TODO: note whether the drive letter is pinned, and what breaks if it changes between sessions -->

## Folder structure

<!-- TODO: the actual layout inside Drive — series, chapters, inputs, outputs -->

```
<!-- TODO: paste the real structure -->
```

## What to keep out of Drive

<!-- TODO: anything that should not be synced — scratch renders, caches, large intermediates — and why -->

---

**See also:** [[Workspace on Drive|Comic-Production-Workspace-On-Drive]] · [[Comic production|Comic-Production]] · [[Troubleshooting|Manual-Troubleshooting]]
