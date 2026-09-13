# Property groups

Everything editable about an object, cut into named slices that one editor each is responsible for —
and the contract that stops two editors overwriting each other.

> **Status — specification (T1, T2).** Today `TextArtifact` is one flat struct and one 867-line panel
> edits all of it. See [[the framework overview|Development-Strip-Editor]] for what is built and what
> is not.

## What a group is

A **property group** is a named struct of related properties, with exactly one editor widget
responsible for it. It has no identity: an object either has the group or does not.

The test that separates a group from a **nested object** is *can there be several of it, and can one be
deleted?* A tail passes — several, deletable. A fill colour does not. A bubble's text does not either:
there is exactly one and it can be emptied but not removed.

## The structs

```cpp
struct ShapeProperties { Shape shape; };
struct SkinProperties  { QColor fill, stroke; int strokeWidth; };
struct StyleProperties { Style style; qreal amount; };
struct TextProperties  { QString text, family; int px; bool bold; int align;
                         QColor colour, outline; int outlineWidth; };
struct TailProperties  { QPointF tip; qreal baseWidth, bend; };
```

An object is its groups plus its children. `TextProperties` is **shared** by a bubble, a caption and a
standalone text object rather than each kind carrying its own copy of the same six fields —
parameterising rather than duplicating with specialisation.

Assembling an editor from an object's groups is the **framework's** job. No kind writes out its own
panel.

### What this costs

- **The file format does not change.** The SVG round-trip and the JSON snapshot read and write the same
  attribute names either way; `artifactsvg.cpp` gains one level of indirection.
- `operator==`, the snapshot and the rasteriser take the same indirection — mechanical, five files.
- It is the **enabling** change: multi-selection, presets, conversion and the ownership tests all reduce
  to *copy this group*, which is only expressible once a group is a thing.

## Ownership

One group owns each property. Nothing else may write it.

| Group | Owns | Present on |
|---|---|---|
| **Placement** | position, anchor page | every placed object |
| **Size** | box / width fraction | bubbles, captions, assets |
| **Compositing** | mute, blend | every placed object |
| **Shape** | `shape` | bubbles |
| **Skin** | `fill`, `stroke`, `strokeWidth` | bubbles, captions |
| **Style** | `style`, `amount` — **not the seed** | bubbles, captions |
| **Text** | text, family, size, bold, align, colour, outline + width | bubbles, captions, standalone text |
| **Tail** | `tip`, `baseWidth`, `bend` | each tail object |
| **Colour correction** | brightness, contrast, saturation, curves | the strip object |
| **Page exclusion** | one flag | each page object |

Three of these rows are decisions rather than bookkeeping:

- **Placement, Size and Compositing belong to every placed object**, not to bubbles. Imported artwork
  therefore gets a properties panel with something in it, and `blend` — plumbed through the model, the
  compositor and the preview but unreachable from the GUI since the day it was written — becomes
  reachable at no cost.
- **Text colour belongs to Text, not Skin.** Editing a balloon's frame does not edit its lettering, so
  the colour tool's two swatches are fill and stroke.
- **The style seed belongs to no editor.** It is set once when an object is placed and seeds the
  filter's noise; applying a preset must *preserve* it, or every restyled balloon in a chapter wears
  identical wobble.

### The text outline

Colour and width, in strip-scale pixels like `fontPixelSize`, so it means the same thing in the preview
and in the output. It is occasional in a balloon and necessary for standalone text — a dark character
whose balloon and lettering are both black, with only the letters' outline in violet.

- **Drawn outside the glyph, not centred on it**: stroke the cached glyph path at twice the width, then
  fill the glyph on top, so the letterform keeps the weight its typeface was drawn with. That is the
  comic-lettering convention, and it is one extra stroke over a path the painter already caches.
- **In the SVG, encode it as two draws — stroked, then filled — rather than relying on `paint-order`.**
  The render goes through librsvg; correctness there outranks elegance.
- **It joins presets with no code.** Presets persist by dropping the content keys from the artifact's
  JSON, precisely so a new styling field is not listed twice.

## The write contract

```cpp
class PropertyGroupEditor {
public:
    virtual PropertyGroup group() const = 0;

    //! Show these values. Called by the framework; never emits.
    virtual void bind(std::span<Object* const> subjects) = 0;

    //! Write ONLY this group's properties into `target`. The single write path.
    virtual void applyTo(Object& target) const = 0;

signals:
    void edited();     //!< continuous — live preview, no history step
    void committed();  //!< settled — one history step
};
```

The framework's write path, in full:

```cpp
for (Object* o : selection) {
    auto next = o->properties();                   // re-read every time
    editor->applyTo(next);                         // only this group
    undoStack->push(new SetProperties(o, next));   // one history step
}
```

Two guarantees, structural rather than by discipline:

1. **An editor cannot write a property it does not own** — `applyTo` is its only write path.
2. **No editor can clobber with a stale copy** — the base is re-read immediately before the patch, every
   time.

The second matters because the current panel does the opposite: it keeps a whole copy of the selected
object and writes the whole copy back on every control change, which is why the controller has to push a
fresh copy into it by hand after a canvas resize. Every additional editor would multiply those
hand-written re-syncs, and each one is a place to forget.

`bind()` takes a span, not a pointer, **from the first line of code**. Retrofitting many-subject support
into nine editors later is the expensive version.

## Roles

A property carries a **role** — its identity across kinds — and a multi-selection matches by role, not
by group. *Text colour* means the same thing in a balloon and in a standalone text, so selecting one of
each and recolouring is a single action.

| Role | Bubble | Standalone text | Asset | Tail |
|---|---|---|---|---|
| *position* | placement | placement | placement | tip |
| *fill colour* | `skin.fill` | — | — | — |
| *outline colour* | `skin.stroke` | — | — | — |
| *text colour* | `text.colour` | `text.colour` | — | — |
| *text outline* | `text.outline` | `text.outline` | — | — |
| *typeface* | `text.family` | `text.family` | — | — |

Two consequences:

- **Position is the one role every object has.** A tail of one balloon and the body of another can still
  be moved together, because a move is the same offset applied to whatever each object calls its
  position.
- **An empty object-state panel is a legitimate state.** It means "these things have nothing in common
  but where they are" — not a failure, and not something to hide.

## Multi-selection

The panel shows the **union of roles** present in the selection. A role no selected object carries is
not shown; a property whose value differs across the selection reads **Mixed**; editing it writes to
every selected object carrying that role.

This is Figma's and Illustrator's behaviour rather than Blender's *edit the active object, then copy to
selected*. A letterer selecting five balloons to recolour them expects one action.

## Reconciling on a selection change

When the selection changes, **open the new editors, then close the old**:

```
newGroups = groupsOf(selection)
for g in newGroups:  open(g) ? editor(g).bind(selection) : create(g).bind(selection)
for g in openGroups - newGroups:  close(g)
```

Update-in-place is the common case — balloon to balloon — and it is what preserves scroll position,
expanded sections and keyboard focus across a selection change. Destroying last means the panel never
flickers through an empty state.

This is the same reconcile-by-key the editor already does for scene items by uid; only the keys differ.

## Presets

A preset is a **set of group values**: `{Shape, Skin, Style, Text minus its content}` — everything a
balloon *is*, minus everything it *says*. It populates those groups and nothing is locked afterwards;
see [[Object state and tool view|Development-Strip-Editor-Panels]] for the badge that reports whether
the values are still the preset's.

## Tests

The ownership table above is the first thing in this GUI that the build can enforce, and the mechanism
is ordinary **GoogleTest** — the same framework the library's tests use, built and run with the same
`msvc-release` preset.

No Qt Creator, no GUI, no event loop: `applyTo` is a pure function from properties to properties, so a
test builds one struct, applies one group, and asserts that every property outside that group is
byte-identical.

```
For each group G:
    a = a randomised property set
    b = a
    editorFor(G).applyTo(b)
    ASSERT every property not owned by G is unchanged
```

It catches exactly the class of bug that has shipped three times in this editor already: code writing a
field that was not its own. It needs one small CMake target and the discipline of keeping L1 free of
`QWidget` — and it is written at **T1**, with the first group, when it is one test rather than nine.

<!-- TODO: once the target exists, correct Development.md, which currently states the GUI has no
     automated tests. -->

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Object state and tool view|Development-Strip-Editor-Panels]] · [[History and undo|Development-Strip-Editor-History]]
