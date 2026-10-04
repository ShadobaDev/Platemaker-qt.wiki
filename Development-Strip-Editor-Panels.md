# Object state and tool options

The two panels that used to be one, the tree that used to be a list, and the rule that keeps them from
becoming the same thing again.

> **Status — built; the OBJECT STACK nests the strip's pages and a bubble's tails.** `ObjectState`,
> `StripState`, `BubbleToolOptions`, `PresetStore` and the tree exist; the strip is pinned last with its
> pages under it, and a bubble's tails under it. A bubble's text gets **no** row: it is a property group
> (Q38). A selected tail shows only its own section in OBJECT STATE — width, bend, *Delete tail*. See
> [[the framework overview|Development-Strip-Editor]]; where each lives in the code, the
> [[code map|Development-Strip-Editor-Code-Map]].

## Two questions, two panels

| | Answers | Subject |
|---|---|---|
| **Tool options**, under the rail | *what will the next object be?* | the active tool's options |
| **Object state**, top right | *what is this object?* | the selection |

They used to be one widget answering both, meaning the selection when there was one and the next
placement when there was not, with nothing on screen saying which. That is why the preset picker was
confusing: one control meant two things depending on state nobody could see.

Splitting them is not enough on its own. The first attempt put the *same* controls in both places on
the grounds that a balloon's colours mean the same thing either way — which is true, and which produced
two panels that looked identical. **The two panels must differ in what they contain**, not only in what
they mean.

## Object state

A breadcrumb naming the subject, then one **collapsible section per property group** the selection has.
No tabs: there is only one kind of thing in this panel, so a tab strip would be navigation without a
destination. Qt has no collapsible container, so `widgets/collapsiblesection/` supplies one — a
disclosure arrow over a content widget, rather than a checkable `QGroupBox`, whose checkbox means
*enabled* and reads as "turn this off".

- **Collapsed by default.** Expanding is manual and the state persists across selection changes of the
  same kind, because the editors are updated in place rather than rebuilt.
- **The breadcrumb is the whole answer to "what am I editing"** — `strip / bubble#7 / tail#2`, or
  `3 objects` with the list on hover.
- **Empty is a legitimate state.** Nothing selected, or a selection with no roles in common, shows a
  short line saying so. It is not hidden and the panel does not become something else. A multi-selection
  reads *N objects*; until the union of roles is built it shows no sections, because one object's values
  under that heading would be a control acting on something other than what the panel names.
- **Mixed values** are shown as `Mixed` rather than as one object's value standing in for all.

**Which sections exist comes from the selected object's kind**, and nothing else. A shapeless text
object has no fill to edit and no tail to grow, so Skin, Style and Tails are **absent** — not greyed. A
greyed control promises something deferred; these are not deferred, they are not part of that object.
The same rule scales to a multi-selection: the sections are those the selection has **in common**, and
a selection with nothing in common shows an empty panel saying so.

Two things keep that from making the panel restless:

- **Group order is fixed** (Shape · Skin · Style · Text · Tails), so a group present on both the old and
  the new selection stays where it was.
- **Editors are updated in place**, never rebuilt, so expansion, scroll position and keyboard focus
  survive a selection change.

Together they mean the panel does not move when one balloon is selected after another — which is almost
every selection — and moves exactly when the *kind* changes, which is worth seeing.

What it never does:

- **It is never hidden.** A tool that authors nothing does not remove it. Hiding it resizes the canvas,
  so the strip jumps sideways whenever the tool changes.
- **It never belongs to a tool.** Selecting the grade tool leaves the selected balloon's properties on
  screen, because the subject of an edit changed, not the object. Picking the Text tool does not strip a
  selected balloon down to its lettering — that was real, and it was an effect with no visible cause.

## Tool options

The active tool's options. For a tool that creates objects, those options are "what the next object will
be": a preset picker, the groups the preset fills, and the application's primary/secondary colour pair.
For a tool that creates nothing — a transform mode — they are its own settings, such as whether scaling
keeps aspect.

**The colour pair is global to the tools**, and it lives in the tool **column**, under the tiles —
not on the TOOL OPTIONS page, which swaps with the tool: furniture that vanishes under the Grade tool is not
furniture. It is entirely independent of the per-object colours in OBJECT STATE: setting a balloon's fill does
not change the pair, and changing the pair does not touch any object. The **eyedropper** is how a
colour moves from the canvas into it, and it takes what is drawn — through the grade, and from the
balloons on the page as readily as from the paper. The **colour tool** is how a colour moves back
out: the left button paints with the primary and Shift with the secondary, and what changes is
**what is under the pointer** — the lettering, the outline, or the fill. The right button stays the
context menu’s.

### Presets populate; they do not lock

Choosing a preset **fills** the properties it covers. Nothing is locked and no unlock step exists — the
artist carries straight on into fine-tuning, which is the point of starting from a preset.

The picker here sets what the **next** object starts from. Restyling one that already exists is a
different act and has its own place: *Apply preset ▸* on the object's context menu. Both go through
`PresetStore::applied()`, the one function that knows what a preset does not carry — the lettering, the
box, the tails and the style seed all survive.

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

The same badge appears beside the group in OBJECT STATE and on the object's row in the OBJECT STACK.

This is what finally removes the original complaint — *a combo box shows a name that stopped being true
the moment you touched a control*. The badge does not prevent the edit; it stops lying about it.

## Object stack — a tree

One tree, in one place. An earlier draft had a tree inside OBJECT STATE **and** a flat list in the OBJECT STACK: two widgets
showing overlapping truths, which is the duplicated-panel mistake one level up.

```
▸ 🗨  "I don't know what's going on..." a bubble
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
- **The strip is an object**, pinned at the bottom — it cannot be moved, deleted or muted, but it can be
  selected. Selecting it shows in OBJECT STATE its pages and the colour adjustments applied to it, each with *Edit*
  (reopens it in the Grade tool) and *Remove*; expanding it lists the pages, and selecting a page is how
  that page is excluded from the grade. The strip and its pages get their own panel, `StripState`,
  because nothing about them is an `ObjectRecord`.
- **The Grade tool's TOOL OPTIONS page is an image editor's colour menu**: the adjustments listed, the chosen one's controls
  below, applied live to the selection. It can act on the strip only; with anything else selected it
  says why and offers *Select the strip*, and picked with nothing selected it selects the strip itself.
- **Rows carry reporting badges** — blend mode when it is not `Over`, muted, the preset name, unanchored.
  These use a neutral tone: they report, they do not advise.
- **Imported artwork is an `ArtworkObject`, not a bubble with nothing filled in.** *Import artwork…* copies
  the file into `overlays/` as `art-<sha16>.<ext>` and registers it with a picture record — no authoring
  sidecar, so its drawing is not ours to re-type — but it is otherwise placed, moved, re-anchored, muted,
  resized, lettered and rendered like any other object, and OBJECT STATE shows it the same `ObjectState` panel as
  everything else, gated by which property groups the record carries.

Selecting a row, clicking the object on the canvas, and the breadcrumb in OBJECT STATE are three views of one
selection and always agree.

## The rule that has to hold

**An editor never knows which surface it is in.** If a group's editor must be more compact under the
rail than on the right, the *surface* asks it to be compact; the editor does not ask where it is.

The previous attempt failed exactly here — the panel carried an enum naming its own seat — and the
visible result was two panels a few hundred pixels apart showing the same large control grid. The enum
is deleted at T2 rather than refined.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Property groups|Development-Strip-Editor-Properties]] · [[Advisories and badges|Development-Advisories]]
