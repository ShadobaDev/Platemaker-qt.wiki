# Object state and tool view

The two panels that used to be one, the tree that used to be a list, and the rule that keeps them from
becoming the same thing again.

> **Status — specification (T2, T5).** The panel split is T2; the object tree with nested rows is T5.
> See [[the framework overview|Development-Strip-Editor]].

## Two questions, two panels

| | Answers | Subject |
|---|---|---|
| **④ Tool view**, under the rail | *what will the next object be?* | the active tool's options |
| **③ Object state**, top right | *what is this object?* | the selection |

They used to be one widget answering both, meaning the selection when there was one and the next
placement when there was not, with nothing on screen saying which. That is why the preset picker was
confusing: one control meant two things depending on state nobody could see.

Splitting them is not enough on its own. The first attempt put the *same* controls in both places on
the grounds that a balloon's colours mean the same thing either way — which is true, and which produced
two panels that looked identical. **The two panels must differ in what they contain**, not only in what
they mean.

## ③ Object state

A breadcrumb naming the subject, then one **collapsible section per property group** the selection has.
No tabs: there is only one kind of thing in this panel, so a tab strip would be navigation without a
destination.

- **Collapsed by default.** Expanding is manual and the state persists across selection changes of the
  same kind, because the editors are updated in place rather than rebuilt.
- **The breadcrumb is the whole answer to "what am I editing"** — `strip / bubble#7 / tail#2`, or
  `3 objects` with the list on hover.
- **Empty is a legitimate state.** Nothing selected, or a selection with no roles in common, shows a
  short line saying so. It is not hidden and the panel does not become something else.
- **Mixed values** are shown as `Mixed` rather than as one object's value standing in for all.

What it never does:

- **It is never hidden.** A tool that authors nothing does not remove it. Hiding it resizes the canvas,
  so the strip jumps sideways whenever the tool changes.
- **It never belongs to a tool.** Selecting the grade tool leaves the selected balloon's properties on
  screen, because the subject of an edit changed, not the object.

## ④ Tool view

The active tool's options. For a tool that creates objects, those options are "what the next object will
be": a preset picker, the groups the preset fills, and the application's primary/secondary colour pair.
For a tool that creates nothing — a transform mode — they are its own settings, such as whether scaling
keeps aspect.

**The colour pair is global to the tools** and always visible here. It is entirely independent of the
per-object colours in ③: setting a balloon's fill does not change the global pair, and changing the
global pair does not touch any object. The **eyedropper** tool is how a colour moves from the canvas
into the pair.

### Presets populate; they do not lock

Choosing a preset **fills** the properties it covers. Nothing is locked and no unlock step exists — the
artist carries straight on into fine-tuning, which is the point of starting from a preset.

The picker therefore stops claiming anything, and a **badge** reports the truth:

| Badge | Meaning |
|---|---|
| `Shout` | every property the preset covers still matches it |
| `Custom` | at least one does not |
| `Mixed` | a multi-selection disagrees |

One changed field and it is `Custom`. The object does **not** remember which preset it came from — a
value that has been edited has no meaningful genesis, and tracking one invites the ship of Theseus into
the data model.

**The badge is computed, not stored.** Comparing the object's values against the preset library each
time it is drawn needs no per-object field, cannot go stale, and self-heals if the artist happens to
edit back to an exact match. It is also the only design with an honest answer for a multi-selection.

The same badge appears beside the group in ③ and on the object's row in ⑤.

This is what finally removes the original complaint — *a combo box shows a name that stopped being true
the moment you touched a control*. The badge does not prevent the edit; it stops lying about it.

## ⑤ Object stack — a tree

One tree, in one place. An earlier draft had a tree inside ③ **and** a flat list in ⑤: two widgets
showing overlapping truths, which is the duplicated-panel mistake one level up.

```
▸ 🗨  "Nie wiem, co się dzieje…"        a bubble
   • Text
   • Tail 1
   • Tail 2
▪ logo.svg                              imported artwork
▸ ▬ STRIP                               always at the bottom
   ▫ page 01
   ▫ page 02  …
```

- **Top-level rows are z-ordered**, front at the top, and drag-reorderable. Composite order *is*
  z-order, in the GUI and in the library alike.
- **Nesting is structural and is not reorderable** — a tail belongs to its balloon.
- **Everything is collapsed by default** and expands manually. Forty pages under the strip would
  otherwise be forty rows of noise.
- **The strip is an object**, pinned at the bottom, not movable and not deletable but selectable.
  Selecting it puts colour correction into ③; expanding it lists the pages, and selecting a page is how
  that page is excluded from the grade.
- **Rows carry reporting badges** — blend mode when it is not `Over`, muted, the preset name, unanchored.
  These use a neutral tone: they report, they do not advise.

Selecting a row, clicking the object on the canvas, and the breadcrumb in ③ are three views of one
selection and always agree.

## The rule that has to hold

**An editor never knows which surface it is in.** If a group's editor must be more compact under the
rail than on the right, the *surface* asks it to be compact; the editor does not ask where it is.

The previous attempt failed exactly here — the panel carried an enum naming its own seat — and the
visible result was two panels a few hundred pixels apart showing the same large control grid. The enum
is deleted at T2 rather than refined.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Property groups|Development-Strip-Editor-Properties]] · [[Advisories and badges|Development-Advisories]]
