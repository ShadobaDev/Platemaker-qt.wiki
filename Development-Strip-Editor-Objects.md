# Strip editor — objects

Bubbles and their tails, what every placed object shares, placement and creation, presets, and imported artwork. Moved word for word from the repository's former `docs/SPECIFICATION.md`.

<!-- moved from docs/SPECIFICATION.md, lines 421-442 -->
#### 2.5.4 Text & bubbles (Bubble / Text tools)

- **One object, two tools.** A bubble is an `ObjectRecord` (`widgets/objectrecord/`): shape, box, tails,
  text, font, colours, line style. The Text tool is the same object with `shape == None`. Nine silhouettes (`shapeOrder()`), plus `None`;
  each brings the rectangle its text may occupy (`textSafeArea()`), which is the half that takes the
  thought — a path is a few lines, knowing where words fit inside it is what stops them crossing a
  stroke.
- **Tails are a list.** Each is a tip (in balloon coordinates, and free to fall *outside* the balloon), a
  base width and a bend. The base is found by casting a ray from the balloon's centre and binary-searching
  for where it crosses the silhouette with `QPainterPath::contains()` — shape-agnostic, so every shape
  grew a working tail for free and a tail may leave any edge. `Painter::bounds()` therefore computes what
  the record actually covers; `box` is the balloon alone.
- **Each tail is an object of its own.** It shares nothing with its siblings: its width and bend are its
  own, and *Add tail* only seeds a new tail's starting values from the last one. It is selected in the
  object tree or by pressing its handle on the strip, which leaves the bubble selected there — its handles
  exist only on a selected bubble — but hides its box and corner grips, which stop resizing while a tail is
  the subject; the selected tail's handle is drawn hollow. OBJECT STATE then shows only **Tail** (width, bend) and
  *Delete tail*, which removes that tail and selects its bubble. A press anywhere else on the bubble selects
  the bubble again.
  - **A tail is addressed by position**, `ObjectController::selectedTail()`, not by an id: undo restores
    whole states and holds no tail by number. A feed that changes how many tails the bubble has cannot say
    which one went, so the selection moves up to the bubble.

<!-- moved from docs/SPECIFICATION.md, lines 757-967 -->
- **Every placed thing is a `StripEdit::Object`.** One `QGraphicsObject` per overlay, and everything an
  author does to one is the same whatever kind it is: select, move, drag a corner, mute, delete,
  reorder. That all lives on the base class, once — including the grips, the drag state machine and the
  "report only a settled drag" rule the undo stack depends on. A kind supplies only what it draws, how
  big that is, and any extra handle it offers.
  - **`BubbleObject`** — painted from the **authoring model** by `Painter::paintPaths()`, so typing
    updates the strip with no file round-trip and the preview is the render because both go through one
    function at one scale. Its tails are the object's handles.
  - **`ArtworkObject`** — imported artwork, drawn from its own pixmap, with no parameters to edit. It
    keeps aspect on a corner drag, because the record stores one width fraction and a distorted one is
    not expressible.
  - **What is clickable is the box, not the bounding rectangle.** `Object::shape()` is the box, plus the
    tail tips (grabbable at any time) and the corner grips while selected. Qt's default would be
    `boundingRect()`, which here is the *drawn extent* — balloon ∪ glyphs ∪ every tail tip, padded for
    grips — a rectangle largely made of empty page whenever a tail is long, and one that lets the upper
    of two overlapping bubbles swallow presses meant for the lower. A tail's shaft is left out
    deliberately: it is a thin sliver far from anything anyone aims at.
  - **The split is a correctness measure, not tidiness.** One item class switching on whether a pixmap
    had been handed to it forces every caller to re-derive the same distinction from the model
    (`m_records.contains(uid)`) — and the ones that get it wrong persist a *default* bubble over
    imported artwork, or make Duplicate write a blank balloon. With two types none of that is
    expressible. Three model-side asks remain and all three are legitimate: choosing which object to
    build, naming a row before the scene has a layout, and comparing records in
    `Project::applyOverlays()`.
- **Placement is resolution-independent.** Every coordinate and the artwork's width are stored as
  fractions of the render's target width, so re-profiling a chapter moves and resizes every object
  proportionally and nothing has to remember what the numbers used to mean. `Layout::targetWidth()` is
  that unit on the GUI side — the strip's width, which *is* the target width because the page domain
  scales every page to it — and `Layout::pixels()` / the write-back in `onOverlayGeometryCommitted()` are
  the only two places a placement crosses between the two forms.
- **Placement is page-anchored.** An overlay stores `anchorInputUid` plus an offset from that page's top;
  the viewer resolves it against the layout it just built, exactly as `ProcessingPipeline::run()` does.
  Dragging across a page boundary silently re-anchors. An overlay whose page is not in the strip is shown
  greyed and listed as an orphan — never re-homed, never deleted.
- **Creation is the library's.** The viewer emits `recordCreated()`; `Project::createOverlay()` writes
  the SVG and calls `ProjectItem::addOverlay()`, which mints the uid, hashes the file and dedups identical
  content. Every other edit arrives as the complete new state on `overlaysCommitted()`.
- **Which preset an object looks like is computed, never stored.** `PresetStore::matching()` restyles
  the object by each preset in turn and keeps the one that changes nothing; `lookLabel()` names it, or
  says *Custom*. A remembered "this came from Shout" would be a field that goes stale on the next edit
  and has no answer at all for a selection of several — this one self-heals if the artist edits back to
  an exact match, and answers *Mixed* when a selection disagrees.
  - **Only the groups a preset fills are compared** — shape, fill & outline, line style, text style. The
    box, the tails and the lettering are the object's own and `applied()` copies them across, and the
    style seed belongs to no group: comparing whole records would make a re-rolled outline report as a
    different look.
  - It is shown where it answers something: **OBJECT STATE** says what the selection *is* (*Mixed* when they
    disagree, nothing at all for a tail), and **the OBJECT STACK** names the preset on a row **only when it matches
    one** — *Custom* on every hand-made balloon would be a column of chips reporting that there is
    nothing to report.
  - **TOOL OPTIONS wears no chip.** Every property a preset covers is on screen a few points below the picker, so
    a chip there would report what the controls already say, and beside the picker it read as a second
    control answering the same question — the fault this panel was rearranged to fix.
  - **The picker offers; it never claims.** The combo in TOOL OPTIONS shows a prompt and no current entry, because
    a drop-down showing an entry means *this is what is selected* and a preset is a one-shot fill that
    stops describing anything the moment a control moves. *Save…* and *Delete* act on the look the
    controls currently **are** — `matching()` again — rather than on a picker's selection.
- **A preset is a bubble with nothing said in it.** `BubblePreset` (`widgets/stripeditor/presetstore.hpp`) is a name
  plus an `ObjectRecord` whose `text`, `box`, `tails` and `styleSeed` are meaningless — applying one
  copies the *look* over the selection and copies the content straight back, so restyling never touches
  the lettering. With nothing selected it restyles `prototype()` instead, which is what the next
  placement is built from. Serialised by taking `ObjectRecord::toJson()` and removing those four keys: the
  reader's defaults fill them back in, and a styling field added to `ObjectRecord` is carried without
  being enumerated anywhere. Built-ins are code and are not deletable; the artist's own live in the
  application config (`QSettings`, key `bubblePresets`) because restyling follows the artist, not the
  chapter. A *pack* is the same array in a file, marked with `platemakerBubblePresets`, imported by
  replacing same-named presets rather than accumulating them.
- **Both axes have a name, and one place each.** *Which silhouette* an object wears is a property;
  *whether it has one* is `ObjectRecord::hasSilhouette()`, the one structural question — it decides
  which property groups the object carries at all. *Whether we author the object* is
  `ObjectController::isParametric()`: true for something whose drawing we generate from a record, false
  for imported artwork. Both were written out by hand at every call site — the silhouette test twenty
  times in eight files, in both polarities, and the authored test eight times. The review counted the
  second as the missing abstraction behind two shipped bugs (E6a, E6a.1), and a third had survived into
  this refactor: OBJECT STATE bound a **default balloon** to a selected picture, because `ObjectRecord::Map::value()`
  returns one for a uid it does not hold — so the panel offered a shape, a fill and a line style for a
  photograph, and swallowed every edit, since only a `BubbleObject` is ever written to.
  - **`carriesGroup(record, group)` is the one answer to "which sections apply".** The lettering is
    the group every kind carries; shape, fill, line style and tails all need a silhouette to sit on;
    `TailItem` belongs to a tail, which is not a record. OBJECT STATE writes it out for a single subject and for a
    set, and the object menu measures a selection by it — the panel used to carry two copies, one of
    which enumerated the groups it wanted by name, so a group added to one was missing from the other.
    A pure function of a record and header-only, which is what lets it be a test rather than a comment.
    What each surface *does* with the answer stays that surface's: OBJECT STATE shows a set the **union**, the
    menu offers only the **intersection**, and a set is never offered Shape or Tails because giving
    several objects one shape is a conversion.
  - **One write path, and pairing is stated rather than inferred.** `applyRecords(uids, records, …)`
    writes whichever kind each object is. There were three paths — one balloon, several balloons, one
    picture — differing in a `qobject_cast` and in what the history step was called, and the two that
    took only a balloon dropped a picture without saying so. The multi-object one also matched its
    records to the selection **by position** and refused whenever the two lengths disagreed, which is
    what made a mixed selection uneditable. OBJECT STATE's own signals carry records and no uids, so the objects
    it was bound to are remembered in `m_panelSubjects` at the moment of binding: a selection that has
    changed since cannot make the right records land on the wrong objects.
  - **A set of several binds whatever kinds it holds.** The panel sorts records into roles — skin and
    line style to the objects with a silhouette, the lettering to all of them — and writes each group
    back only to the objects it was bound from, so the union is what shows and nothing is written to an
    object that has no place for it.
  - **The objects hold the state; the controller holds no second copy.** `ObjectController` used to
    keep an `ObjectRecord::Map` beside the objects and write both at every edit — ten hand-maintained sync
    points, and a write path that updated one of them left the other describing something that is not
    on screen. What is left is a *seed*: the records the last feed brought, read only to build an
    object that does not exist yet and to answer for a uid that has none. Every other read goes through
    `recordFor()`, and what goes out on `overlaysCommitted()` is `currentRecords()`, derived from the
    objects at the moment it is asked for. A record reaches an object in exactly two places — its
    constructor, and the adoption loop in `setSource()`, which is the one direction a record travels
    from outside.
  - **Every object carries an authoring record, and `Object::record()` is how anything asks for
    it.** A balloon's is everything about it; a picture's says which file it is and what words are over
    it. The accessor used to be declared once per subclass, so a caller had to prove which subclass it
    held before it could read a record — twenty-three `qobject_cast`s, against one use of `kind()` —
    and a write path that proved only one of them dropped the other without saying so. What remains
    cast is what only one kind *has*: a picture's pixmap, a balloon's library rasterisation.
  - **The object is the authority on what a picture is.** `ArtworkObject` keeps its record describing
    the file it loaded, at that file's own pixels (`describePicture()`), so asking any object for a
    record can never hand back the default *speech balloon* that `ObjectRecord::Map::value()` returns for a
    uid it does not hold — the value behind four shipped defects. A record placed before pictures had
    one, or one whose size was guessed at import, is repaired the moment the object adopts it. The box
    matters because `Svg::write()` refuses an empty one, so an unrepaired picture silently cannot
    be lettered; the size itself is read by the one loader that asks an SVG rather than the image
    plugin, and carried on the import signal because the far end sees only the copy it just wrote.
  - **A row names a picture by its lettering, or by its file.** `ArtworkObject::label()` returned the
    constant *"(imported artwork)"*, which made every picture's row identical and two comments about
    it false.
  - **One OBJECT STATE for every kind of object.** A picture was given a panel of its own, on the grounds that
    it had no property groups; V5 gave it lettering, and what was left was `ObjectState` with its
    sections hidden — which is what deciding *which* sections apply already does (`carriesGroup()`).
    So a picture is bound like any other object: its file names it, its lettering is the same section a
    balloon's is, and its one extra question is a row. **Its size is a percentage of its own pixels**,
    where 100% is one image pixel per strip pixel — a percentage rather than a width because the
    artist's question is *how much bigger than I drew it*, and because the stored form is a fraction of
    the page, so the same percentage survives a re-profile. Like blend it belongs to the overlay rather
    than to the drawing, so it is not a property group and arrives through its own setter. Moving the
    spin box previews; releasing it is the one history step. *Fit to text* is absent for a picture,
    whose box is the picture's and not its words'.
  - **The object's menu offers artwork only what applies to it.** *Apply preset ▸*, *Save as preset…*,
    *Apply from tool options ▸* and the two colour entries are **absent** — not greyed — unless
    **every** selected object can take them: greying says *not now*, and these never apply to a picture
    somebody else drew. The intersection rather than the union, the same rule *Convert to ▸* follows
    (Q32) and for the same reason — offering *Fill with primary colour* over a balloon and a picture
    would be offering to do it to both and quietly doing it to one. In their place artwork has two of its own, **Original size** (100%) and **Fit to strip
    width**, which a balloon does not get: a balloon has no size of its own, since its drawing is
    generated at whatever size it is given.
- **Placing artwork is a tool, not a menu entry.** The **Artwork** tool's options (TOOL OPTIONS) hold one picture
  — chosen once, previewed, and remembered in `QSettings`. There are two ways to put it down, and they
  differ in the one thing artwork cares about:
  - **Dragged out of TOOL OPTIONS' preview** it lands at **its own size**, centred where it was dropped — past
    the strip's edge if that is what it is, which for a sound effect is the point rather than a mistake
    to correct. The payload is a file URL, so a picture dragged in from a file manager lands the same
    way, under any tool.
  - **Dragged on the strip** with the tool armed, it is fitted to the box drawn.

  Arming the tool with nothing chosen asks for a file there and then, before any drag, so a dialog
  never interrupts one. It exists because importing used to be
  reachable only from the object list's context menu, which is not where anyone looks to *add*
  something. *Import artwork…* stays on that menu for the case with no tool armed.
  - **An imported SVG that carries a recipe comes home as a balloon.** Our own files hold the parameters
    they were drawn from in the `pm:` namespace, and `Svg::read()` reads them back — so a bubble
    sent by a collaborator, or copied out of another chapter, arrives re-typable instead of being filed
    as a picture of itself. Matched on the **namespace URI**, never the prefix, which in XML is only a
    local shorthand. A drawing with no recipe stays artwork, which is the honest answer: someone else's
    paths are not something our silhouettes can express.
  - **The namespace is `https://github.com/ShadobaDev/Platemaker-qt/ns/artifact/1`** — an identifier,
    not an address. XML compares a namespace name as a string and never fetches it, so it neither has
    to resolve nor may ever change once files carry it. It names the repository because that is a name
    the project controls, and says *artifact* because the record describes pictures as well as
    balloons. It is compared **whole and exactly** (`QXmlStreamAttributes::hasAttribute(ns, name)`), and
    **exactly one namespace is accepted** — no alias for any earlier spelling. A file that does not
    match is not an error: it has no recipe, so it is placed as a picture and still renders.
  - **One version number.** The URI's trailing `/1` changes only when a file becomes unreadable to an
    older build — an old reader *should* then fail to recognise it at all, which a different namespace
    achieves by itself. The file carries no version attribute of its own: nothing would read one until a
    released reader meets a newer file. The first compatible revision that has to be told apart adds
    one, and a file without it is this format.
- **There is one record type and three kinds of object.** `ObjectRecord::artwork` names an imported
  picture — a file name inside the workspace's `overlays/` — and its presence *is* the kind: empty and
  the drawing is ours (a balloon when `shape` is not `None`, lettering when it is), non-empty and the
  drawing is somebody else's. A second map keyed by the same uid would be a second channel carrying the
  same object, and the two would drift; a record that says what it is keeps one. `isArtwork()` makes
  `hasSilhouette()` and `hasTail()` answer *no* whatever else the record holds, so our geometry cannot
  be applied to a picture by accident.
  - **A picture can be lettered.** The same `Text` group a balloon carries is bound to it — one editor,
    one group, one answer — and laid out across the whole picture, which `textSafeArea()` already gave
    to any object with no silhouette of ours. Hand-drawn balloons and sound effects are typeset without
    ceasing to be somebody's drawing.
  - **What the render composites is a wrapper.** A lettered picture's overlay points at a generated
    `ovl-<sha>.svg` that **embeds the picture as a data URI** and draws the lettering over it; an
    unlettered one points straight at the imported file, so the common case writes nothing. Embedded
    rather than referenced because the library hands the renderer a buffer with **no base path**
    (`vips_svgload_buffer` → librsvg), so a relative `href` has nothing to resolve against — and a
    wrapper that cannot draw its picture is never written, because it would render as lettering
    floating over nothing.
  - **The item draws the picture, not the file the library renders.** They are the same thing until
    the picture is lettered; after that the overlay points at the wrapper, and an item built from
    *that* would draw the words twice — once baked into the wrapper and once itself. `pictureFor()`
    resolves the record's `artwork` beside the overlay's own file, so the preview is built from what
    the artist imported and the lettering stays the editor's to draw.
  - **A vector picture stays vector on the canvas.** `ArtworkObject` keeps a `QSvgRenderer` for an SVG
    source and draws through it, so zooming in sharpens the sprite instead of magnifying pixels chosen
    at import. The rasterised copy is kept for the row's icon and for the one question a picture has to
    answer about itself — how big it is. A raster source draws as it always did.
  - **The picture itself is never overwritten.** `Svg::writeFile()` ignores its reuse path for an
    artwork record: that path may be the imported file, and the imported file is the one thing in the
    workspace we did not make.
- **Imported artwork is the same overlay with fewer attributes.** *Import artwork…* copies a file into
  `overlays/` as `art-<sha16>.<ext>` and registers it with a **picture record** — `artwork` naming the
  file, `shape` `None`, `box` the picture's own pixels — so it becomes an `ArtworkObject`: placed, moved,
  re-anchored, muted, resized, lettered and rendered like any bubble, but its drawing is not ours to
  re-type. Duplicating one goes back through the import channel rather than through creation, and the
  library dedups the identical bytes onto the file already there.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Property groups|Development-Strip-Editor-Properties]] · [[Workspace folder ownership|Development-Workspace-Ownership]]
