# Strip editor — objects

Bubbles and their tails, what every placed object shares, placement and creation, presets, and
imported artwork.

## Bubbles and tails

- **One object, two tools.** An object is a `Composition` (`widgets/composition/composition.hpp`): a balloon
  (its style, its bodies each with its shape and size, its tails) or a picture, and the words set over it. The
  Text tool's object is words with no balloon. Five kinds of silhouette (`shapeOrder()`),
  plus `None`, what an object with no balloon reads as, some with parameters (the corner radius of a Box and a Polygon, the nodes of a Polygon and
  a Curve, relative to the box); the picker offers **templates** of them (`shapeTemplates()`: the speech
  balloon and the caption box are Boxes; the shout, diamond, caption plate and banner are Polygons; the
  scroll is a Curve; the thought balloon is a Cloud, its lobes and their size parameters). **The words sit on a seat, in a frame of their own** (`Words::seat`, `Words::frame`): the seat is a
  body or the picture (`seated()`), and each of the four edges is *automatic* — as far as the seat's inner box,
  a body's box less the stroke and the edge's teeth or a picture's whole box — or *set*: that far in from it,
  negative past it (`textSafeArea()`). The frame keeps its distances from the seat's edges when the seat changes
  size. No shape is asked where words fit: the author places them. A text object's words (`None`) have no seat
  and keep their own box.
- **The block is aligned in its frame.** `blockRect()` aligns it across by `TextProperties::align` (left, middle,
  right) and up and down by `TextProperties::valign` (top, middle, bottom); a block larger than the frame goes
  past it away from the side it is aligned to, both ways from the middle. Runs set their letters in their own font
  (`layOutText()` puts a character format on them), so the block is measured with them; where there are runs
  `textOutline()` outlines each fragment of a line in its font at `QTextLine::cursorToX()`, and `textFills()` gives
  the letters by the fill they wear. `textOutline()` draws it there, clipped
  to the frame at the sides only, so lines the frame has no room for run on past it and are never cut.
- **The lettering is never wrapped.** `layOutText()` lays it out with `QTextOption::NoWrap`: the lines
  are the author's line breaks, and the box width only places each line by its alignment. The layout
  therefore does not depend on the box. `TextProperties::lineSpacing` (percent, default 100) sets a
  proportional line height; at 100 the block format is left alone, because a proportional 100 is not the
  same arithmetic as Qt's default single height. `letterSpacing` (thousandths of an em, on each `QFont`) and
  `kerning` are set there too, so measuring follows them.
- **Vertical text and the warp are laid out after the document.** `TextProperties::vertical` sets each line
  as a column (`columnsLeft` the other way), its letters one em of their font apart plus the letter spacing,
  laid out by `lettering.cpp` itself: Qt's layout has no vertical mode. `TextProperties::warp`, an open
  Bézier in fractions of the flat block, bends the outlines of either along it; the frame, *Fit to text* and
  the overflow measure the bent block. Its nodes are edited on the strip through the `Bezier` engine
  (`bezier.*`, `k_warpRules`: open, two nodes the fewest), the one the Curve shape uses.
- **Fitting is geometry.** Because the layout does not depend on the box, `Geometry::textBlockSize()`
  measures each words' lettering once (`textBlocks()`, one block per words), and everything else is a
  comparison of each block against its own words' `Geometry::textArea()`: `fits()` (half a pixel of slack, so
  whole-pixel rounding is not an overflow), `textOverflows()` for one words, and
  `fitBoxFor()` — the smallest box on both axes in which every words holds its block, a binary search per axis
  repeated until both settle
  (a thought balloon's lobes follow the shorter side, so the axes are not independent), floored at the
  grips' 40 px. Only the fit asks the outline too: where the block, held by the frame, still crosses it (an
  ellipse's curve, a box's rounded corners, edges set past it), `liesInOutline()` — the block grown by the stroke
  and the teeth, its corners round, inside the bare outline path — drives a second search that grows the box in
  proportion, then tightens each side on its own. The red overflow stays the frame's alone, drawn round each
  words' frame its lettering spills out of. `fittedBox()` is the two together (*Convert to ▸*, a text object).
  *Fit to text* on a balloon is `fitToBlocks()`: the rectangle the placed blocks lie in becomes the body's seat
  (centred on them, grown in proportion until `liesInOutline()`), and each frame is measured again from it
  (`frameKeeping()`: an edge past the seat is automatic, and the frame is cut so the block's alignment keeps it in
  place), so the blocks do not move against each other. `fits()`, `liesInOutline()`, `fitBoxFor()` and
  `fitToBlocks()` touch no font, so they are unit-tested for every shape without a `QGuiApplication`.
- **The lettering does not move; the box moves around it.** Every composition edit goes through
  `ObjectController::applyCompositions()`, and `settleBox()` there is the one rule: whenever the box
  changes — *Fit to text*, *Convert to ▸* (which fits the box to the new kind) — the object moves by
  the difference of `Geometry::textAnchor()` before and after: the
  point of the frame the block is aligned to keeps its place on the strip. The tail tips move
  back by the same amount. A grip drag keeps them too: `Object::setBoxSize()` carries the shift of the
  box's corner, and a bubble moves its tips by it, scaling only their base width.
  - **The panel's box and tips are not edits.** OBJECT STATE holds a copy of the composition from when it was
    bound, and no property group owns the box or the tips — so `PanelBinder::applyEdits()` takes both from
    the object. Otherwise an edit after *Fit* or a grip drag would put back the box from before it.
  - **Editing does not resize.** Growing the box on an edit was built and taken out: deleting letters
    left it grown, and any edit to a box dragged smaller on purpose grew it back. The red outline says
    the words do not fit; *Fit to text* and the frame's arrows answer it.
- **Overflow is shown, not prevented.** A selected object whose lettering does not fit has its text
  area outlined in red by the selection chrome, measured when the object reports a change rather than
  on every repaint. Seated lettering is clipped to its frame at the sides only: lines it has no room for go on
  past it, up or down, and are never cut.
- **Tails are a list.** Each is a tip (in balloon coordinates, and free to fall *outside* the balloon), a
  base width and a bend, and leaves from its **anchor** (`Tail::anchor`, a fraction of its body's box, the middle
  unless the author moved it; its handle shows on a picked tail, a double-click puts it back). The tail's line is
  cast from the anchor to the tip, binary-searching for where it crosses the silhouette with
  `QPainterPath::contains()`, and the base is found inside the bubble along that line, walked back until both its
  ends are inside (`baseAlong()`), so it never notches the outline. An anchor too near the edge for the way the tail
  runs is drawn moved towards the middle until the base fits (`Geometry::fittedTail()`); the anchor set is never
  changed, and its drag stops at that limit — shape-agnostic, so every shape
  grew a working tail for free and a tail may leave any edge. A body's edge (zigzag, torn…) is laid on the bare
  outline before its tails are united into it, so a tail stays smooth; with *Include tails*
  (`EdgeParams::tails`) each of its tails and bridges wears the edge on its own outline, dealt from the seed and
  the tail's id (`tailShapeOf()`), so moving a tail leaves the body's edge as it was. `Geometry::bounds()` therefore computes what
  the composition actually covers; a body's `size` is the balloon alone.
- **Each tail is an object of its own.** It shares nothing with its siblings: its width and bend are its
  own, and *Add tail* (in OBJECT STATE's Tails, or the object menu) only seeds a new tail's starting values from the
  last one (`addedTail()`). It is selected in the
  object tree or by pressing its handle on the strip, which leaves the bubble selected there — its handles
  are drawn only on a selected bubble — but hides its box and grips, which stop resizing while a tail is
  the subject; the selected tail's handle is drawn hollow. OBJECT STATE then shows only **Tail** (width, bend) and
  *Delete tail*, which removes that tail and selects its bubble. A press anywhere else on the bubble selects
  the bubble again.
  - **The bubble is the tail's carrier, not a subject.** It is selected on the canvas only to carry the
    handles, so nothing that acts on objects acts on it: the context menu offers a tail only *Delete*, and
    the object tree highlights the tail's row, unfolding the bubble's row to show it.
  - **A tail is selected by its element id** (`ElementRef`, `objects/selection.hpp`), not by its position: a
    feed that changes the bubble's other tails (an undo, a preset) leaves it selected, and one that takes it
    away leaves its bubble. What is selected is `SelectionModel`'s (QtCore, unit-tested): the objects in pick
    order, the tails, their carriers, the strip or a page; the controller draws and binds what it says.
  - **Words are picked like a tail, alone** (`SelectionModel::selectWords()`, `Subject::Words`): by their row
    in OBJECT STACK, or, of an object with several, by a press on their text (within the rectangle of its
    letters), inside the frame of empty ones, or on their frame's handle (`Object::wordsPressed()`, sent after the
    press on the object it is, so the words win); their object is the carrier. `Object::setPickedWords()` orders the handles
    (`HandleContext::words`: the picked frame's first, so where frames lie over each other a press takes it) and
    the chrome draws that frame thicker and lighter (the first words' with none picked, `markedWords()`).
    OBJECT STATE shows them as a tail is shown (`boundToWords()`, `ObjectState::setWords()`): the Text section
    alone, bound to those words (`TextEditor::setWords()`), and *Delete words*. Delete
    removes them (`Edits::removeWords()`, never the last); *Add words* (`ObjectController::addWords()`,
    `Edits::addWords()`) adds words last on their seat and picks them, the seat's words then sharing its text area
    in equal bands, top to bottom, the body grown first (`growSide()`, top left corner kept) when a band cannot
    hold the tallest text or the area the widest. A script's text-box dropped on a bubble held under it for `k_joinHold`
    (`ObjectController::aimDrop()`, lit as a join is) is said there by `Edits::sayOn()`: in the bubble's empty
    words, or in words added on it, the bubble's words then in the script's order (`Edits::orderSeat()`).
  - **Several tails and no whole object** (Ctrl on the strip, or the list) bind OBJECT STATE to the tail's
    section for all of them (`boundToTails()`): a value they share shows, one they do not reads *Mixed*,
    and an edit writes only what was moved to each tail (`TailEditor::applyEditedToTail()`), one history
    step. Every selected tail's handle is drawn hollow. Tails with a whole object stay *Mixed*: the
    balloon is the parent, and a balloon and its own tail are not selected together.
  - With **Ctrl**, a tail joins a selection instead of replacing it
    ([[Selection|Development-Strip-Editor-Panels#selection]]).

## Joined balloons

- **A balloon is a chain of bubbles.** `Balloon::bodies` are its bubbles, each with its own place, shape, size,
  tails and words. A **bridge** is a `BalloonTail` whose far end is a body (`BalloonTail::to`, with its own anchor
  `toAnchor`) instead of a tip: a tail's width, bend and breaks, no tip. The rules are pure functions on a
  composition in `composition/chain.*` (namespace `Chain`): every two bubbles are joined through bridges, a bubble
  has at most `k_maxBridgesPerBody` (two), no ring is closed. An edit that would break them is refused with a
  `ChainError`, the composition as it was; one that cuts the chain hands back its `pieces()`.
- **One style, one outline, one SVG.** The bubbles wear the balloon's style, seed and preset; a bridge is drawn
  between the two bodies' edges, its ends pulled inside (`bridgePath()`), and bubbles and bridges are one outline.
  A fading fill is laid across the whole chain (`fillBox()`).
- **The reading order is the chain's** (`Chain::order()`): from the first end listed in `bodies`, along the
  bridges. `Chain::wordsInOrder()` reads the words by it, each bubble's in their list order.
- **Picking goes through, one level at a time.** The first click picks the balloon: its frame is round every
  bubble, with no grips (`frameBox()`, `isChain()`), and a drag moves it all. A click in a bubble of the balloon
  already selected picks that bubble (`Subject::Body`): its grips resize it alone (`Chain::resizeBody()`), shape
  editing and *Fit to text* act on it, and the Shape and Tails sections are its own. A further click picks its
  words. Esc steps back a level (`leaveElement()`); the canvas takes it by `ShortcutOverride` in
  `ObjectMenu::eventFilter()`, because the main window's *Stop* is Esc too and Qt fires neither of two shortcuts
  on one key.
- **Making a chain.** *Add bubble* on a bubble (`Chain::addBody()`): a copy of it below and to the right, bridged,
  with empty words in its lettering. *Join* in the menu, two balloons selected (`Chain::join()`): bridges the two
  chain ends nearest each other, the first picked chain keeping its reading direction. Or the **hold-to-join gesture**: a tail's tip held over another balloon's bubble
  for `k_joinHold` (`ObjectController::aimJoin()`, `joinTargetAt()`) outlines it, red where
  `Chain::canJoinByTail()` allows the join and grey dashed where not (`BubbleObject::setJoinLight()`); released
  while lit, `Chain::joinByTail()` reads the held tail's bubble **just before** the one under the tip: the held
  tail becomes the bridge, and a bridge the insertion cuts moves to the new neighbour. One of the two chains goes
  in whole, so the tail's bubble must be the last of its chain or the target the first of its own; a middle over a
  middle is refused. Esc, or moving off, cancels. Joining is never by overlap: two balloons may overlap on purpose.
- **Whose look and whose overlay.** The menu's *Join* keeps the first picked; the gesture keeps the held tail's
  overlay, and its style, except that a lone bubble joining a chain takes the chain's style. The words keep their
  lettering. The other overlay is removed, one undo step (`commitJoin()`).
- **Splitting.** *Delete* on a middle bubble, or on a bridge (`Chain::withoutBody()`, `Chain::withoutBridge()`),
  cuts the chain. The piece with the first body keeps the overlay; each other becomes a new overlay, a copy of the
  record, placed where its drawing lay (`ObjectController::applyPieces()`). The commit of the overlays creates it:
  an overlay with no uid in `overlaysCommitted` comes with its composition, and `Project::applyOverlays()` mints the
  uid in the same commit, so the split is one undo step.

## An object's own mask

- **Regions that hide part of their object.** `Composition::mask` (`Mask`, `composition.hpp`): an id of its own
  (what selects it) and its `regions`, each a `Body` (an id of its own, a place, a size and a balloon shape) in
  the composition's frame, lying apart, as few as can be. `Geometry::maskOutline()` is all of them,
  `Geometry::maskBox()` the box round them. One fade over all of them, two things apart: the fade's **shape** (`shape`: None hides the regions
  evenly; Linear along `fade`, a line in fractions of `maskBox()`, hidden wholly at its start and not at all
  at its end; Rectangle and Ellipse by **the fill's cross** on `maskBox()`, the `fade…` fields of its `tone`,
  `fadeTone()`: hidden wholly at the centre, not at all past the arms' ends, the corners square or on ellipses,
  turned over by *From the centre*; Edge inwards from the regions' outline, as deep as `edgeWidth`) and **how** it
  fades (`transition`: Smooth; Halftone, Hatch, Cross-hatch, with `tone`'s `spacing` and `angle`, breaking what the
  mask leaves into their marks; Zigzag, teeth; Torn, a rip). Any shape with any transition; with no fade a transition shows
  nothing, and the Mask section hides it. A Smooth Edge is a blur (`maskBlur()`, a Gaussian of a quarter of the
  width, centred on the outline, so it hides a little outside the region and reaches `maskReach()` past it); the
  others by an Edge go inwards only, their tone the depth over the width (`edgeCover()`), the zigzag's teeth (or
  the rip) the Shape section's zigzag (or torn) edge pushed in as deep as the width. `maskCover()` is how much it hides at a point. Kept inside (`keepInside`), it works the other way round: the region is what shows and
  the rest of the object is hidden, as a balloon tucked into a panel keeps what is inside the panel's frame. It
  cuts everything the object draws: every bubble of a chain, bridges, tails,
  words, a picture. It is in the composition's JSON, so it moves, duplicates, undoes and is written with its object;
  `resize()` scales its regions and holes with the grips' box from that box's corner, its own grips together
  (`resizeMask()`). Where it hides is `Geometry::maskOutline()`: the regions, the holes cut out by odd-even (an
  island in a hole hides again) and cut to the regions, so a hole's node dragged past its region hides nothing
  there; the SVG, the cut on screen, picking and the Edge fade all take it from there. A bubble moved alone in a chain leaves it where
  it is.
- **Written as the SVG's mask.** `maskDefs()` (`svg.cpp`) defines a luminance `<mask>` over the whole viewBox in
  user space: white, and smoothly its **shades** (`Geometry::maskShades()`: the region black, or a `linearGradient`
  along its line; by the cross, quarter by quarter round its centre, a quarter with one arm fading a linear gradient
  along it, a Rectangle's quarter with both split along the line through the arms' starts and ends into two linear
  gradients, exact, an Ellipse's a `radialGradient` on the ends' ellipse, exact when both arms start at the same
  fraction of their ends), or a Smooth Edge's region blurred by an `feGaussianBlur`, not cut to it; the content goes
  in a `<g mask>`
  (`contentGroup()`). The shades are drawn `crispEdges` and the whole cut to the region (`clipPath`), smoothed:
  where two meet their tone is the same, and two smoothed edges would leave a seam. A pattern is `Geometry::maskMarks()`: the region
  black where the cross hides anything (`fadeExtent()`: inside its ends, or outside its starts when turned over),
  the marks white over it (`halftoneMarks()`, their tone mapped by `maskTone()` so each pattern covers as much as a
  smooth fade would at each place); nothing is hidden past the arms' ends, where marks that meet would leave
  seams. A **Zigzag** is `maskMarks()` too, with no marks: what each shade hides, cut off by teeth across its front
  (`zigzagAlong()` across a linear shade, `zigzagRound()` round a radial one), from where it hides wholly to where it
  hides nothing, so the fade's handles set where the teeth start and end; black in the mask, the rest white. A
  **Torn** front is the same with a ragged line for the teeth (`tornAlong()`, `tornRound()`): points a quarter of
  the spacing apart, each as deep into the fade as `tornDepth()` deals from the object's seed (a wobble one spacing
  long, a finer jag on it), so it stays put while the mask is edited and *Re-roll* tears it anew. Geometry, not a
  noise filter, so the strip and the render agree during a drag too. Which of
  these is `Mask::transition` (Smooth, Halftone, Hatch, CrossHatch, Zigzag, Torn; written by name when not Smooth); `tone`
  carries only the cell's spacing and angle and the cross. The library renders it as any SVG, and needs no
  change for it.
- **Cut on screen the same way.** `Painter::paintCut()` draws the object into a layer and takes the region away
  (`DestinationOut`, or `DestinationIn` to keep inside, the whole layer's image drawn so what lies outside goes
  too), so the object's blend mode still applies to what is left. A patterned
  transition is drawn into an image of its own first, the marks cleared out of it as a fill's marks are drawn
  (`fillMarks()`: dots stamped, bars in pieces), and that image taken away. Smooth shades are drawn unsmoothed
  into an image, which then fills the region, smoothed, as the SVG cuts them. A Smooth Edge's region is filled and
  its alpha blurred (`blurCover()`: three box blurs each way, close to the SVG's Gaussian), so a mask never makes an
  object one only the library draws.
- **Picked like a bubble** (`Subject::Mask`, `SelectionModel::selectMask()`): by its row *Mask* under the object,
  the last of its rows, or by a click going through, as into a bubble of a chain: on the one object selected, a
  click where the mask hides it picks the mask, and a drag from there moves it (`onObjectPressed()`). *Where it
  hides* is what the eye sees (`Geometry::maskHidesAt()`): at least half hidden by the smooth fade or the cross's
  tone (`k_maskPickCover`; between a halftone's dots counts too) and something of the object drawn there (`partAt()`,
  or its picture). There it comes before a bubble and words, which cannot be seen. In the object it is the picked body (`Object::setPickedBody()` with the mask's id,
  `pickedMask()`): its box (`maskBox()`) is the chrome's, the grips resize it, a press inside it moves it, and shape
  editing offers its handles alone (`Geometry::handlesOf()`: the line's two ends or the cross, the fill's
  `fadeHandles()` on `maskBox()`, under the mask's, or every region's and every hole's outline's under its id, a
  polygon's "+": both at once, the fade's first, so where one lies on a node a press takes the fade's. A fade started lies off
  the outline's handles: a line picked in the Mask section runs from 0.9 to 0.1 of the box, a cross is centred, each arm fading from 60 % to 90 % of its reach (`MaskEditor`), and
  every region starts as a Curve of four sharp corners (`rectRegion()`), never a Box with its corner radius. While
  a mask tool is armed a press paints, and no handle takes it (`CanvasInput`). Shape editing of a mask draws its
  outline alone, none of the object's text areas (`SelectionChrome::refresh()`);
  `dragMask()`, `dragMaskFade()`, `dragMaskCross()`); Delete on picked nodes, *Point type*, *Add handles* and
  *Convert to curve* act on the outline of the region whose nodes are picked, or of the one region, as on a body's
  (`outlinePicked()`, `outlineRect()` in `shapeeditmode.cpp`; `maskRegion()`), so a Curve can be traced along a
  panel's frame. A press on its grips or handles keeps it picked (`onObjectPressed()`), as it keeps
  a picked bubble. OBJECT STATE shows no Shape section for a mask: its regions are the mask tools', edited
  by their nodes. It shows the Mask section, the same for a mask object, (`MaskEditor`: Keep inside, Fade (None, Linear, Rectangle, Ellipse, Edge), an Edge's
  Width, Transition (Smooth, Halftone, Hatch, Cross-hatch, Zigzag, Torn; hidden with no fade), a pattern's Spacing
  and Angle (a zigzag's or a rip's Spacing alone), and with a cross the fill's
  *Cross at* and *From the centre*, `FadeRows`), and *Delete mask*. *Cross at* puts the cross's centre on the
  middle, a side or a corner of `maskBox()` (Custom, shown and not picked, once dragged elsewhere); the fill's
  Fill section has the same row. The centre can always be dragged as well: `fadeHandles()` draws a dot nearer it
  than the handles' clearance that far out along its arm (dragged, the dot goes where it is drawn), and an arm
  with no length, the centre on its side, offers no dots.
- **Made and removed.** *Add mask to object* (the object menu, `ObjectController::addMask()`, `Edits::addMask()`): a plain
  rectangle over the right third of the frame, reaching past its top, bottom and right so its Edge fade, a soft edge
  `Mask::k_defaultEdgeWidth` deep following whatever is painted, shows nothing back there. An object has
  one mask. Delete with the mask picked removes it (`Edits::removeMask()`).
- **A mask object** is a composition holding a mask and nothing else (`isMaskObject()`): its frame and size are the
  box round its regions (`frameOf()`, `sizeOf()`, `resize()` scales them), and what it draws reaches as far as a
  Smooth Edge blurs (`maskReach()` in `bounds()`). Its file (`Svg::write()`) draws what it covers, black as opaque as it
  hides: its own mask's definition with black and white swapped (`maskDefs()`, so the fade and the transition are
  the object mask's), laid on a black rect, in a group of the library's `k_maskCoverageClass` at
  `opacity="0"`. Anything but the library's mask role sees a transparent image. The project writes its overlay's
  `role` as `Mask` (`Project`'s `roleOf()`), and the library cuts it out of every overlay below it.
  - **On the strip** it is a `BubbleObject` that draws nothing; a press goes through
    it to what it covers where it hides nothing (`hitArea()`): Applied, it is pressed only where it hides an object below it
    (`setCovered()`, its regions within the objects it cuts, from `refreshCuts()`), so a press on the bare strip
    cannot take a mask nobody sees; Hued or selected, anywhere in its box, from its row *(mask)* (its glyph the layer mask,
    no *Mask* row under it). It is its mask: `pickedMask()` answers it picked or not, so the chrome, the Mask
    section (`PanelBinder` binds it as a mask) and shape editing are the mask's; it moves and resizes whole.
    Delete, or erasing it to nothing with the brush, removes it (`removeObjects()`). Esc lets it go, as it leaves an
    object's own mask: nothing is selected, and the strip is no longer dimmed (`leaveElement()`).
  - **What it cuts on screen:** `ObjectController::refreshCuts()` gives every object the mask objects above it whose
    boxes meet its own, each laid on it by the two items' transforms (`Painter::Cut`), after a sync, an edit and
    during a drag; `Object::paint()` draws through `Painter::paintCuts()`, which takes each mask's cover
    (`coverOf()`, the object mask's, shared with `paintCut()`) from a layer; kept inside, its drawn box but its
    regions. `setCuts()` repaints only when they changed, so the item's cache holds.
  - **Applied or Hued** (its Mask section's *View*, `MaskEditor`; toggled by *Hued* in its menu, on the strip and in
    OBJECT STACK; `Mask::hued`): Applied shows only its effect;
    Hued draws what it covers over its box, black where it hides and white where it keeps, at half opacity
    (`Painter::paintHued()`). The editor's view alone: kept in the object's content, left out of its file's copy
    (`contentElement()`), so toggling it changes neither the file nor its hash, and the render always applies the
    mask. Its menu has no look entries and no blend: it draws nothing.
  - **Dimmed round** while a mask is selected (a mask object, or an object's own picked), under any tool: the strip
    but its regions darkened by 60%, their edge a blue hairline (`refreshDim()`, a shapeless `SeeThrough` item over the objects, under the brush's
    ring), so which mask is worked on, and its shape, can be seen.
  - **Made** by the tool *Add mask object* (`Tool::placesMask`: its placement builds `maskObject()`, a rectangle,
    and starts on an object too).
- **Drawn with the mask tools** (`ToolKind::Paint`, `Tool::maskTool`; one `MaskGesture` whose `MaskStroke` the
  options page `MaskToolOptions` sets; the area from its points is `maskArea()`). Their one switch *Add* /
  *Subtract* is shared. **Mask brush:** the size in strip pixels; its cursor is a ring that size, drawn on the strip,
  with no pointer of the system's. **Mask shape:** *Rectangle* / *Ellipse*, a box dragged (Shift a square, Alt from
  its centre), painted on release. **Mask lasso:** *Freehand*, dragged and closed back to its start on release;
  *Polygonal*, a corner per click, closed by a double click, Enter or a click within 8 screen pixels of the first
  corner; Backspace takes a corner back, Esc drops it (`CanvasInput` takes these keys before the shortcuts while it
  is drawn), Shift keeps an edge at 45° (`snappedTo45()`); picking another tool or mask drops it. **Magic wand:**
  a click takes the area at once (`wandArea()`): the page's pixels reached from the clicked one through their side
  neighbours (a line a pixel wide, drawn diagonally, still stops it) whose every channel is within *Tolerance*
  (0–255, 32 by default) of its; its holes up to `k_wandSpeckArea` (64) pixels filled, as a flat colour's grain
  leaves thousands, each a hole of three nodes at least; widened by *Grow* pixels (the area's stroke united). Its
  outline is traced along the pixels' edges straight into polygons, corners only: a `QRegion` made into a path
  and `simplified()` took seconds on a page. It reads the page as the strip shows it, graded when the grade is
  on, never a balloon over it (`PageReader`, which the editor gives the gesture, as the objects may not read the
  pages); between two pages, or on a page still showing its proxy, a click takes nothing (the page is asked for,
  as the colour picker does). It cannot take screentone or shading, which are not one colour; its options say so. Each paints the one
  mask selected, a mask object or an object's own mask picked (`ObjectController::canPaintMask()`); the mask tools
  are on the specialized rail only while there is one ([[Shell|Development-Strip-Editor-Shell]]), so one armed
  always has a mask to draw on. Under it no press moves, resizes or aims an object. While it is drawn the
  area is only shown, see-through (the brush's track stroked to the size, `QPainterPathStroker`, round). Once drawn
  `Edits::paintMask()`: Add hides and Subtract shows, so with Keep inside Add takes from the regions
  and Subtract adds. The regions the area meets, with the holes in them and the islands in those, are united
  with it (or it is taken from them) and split into contours: one inside an even number of others a region, an odd
  number a hole (`Mask::holes`), so Subtract wholly inside cuts a hole and Add inside a hole makes an island; each
  its box the whole pixels round it, its nodes a Curve fitted within half a screen pixel (`Bezier::fitted()`). What
  it does not meet keeps its nodes; one that adds nothing or takes nothing (measured by the areas: `contains()`
  misses a hole wholly inside the stroke) is no edit. The line and the cross stay where
  they were on the object (`crossMoved()`). Subtracted to nothing, the mask goes. One history step, *Add to mask* or *Subtract from mask*, and the mask picked. Drawing leaves
  shape editing, whose picked nodes would be another region's.

## Every placed thing is an object

- **Every placed thing is a `StripEdit::Object`.** One `QGraphicsObject` per overlay, and everything an
  author does to one is the same whatever kind it is: select, move, drag a grip, mute, delete,
  reorder. That all lives on the base class, once — the drag state machine (`beginDrag()` / `dragTo()` /
  `endDrag()`) and the "report only a settled drag" rule the undo stack depends on. **A press that changes what is
  selected only selects**: on an object not selected, in a bubble not picked, where a mask hides it, on words not
  picked, beside the picked mask or bubble (the object is selected whole again), the drag it began ends before anything moves (`Object::holdStill()`); moving takes a second press. That move
  waits for the pointer to leave the press by the system's drag distance (`QStyleHints::startDragDistance()`, in
  `mouseMoveEvent()`), so a click's slip, the first of a double-click, moves nothing. Grips, handles and tails, on
  what is selected already, drag at once. A kind supplies only
  what it draws, how big that is, and any extra handle it offers.
  - **The selection chrome is one item above every object** (`SelectionChrome`): the dashed box, eight
    grips (corners and edges, GIMP's model) and every tail handle of whatever is selected. Drawn by each
    object it sat at that object's place in the stack, so an object above hid its grips and took presses
    meant for them; drawn above everything, in scene units at a fixed screen size, it does neither, and a
    picture's item scale no longer changes its grips' size. Its shape is the grips alone, so other presses
    fall through; a press on a grip hands the drag to the object (`Object::beginDrag()`). It follows the
    objects through `Object::chromeChanged()` and the zoom through `ObjectController::refreshChrome()`.
  - **Shape editing** (`Object::setShapeEditing()`) swaps the box and its grips for the outline, traced,
    and the shape's own handles: `ShapeInfo::handles()` lists them in balloon coordinates (a Box's radius
    arrow; a Polygon's nodes, its radius arrow and a "+" per edge; a Cloud's lobe size, the same arrow at
    its first lobe's centre; the edge's depth, the same arrow again, for any kind with an edge
    (`shapeHandles()` adds it to the kind's own, `dragShapeHandle()` is the inverse); a Curve's picked node's two tangent
    handles — one it lacks offered a third of the way to its neighbour on that side (`grownHandle()`), made
    its own by a drag — its nodes and a "+" halfway along each segment) and `ShapeInfo::dragHandle()` is the
    inverse, both in `shapes.cpp`. A Curve's handle drag keeps its node's type (`keepType()`); its "+"
    splits the segment by de Casteljau (`withVertexAdded()`), so the outline does not change.
    **A handle belongs to an element** (`handles.hpp`): `Geometry::handlesOf()` gathers a composition's — its
    body's outline and edge, its fill's fade, its words' text area — and gives each its element's id and its
    owner's drag (and, for a "+", its press). A handle says how it is drawn (`Handle::Glyph`: node, plus,
    tangent, arrow, a fade's start, end and centre) and which node a press picks; each owner tells its own
    apart by `part` (`ShapePart`, `FadePart`, `TextAreaPart`). The chrome draws glyphs and the editor hands
    presses and drags on: neither knows what a handle is for. A press on one is `Grip::Shape`; `Object`
    drags it against the composition as it was at the press; a node's owner fits the box to the outline as it moves — grown past it, shrunk back
    as it comes in (`Geometry::outlineExtent()`: a Polygon's nodes, a Curve's drawn outline; tips and nodes re-measured, so
    nothing else moves) and reports one settled drag, *Edit shape* on the undo stack. `ShapeEditMode`
    (`objects/shapeeditmode.*`, the controller's `shapeEdit()`) owns which object is edited, its input and its
    operations (a node's type, *Add handles*, *Convert to curve*, deleting nodes): a double-click or the menu enters it; a double-click anywhere on the
    strip, Esc, the menu or a selection made in OBJECT STACK leaves it (a double-click on another object
    selects that one). While it is on, `CanvasInput` keeps the strip's left button off the balloon: a
    single click there does nothing, a drag draws a band whose nodes are picked (`ShapeEditMode::pickNodesIn()`; Ctrl
    adds; a band round none changes nothing), and the arrows walk the pick round the outline as seen on
    screen (`ShapeEditMode::stepPick()`: Shift extends it, Alt+Shift shrinks it).
    The pick is a **set** of nodes (`Object::pickedVertices()`, the last one picked last): a press on a
    node picks it alone, or keeps the set if it is in it; Ctrl+press adds or takes one away. A drag of a
    picked node moves the whole set with its handles (`withNodesMoved()`). Delete takes the picked nodes
    (a Polygon keeps three), *Point type ▸* sets each picked Curve node's type
    (`withNodeType()`), *Add handles* grows the ones each lacks on a straight side without bending it
    (`withHandlesGrown()`); a right press on a node picks it (`Object::pickNodeOf()`,
    `pickedVertexChanged()`), so the menu a right-click opens is that node's, and a press on the words asks OBJECT STATE for the caret (`textFocusRequested()`).
    A balloon or a picture with words also shows its frames, one per words with a seat: the chrome draws each rectangle, and
    each words offers four
    arrows and a handle at its middle (`textAreaHandles()`: `TextAreaPart::Anchor` first, drawn as a ring with a
    cross, so a press where an arrow lies over it takes the middle; then `Side` left and right, `Top`, `Bottom`).
    The middle is a handle only, never saved: it is wherever the frame's middle is. `dragTextAreaHandle()` turns an
    arrow into a set edge, and the middle into the whole frame moved, its middle kept within the body, both in
    `lettering.cpp`. A double-click on one puts it back (`Handle::reset`, the words' own: the edge automatic, the
    frame centred in the body, its size kept) instead of leaving
    shape editing (`ShapeEditMode::leaveAt()`). A
    balloon is offered shape editing when its kind has `handles`, its fill a fade's cross, or it has words. *Convert to curve* (`curveOf()`) turns any other kind's
    outline into the Curve that draws it, element by element, and enters shape editing.
  - **The resize maths is a pure function**, `resizedRect()` (`objects/resize.*`): the dragged corner or
    edge moves, the opposite one is the anchor; **Shift** keeps the aspect (a corner goes to the point of the
    diagonal nearest the pointer), **Ctrl** anchors the centre. Sizes snap to one item unit before anchoring, so the
    anchored side never drifts, and a box below 40 px is refused rather than clamped (`resizeRule()`).
    Artwork is resized by its box as a balloon is, so its words keep their size; it keeps its file's aspect
    (`keepsAspect()`), whatever is held. An
    edge grip answers along the whole edge and is drawn as a square at its middle; it is not offered on
    artwork nor on an edge shorter on screen than three grips.
  - **`BubbleObject`** — painted from the **authoring model** by `Painter::paintPaths()`, so typing
    updates the strip with no file round-trip; the file is written from the same paths at the same
    scale, so the preview is the render. A bubble with a filter (a Rough texture, a blurred shadow) shows the library's own rasterisation at rest
    ([[Where a bubble lives|Development-Workspace-Ownership#where-a-bubble-lives-and-when-it-becomes-pixels]]).
    Its tails are the object's handles.
  - **`PictureObject`** — imported artwork, drawn from its own picture (an SVG through `QSvgRenderer`,
    below), stretched to its composition's size. It
    keeps its file's aspect on a corner drag: a distorted logo is not what anyone dragging its corner meant.
  - **What is clickable is the box, not the bounding rectangle.** `Object::shape()` is the box, plus the
    tail tips that are drawn (grabbable at any time); the grips are the chrome's. A tip inside its own
    balloon draws no tail (`Geometry::tailsDrawn()`), so it is not in the shape — a press there moves the
    balloon — and is reachable only through the chrome, once the balloon is selected. Qt's default would be
    `boundingRect()`, which here is the *drawn extent* — balloon ∪ glyphs ∪ every tail tip, padded for
    grips — a rectangle largely made of empty page whenever a tail is long, and one that lets the upper
    of two overlapping bubbles swallow presses meant for the lower. A tail's shaft is left out
    deliberately: it is a thin sliver far from anything anyone aims at.
  - **The split is a correctness measure, not tidiness.** One item class switching on whether a pixmap
    had been handed to it would force every caller to re-derive the same distinction from the model —
    and a caller that gets it wrong persists a *default* bubble over imported artwork, or makes
    Duplicate write a blank balloon. With two types none of that is expressible. Three model-side asks remain and all three are legitimate: choosing which object to
    build, naming a row before the scene has a layout, and comparing compositions in
    `Project::applyOverlays()`.
## Placement and creation

- **Placement is resolution-independent.** Every coordinate and the artwork's width are stored as
  fractions of the render's target width, so re-profiling a chapter moves and resizes every object
  proportionally and nothing has to remember what the numbers used to mean. `StripLayout::targetWidth()` is
  that unit on the GUI side — the strip's width, which *is* the target width because the page domain
  scales every page to it — and `StripLayout::pixels()` / the write-back in `onOverlayGeometryCommitted()` are
  the only two places a placement crosses between the two forms.
- **Placement is page-anchored.** An overlay stores `anchorInputUid` plus an offset from that page's top;
  the editor resolves it against the layout it just built, exactly as `ProcessingPipeline::run()` does.
  Dragging across a page boundary silently re-anchors. An overlay whose page is not in the strip is
  **unanchored**: drawn faint, not selectable on the strip (there is nothing to select it *on*, so it is
  picked in the object stack), never re-homed by itself and never deleted. *Re-anchor to ▸* on its menu
  puts it on a page ([[Inputs and anchoring|Development-Anchoring]]).
- **Creation is the library's.** The editor emits `compositionCreated()`; `Project::createOverlay()` writes
  the SVG and calls `ProjectItem::addOverlay()`, which mints the uid, hashes the file and dedups identical
  content. Every other edit arrives as the complete new state on `overlaysCommitted()`.
## Presets

- **An object remembers the preset last applied to it**, `Composition::preset` (the preset's uid and
  its name then), written in its content (`preset`, only when it has one). It is a hint, never a link: nothing follows the preset once it is copied in, and no comparison of
  values clears it — similarity is not binary. What shows it and what it opens:
  [[Panels|Development-Strip-Editor-Panels]].
  - **A preset has a uid**, `BubblePreset::uid`, made when it is first saved and kept through a rename, an
    edit saved over it, an export and an import (a same-named import replaces in place and keeps the
    uid). A built-in's is fixed in code. `PresetStore::applied()` sets the origin; a preset with no uid —
    the picker's *No preset*, the default — leaves none.
- **A preset is a bubble with nothing said in it.** `BubblePreset` (`widgets/stripeditor/presetstore.hpp`) is a name,
  a balloon (`BalloonLook`: a shape and a `BalloonStyle`), none for a text preset, and a lettering with no words —
  applying one sets the look over the selection and leaves the words (their text and runs), the size, the tails
  and the seed, so
  restyling never touches the lettering. With nothing selected it restyles `prototype()` instead, which is what
  the next placement is built from. Saved as `{name, uid, balloon: {shape, style}, lettering}`, each part in the
  content's own form (`composition.hpp`). Built-ins are code and are not deletable; the artist's own live in the
  application config (`QSettings`, key `bubblePresets`) because restyling follows the artist, not the
  chapter. A *pack* is the same array in a file, marked with `platemakerBubblePresets`, imported by
  replacing same-named presets rather than accumulating them.
## What an object is, and who answers

- **Both axes have a name, and one place each.** *Which silhouette* an object wears is a property;
  *whether it has one* is whether its composition has a balloon, the one structural question — it decides
  which property groups the object carries at all. *Whether we author the object* is
  `ObjectController::isParametric()`: true for something whose drawing we generate from its composition,
  false for imported artwork. Written out by hand at each call site instead, either test is a place to get
  it wrong — and the wrong answer is quiet: a panel bound to the wrong kind offers a shape, a fill and a
  line style for a photograph and swallows every edit.
  - **`carriesGroup(composition, group)` is the one answer to "which sections apply".** The lettering is
    the group every kind carries; shape, fill, line style and tails all need a balloon to sit on;
    `TailItem` belongs to a tail, which is not an object. OBJECT STATE writes it out for a single subject and for a
    set, and the object menu measures a selection by it — one answer, so a group added to it reaches
    every surface. A pure function of a composition and header-only, which is what lets it be a test rather than a comment.
    What each surface *does* with the answer stays that surface's: OBJECT STATE shows a set the **union**, the
    menu offers only the **intersection**, and a set is never offered Shape or Tails because giving
    several objects one shape is a conversion.
  - **One write path, and pairing is stated rather than inferred.** `applyCompositions(uids, compositions, …)`
    writes whichever kind each object is, so no path can take only a balloon and drop a picture
    without saying so. Compositions are never matched to the selection **by position** — that refuses
    whenever the two lengths disagree, which makes a mixed selection uneditable. OBJECT STATE's own signals carry compositions and no uids, so the objects
    it was bound to are remembered by `PanelBinder` (`objects/panelbinder.*`, `subjects()`) at the moment of binding: a selection that has
    changed since cannot make the right compositions land on the wrong objects.
  - **A set of several binds whatever kinds it holds.** The panel sorts compositions into roles — skin and
    line style to the objects with a silhouette, the lettering to all of them — and writes each group
    back only to the objects it was bound from, so the union is what shows and nothing is written to an
    object that has no place for it.
  - **The document holds the state; the objects only show it.** `Document` (`objects/document.*`) is the one
    place an object lives: its overlay and its composition, and the groups the overlays are gathered in. A group is
    the reach of the masks in it and can be muted, as the render reads it (`Document::reaches()`, `isShown()`);
    every operation that changes membership keeps a group's members together in the stack, gathering them where
    needed, while a file written elsewhere is shown as it is. Every edit is written there first and then
    shown (`ObjectController::applyCompositions()`); an edit made on the canvas — a tail aimed, a grip, a node — is
    offered by the object (`Object::compositionEdited`), taken by the document, and shown back, so an object
    never changes what it is by itself and cannot drift from what is saved. `compositionOf()` reads the document,
    and what goes out on `overlaysCommitted()` is the document's. A picture never lettered has no composition
    there; its object's description of itself (`PictureObject::described()`: this file, at the file's own pixels)
    answers, and becomes the document's once it is lettered.
  - **Every object carries its composition, and `Object::composition()` is how anything asks for
    it.** A balloon's is everything about it; a picture's says which file it is and what words are over
    it, on the base class — so no caller has to prove which subclass it holds before reading it.
    What is still cast is what only one kind *has*: a picture's pixmap, a balloon's library
    rasterisation.
  - **The object is the authority on what a picture is.** `PictureObject` keeps its composition describing
    the file it loaded, in that file's aspect, with words seated on it to letter (`describePicture()`), so
    asking any object for one can never hand back a balloon for a picture. **Its size is the artist's**, as a
    body's is: a resize changes it, never the item's scale, so the words keep their size and the wrapper is drawn
    at it. A size guessed at import is given the file's aspect the moment the object adopts it. The box
    matters because `Svg::write()` refuses an empty one, so an unrepaired picture silently cannot
    be lettered; the size itself is read by the one loader that asks an SVG rather than the image
    plugin, and carried on the import signal because the far end sees only the copy it just wrote.
  - **A row names a picture by its lettering, or by its file** (`PictureObject::label()`), so no two
    pictures' rows read the same.
  - **One OBJECT STATE for every kind of object.** A picture needs no panel of its own: deciding
    *which* sections apply (`carriesGroup()`) already hides the ones it lacks. So a picture is bound
    like any other object: its file names it, its lettering is the same section a
    balloon's is, and its one extra question is a row. **Its size is a percentage of its own pixels**,
    where 100% is one image pixel per strip pixel — a percentage rather than a width because the
    artist's question is *how much bigger than I drew it*. It sets the composition's size, as a grip drag
    does, through its own setter: it is not a property group. Moving the
    spin box previews; releasing it is the one history step. *Fit to text* is absent for a picture,
    whose box is the picture's and not its words'.
  - **The object's menu offers artwork only what applies to it.** *Apply preset ▸*, *Save as preset…*
    and the two colour entries are **absent** — not greyed — unless
    **every** selected object can take them: greying says *not now*, and these never apply to a picture
    somebody else drew. The intersection rather than the union, the same rule *Convert to ▸* follows
    and for the same reason — offering *Fill with primary colour* over a balloon and a picture
    would be offering to do it to both and quietly doing it to one. In their place artwork has two of its own, **Original size** (100%) and **Fit to strip
    width**, which a balloon does not get: a balloon has no size of its own, since its drawing is
    generated at whatever size it is given.
## Imported artwork

- **Placing artwork is a tool, not a menu entry.** The **Artwork** tool's options (TOOL OPTIONS) hold one picture
  — chosen once, previewed, and remembered in `QSettings`. There are two ways to put it down, and they
  differ in the one thing artwork cares about:
  - **Dragged out of TOOL OPTIONS' preview** it lands at **its own size**, centred where it was dropped — past
    the strip's edge if that is what it is, which for a sound effect is the point rather than a mistake
    to correct. The payload is a file URL, so a picture dragged in from a file manager lands the same
    way, under any tool.
  - **Dragged on the strip** with the tool armed, it is fitted to the box drawn.

  Arming the tool with nothing chosen asks for a file there and then, before any drag, so a dialog
  never interrupts one. A tool, because the object menu is not where anyone looks to *add*
  something; *Import artwork…* stays on that menu for the case with no tool armed.
  - **An imported SVG that carries a recipe comes home as a balloon.** Our own files hold a copy of the
    content they were drawn from (`<pm:content>`), and `Svg::read()` reads it back — so a bubble
    sent by a collaborator, or copied out of another chapter, arrives re-typable instead of being filed
    as a picture of itself. Matched on the **namespace URI**, never the prefix, which in XML is only a
    local shorthand. A drawing with no recipe stays artwork, which is the honest answer: someone else's
    paths are not something our silhouettes can express.
  - **The namespace is `https://github.com/ShadobaDev/Platemaker-qt/ns/artifact/1`** — an identifier,
    not an address. XML compares a namespace name as a string and never fetches it, so it neither has
    to resolve nor may ever change once files carry it. It names the repository because that is a name
    the project controls, and says *artifact* because the composition describes pictures as well as
    balloons. It is compared **whole and exactly** (`QXmlStreamAttributes::hasAttribute(ns, name)`), and
    **exactly one namespace is accepted** — no alias for any earlier spelling. A file that does not
    match is not an error: it has no recipe, so it is placed as a picture and still renders.
  - **One version number.** The URI's trailing `/1` changes only when a file becomes unreadable to an
    older build — an old reader *should* then fail to recognise it at all, which a different namespace
    achieves by itself. The file carries no version attribute of its own: nothing would read one until a
    released reader meets a newer file. The first compatible revision that has to be told apart adds
    one, and a file without it is this format.
- **One composition, three kinds of object.** What an object has *is* its kind: a balloon and words (ours), words
  alone (ours), or a picture — a file name inside the workspace's `overlays/` — and words (somebody else's
  drawing). One background at most: a picture beside a balloon is not read. A second map keyed by the same uid
  would be a second channel carrying the same object, and the two would drift; a composition that says what
  it is keeps one, and a picture has no balloon for our geometry to act on.
  - **A picture can be lettered.** The same `Text` group a balloon carries is bound to it — one editor,
    one group, one answer — and its words sit on the picture as a balloon's sit in a body: a frame over the
    whole picture by default, moved by the same handles in shape editing (`PictureObject::canEditShape()`).
    Hand-drawn balloons and sound effects are typeset without ceasing to be somebody's drawing.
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
    resolves its picture's file beside the overlay's own file, so the preview is built from what
    the artist imported and the lettering stays the editor's to draw.
  - **A vector picture stays vector on the canvas.** `PictureObject` keeps a `QSvgRenderer` for an SVG
    source and draws through it, so zooming in sharpens the sprite instead of magnifying pixels chosen
    at import. The rasterised copy is kept for the row's icon and for the one question a picture has to
    answer about itself — how big it is. A raster source draws as it always did.
  - **The picture itself is never overwritten.** `Svg::writeFile()` ignores its reuse path for a
    picture: that path may be the imported file, and the imported file is the one thing in the
    workspace we did not make.
- **Imported artwork is the same overlay with fewer attributes.** *Import artwork…* copies a file into
  `overlays/` as `art-<sha16>.<ext>` and registers it with a composition of a **picture** — its file, its
  size the picture's own pixels — and words over the whole of it, so it becomes an `PictureObject`: placed, moved,
  re-anchored, muted, resized, lettered and rendered like any bubble, but its drawing is not ours to
  re-type. Duplicating one goes back through the import channel rather than through creation, and the
  library dedups the identical bytes onto the file already there.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Property groups|Development-Strip-Editor-Properties]] · [[Workspace folder ownership|Development-Workspace-Ownership]]
