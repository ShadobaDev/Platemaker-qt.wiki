# Contributing

Contributions are welcome. This page covers the conventions that are easy to get wrong.

## Branching

```
main          stable, matches the latest release tag
dev           active development — the default target for feature branches
feature/<name>
fix/<name>
```

<!-- TODO: state where pull requests should point and what gets merged into main -->

## Editing `.ui` files

> **`.ui` files are edited in Qt Designer, never by hand.**

<!-- TODO: explain why — Qt Creator regenerates ui_*.h from them at build time, and hand edits are silently overwritten. Also note that a file open in Designer will clobber on-disk changes when it saves. -->

Adding a widget to a dialog or window:

1. Open the `.ui` file in Qt Designer inside Qt Creator
2. Drag the widget in
3. Set its object name and properties
4. Build — the header is regenerated
5. Reference it as `ui->objectName` from the `.cpp`

<!-- TODO: note the object-name convention actually used, e.g. pushButtonRender, comboBoxOutputProfile -->

## Coding style

<!-- TODO: link to PlateMaker's docs/CODING_STYLE.md rather than restating it, then list anything specific to the GUI repository -->

Shared conventions live in
[`docs/CODING_STYLE.md`](https://github.com/ShadobaDev/PlateMaker/blob/main/docs/CODING_STYLE.md)
in the library repository.

## Doxygen comments

<!-- TODO: the house format. Short members use //!< on the declaration line; anything with parameters or a return value gets a /** @brief ... @param ... @return ... */ block. Public API is documented in the header, not the .cpp. -->

## Commit messages

<!-- TODO: the format actually used, e.g. type(scope): summary -->

## Pull requests

<!-- TODO: what a good PR contains; that CI must pass; that the CLA applies -->

By opening a pull request you agree to the
[Contributor License Agreement](https://github.com/ShadobaDev/Platemaker-qt/blob/main/CLA.md).

## Updating this wiki

<!-- TODO: the wiki is a separate git repository — clone Platemaker-qt.wiki.git, edit, push to master -->

Conventions to keep:

- Pages are flat files in the repository root, prefixed `Manual-`,
  `Comic-Production-` or `Development-`. No subdirectories — they change the page URL
  depth, and pages created from the browser land in the root anyway
- Links in prose and in `_Sidebar.md` use `[[Display text|Page-Name]]`
- **Links inside a table use `[Display text](Page-Name)` instead.** The `|` in a wiki link
  collides with the table's own column separator, so table cells take ordinary Markdown
  links
- Images live under `images/`, grouped by page slug **as a default, not a rule** — one
  screenshot that serves several pages (a window shot reused across Main window and Menu
  reference, say) stays in one place and is referenced from each page. Do not duplicate a
  file just to satisfy the folder layout
- Images are referenced by their full `raw.githubusercontent.com/wiki/…` URL, not a relative
  path, which is why a cross-folder reference works fine
- Image filenames have no spaces, so no URL needs `%20`
- Every new page is added to `_Sidebar.md`, otherwise nothing links to it
- Every page ends with a **See also** line, so readers arriving from a search engine can
  still navigate

---

**See also:** [[Development|Development]] · [[Architecture|Development-Architecture]] · [[Releasing|Development-Releasing]]
