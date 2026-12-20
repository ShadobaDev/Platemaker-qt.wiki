# Object state and tool options

The two panels that used to be one, the tree that used to be a list, and the rule that keeps them from
becoming the same thing again.

> **Status — built; the OBJECT STACK nests the strip's pages and a bubble's words and tails.** `ObjectState`,
> `StripState`, `BubbleToolOptions`, `PresetStore` and the tree exist; the strip is pinned last with its
> pages under it, and a bubble's words (*Words n*, an **Aa** glyph) and tails under it, a lettered picture's
> words too; a text object is its one words and gets none. A words row picks those words alone
> (`ObjectController::selectWords()`); with one words left, *Delete words* is not offered.
> A selected tail shows only its own section in OBJECT STATE — width, bend, *Delete tail*; picked words show
> only the Text section, for them alone, and *Delete words*. An object with several words edits their lettering
> in its Text section as a set's (what was touched goes to every words; no text box). See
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

A breadcrumb naming the subject, then one **collapsible section per property group** the selection has,
sorted onto **thin tabs**. Qt has no collapsible container, so `widgets/collapsiblesection/` supplies one — a
disclosure arrow over a content widget, rather than a checkable `QGroupBox`, whose checkbox means
*enabled* and reads as "turn this off".

- **Three tabs, by the question a group answers:** **Shape** (its form — Shape, Tails, a selected tail, a
  mask), **Style** (its paint — Fill, Line, Texture, Effects, a censor's Effect) and **Text**. One table,
  `categoryOf(PropertyGroup)` in `objectstate.cpp`, places every group; it is a `switch` with no `default`,
  and the build makes an unhandled enumerator an error (`/we4062`, `-Werror=switch`), so a group added later
  does not build until it has a place. A picture's size and the blend are the table's fourth place,
  **above the tabs**: every object has them, so they never make a tab.
- **The tabs never ask what is selected.** Which sections show is decided as before (the subject rules,
  `carriesGroup()`); `CategoryTabs` reads only the result, from the sections' show and hide events. A
  category is present while any of its sections shows, and the tab row shows while **two or more** are
  present: a balloon has Shape · Style · Text, a censor Shape · Style, while a text, a picture, a mask, a tail
  or words show one page and no tabs.
- **The tab picked is remembered** across sessions per set of present tabs, so the next balloon opens where
  the last was left; a set never picked opens on Text if it has it.
- **A section alone on the page shown is pinned open** (`CollapsibleSection::setPinnedOpen()`): shown expanded and deaf to clicks, its
  remembered expansion untouched.

- **The shape's parameters** (corner radius, lobes, edge — `ShapeEditor::parameters()`) sit in the *Shape*
  section under its tiles, as in TOOL OPTIONS.
- **Under the tabs, past one rule:** the actions (*Fit to text*, *Add words* for a balloon or a picture,
  *Delete* — *Delete tail*, *Delete words* for those).
- **One column of fields.** Every form in the panel, in a section or under them, has its labels as wide
  as the widest (less a section's indent, `CollapsibleSection::k_contentIndent`), so every field starts
  at one place whichever rows show (`alignLabels()`, once, after the panel is built).
- **Collapsed by default** (but for the most edited, and a section pinned open). Expanding is manual and the
  state persists across selection changes of the same kind, because the editors are updated in place rather
  than rebuilt.
- **The header names the subject** — *Bubble*, *Text*, a picture's file, *Tail n*, *Words n*, *N tails* or
  *N objects* — and, after it, the chip of the preset the object was made from.
- **Empty is a legitimate state.** Nothing selected, or a selection with no roles in common, shows a
  short line saying so. It is not hidden and the panel does not become something else. A multi-selection
  reads *N objects* and shows the union of its sections — see [Selection](#selection), below.
- **Mixed values** are shown as `Mixed` rather than as one object's value standing in for all. It
  appears with several objects (or tails, or words) bound, on a control whose value differs between them, and
  on the Text section's lettering rows for letters selected in the text box that differ. It is
  not a value: setting the control gives that one property to every selected object that has it, and
  the control cannot be put back to `Mixed`. **Undo** brings the differing values back.
- **Number boxes have a bar.** Every number box in the strip editor, its dialogs included, has **−** on its
  left, **+** on its right, its value centred, and behind it a bar for where the value sits in its range.
  Dragging along the box sets the value at the pointer, in whole steps; a click without moving places the
  text cursor, so typing works as anywhere else. A box whose range reaches far past the values in use ends
  its bar sooner (text size at 120 px, a picture's size at 400 %): a drag stops there, typing still reaches
  the maximum. A whole drag is one undo step. The look is the application style's (`AppStyle`), the drag
  and the centring an application-wide filter (`NumberBox::Filter`); both apply to a spin box under the
  editor's root, which sets `NumberBox::k_scopeProperty`, and read the bar's end from the box's `barMax`
  property, set by a field table's `RowSpec::barMax` or where the box is built.

**Which sections exist comes from the selected object's kind**, and nothing else. A shapeless text
object has no fill to edit and no tail to grow, so Fill, Line, Texture, Effects and Tails are **absent** — not greyed. A
greyed control promises something deferred; these are not deferred, they are not part of that object.
The same rule scales to a multi-selection: a section is there when at least one selected object carries
its group, bound to the objects that carry it ([[Property groups|Development-Strip-Editor-Properties]]).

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
be": a preset picker, a few of OBJECT STATE's rows, and the application's primary/secondary colour pair.
**Which rows is a map in the tool registry** (`Tool::optionRows`, a list of `Row`): the Speech bubble shows
the shape's tiles, whether the balloon has a tail, and the fill's and the line's colours, the Text tool the font, the letters' colour and
their outline. Each property editor names its rows (`PropertyGroupEditor::rows()`) and shows only those it
is given (`showOnly()`); OBJECT STATE gives none and shows them all. The rows a tool leaves out are not
edited for the next object: they come from the preset picked, or the default, as they are.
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

The picker names what the next object is made from: *No preset* — the default, a default `BubblePreset`'s
values, which is not a preset and is not listed — or a preset. A row changed in TOOL OPTIONS is laid over
it and the picker keeps the name; picking again starts over from it. Presets are saved from an object
(*Save as preset…*), not here; *⋯ → Delete preset* removes the picked one when it is the artist's own.

**Manage presets** (*⋯ → Manage presets…*, `presets/presetsdialog.*`, a `.ui` form) lists the presets, draws
the selected one as a balloon saying something, and edits it with OBJECT STATE's editors, every row
(`PropertyGroupSet`, built into the form's `editorsHost`). A preset is saved explicitly — *Save*, *Revert*,
and a question when another preset is picked or the dialog closed with edits unsaved — because an edit
changes what the next objects made from it look like, and nothing that exists: a preset is copied into an
object, never attached to it. The built-ins are drawn but not edited, renamed or deleted; *Duplicate* makes
an editable copy. *Import…* and *Export…* are the same functions as *Tools → Import / Export bubble presets*
(`importPresetPack()`, `exportPresetPack()`). The dialog is its own region of the strip editor's layers
(`cmake/check_layers.cmake`): it uses `properties/`, and the main window opens it.

Laid out in three columns, so a long list of objects does not push the preset's editors out of sight:

```
+--------------+---------------------+--------------+
|              |  sample             |              |
| PRESET LIST  +---------------------+ OBJECTS MADE |
| (and its     |  OBJECT STATE's     | FROM IT      |
|  work)       |  editors            | (and Show)   |
|              |  Revert  Save       |              |
+--------------+---------------------+--------------+
|                                            Close  |
+---------------------------------------------------+
```

**A preset onto existing objects** — OBJECT STATE's *Apply a preset…* picker, or *Apply preset ▸* on the
object's menu — restyles every selected object we draw, one or many, as one history step, after a question
(*Accept*, *Cancel*) asked in one place, the editor, since it replaces their look. Their words, size and
tails stay; a text object keeps having no shape; a picture is left alone (`applyPresetToSelection()`).
*Reset to default* beside the picker, and on the menu, does the same with the default — no preset — and
clears the origin (`resetSelectionLook()`).

**Presets come in two kinds, read from the look** (`isTextPreset()`): one with no shape, saved from a text
object, is a **text** preset; every other is a **bubble** preset, the built-ins among them. Each list offers
the kind it can apply: the Text tool's picker text presets, the Speech bubble's bubble presets, OBJECT
STATE's picker and *Apply preset ▸* the selection's kind (both, in two sections, for a set of the two).
*Manage presets* has a tab per kind (*Bubbles*, *Text*), the text tab showing only the lettering's editors;
an *Artwork* tab would come with presets for artwork.

**An object remembers the preset last applied to it** (`Composition::preset`: the preset's uid and
its name then), set by applying one — drawing with it picked, *Apply preset ▸* — and by *Save as preset…* on
the object it saved from. It is a hint of where the look came from, never a link: an edit to the object
leaves it, and an edit to the preset changes no object. Similarity is not binary, so no comparison clears
it; only another preset replaces it. A preset keeps its uid (`BubblePreset::uid`) through a rename, an
edit, an export and an import; a built-in's is fixed in code.

The object's row in the OBJECT STACK and OBJECT STATE show it as a chip, *Shout-based*, under the preset's
current name. In OBJECT STATE a click opens *Manage presets* on that preset, whose list of *Objects made
from it* covers every project of the workspace, grouped by project; *Show* opens that project's strip
editor on the object. A preset that is not among the artist's (deleted, or another machine's) is named as
it was applied, muted; a click offers to make it one again from the object, under its uid
(`PresetStore::restore()`), so every object made from it is based on a preset of the artist's again.

## Object stack — a tree

One tree, in one place. An earlier draft had a tree inside OBJECT STATE **and** a flat list in the OBJECT STACK: two widgets
showing overlapping truths, which is the duplicated-panel mistake one level up.

```
▸ 🗨  "I don't know what's going on..." a bubble
   Aa Words 1
   Aa Words 2
   • Tail 1
   • Tail 2
▪ logo.svg                              imported artwork
▸ ▬ STRIP                               always at the bottom
   ▫ page 01
   ▫ page 02  …
```

- **Top-level rows are z-ordered**, front at the top, and drag-reorderable. Composite order *is*
  z-order, in the GUI and in the library alike.
- **Nesting is structural and is not reorderable** — words and a tail belong to their balloon.
- **A joined balloon is listed in reading order** (`Chain::order()`): its row, then its bubbles and bridges in
  turn, each bubble with its words and tails under it, a bridge with a glyph of its own. A balloon of one bubble
  has no bubble level: its words and tails sit directly under its row.
- **Everything is collapsed by default** and expands manually. Forty pages under the strip would
  otherwise be forty rows of noise.
- **The Grade tool's TOOL OPTIONS page is an image editor's colour menu**: the adjustments listed, the chosen one's controls
  below, applied live to the selection. It can act on the strip only; with anything else selected it
  says why and offers *Select the strip*, and picked with nothing selected it selects the strip itself.
- **Imported artwork is an `PictureObject`, not a bubble with nothing filled in.** *Import artwork…* copies
  the file into `overlays/` as `art-<sha16>.<ext>` and registers it with a picture composition — no authoring
  sidecar, so its drawing is not ours to re-type — but it is otherwise placed, moved, re-anchored, muted,
  resized, lettered and rendered like any other object, and OBJECT STATE shows it the same `ObjectState` panel as
  everything else, gated by which property groups the composition carries.

Selecting a row, clicking the object on the canvas, and the breadcrumb in OBJECT STATE are three views of one
selection and always agree.

- **The object stack is a tree, and a way to pick existing objects rather than a structure of its own.**
  Every row points at an object the editor already has — an overlay by uid, a page by input uid, words or a
  tail by its object's uid and its element id — and holds nothing else. Overlays are top level, front-most
  first, each bubble with a *Words N* row per words and a *Tail N* row per tail (a lettered picture with its
  words' rows), and last an object's *Mask*, its glyph the mask as a layer mask is shown (`maskGlyph()`: the
  frame white, hidden black, grey where it fades); **the strip is pinned last with its pages nested under it**,
  collapsed until opened.
  - **The strip and its pages are selectable subjects, not overlays.** `ObjectController::Subject` says
    which kind of thing is selected — none, an overlay, a tail, words, a bubble of a chain, an object's mask, the
    strip or a page — and selecting one lets go of
    every overlay through the same path an empty click takes. OBJECT STATE is a stack of two panels chosen by that
    subject: `ObjectState` for overlays, `StripState` for the strip and its pages.
  - **The strip** shows its page count, how many pages its grade skips, and the adjustments that grade
    applies — *Curves*, *Brightness & contrast*, *Saturation*, in the order the library runs them — each
    with its values, *Edit* (which opens it in the Grade tool) and *Remove* (one undo step, *Remove …*),
    the way an image editor lists the filters applied to a layer. Rows are rebuilt only when *which* adjustments apply changes;
    while a slider moves only their text is rewritten. The strip cannot be dragged, dropped on or muted:
    a strip that could be hidden would stop showing what renders.
  - **A page** shows its size in the strip and **Excluded from colour correction**, which adds or removes
    its uid in `ColourCorrection::excludedInputUids` — the one colour decision the library lets a page
    make. The toggle is made against the grade the editor last showed and goes out as one undo step,
    named *Exclude page from colour correction* or *Include page in colour correction*.
  - **Every row wears the object it stands for.** The glyph is the object's own silhouette — *this*
    balloon with *its* tails — scaled into `k_rowGlyphPx` points from `Geometry::silhouette()`, filled in the object's
    colour and outlined in the palette's, so it survives both themes. There is no rendering and no library
    round-trip: the path is already geometry. The lettering is left out because the row's text *is* the
    lettering — the first `k_labelChars` characters of it. A shapeless object wears **Aa** (drawn as
    outlines, so hinting cannot clip it), and so does a words row; a tail row wears a tail, and imported artwork wears itself,
    scaled; the strip and its pages wear glyphs of their own, so no row is shorter than its neighbours.
    A tail's glyph is a curved sliver rather than a V, because the tree already draws a chevron beside it.
    Every glyph is drawn at the view's `devicePixelRatioF()` — drawing at one and letting the view scale up
    is what makes an icon look soft on a scaled display — and cached per object against what it is made of:
    the shape, the tails, the box, the two colours and that ratio.
  - **Every row reports what is true of its object**, as chips after its name: *unanchored* (in the
    Warning tone) when the page it was placed on is not in the strip, the preset it was made from, and the
    blend mode by name whenever it is not `Over` (both neutral).
    They are facts nobody typed and that the row says nowhere else — **muting is deliberately not among
    them**, because the row's own eye (its check state, drawn open or closed by the application stylesheet)
    already answers it, and a chip repeating the control beside it
    is a second voice saying the same thing. The blend mode is lower-cased here and Title Case on the
    menu, also deliberately: a menu entry is a command and a chip is a remark.
    - **The chips win the width.** `layOutBadges()` drops a chip that would cross the row's edge, and
      silently, so a long line of lettering would have stopped the row reporting; the name is elided to
      whatever the chips leave. An unanchored object correspondingly **lost the word *orphan* where its
      page number goes** — the chip says that now, and saying it twice cost the row the width it needs.
  - **What the artist opened stays open.** A row is moved by taking it out and inserting it, which makes
    the view forget whether it was expanded, so that is carried across; and rows for deleted objects are
    removed before the strip is placed, so a deletion above it does not move — and fold — the strip.
  - **Updated in place, never cleared and refilled.** Every edit returns to the editor as a feed, so a
    tree rebuilt on each feed would lose what the artist had open, selected or scrolled to at exactly the
    moment they were using it; rows are matched to overlays by uid and only what changed is touched.
  - **Drops land between rows, never onto one** — no row accepts a drop — because nesting is structural
    and not something a drag may create. A tree moves a row by taking it out and inserting it again, so
    a drag can arrive as several model signals: they restart one zero-length timer, and the commit it
    fires compares the rows with the overlays and records nothing if the order did not change. The
    take also clears the row's selection, which is ignored until that commit has re-shown it.

## Selection

- **The selection is a set with a primary.** `ObjectController` holds the selected overlays in the order
  they were picked; the **last** is the primary, which is what `selectedOverlay()` returns and what every
  single-subject path still reads. The canvas gathers a set with Ctrl+click — the scene always
  multi-selected, the controller used to take the first item and drop the rest — and the tree gathers one
  with Ctrl and Shift (`ExtendedSelection`).
  - **The strip and a page stay single, and so does a tail picked without Ctrl.** Picking one collapses
    the set: there is one strip, a page is a row of it, and a tail belongs to one balloon. With Ctrl a
    tail joins the set instead (below).
  - **OBJECT STATE binds the whole set** through `setCompositions()`: the sections shown are those at least one
    selected object carries, and a control whose value differs across the selection says **Mixed** rather
    than showing the first object's. Every control kind has a way to say it — a chequered swatch, a spin
    box using the value below its minimum with Qt's `specialValueText`, a combo with no current entry and
    a *Mixed* placeholder, and a tri-state check box — so fill, outline, stroke width, line, texture,
    font, size, bold, alignment and the lettering's colour are all editable across a selection.
    So is every generated row (`FieldRows`, `properties/fieldrows.hpp`, e.g. the flash's eleven): each
    row is *Mixed* and *touched* on its own.
  - **Shape and the tails are absent for a set, and so is the lettering's own text**: giving several
    objects one shape is a conversion, adding a tail to five balloons is five objects, and five balloons
    do not share one line. The rest of the Text section — font, size, bold, italic, alignment, colour — is
    there; what is set for a set is each words' own whole, so it is taken off their runs (a run's fill stays).
  - **The text box is a small word processor** (`TextEditor::showSelection()`). Letters selected are the font,
    size, bold, italic and colour rows' subject: they show the selection's lettering (*Mixed* where its letters
    differ; a *Mixed* size steps up from the least and down from the greatest, `MixedSpinBox`), and a change makes
    or changes a run over it (`setOnSelection()`). Once the caret has been put in the box, the caret alone shows
    the lettering of the letter before it, and a change is the lettering of the letters typed next
    (`mergeCurrentCharFormat()`): nothing changes on the strip until one is. Select all, then change, sets the
    words' own, as a run over the whole text is folded into them (`tidyRuns()`). The panel just bound, before the
    caret is put in the box, edits the words' own and takes the field off every run (`clearFromRuns()`). The runs
    ride on the letters as character format properties (`putRuns()`, read back by `fromBox()`), so typing carries
    them along. The box shows each letter in its family, bold and italic, its size as a rank among the sizes in
    use (one pixel apart from the box's own) and a run's colour, through a `QSyntaxHighlighter` (`lookOf()`): a
    look, never in the document. A rebinding keeps the selection or the caret the subject.
  - **A role is which objects a group is bound to.** The skin editor is bound to the shaped objects only,
    so lettering with no balloon neither votes *Mixed* with a fill it never uses nor receives one.
  - **Writes are property-granular for a set**: `PropertyGroupEditor::applyEditedTo()` writes only what
    the artist touched since `bind()` and leaves every other property as each object had it. One subject
    still takes the whole-group `applyTo()`. The edits come back as `changedMany()` / `committedMany()`,
    in the selection's order, and land as one history step (*Edit N objects*).
  - **The colour tool follows the same rule**: poured onto an object that is part of a selection, it
    paints every selected object in the role it has, as one step, and the selection stays.
  - **Delete acts on the whole set, as one history step** (*Delete N objects*) — one gesture, one undo.
    Duplicate, *Apply preset ▸* and *Re-anchor to ▸* are **disabled** while several are selected: they act on
    one object and say so.
  - A feed re-applies the set and drops whatever no longer exists, so an undo that removed two of five
    leaves three selected rather than clearing the lot.
  - **A selection may hold objects and tails at once**, because *position* is the role they share: a tail
    of one balloon and the body of another are dragged as one thing. Ctrl gathers them — on a tail's row in
    the tree, or on its handle on the strip — and the balloon a selected tail belongs to is selected with
    it, because its handles only exist while it is. OBJECT STATE then shows **no** property sections: what such a
    selection has in common is where it sits, and that is edited by dragging rather than in a panel.
  - **Dragging one of a selection moves all of it** — *position* is the one property every object has.
    Each co-mover is placed at the position it held when the drag began plus the drag's delta, so a fast
    drag cannot make the formation drift; the whole move is **one** history step (*Move N objects*), and
    each object re-anchors to whatever page it lands on, exactly as a single drag does. Only a **move**
    carries the others: a resize is that object's own size.
- **Selection is the canvas's, not a tool's.** Every object is selectable, movable and resizable under
  every tool; an unanchored one is the only exception, because it is not on the strip. A tool decides
  what a *placement* creates — armed in `CanvasInput` and drawn by `Placement` — so `ObjectController`
  knows nothing about the active tool; it is told only what TOOL OPTIONS says the next object is
  (`setToolDefaults()`). Anything more would put the same gate in two places
  and make the object panel depend on a cause the artist cannot see.

## The object menu

- **The object's context menu is the widgets' own action list**, the same `QAction`s on the canvas and
  the tree, so the two cannot drift and every entry keeps its shortcut; a right-click selects the object
  it points at unless that object is already part of the selection. The tree shows them as a `QMenu`
  (`Qt::ActionsContextMenu`); the canvas (`Qt::CustomContextMenu`) as a `CanvasMenu` or the same `QMenu`,
  as the application's preferences say (`CanvasMenuSettings`, in `QSettings`, set in *Edit →
  Preferences…*):
  - **`CanvasMenu`** is a child of the viewport laid over all of it: it dims the strip, a press beside it
    or Esc closes it, and it moves itself in from an edge. Seven buttons around the pointer —
    *Duplicate* north, *Delete* east, *Send to back* west, and four diagonals by kind
    (`ObjectMenu::canvasButtons()`: a balloon, lettering, artwork, a mask object, several objects) — and
    below them every other visible entry, grouped by the separators, whose text is the group's title. A
    button whose entry does not apply is greyed, never removed, so a slot keeps its entry for a kind.
    Nothing selected, or a tail alone: the plain menu.
  - **The flick** (a preference): the right press opens the menu, the release chooses what the pointer
    points at; within the dead zone the menu stays open. `ObjectMenu` watches the viewport's press, move
    and release without taking them, so the press still selects. Its filter is installed before
    `CanvasInput`'s and so runs after it: the Colour picker, which owns the right button, keeps it.
  - **The sections** (Look, Arrange, Group, Shape and text, Object): what the object looks like —
    *Apply preset ▸*, **Blend ▸** — then where it sits in the stack — **Bring forward**, **Send back** — then
    what happens to it whole: **Convert to ▸**, *Re-anchor to ▸*, *Duplicate*, *Delete*, and *Import
    artwork…* which needs no selection at all.
  - **A joined balloon's entries** ([[Joined balloons|Development-Strip-Editor-Objects#joined-balloons]]): *Join*
    with two balloons selected, *Add bubble* on a bubble, and *Delete* on a picked bubble or bridge, which splits
    the chain when it cuts one.
  - ***Add tail*** on a balloon or a bubble of it (not a censor): one more tail from the picked bubble, placed by
    `addedTail()`, the rule OBJECT STATE's *Add tail* uses too (`Edits::addTail()`); the new tail is selected.
  - ***Add mask to object*** on an object with none, or on an element of it
    ([[An object's own mask|Development-Strip-Editor-Objects#an-objects-own-mask]]); *Delete* on the picked mask
    removes it.
  - **Blend is a property of every kind, so it is in OBJECT STATE as well as on the menu.** `BlendEditor`
    (`properties/`) is the one row a balloon, a piece of lettering and imported artwork all show —
    deliberately **not** a `PropertyGroupEditor`, because blend lives on `StripOverlay` rather than on
    the composition: it belongs to the object, not to the drawing. A selection that disagrees
    shows *Mixed* (no current entry, a placeholder), exactly as a mixed swatch does. A selected tail
    has no row: its composite is its balloon's. The menu's tick and the row read **one** computation,
    `selectionBlend()`, so they cannot disagree.
  - **Blend** applies to the whole selection as one step, and the tick shows the mode only when the
    selection agrees — the same answer OBJECT STATE gives by saying *Mixed*. The mode has been in the model, the
    compositor and this preview since the library shipped it; this menu and the row are what reach it.
  - **The colour entries spend the pair**: *Fill with primary colour* and *Outline with secondary colour*
    apply it to every selected object that has that role, exactly as the colour tool does when poured onto
    one — the menu is what makes the gesture discoverable. They read the pair and never write it.
  - A line style that arrives on an object with no seed gets one through `topUpStyleSeed()` — the
    one place that mints one, which `collect()`, a preset and a fresh placement all call.
  - **Save as preset…** stores the selected balloon's look through `PresetStore`, which is the one place
    that knows a preset carries no lettering.
  - **Convert to ▸ crosses the one boundary there is: Text or Balloon.** An object either has a
    balloon — to fill, to roughen, to grow tails from — or it has not, and that decides which
    property groups it carries at all. *Which* silhouette is a property, so it is not in this menu; a
    conversion to Balloon arrives at the balloon TOOL OPTIONS shows, its tiles' shape in its style. The whole selection goes in one step, and an object already of that kind passes
    through untouched — including its place in the stack, since nothing in the conversion reorders
    anything. Select two texts and a balloon, convert to Balloon, and the balloon is simply not in the
    diff. The tick is on the kind, so any silhouette ticks *Balloon*, and only when the selection
    agrees — as Blend's does.
    - **What an object is, is what it has.** To text, the balloon goes, with its style and its tails
      (`withoutBalloon()`): the words keep the size and the place its body had. Back to a balloon, it is a
      new one, with no tail (`withBalloon()`). Undo brings the old one back.
    - **A kind is something only an authored object has.** Imported artwork has no balloon to convert
      and a tail is not a kind of object, so a selection containing either can reach nothing and the
      menu is greyed. Every authored object can reach every shape, which is why the *intersection* the
      menu offers is, today, either all of them or none.
    - Shapes are named in **one place** (`shapes.cpp`: the kinds' titles and the templates' titles),
      so this menu and OBJECT STATE's shape tiles cannot come to call them different names. The tiles
      are the templates; a tile is current while the shape equals its template, and picking one is
      what the tails follow (`ShapeEditor::picked()`), not editing a parameter.
  - **Bring forward / Send back** (and *to front / to back*) move the selection through `stripOverlays`, which
    *is* the composite order — the list has always shown it, reversed, and a drag has always committed it. They
    move rows of the stack, not places in the vector (`Document::move()`): a member moves among its group's
    members and stops at the group's edge; an object in none, or a whole group, passes an object in none or a
    whole group in one jump. Several picked rows each pass the next row not picked, keeping their order; a block
    at the end holds. An entry is greyed where nothing can move (`Document::canMove()`). No move splits a group.
  - **Group** (Ctrl+G) makes the selected objects a group named "Group N", gathered next to the topmost of
    them, its name then opened for editing in the stack; **Add to group ▸** gathers them to a group;
    **Remove from group** takes them out (one from between members moves just above them, so a group is never
    split); **Ungroup** (Ctrl+Shift+G) and **Rename group** act on groups all of whose members are selected —
    which is what picking a group's row does. Each is one undo step (`Document`'s operations, in
    `ObjectController`).
  - **Delete** with a whole group picked is *Delete group with its objects*: the editor asks first, naming the
    groups and listing the objects that go (`ObjectController::groupDeleteRequested()`), wherever Delete came
    from; Yes removes them and the groups in one undo step. An empty group's row picks the group itself, which
    Delete removes at once and Rename names.

## The rule that has to hold

**An editor never knows which surface it is in.** If a group's editor must be more compact under the
rail than on the right, the *surface* asks it to be compact; the editor does not ask where it is.

The previous attempt failed exactly here — the panel carried an enum naming its own seat — and the
visible result was two panels a few hundred pixels apart showing the same large control grid. The enum
was deleted rather than refined.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Property groups|Development-Strip-Editor-Properties]] · [[Advisories and badges|Development-Advisories]]
