# Inputs and anchoring

What happens to lettering when the page under it is removed, replaced or reordered — and why a render
is allowed to stop and ask.

> **Status — partly built.** Anchoring and the unanchored state exist and work. *Replace file…*, the
> delete-time warning, *Re-anchor to ▸* and the render gate are specification (T4).

## How anchoring works

An overlay stores the **uid of the input page it rides on** plus an offset from that page's top, and
both the render and the preview resolve that pair against the strip they just laid out. The preview
cannot disagree with the render about where a balloon lands, because they do the same arithmetic.

Every coordinate and the artwork's width are stored as **fractions of the render's target width**, so
re-profiling a chapter from 800 px to 1600 px moves and resizes every object proportionally and nothing
has to remember what the numbers used to mean.

The uid matters more than it looks: it is what makes a *file* replaceable without the lettering
noticing, and what makes the two undo stacks independent
([[History and undo|Development-Strip-Editor-History]]).

## Unanchored

An overlay whose anchor page is not in the strip is **unanchored**. It is drawn greyed, is not
selectable, and is left out of the composite — the library reports it rather than failing, and the
editor shows it rather than dropping it. **Nothing is deleted**: an unanchored object is waiting, not
broken.

An overlay with an **empty** anchor is unanchored too. An empty anchor names no page, so it can never be
placed.

> **Naming.** "Orphan" already means *a stale output file from a previous configuration* elsewhere in
> this application. The overlay sense is **unanchored** everywhere, so the two never have to be told
> apart from context.

## Replacing a page

*“I have a newer scan of page 4”* should never produce an unanchored object, and deleting the input and
adding another is the wrong gesture for it.

**Replace file…** on the input row swaps the file behind an input and **keeps the uid**. Every overlay
stays anchored, because the anchor was never about the file. This is the operation to reach for whenever
the page is conceptually the same page.

## Deleting a page

Deleting an input has to stay possible, so delete-then-add has to work too.

**At the moment of deletion**, the confirmation says what is about to happen — *“3 objects are anchored
to this page; they will be unanchored”* — and offers to delete them in the same step. That does not
replace the render gate; the artist may still choose to keep them. It moves the first mention of the
problem to the moment that caused it.

**Afterwards**, the objects are unanchored and there are two ways back:

- an advisory in the status bar carrying its own way in — *“3 objects unanchored — **show them**”*,
  which opens the strip editor with exactly those objects selected;
- an explicit **Re-anchor to ▸** in the object's context menu, acting on that selection. Dragging an
  object onto a page also re-anchors it, as it does today.

### Why re-anchoring is never automatic

An automatic re-anchor would have to guess, and the only thing it could guess from is ordinal position —
*these belonged to the fourth page, here is a new fourth page*. Delete page 4 without replacing it and
page 5 **becomes** the fourth page, so the guess silently moves one page's lettering onto another page's
art.

Silently wrong lettering is the worst failure this application can produce. It is worth a click to avoid.

Where it **is** unambiguous — exactly one page carries no objects and one group of objects is unanchored
— *Re-anchor to ▸* may pre-highlight that page. A suggestion costs nothing; an assumption costs a
chapter.

## The render gate

A render stops and asks while any unanchored object exists:

```
Render → 3 objects are unanchored:

   [ Open strip editor ]  [ Delete the 3 objects ]  [ Render anyway ]  [ Cancel ]
```

Three things about this prompt are deliberate:

- **It lives in the GUI, before dispatch.** The library's job is to render what it is given and report
  what it dropped; *refuse to start* is a policy the application owns. The GUI already knows the answer
  without asking anyone — it is the same test it draws greyed objects with.
- **It is a prompt, not a prohibition.** *Render anyway* is exactly what the library does unaided, so
  offering it costs nothing. The gate exists to stop the artist finding out an hour later, not to
  overrule them.
- **It is one rule, not a list.** Any advisory at Error level stops the render and asks; unanchored
  objects are the first, and nothing has to be added here when there is a second.

## Reordering pages

Reordering changes where a page sits, not what it is, so nothing unanchors and every balloon follows its
own page. This is the case that page-relative placement makes free, and row 4 of the
[[undo checklist|Development-Strip-Editor-History]] is there to keep it honest.

---

**See also:** [[History and undo|Development-Strip-Editor-History]] · [[Advisories and badges|Development-Advisories]] · [[Projects|Manual-Projects]] · [[Rendering|Manual-Rendering]]
