# Strip editor — code map

Where the code for each part of the screen lives, what each folder may use, and how the parts talk.
The *why* is in [[the tool framework|Development-Strip-Editor]]; the file-by-file recipes for adding a
tool, a shape or a kind of object are in
[*Extending the strip editor*](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/SPECIFICATION.md#extending-the-strip-editor).

## The screen is the folder tree

Every folder under `widgets/stripeditor/` is one region of the editor, named as it is on screen.

```
┌───────────────┬──────────────────────────────────┬───────────────────────┐
│ COMMON TOOLS  │                                  │ OBJECT STATE          │
│ SPECIALIZED   │                                  │ objectstate/          │
│ toolrail/     │          CANVAS                  │                       │
├───────────────┤          canvas/                 ├───────────────────────┤
│ TOOL OPTIONS  │                                  │ OBJECT STACK          │
│ tooloptions/  │   what is drawn on it: objects/  │ objectstack/          │
└───────────────┴──────────────────────────────────┴───────────────────────┘
      editor.* (the root) builds all five and wires them together
```

Two folders are not regions. **`objects/`** is what sits on the canvas and the controller that owns it.
**`properties/`** holds the editors that TOOL OPTIONS and OBJECT STATE both show.

## Folders and their files

```
widgets/stripeditor/
├── editor.{hpp,cpp,ui}        the shell: builds the regions, wires them, zoom, the grade's glue
├── presetstore.*              named looks: built-ins, the user library, packs
├── scrolledpage.hpp           wraps a panel page in a scroll area
├── toolrail/                  LEFT, TOP
│   ├── toolregistry.*           the tool table: one row per tool, what it does to the canvas
│   ├── toolrail.*               both rails: the common tiles, the colour pair and the furniture round it
│   │                            (addFurniture()); the specialized tiles
│   ├── colourpair.*             primary/secondary colours: furniture, not a tool
│   └── cursors.*                which cursor, from the tool and what is under the pointer
├── tooloptions/               LEFT, BOTTOM: what the next object will be
│   ├── tooloptionsstack.*       one page per tool, and the page for tools with none
│   ├── bubbletooloptions.*      Speech bubble and Text
│   ├── picturetooloptions.*     Artwork: which picture the next placement puts down
│   ├── masktooloptions.*        the mask tools: Add or Subtract, each tool's own, why it paints nothing
│   └── gradetooloptions.*/.ui   Colour correction
├── canvas/                    CENTRE: the strip and what a press on it does
│   ├── stripitem.*              draws every page as one seam-free item
│   ├── pagesource.*             page memory: proxy, sharp and graded images
│   ├── canvasinput.*            the viewport's event filter, routed by the armed tool
│   └── sampling.*               the colour under the eyedropper
├── objects/                   what is placed on the strip
│   ├── object.*                 the base every object answers to
│   ├── bubbleobject.*           a balloon or lettering Platemaker drew (plain text is a
│   │                            bubble with no balloon)
│   ├── pictureobject.*          imported artwork, raster or vector
│   ├── objectcontroller.*       the objects, the selection, the drag, and every operation
│   ├── placement.*              a Create tool's drag: the rubber band and what it places
│   ├── maskgesture.*            a mask tool's gesture: the brush's ring, the area drawn, then painted
│   ├── maskarea.*               the area a mask tool draws from its points, a pure function
│   ├── resize.*                 the eight grips' resize maths, a pure function
│   ├── selection.*              what is selected (SelectionModel): objects, tails by element id, words, the strip, a page
│   ├── shapeeditmode.*          shape editing: which object, its input on the strip, its operations
│   ├── panelbinder.*            what OBJECT STATE is bound to, and its answers written back to those objects
│   ├── document.*               the objects as the project holds them (overlay and composition), the one place
│   │                            each lives, and the operations on them (Document; Edits on one composition)
│   ├── selectionchrome.*        the selection's box, grips and tail handles, above every object
│   └── striplayout.*            the strip's pages: where each sits, what an overlay anchors to, and an overlay's
│                                place both ways (scene ↔ page anchor and fractions; its scale, a picture's %)
├── properties/                SHARED by TOOL OPTIONS and OBJECT STATE: one editor per group
│   ├── propertygroup.*          the group list
│   ├── propertygroupeditor.*    the base: live `changed`, settled `committed`
│   ├── propertygroupset.*       a balloon's four look editors, and the rules for applying them
│   ├── shapeeditor.* skineditor.* styleeditor.* texteditor.*
│   ├── regularpolygondialog.*   *Regular polygon / star…*: a Polygon's nodes from a few numbers (a .ui)
│   ├── taileditor.* taillisteditor.* nexttaileditor.*
│   ├── maskeditor.*             a mask: keep or hide, where it fades and how, its view
│   ├── faderows.hpp             where a fade's cross stands, its shape, its turning over: the fill's and a mask's
│   ├── blendeditor.*            the one property every kind carries
│   └── colouradjustment.*       one named part of the grade
├── objectstate/               RIGHT, TOP: what the selected thing is
│   ├── objectstatestack.*       which panel shows, from what is selected
│   ├── objectstate.*            an object, several, a tail or words
│   ├── categorytabs.*           its sections on thin tabs, from which sections show
│   └── stripstate.*             the strip or a page
└── objectstack/               RIGHT, BOTTOM: every object in composite order
    ├── objectstack.*            the tree: rows, chips, drag to reorder, mute
    ├── objectmenu.*             the right-click menu's entries, on the stack and the canvas alike
    ├── canvasmenu.*             the canvas's form of it: buttons around the pointer, a list below; its preferences
    └── rowglyph.*               the object drawn small for its row

widgets/composition/          outside the editor: the project and the main window use it too
├── composition.*              what an object is: a balloon (bodies, tails) or a picture, and words; making
│                              and converting one, and the content's JSON
├── elementid.*                an element's id (ElementId): random, unique in its project, minted in one place
├── names.*                    what each kind of shape, fill, edge, line and texture is called, in a file and on screen
├── propertygroups.hpp         the groups an element is made of: Shape, Skin (fill), Style (line), Texture,
│                              Effects, Text, Tails; and Paint, a sub-group the fill, line and shadow hold
├── fields.hpp                 a group's fields listed once, and the equality that walks them
├── geometry.hpp               what a composition is as paths: silhouette, lettering, fit (namespace Geometry)
├── handles.*                  edit mode's handles, each its element's: how it is drawn, its owner's drag
├── chain.*                    a joined balloon's rules and edits: bridges, reading order, joining, splitting
│                              (namespace Chain)
├── shapes.*                   every kind, one table entry each: names, outline; the templates
├── styles.*                   every line and texture, one table entry each: names, a line's strokes
│                              of its own (the flash's ink), a texture's reach
├── bezier.*                   a path of Bézier nodes, open or closed, and its edits (namespace Bezier); a closed
│                              polygon fitted with as few nodes as keep within a tolerance (fitted())
├── edgewalk.*                 a closed edge walked by arc length: a point and its direction (EdgeWalk)
├── outline.*                  the outline a line takes: rings, corners, what covers a part, the tails' ends
├── silhouette.cpp             the outline with its tails, what it covers, what a point lands on
├── lettering.cpp              the words set (with their runs) and outlined, the text area and its arrows,
│                              fitting (fitBoxFor(), fitToBlocks()), the letters' shadow (textShadowOf())
├── painter.*                  draws a composition on a QPainter (namespace Painter)
├── renderlist.*               what a balloon and words draw, in order, once: items and definitions (namespace Render)
├── svg.*                      a composition as SVG and back (namespace Svg)
├── typedtext.hpp              a text edit's text as typed: no-break spaces kept, its breaks line feeds (the
│                              script editor's and the Text panel's)
└── compositionstore.*         every open project's compositions, by project uid

widgets/script/               the chapter's manuscript, outside the editor
├── scriptfile.*               its file read and written as XML: page-boxes, text-boxes, their metadata (namespace
│                              Script); pure, tested in test_script.cpp, which also reads the format's example,
│                              docs/script-format.pmscript.xml, valid against docs/script.xsd (both built into
│                              the app, app/resources.qrc; see Manual-Script-Format); setValue() and
│                              setComment(): a key or a comment set as the editor sets it. A panel is one of a
│                              page-box's text-boxes (Text::panel): panelSize() its texts, moveText() moves them with
│                              it; no diff compares it (TextFlag::Panel, settled())
├── stripdiff.*                the script against the strip: page-boxes bound, waiting or lined up, each
│                              text-box's state by its id, the arrows, the script made to follow the strip's pages;
│                              wordsOf(): the strip's words in reading order, from its objects; allToScript(),
│                              allToStrip(): every arrow one way; bind(): a free page-box bound by the author
├── importdiff.*               an imported file against the project's script: texts pair by id, text and order,
│                              page-boxes by their id or by their texts; what the project takes, in the import's
│                              order (a text, a whole page-box, or all it says, what only the project has
│                              kept), or copies anywhere
├── lcs.hpp                    the longest common subsequence, of characters (retext) or of text-boxes (importdiff)
├── scriptstore.*              every project's script and its file, `scripts/<name> [<uid>].pmscript.xml`: read,
│                              saved when changed or renamed, a change on disk told from our own save, a file that
│                              is no script kept until the author changes the script; writeCopy(); tested in
│                              test_script.cpp. The main window holds it (mainwindow/scripts.cpp: load, save,
│                              Save As, the history scope, the watcher)
└── retext.*                   a text given to words, their lettering kept where its characters are (what →
                               does); changedWords(): where two texts differ, word by word (what a text-box
                               highlights when its text differs); the three tested in test_script_engine.cpp

widgets/scripteditor/         the script editor, a tab of the main window (mainwindow/scripts.cpp opens it)
└── scripteditor.*             page-boxes headed by the strip page they stand for, text-boxes edited in place
                               (namespace ScriptEdit); says each pause in typing as one edit; what it is given
                               is laid against what it shows page-box by page-box (only a page-box that
                               changed is built again, a text typed in never is; the place in view kept); boxes added,
                               deleted and stepped from their menu and the buttons beside it (Buttons;
                               Script::stepText), dragged from anywhere on them, a click arming a text (DragStart;
                               Script::movePage/moveText); who speaks as a chip coloured by its place among the
                               chapter's speakers, edited in place (editSpeaker); comments as notes under their
                               box (NoteEdit; Script::setComment); the keys of a text typed in (keyPressed)
                               Import… and Export a copy… are signals: mainwindow/scripts.cpp asks, reads and
                               writes (Script::divide, asText, labelled). In a diff, read only on the file's
                               side: marks and arrows, a text-box dragged onto the script, Copy to…;
                               in both sides the words that differ highlighted (Mark::changed, in the gutter's
                               blue: Diff::View::Link::colourOf)
                               Beside the strip: an arrow each way on a text-box (each points at the side it
                               changes), and the strip's words no text-box has, greyed where they would stand;
                               each page-box at least as tall as its strip page, each box in it level with its
                               object where the boxes above leave room (setLevels, LevelLayout); a text typed in
                               selects its words on the strip (textFocused), and what is picked there frames its
                               text-boxes (setSelected, Script::pickedTexts); nothing scrolls. ← on a text-box
                               with no words makes its balloon, and All ← one for each such text
                               (MainWindow::giveToStrip: Script::balloonPage, Editor::balloonSaying from the
                               Balloon tool's prototype, placed by StripLayout::freePlace, Script::setId), one step
widgets/diffview/             the diff view: a side alone, or two side by side under a bar of joined controls at
│                             its right end (Scroll together | Differences only, Previous | Next and "3 / 12",
│                             All ← | All →, and for an import Apply / Cancel; icons/diff/; the sides untitled,
│                             what a diff says on its bar is View::Labels), with a difference map (View::Map) at
│                             the right edge
├── diffview.*                 Diff::View; the script dock's widget, around the script editor, and the strip
│                              editor's, around its canvas (its *Script* toggle lends it the script's editor, the
│                              panels moved to the left under the basic rail, TOOL OPTIONS hidden); the splitter's
│                              handle is the gutter joining each page pair and each text to its span on the other side
└── scrollsync.hpp             two sides scrolled together page by page (level at each pair's tops and ends, in
                               proportion between), the differences Next and Previous stop at, and boxes stacked
                               level with what they stand for (levelled) (pure)
```

## How an overlay's SVG is made

A balloon on disk is one SVG file, `<workspace>/overlays/ovl-<sha>.svg`, and the library renders that
file and nothing else. Everything in it comes from the composition, through two namespaces:

```
Composition                         composition.hpp, propertygroups.hpp
   │   what an object is: a balloon (style, bodies, tails) or a picture, and words
   ▼
Render::balloon(), Render::lettering()   renderlist.cpp: what is drawn, in order, once; the
   │                                  painter plays it (Painter::play()), the SVG writes it
   ▼
Svg::write(composition)             svg.cpp
   ├── <pm:content>                   a copy of the content (contentOf()), which Import reads (Svg::read)
   ├── <defs>                         patterns, and filters from the kinds: textureInfo().filter
   │                                  (roughFilter()), lineInfo().outlineFilter (dryInkFilter())  styles.cpp
   │                                  and the object's own mask (maskDefs()): everything below is then
   │                                  drawn in a <g mask> (contentGroup())
   ├── <g filter>                     the balloon, the texture's filter on it
   │   ├── Geometry::silhouette() ──► <path>  the outline with the tails united into it silhouette.cpp
   │   │      └── shapeInfo(kind).outline     one table entry per shape: cloudPath(), …   shapes.cpp
   │   └── Geometry::ink()        ──► <path>  a line's own strokes (the flash) round the  styles.cpp
   │                                          outline model (outlineModel()), in the stroke colour;
   │                                          the solid outline is then left off
   │      Rough with rough.fill off draws the balloon in parts instead: the shadow under the filter,
   │      the fill under a <mask> of the filtered silhouette (not displaced, drawn past it by the
   │      texture's reach), then the line and its strokes under the filter — so a pattern stays put
   └── <g>                            the lettering (Render::lettering()), never under the texture
       ├── its shadow              ──► <path>/<g>  the letters moved, a band          renderlist.cpp
       ├── outline                 ──► <path>  the glyphs stroked at twice its width
       └── Geometry::textOutline() ─► <path>  the lettering as glyph outlines           lettering.cpp
                                       (by fill, textFills(), where a run sets one)
   ▼
ovl-<sha>.svg  ──►  libplatemaker rasterises it with librsvg at render time
```

- **The geometry is computed once, in `Geometry`, and written as plain paths.** The SVG has no
  `<ellipse>` and no `<text>`: any renderer draws it, and no font has to be installed to render it.
- **The canvas draws the same paths.** `BubbleObject` caches them (`Painter::Paths`, from
  `Painter::resolve()`: the silhouette, the shadow, a fading fill's marks, the ink and the lettering)
  and paints them with `Painter::paintPaths()`, so the preview and the file cannot
  disagree on a shape. A flash, a brush and a halftone shadow's fade are plain paths too, so they are
  drawn locally like a clean balloon.
- **A filter is the exception.** A texture (Rough) and a blurred shadow are SVG filters, which Qt cannot
  run, so a balloon with one (`Geometry::hasFilter()`) is previewed by asking the library to rasterise its SVG
  (`ObjectController`, the "sharp" raster), at strip scale, as the output carries it, so it is soft when
  zoomed in. The filter's reach beyond the geometry is reserved by
  `Geometry::styleMargin()`, read from the same fields the filter is written from.
- **`Geometry` is what is drawn; `Painter` only draws it.** The SVG writer uses `Geometry` and paints
  nothing; the canvas, the row glyphs and the shape tiles go through `Painter`.
- **The way back.** An object is its content, its composition's JSON (`Svg::contentOf()`, `composition.hpp`), which the
  workspace keeps with the overlay (`StripOverlay::content`) and `Svg::readOverlays()` reads back.
  `Svg::read()` rebuilds a composition from a file's `<pm:content>` (Import); a file without one (drawn by hand,
  or edited elsewhere) is kept as a flat picture.

## What may include what

```
toolrail ─────┐
tooloptions ──┼──► properties ──► widgets/composition
objectstate ──┘         ▲
objectstack ──► objects ┘
canvas ───────► objects
editor (root) ──► everything — the only place the regions meet
```

- **A region never includes another region.** TOOL OPTIONS and OBJECT STATE meet through
  `properties/` (the same editor classes) and through `Editor` (the wiring).
- **Nothing includes `editor.hpp`.** The root's other files (`presetstore`, `scrolledpage`) are shared.
- **Includes name their folder:** `#include "objects/object.hpp"`. `widgets/stripeditor` is the only
  include root, so an include line *is* the dependency, and an unqualified one does not compile.

**It is checked on every build.** `cmake/check_layers.cmake` runs before `Platemaker` compiles, and as
the `strip_editor_layers` test. A violation stops the build with `file:line: error: tooloptions/ may
not include objectstate/`.

A few headers are allowed across a region line. The script lists each one with its reason, and warns
when one is no longer used. Today they are:
- the tool table and the cursor rule (`toolrail/toolregistry`, `toolrail/cursors`), for the canvas,
  TOOL OPTIONS and the objects;
- the strip's layout, for OBJECT STATE;
- `loadPixmap()`, for the Artwork tool's preview;
- the colour pair, for the object menu.

## How the parts talk

```mermaid
flowchart TB
    MW["MainWindow / Project<br/>persistence, one undo history per project"]
    up1(["compositionCreated · overlaysCommitted<br/>pictureImportRequested · colourCorrectionCommitted"])
    down1(["setOverlaySource · setColourCorrection<br/>setPreviewSource"])

    subgraph EDITOR["Editor: the only place the regions meet"]
        direction TB
        RAIL["TOOL RAIL"]
        E["Editor"]
        OPT["TOOL OPTIONS page"]
        CI["CanvasInput"]
        CP["ColourPair"]
        PL["Placement"]
        OC["ObjectController<br/>the model and the selection"]
        OS["OBJECT STATE"]
        STACK["OBJECT STACK,<br/>object menu"]
        ci2e(["sampleRequested · colourApplyRequested<br/>pictureDropped · zoomStepRequested"])
        os2oc(["changed · committed"])
        oc2os(["PanelBinder: boundToComposition ·<br/>boundToTail · boundToCompositions…"])
        st2oc(["reads getters,<br/>calls methods"])
        oc2st(["stackChanged · selectionChanged<br/>subjectRowChanged"])
    end

    E --- up1 --> MW
    MW --- down1 --> E

    RAIL -->|"toolPicked"| E
    E -->|"setTool"| OPT
    E -->|"setTool"| CI
    CI --- ci2e --> E
    E -->|"sampleCanvas"| CP
    E -->|"colour to apply"| OC

    CI -->|"a Create drag"| PL
    PL -->|"places"| OC

    OS --- os2oc --> OC
    OC --- oc2os --> OS
    STACK --- st2oc --> OC
    OC --- oc2st --> STACK

    classDef signal font-size:12px,stroke-dasharray:3 3
    class up1,down1,ci2e,os2oc,oc2os,st2oc,oc2st signal
```

The dashed pills are the signals or calls that travel along an arrow.

- **ObjectController is the model and the selection.** It holds no widget of any region. The stack
  and the menu are views of it, the way a list view is a view of a model. OBJECT STATE may not
  include it, so the controller tells it what to show by signal, and the Editor connects the two.
- **No edit is final in the editor.** Every change leaves as a signal, MainWindow pushes it onto the
  project's undo history, and the result comes back through `setOverlaySource()`. See
  [[History and undo|Development-Strip-Editor-History]].
- **Live and settled have one spelling.** `…changed` is live (preview, no history step);
  `…committed` is settled (one undo step). Every editor and panel uses the pair.

## I want to… → look in

| I want to… | Look in |
|---|---|
| add a kind of object | `objects/` (a subclass of `Object`); its element in `widgets/composition/composition.hpp` |
| change how balloons join or split | the rule and the edit in `widgets/composition/chain.*` (pure, tested in `test_chain.cpp`); the gesture and the menu in `ObjectController` (`aimJoin()`, `joinByTail()`, `joinSelection()`, `applyPieces()`) |
| add or change a property | the struct in `widgets/composition/propertygroups.hpp` and one line in its `fields()` list (that saves and compares it), its editor in `properties/`, the group in `properties/propertygroup.hpp` |
| add a shape | the recipe in [*Extending the strip editor*](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/SPECIFICATION.md#a-shape); a ready-made outline of an existing kind is one row of `shapeTemplates()`, a new kind one entry in `k_shapes` plus a template, both in `widgets/composition/shapes.cpp` |
| change what is written to a balloon's SVG | `Svg::write()` in `widgets/composition/svg.cpp`, and the map above |
| change a texture (Rough) | its filter in `roughFilter()` and its `reach` (`styles.cpp`), the balloon in parts in `Render::balloon()` (`renderlist.cpp`, `rough.fill`), all from its section `RoughParams`; the Marker look is the section's defaults, the Ink look `inkRough()`; its rows in `k_roughRows` (`styles.cpp`) |
| change or add an effect (the shadow) | a field of `EffectProperties`, or of the `Shadow` sub-group every shadow shares (`propertygroups.hpp`); drawn from `shadowOf()`'s `ShadowPaths` (the caster moved, and a band to draw over it, never a union) with `shadowPaint()` or `shadowLayerPaint()` (`styles.cpp`), as the render list's shadow items (`shadowItems()`, `renderlist.cpp`), which the painter and the SVG play, its reach in `shadowReach()` (within `styleMargin()`), a filter one in `hasFilter()` (`blursShadow()`); a fading halftone's marks by `halftoneMarks()`, filled by the painter's `fillMarks()`; its rows in `properties/shadowrows.hpp` (`ShadowRows`), laid out by `properties/effectseditor.cpp` |
| change or add a pattern (a Paint's) | its entry in `k_patterns` and its marks in `patternCell()` (`styles.cpp`); drawn by `Painter::paintBrush()` (`painter.cpp`) and `patternDefs()` (`svg.cpp`) from that one cell; its rows in `PaintRows` (`properties/paintrows.hpp`), the same in the Fill, Line, Effects and Text sections, offering what the group's key table lists; a fill's fade is `fadeTone()` and `fillTone()`, drawn clipped to the silhouette, and its cross in shape editing `fadeHandles()`/`dragFadeHandle()` (drawn by `SelectionChrome`) |
| change or add a lettering effect | a field of `TextProperties` (`propertygroups.hpp`), a Paint or a `Shadow` under keys of its own; drawn only from `Render::lettering()` (`renderlist.cpp`), in drawing order: shadow, outline, letters; its reach in `boundsOf()` (`silhouette.cpp`), a band the letters own in `partAt()`, a filter in `hasFilter()`; its rows in `properties/texteditor.cpp` over `FieldRows`, `PaintRows` and `ShadowRows` |
| change what a run of other lettering may set | a field of `TextRun` (`propertygroups.hpp`), kept tidy by `tidyRuns()` and saved by `runToJson()`/`runFromJson()` (`composition.cpp`); laid out by `layOutText()` (`lettering.cpp`); in the text box `runFormat()`, `withFormat()` and `fromBox()` (`properties/texteditor.cpp`) |
| change where the words sit | `lettering.cpp` alone: `textSafeArea()` (the frame), `blockRect()` (where the block sits), `textOutline()` (the clip, at the sides), `fits()`, `textAnchor()`; the text area's arrows `textAreaHandles()`/`dragTextAreaHandle()` of each words, appended by `Geometry::handlesOf()`, offered by `Object::shapeHandles()` and drawn by `SelectionChrome` |
| make the strip paint faster | each `Object` keeps its last picture (`DeviceCoordinateCache`, not under a blend mode: `cacheFor()` in `object.cpp`), in Qt's pixmap cache, raised by the Editor; the painter (`painter.cpp`) stamps a halftone's dots and fills many small marks a few at a time (`fillMarks()`, `piecesOf()`), for a line whose strokes lie apart (`LineInfo::apart`, which sets `Render::Item::marks`), and strokes an outline round many contours the same way (`strokeInPieces()`): Qt's rasteriser is slow on one large path of many subpaths |
| change the brush or the dry brush | its strokes (`brushInk()`; `drybrushInk()`, the corners and the parts it follows from the outline model, `outline.*`, built by `outlineModel()` in `silhouette.cpp`) and their reach (`brushReach()`, `drybrushReach()`) in `styles.cpp`, along `EdgeWalk` and `smoothNoise()` (`edgewalk.*`; `loopedNoise()`, a period's worth round a whole loop); its numbers the sections `BrushParams`, `DrybrushParams` (`propertygroups.hpp`), their rows `k_brushRows`, `k_drybrushRows` (`styles.cpp`); its width is the line's stroke width |
| change the flash | its strokes (`flashInk()`) in `styles.cpp`; a parameter is a member of the section `FlashParams` plus its line in its `fields()` (`propertygroups.hpp`), and its panel row in `k_flashRows` (`styles.cpp`), built by `SectionRows` (`properties/fieldrows.hpp`); its direction per shape is `flashStretch` in `shapes.cpp` |
| add a line or a texture | a value in `StyleProperties::Line` (move `k_lastLine`) or `TextureProperties::Kind` (move `k_lastKind`) and an entry in `styles.cpp`'s table; a line's numbers a section (a struct with `fields()` and `section()`, a member of `StyleProperties` listed in its `sections()`), named in its entry's `sections`, its rows built by the Line panel; a texture's filter in its entry (`roughFilter()`), its numbers a section of `TextureProperties` likewise, its rows built by the Texture panel; a line reads its numbers, the outline model and a seed, never the composition |
| add a tool | a row in `toolrail/toolregistry.cpp`; its page in `tooloptions/`, registered by the Editor (the stack asserts every tool has one) |
| link a tool's options to an object's properties | `properties/propertygroupset.*` and the page's `prototype()` |
| use the colour pair | `toolrail/colourpair.*`; it is read by the bucket (`canvas/canvasinput` → `ObjectController::applyColourAt`), written by the eyedropper (`canvas/sampling`), and read by the menu's Fill and Outline |
| change what the strip or a page shows | `objects/striplayout.*` (geometry), `canvas/stripitem.*` (drawing), `objectstate/stripstate.*` (its panel) |
| add a filter like the grade | `toolrail/` (row) + `tooloptions/gradetooloptions.*`; the glue is in `editor.cpp` |
| make a filter reach the render | the **library**: a model field, its codec, the strip builder. No GUI folder makes that cheap |
| change what a right-click offers | `objectstack/objectmenu.*` for the entries; the operation itself in `objects/objectcontroller.*` |
| change a cursor | `toolrail/cursors.*` |

---

**See also:** [[Tool framework|Development-Strip-Editor]] ·
[[Object state and tool options|Development-Strip-Editor-Panels]] · [[Architecture|Development-Architecture]]
