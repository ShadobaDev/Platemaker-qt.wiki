# Property groups

Everything editable about an object, cut into named slices that one editor each is responsible for —
and the contract that stops two editors overwriting each other.

> **Status — built.** All five groups and their editors exist, one tail is a group of its own
> (`TailProperties`), and `tests/gui-unit-tests/` checks every one. The editors are shown by the
> object-state and tool-option panels. See
> [[the framework overview|Development-Strip-Editor]].

## What a group is

A **property group** is a named struct of related properties, with exactly one editor widget
responsible for it. It has no identity: an object either has the group or does not.

The test that separates a group from a **nested object** is *can there be several of it, and can one be
deleted?* A tail passes — several, deletable. A fill colour does not. A bubble's text does not either:
there is exactly one and it can be emptied but not removed.

## The structs

```cpp
struct ShapeProperties { enum class Kind { None, Speech, … }; Kind kind; };
struct SkinProperties  { QColor fill, stroke; int strokeWidth; };
struct StyleProperties { enum class Kind { Clean, Marker, Ink }; Kind kind; qreal amount; };
struct TextProperties  { QString body, family; int pixelSize; bool bold; int align; QColor colour; };
struct TailsProperties { QList<Tail> items; };
struct TailProperties  { int index; Tail tail; };   // one tail, the group of a selected tail object
```

`ObjectRecord` composes them, and keeps `Shape` and `Style` as aliases for the enums that moved into
their groups — so every existing `ObjectRecord::Shape::Speech` still compiles and every persisted name
is untouched.

**Two properties belong to no group**, which is what stops a preset copying them: `box`, which belongs
to the object rather than to its look, and `styleSeed`, which is set once when a balloon is placed. A
seed inside `StyleProperties` would be written by every applyTo(), and a chapter of marker balloons
would wear one repeated wobble.

Groups arrived **with their editors**, not as a rename landing ahead of the code that would use them:
a struct with no owner is a rename; a struct with an owner is the contract.

An object is its groups plus its children. `TextProperties` is **shared** by a bubble, a caption and a
standalone text object rather than each kind carrying its own copy of the same six fields —
parameterising rather than duplicating with specialisation.

Assembling an editor from an object's groups is the **framework's** job. No kind writes out its own
panel.

### What this costs

- **The file format does not change.** The SVG round-trip and the JSON snapshot read and write the same
  attribute names either way; `recordsvg.cpp` gains one level of indirection.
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
| **Tail** | the list — how many, and each tail's values when one is added | bubbles |
| **TailItem** | `tip`, `baseWidth`, `bend` of one tail, by index | each tail object |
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
- **It joins presets with no code.** Presets persist by dropping the content keys from the record's
  JSON, precisely so a new styling field is not listed twice.

## The write contract

```cpp
class PropertyGroupEditor : public QWidget {
public:
    using Subjects = QList<const ObjectRecord*>;

    virtual PropertyGroup group() const = 0;

    //! Show these values. Called by the framework; never emits.
    virtual void bind(const Subjects& subjects) = 0;

    //! Write ONLY this group's properties into `target`. The single write path.
    virtual void applyTo(ObjectRecord& target) const = 0;

    //! The single-subject case, which is every caller until multi-selection lands.
    void bindOne(const ObjectRecord& subject);

signals:
    void changed();    //!< continuous — live preview, no history step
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

**A set is written property by property.** `applyTo()` writes a whole group, which is right for one
object and wrong for several — it would stamp the first object's other values onto the rest. So
`applyEditedTo()` writes only what the artist has **touched** since `bind()`, and the panel binds each
group to the objects that carry it: the skin group to the shaped ones, the lettering's colour to all of
them. That is what a **role** is, built rather than described.

**Reading the target is allowed; writing outside the group is not.** `TailListEditor::applyTo()` reads
the shape, because a shapeless record has nothing to grow a tail from, and still writes only the tails.
`TailEditor::applyTo()` reads its tail's tip, so a spin box cannot undo a drag made since, and writes only
that tail.

One ordering rule follows from that, and it is the only one: **apply Shape before Tails.** Nothing else
in the five can collide, because no property has two owners.
   time.

The second matters because the current panel does the opposite: it keeps a whole copy of the selected
object and writes the whole copy back on every control change, which is why the controller has to push a
fresh copy into it by hand after a canvas resize. Every additional editor would multiply those
hand-written re-syncs, and each one is a place to forget.

`bind()` takes a **list**, not a pointer, **from the first line of code**. Retrofitting many-subject
support into nine editors later is the expensive version. It is a `QList` rather than a `std::span`
because the GUI builds as C++17 — `qt_standard_project_setup()`'s default — and nothing here is worth a
standard bump for.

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

The panel shows the roles the selection has **in common** — the intersection, not the union. A property
whose value differs across the selection reads **Mixed**; editing it writes to every selected object.
A selection with nothing in common shows an empty panel saying so, which is a legitimate state.

The intersection rather than the union, because the panel describes what the selection *is*: showing a
fill for a group of objects only some of which have one would be the greyed-control lie again, one level
up. What the union is for has a better home — an **applicator tool** applies its value to everything it
hits that can take it, which is the bulk operation without the dishonest panel.

Editing still writes to every selected object at once, which is the half of Figma's behaviour worth
having: a letterer selecting five balloons to recolour them expects one action, not Blender's *edit the
active object, then copy to selected*.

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
see [[Object state and tool options|Development-Strip-Editor-Panels]] for the badge that reports whether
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

The target is `tests/gui-unit-tests/`, off by default so an ordinary Qt Creator build is unaffected:

```
cmake -S . -B build/tests -DPLATEMAKER_GUI_BUILD_TESTS=ON
cmake --build build/tests --target platemaker-gui-tests
ctest --test-dir build/tests
```

<!-- moved from docs/SPECIFICATION.md, lines 731-756 -->
## Property groups — in full

- **A balloon's editable state is five property groups.** A group is a named struct with exactly one
  editor responsible for it; the editor reads through `bind()` and writes through `applyTo()`, which
  touches only that group. `ObjectRecord` composes them — `ShapeProperties`, `SkinProperties`,
  `StyleProperties`, `TextProperties`, `TailsProperties` — and `StripEdit::PropertyGroupEditor` is the
  contract their editors implement. One level down, **`TailProperties`** is one tail by index: its
  `applyTo()` writes that tail and no other, and an index the balloon no longer has writes nothing, so a
  deleted tail cannot come back.
  - **The base is re-read before every patch**, and each editor writes one member. An editor holding a
    copy of the whole record would write back stale values for properties it never touched — a canvas
    resize during an edit being the obvious way in.
  - **Two properties belong to no group**, so no editor and no preset can copy them: `box` (the
    object's, not the look's) and `styleSeed` (per balloon, minted the first time it is styled and
    never re-rolled — a preset carrying it would give a chapter one repeated wobble, and a balloon
    with no style has no wobble to seed).
  - **Reading the target is allowed; writing outside the group is not.** `TailListEditor::applyTo()`
    reads the shape, because a shapeless record has nothing to grow a tail from; `TailEditor::applyTo()`
    reads the tail's tip, so a spin box cannot undo a drag made since.
  - **The enums live with their groups** — `ShapeProperties::Kind`, `StyleProperties::Kind` — with
    `ObjectRecord::Shape` and `::Style` kept as aliases, so every existing spelling still compiles and
    the persisted names are untouched.
  - The rule that makes it work: **an editor never knows which surface it is in.** A surface asks an
    editor to be compact; an editor never asks where it is, or the two surfaces drift into showing the
    same thing.
  - `tests/gui-unit-tests/` links `Qt6::Gui` and nothing else, so anything it can reach is free of
    `QWidget` by construction. Thirty tests: one per group, the two colour groups' boundary, the seed,
    the file format, the conversion and import rules, and which groups a record carries at all.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Object state and tool options|Development-Strip-Editor-Panels]] · [[History and undo|Development-Strip-Editor-History]]
