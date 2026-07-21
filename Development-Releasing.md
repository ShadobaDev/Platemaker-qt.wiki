# Releasing

Cutting a release of the Platemaker GUI.

## Versioning

<!-- TODO: where the version number is defined, the scheme used, and how it relates to the required libplatemaker version -->

<!-- TODO: note the minimum library version is enforced at configure time since 1.1.0, so bumping it is a deliberate step -->

## Updating the changelog

<!-- TODO: docs/CHANGELOG.md, the Added / Changed / Fixed structure, and the house style — entries written from the user's point of view, not the commit's -->

## Building the artifacts

<!-- TODO: the release build configuration, and the installer target -->

```bash
cmake --build build/<kit-name> --target installer
```

→ [[Building|Development-Building]]

## The installer

<!-- TODO: Platemaker.iss — what it bundles, where it writes, the Start menu entry, and what it deliberately leaves alone on uninstall -->

<!-- TODO: note the unsigned-binary SmartScreen warning and whether anything is done about it -->

## Tagging and publishing

<!-- TODO: the tag format, which branch is tagged, and what goes into the GitHub release description -->

## Post-release checks

<!-- TODO: checklist — install on a clean machine, open an existing workspace from the previous version, render a chapter, confirm About → Version reports the right numbers -->

- [ ] <!-- TODO -->

## Updating the wiki

<!-- TODO: the version block on Home and the footer both carry the version number — they need bumping too -->

---

**See also:** [[Building|Development-Building]] · [[Contributing|Development-Contributing]] · [[Development|Development]]
