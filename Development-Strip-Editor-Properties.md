# Property groups

Everything editable about an object, cut into named slices that one editor each is responsible for —
and the contract that stops two editors overwriting each other.

> **Status — built.** All seven groups (shape, fill, line, texture, effects, text, tails) and their
> editors exist, one tail is a group of its own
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
struct ShapeProperties { enum class Kind { None, Box, … }; Kind kind; CornerParams corner;
                         QList<ShapeNode> nodes; CloudParams cloud; BowParams bow;
                         enum class Edge { None, Zigzag, Wave, Scallop, Spike, Torn }; Edge edge;
                         EdgeParams teeth; };   // sections: a family reads its own
struct CornerParams    { qreal radius; };                  // key cornerRadius
struct CloudParams     { int lobes, lobeSize; };           // keys lobes, lobeSize
struct BowParams       { int depth, irregularity; };       // keys bow, bowIrregularity
struct EdgeParams      { qreal pitch, depth; int irregularity; bool tails; };   // keys edgePitch, …
struct Paint           { QColor colour; enum class Kind { Solid, Dots, Lines, Grid }; Kind kind;
                         QColor second; qreal spacing, size; int angle;
                         qreal fadeLeftFrom, fadeLeftTo, …, fadeBottomTo;
                         qreal fadeCentreX, fadeCentreY; bool fadeReversed, fadeRound; };   // a sub-group
struct SkinProperties  { Paint fill; };
struct StyleProperties { enum class Line { Clean, Flash, Brush, Drybrush, Dashed, Multi, Sketch,
                                             DryInk, Explosion }; Line line; Paint stroke;
                         int strokeWidth; FlashParams flash; BrushParams brush;
                         DrybrushParams drybrush; DashParams dash; MultiParams multi;
                         SketchParams sketch; DryInkParams dryInk; };   // sections: a line reads its own
struct FlashParams     { qreal outerPitch, …; int outerPitchJitter, …, coreStretch; };   // keys flashOuterPitch, …
                       // likewise BrushParams, DrybrushParams, DashParams, MultiParams, SketchParams, DryInkParams
struct TextureProperties { enum class Kind { None, Rough }; Kind kind; RoughParams rough; };
struct RoughParams     { qreal frequency; int octaves; qreal displacement, blur; bool fill; };   // keys roughFrequency, …
struct Shadow           { bool on; qreal spread, x, y, softness; };   // a sub-group, its Paint beside it
struct EffectProperties { Shadow shadow; Paint shadowFill; };
struct TextProperties  { QString body, family; int pixelSize; bool bold, italic; int align, valign; Paint fill;
                         int lineSpacing, letterSpacing; bool kerning, vertical, columnsLeft;
                         QList<ShapeNode> warp; Paint outline; qreal outlineWidth;
                         Shadow shadow; Paint shadowFill;
                         QList<TextRun> runs; };   // not a field: the words' own, like the body
struct TailLook        { enum class Style { Plain, Circles }; Style style; CirclesParams circles;
                         enum class Tip { Sharp, Round, Cut }; Tip tip; EndParams end;   // a Plain tail's end
                         BreakParams breaks; };                                  // and its zigzag
struct CirclesParams   { int count; qreal pitch, offset; };          // sections, kept whatever the style
struct EndParams       { int width; };
struct BreakParams     { int count, jog; bool clockwise; };
struct Tail            { QPointF tip; qreal baseWidth, bend; TailLook look; };
struct TailsProperties { QList<Tail> items; TailLook nextLook; };   // nextLook: the look picked last, for Add tail
struct TailProperties  { int index; Tail tail; };   // one tail, the group of a selected tail object
```

A composition's elements hold them (`composition.hpp`): a balloon's `BalloonStyle` the line, the fill, the
texture, the effects and the next tail's look; each body its shape; the words their lettering. Every group has
`from(const Composition&)` and `applyTo(Composition&)`, which address the balloon, its first body and the first
words; the Shape and Tails groups also take a body, the picked bubble of a joined balloon. A balloon's group writes
nothing to an object with no balloon.

**Two properties belong to no group**, which is what stops a preset copying them: the size, which belongs
to the object rather than to its look, and the seed, minted the first time a balloon is styled (`topUpStyleSeed()`)
and kept from then on. A seed inside `StyleProperties` would be written by every applyTo(), and a
chapter of rough balloons would wear one repeated wobble; a balloon with no style has no wobble to seed.

Groups arrived **with their editors**, not as a rename landing ahead of the code that would use them:
a struct with no owner is a rename; a struct with an owner is the contract.

An object is its groups plus its children. `TextProperties` is **shared** by a balloon, standalone lettering and a
lettered picture rather than each kind carrying its own copy of the same six fields —
parameterising rather than duplicating with specialisation.

Assembling an editor from an object's groups is the **framework's** job. No kind writes out its own
panel.

### What it cost

- **Nothing in the file format.** The content reads and writes each field under the key it had before the
  groups existed.

### Every field listed once

A group of scalars lists its fields in a static `fields()`: the key each is saved under, and a pointer
to the member.

```cpp
template <class V> static void fields(V&& v)
{
    v("line", &StyleProperties::line);
    static constexpr const char* k_stroke[] = {"stroke", "strokeKind", "strokeSecond",
                                               "strokeSpacing", "strokeSize", "strokeAngle"};
    Paint::fieldsAs(v, &StyleProperties::stroke, k_stroke);   // a sub-group, under keys of its own
    v("strokeWidth", &StyleProperties::strokeWidth);
}
```

A **sub-group** (`Paint`: a colour, or a pattern over it; `Shadow`) lists its fields once, in its
`members()`, and each group that holds one lists them under its own keys with its `fieldsAs()`, so the
files stay flat (`shadow`, `shadowSpread`…) and a Paint is not written out three times. A null key leaves
out a part the place does not use (the line and the shadow do not fade; the shadow's pattern has no
colour of its own). A field list nests one level only, so a Shadow's Paint is the group's own member
beside it, and the shadow's functions take the two (`shadowOf(shadow, fill, caster)`). Every walk reaches
a field through `Fields::at()`, which takes a plain member or a `Fields::Nested` one; `FieldRows` skips the
nested ones, which `PaintRows` and `ShadowRows` show (each a `FieldRows` over the sub-group's own plain
keys).

Two things are walks over that list, each written once: the group's `operator==` (`Fields::equal()`,
`fields.hpp`) and its part of the object's **content** (`groupToJson()`/`groupFromJson()`,
`composition.cpp`), the JSON the workspace keeps with the overlay and the SVG copies, and a preset. So a new
property is one line in its group's list, and it cannot be saved without being compared, or compared
without being saved.

- **The content is the composition's: an element an object, a group an object in it** (the balloon's `style`
  — `line`, `fill`, `texture`, `effects`, `nextTail` —, its `bodies` each with its `shape`, and its `tails`; the
  `words` each with its `text`), **and a section an object inside its group**, under its name (`flash`, `corner`…). A
  section's number is left out while it is its default, and a reader takes the default for a key it does not
  find; every other field is written whatever its value, so a file always says what kind of balloon it is.
- **The key is the persisted name.** It may differ from the member: `TextProperties` saves `body`, `family`,
  `pixelSize` and `colour` as `text`, `fontFamily`, `fontSize` and `textColour`. A section's name and its
  group's keys are one namespace: two equal would overwrite each other (the edge's section is `teeth`, its kind
  `edge`).
- **What is not a group of scalars is written by hand**: ids and links (a tail's `root`, the words' `seat`),
  places and sizes, the tails, the picture's file name and the seed, and the family a file records (`fileFontFamily()`), which is the default's real name where
  the words say "the default". `pm:fontFallback`, which says what a file's lettering was set in rather than
  being a property, is the file's, on its `<pm:content>`.
- `Fields.EveryFieldIsComparedAndSaved` changes each field on its own and checks it breaks equality and
  comes back from the content and the SVG; `Fields.EveryKeyIsUnique` checks no two fields share a key (the old
  attributes are one flat namespace).
- It was the **enabling** change: multi-selection, presets, conversion and the ownership tests all reduce
  to *copy this group*, which is only expressible once a group is a thing.

## Ownership

One group owns each property. Nothing else may write it.

| Group | Owns | Present on |
|---|---|---|
| *Placement* | position, anchor page — on the overlay, no editor | every placed object |
| *Size* | width fraction — on the overlay, no editor | every placed object |
| *Compositing* | mute, blend — on the overlay, no editor | every placed object |
| **Shape** | `shape` | bubbles |
| **Skin** (the *Fill* section) | its Paint: `fill`, `fillKind`, `fillSecond`, `fillSpacing`, `fillSize`, `fillAngle`, `fillFade…` | objects with a silhouette |
| **Style** (the *Line* section) | `line`, `stroke`, `strokeWidth`, and every line's section (`flash…`, `brush…`, `drybrush…`, …) — **not the seed** | objects with a silhouette |
| **Texture** | `texture`, `rough…` | objects with a silhouette |
| **Effects** | `shadow…` | objects with a silhouette |
| **Text** | text, family, size, bold, italic, align (across and up and down), colour; the runs | every kind: balloons, standalone lettering, pictures (each words its own) |
| **Tail** | the list — how many, and each tail's values when one is added | bubbles |
| **TailItem** | `tip`, `baseWidth`, `bend` of one tail, by index | each tail object |
| **Colour correction** | curves, brightness/contrast, saturation | the strip |
| **Page exclusion** | one flag | each page object |

Three of these rows are decisions rather than bookkeeping:

- **Placement, Size and Compositing belong to the object, not to its look.** They live on the overlay
  (`StripOverlay`), never in the composition, so no editor writes them and no preset carries them. The enum
  keeps their names (`propertygroup.hpp`) only because a section's number is persisted. Blend is a row in
  OBJECT STATE that acts on the overlay; an imported picture's size, a percentage of its file's, is a row
  that sets its composition's size.
- **Text colour belongs to Text, not Skin.** Editing a balloon's frame does not edit its lettering, so
  the colour tool's two swatches are fill and stroke.
- **The style seed belongs to no editor.** It is set once when an object is placed and seeds the
  filter's noise; applying a preset must *preserve* it, or every restyled balloon in a chapter wears
  identical wobble.

### The text outline

`TextProperties::outline` (a Paint: a colour, or a halftone of a second colour over it) and
`outlineWidth`, in strip-scale pixels like `pixelSize`, so it means the same thing in the preview and in
the output; 0 is none, the default. Keys `textOutline…` and `textOutlineWidth`. It is occasional in a balloon and necessary for standalone text — a dark character
whose balloon and lettering are both black, with only the letters' outline in violet.

- **Drawn outside the glyph, not centred on it**: the glyph path is stroked at twice the width, round
  joins and caps, then the glyph is filled on top, so the letterform keeps the weight its typeface was
  drawn with. That is the comic-lettering convention, and it is one extra stroke over a path the painter
  already caches.
- **One place draws it**, with the letters: `Render::lettering()`, which the painter plays and `Svg::write()`
  writes (a balloon and a lettered picture alike); its pattern, if any, is `pm-text-outline` in the `<defs>`
  (`pm-text-outline-2` for the second words of a composition, and so on).
- **In the SVG it is two draws — stroked, then filled — not `paint-order`.** The render goes through
  librsvg; correctness there outranks elegance.
- **The bounds and the hit test grow by it**: `boundsOf()` widens the lettering's rectangle by the width,
  and `partAt()` answers *Text* on the band.
- **It joins presets with no code.** A preset's lettering is the `TextProperties` group, saved by the same
  walk, so a new lettering field is not listed twice.
- **The letters' shadow** is the balloon's `Shadow` and its Paint (`TextProperties::shadow`,
  `shadowFill`, keys `textShadow…`), cast by the letters with their outline: `textShadowOf()`
  (`lettering.cpp`) grows them by the outline's width and the spread together and hands that to the
  shared `shadowOf()`. A shadow is never a union of its caster and its band (a union of a line of
  lettering took a second and a half): `shadowOf()` returns `ShadowPaths`, the caster moved and how far
  it grows, drawn as the body and a round stroke `2 × grow` wide in one group (`shadowItems()`,
  `renderlist.cpp`: the painter fills it in one layer, `drawInLayer()`, the SVG writes it as a `<g>`), opaque,
  given the shadow's alpha once. A fading halftone measures from the caster and adds the spread. Drawn first in
  `Render::lettering()` (`shadowItems()` is the balloon's too), written with its own `pm-text-shadow` blur and `pm-text-shadow-fill` pattern; a soft one
  makes `hasFilter()` true, so the balloon previews through the library; its reach joins `boundsOf()`.
  Solid at offset 0 it is the second outline, soft at offset 0 the glow: no effect of its own for either.
  Its rows are the balloon's, `ShadowRows<TextProperties>`.
- **The letters' own paint** is a Paint too (`TextProperties::fill`): its colour keeps the key
  `textColour` it had as a plain colour, its pattern is `textKind`, `textSecond`, `textSpacing`,
  `textSize`, `textAngle`, and it does not fade. Written with a `pm-text-fill` pattern; the Text section's
  *Colour* is a `PaintRows`, as the Fill's is.
- **Its rows** are the Text section's *Outline* (a `FieldRows` over `textOutlineWidth`) and a `PaintRows`
  over `outline`, shown once anything bound has one.
- **Italic** (`italic`) works as `bold` does; the content writes it only when set, so a lettering without it is
  the file it was.
- **Runs** (`TextProperties::runs`, `TextRun`): stretches of the body in other lettering, each `{from, length}`
  over its characters and whichever of the family, the size, bold, italic and the fill (a Paint) it overrides;
  the outline, the shadow, the alignment and the line spacing stay the words'. Not a field: like the body they
  are the words' own, never a preset's (a preset clears them with the body, and applying one keeps the object's).
  Saved as `runs`, an array of objects under the lettering's keys (`fontFamily`, `fontSize`, `bold`, `italic`)
  and `fill`, an object of the Paint's own keys; only when there are some. `tidyRuns()` keeps them in order,
  within the body, without overlaps, overrides equal to the words' own or neighbours alike, on reading.

## The write contract

```cpp
class PropertyGroupEditor : public QWidget {
public:
    using Subjects = QList<const Composition*>;

    virtual PropertyGroup group() const = 0;

    //! Show these values. Called by the framework; never emits.
    virtual void bind(const Subjects& subjects) = 0;

    //! Write ONLY this group's properties into `target`. The single write path.
    virtual void applyTo(Composition& target) const = 0;

    //! Only what the artist touched since bind() — the multi-selection write path.
    virtual void applyEditedTo(Composition& target) const;

    //! The single-subject case.
    void bindOne(const Composition& subject);

signals:
    void changed();    //!< continuous — live preview, no history step
    void committed();  //!< settled — one history step
};
```

The write path, in outline:

```cpp
// OBJECT STATE, on any control change (ObjectState::onControlChanged)
for (Composition& r : boundObjects)              // the objects it was bound to, re-read
    for (editor : the groups r carries)
        editor->applyEditedTo(r);                 // only this group, only what was touched
emit changed(compositions) or committed(compositions);      // live preview, or one history step

// PanelBinder::applyEdits: onto the objects it was bound to (subjects());
// a commit leaves as overlaysCommitted → MainWindow → one undo step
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
the shape, because an object with no balloon has nothing to grow a tail from, and still writes only the tails.
`TailEditor::applyTo()` reads its tail's tip, so a spin box cannot undo a drag made since, and writes only
that tail. One level down, **`TailProperties`** is one tail by index: its `applyTo()` writes that tail and
no other, and an index the balloon no longer has writes nothing, so a deleted tail cannot come back.

One ordering rule follows from that, and it is the only one: **apply Shape before Tails.** Nothing else
among the groups can collide, because no property has two owners.

The second guarantee is the one that matters in practice: an editor holding a copy of the whole composition
would write back stale values for properties it never touched — a canvas resize during an edit being the
obvious way in.

`bind()` takes a **list**, not a pointer, **from the first line of code**. Retrofitting many-subject
support into nine editors later is the expensive version. It is a `QList` rather than a `std::span`
because the GUI builds as C++17 — `qt_standard_project_setup()`'s default — and nothing here is worth a
standard bump for.

## Roles

A property carries a **role** — its identity across kinds — and a multi-selection matches by role, not
by group. *Text colour* means the same thing in a balloon and in a standalone text, so selecting one of
each and recolouring is a single action.

| Role | Balloon | Standalone lettering | Picture | Tail |
|---|---|---|---|---|
| *position* | placement | placement | placement | tip |
| *fill colour* | `skin.fill.colour` | — | — | — |
| *outline colour* | `style.stroke.colour` | — | — | — |
| *text colour* | `text.colour` | `text.colour` | `text.colour` | — |
| *typeface* | `text.family` | `text.family` | `text.family` | — |

Two consequences:

- **Position is the one role every object has.** A tail of one balloon and the body of another can still
  be moved together, because a move is the same offset applied to whatever each object calls its
  position.
- **A panel with no sections is a legitimate state.** Objects and tails selected together have only
  *position* in common, and position is edited by dragging, so OBJECT STATE says so and shows nothing.

## Multi-selection

OBJECT STATE shows the **union**: a section is there when at least one selected object carries its group
(`carriesGroup()`), bound to the objects that carry it and written back only to those — the skin to the
ones with a silhouette, the lettering to all. A value that differs across them reads **Mixed**; editing it
writes to every object that carries it.

The **object menu** offers the **intersection** instead, because an entry that acts on part of a
selection is an entry that lied about its subject. The panel used to show the intersection too, which hid
the lettering from a balloon and a lettered picture selected together — the one thing they share.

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

A preset is a **balloon and a lettering**: the balloon's shape and its style (`BalloonStyle`: Style, Skin,
Texture, Effects, the next tail's look), absent for a text preset, and the Text group minus its words —
everything a balloon *is*, minus everything it *says*. It populates those groups and nothing is locked afterwards;
see [[Object state and tool options|Development-Strip-Editor-Panels]] for the badge that reports whether
the values are still the preset's.

## Tests

The ownership table above is the first thing in this GUI that the build can enforce, and the mechanism
is ordinary **GoogleTest**, the framework the library's tests use. `tests/gui-unit-tests/` links `Qt6::Gui`
and nothing else, so anything it can reach is free of `QWidget` by construction.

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
`QWidget` — and it was written with the first group, when it was one test rather than nine. There are
87 now, in seven files: the property groups (one per group, the two colour groups' boundary, the seed,
the file format and its golden render, conversion and import, which groups a composition carries, the shapes,
lines and effects), presets, colour adjustments, resizing, fitting the lettering, and the workspace
folder and its lock.

The target is `tests/gui-unit-tests/`, off by default so an ordinary Qt Creator build is unaffected:

```
cmake -S . -B build/tests -DPLATEMAKER_GUI_BUILD_TESTS=ON
cmake --build build/tests --target platemaker-gui-tests
ctest --test-dir build/tests
```

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Object state and tool options|Development-Strip-Editor-Panels]] · [[History and undo|Development-Strip-Editor-History]]
