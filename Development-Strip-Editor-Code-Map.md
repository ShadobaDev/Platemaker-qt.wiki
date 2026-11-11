# Strip editor — code map

Where the code for each part of the screen lives, what each folder may use, and how the parts talk.
The *why* is in [[the tool framework|Development-Strip-Editor]]; the file-by-file recipes for adding a
tool, a shape or a kind of object are in
[*Extending the strip editor*](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/SPECIFICATION.md#extending-the-strip-editor).

## The screen is the folder tree

Every folder under `widgets/stripeditor/` is one region of the editor, named as it is on screen.

```
┌───────────────┬──────────────────────────────────┬───────────────────────┐
│ TOOL RAIL     │                                  │ OBJECT STATE          │
│ toolrail/     │                                  │ objectstate/          │
│               │          CANVAS                  │                       │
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
│   ├── toolrail.*               a tile per row, and the colour pair under them
│   ├── colourpair.*             primary/secondary colours: furniture, not a tool
│   └── cursors.*                which cursor, from the tool and what is under the pointer
├── tooloptions/               LEFT, BOTTOM: what the next object will be
│   ├── tooloptionsstack.*       one page per tool, and the page for tools with none
│   ├── bubbletooloptions.*      Speech bubble and Text
│   ├── artworktooloptions.*     Artwork: which picture the next placement puts down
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
│   ├── artworkobject.*          imported artwork, raster or vector
│   ├── objectcontroller.*       the objects, the selection, the drag, and every operation
│   ├── placement.*              a Create tool's drag: the rubber band and what it places
│   ├── resize.*                 the eight grips' resize maths, a pure function
│   ├── selectionchrome.*        the selection's box, grips and tail handles, above every object
│   └── striplayout.*            the strip's pages: where each sits, what an overlay anchors to
├── properties/                SHARED by TOOL OPTIONS and OBJECT STATE: one editor per group
│   ├── propertygroup.*          the group list
│   ├── propertygroupeditor.*    the base: live `changed`, settled `committed`
│   ├── propertygroupset.*       a balloon's four look editors, and the rules for applying them
│   ├── shapeeditor.* skineditor.* styleeditor.* texteditor.*
│   ├── regularpolygondialog.*   *Regular polygon / star…*: a Polygon's nodes from a few numbers (a .ui)
│   ├── taileditor.* taillisteditor.* nexttaileditor.*
│   ├── blendeditor.*            the one property every kind carries
│   └── colouradjustment.*       one named part of the grade
├── objectstate/               RIGHT, TOP: what the selected thing is
│   ├── objectstatestack.*       which panel shows, from what is selected
│   ├── objectstate.*            an object, several, or a tail
│   └── stripstate.*             the strip or a page
└── objectstack/               RIGHT, BOTTOM: every object in composite order
    ├── objectstack.*            the tree: rows, chips, drag to reorder, mute
    ├── objectmenu.*             the right-click menu, on the stack and the canvas alike
    └── rowglyph.*               the object drawn small for its row

widgets/objectrecord/          outside the editor: the project and the main window use it too
├── objectrecord.hpp           what a bubble is: the record an overlay is rendered from
├── propertygroups.hpp         the groups a record is made of: Shape, Skin (fill), Style (line), Texture,
│                              Effects, Text, Tails; and Paint, a sub-group the fill, line and shadow hold
├── fields.hpp                 a group's fields listed once, and the equality that walks them
├── geometry.hpp               what a record is as paths: silhouette, lettering, fit (namespace Geometry)
├── shapes.*                   every kind, one table entry each: names, outline, text area; the templates
├── styles.*                   every line and texture, one table entry each: names, a line's strokes
│                              of its own (the flash's ink), a texture's reach
├── edgewalk.*                 a closed edge walked by arc length: a point and its direction (EdgeWalk)
├── silhouette.cpp             the outline with its tails, what it covers, what a point lands on
├── lettering.cpp              the words set and outlined, the text area and its arrows, fitting,
│                              the letters' shadow (textShadowOf())
├── recordpainter.*            draws a record on a QPainter (namespace Painter)
├── recordsvg.*                a record as SVG and back (namespace Svg)
└── recordstore.*              every open project's records, by project uid
```

## How an overlay's SVG is made

A balloon on disk is one SVG file, `<workspace>/overlays/ovl-<sha>.svg`, and the library renders that
file and nothing else. Everything in it comes from the record, through two namespaces:

```
ObjectRecord                        objectrecord.hpp, propertygroups.hpp
   │   what a balloon is: shape, box, tails, style, text, skin
   ▼
Svg::write(record)                  recordsvg.cpp
   ├── pm:* attributes                the recipe, so the editor can read the balloon back (Svg::read)
   ├── styleDefs()                    the texture's <filter>, from its rough… fields   recordsvg.cpp
   ├── <g filter>                     the balloon, the texture's filter on it
   │   ├── Geometry::silhouette() ──► <path>  the outline with the tails united into it silhouette.cpp
   │   │      └── shapeInfo(kind).outline     one table entry per shape: cloudPath(), …   shapes.cpp
   │   └── Geometry::ink()        ──► <path>  a line's own strokes (the flash), in the    styles.cpp
   │                                          stroke colour; the solid outline is then left off
   │      Rough with roughFill off draws the balloon in parts instead: the shadow under the filter,
   │      the fill under a <mask> of the filtered silhouette (not displaced, drawn past it by the
   │      texture's reach), then the line and its strokes under the filter — so a pattern stays put
   └── <g>                            the lettering (letteringElements()), never under the texture
       ├── shadowElements()        ──► <path>/<g>  its shadow: the letters moved, a band  recordsvg.cpp
       ├── outline                 ──► <path>  the glyphs stroked at twice its width
       └── Geometry::textOutline() ─► <path>  the lettering as glyph outlines           lettering.cpp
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
- **The way back.** `Svg::read()` rebuilds the record from the `pm:*` attributes, and
  `ObjectRecord::toJson()` is the same record in the undo history's form. A file without `pm:*` (drawn
  by hand, or edited elsewhere) is kept as a flat picture.

## What may include what

```
toolrail ─────┐
tooloptions ──┼──► properties ──► widgets/objectrecord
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
- `loadArtwork()`, for the Artwork tool's preview;
- the colour pair, for the object menu.

## How the parts talk

```mermaid
flowchart TB
    MW["MainWindow / Project<br/>persistence, one undo history per project"]
    up1(["recordCreated · overlaysCommitted<br/>artworkImportRequested · colourCorrectionCommitted"])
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
        ci2e(["sampleRequested · colourApplyRequested<br/>artworkDropped · zoomStepRequested"])
        os2oc(["changed · committed"])
        oc2os(["boundToRecord · boundToTail<br/>boundToRecords…"])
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
| add a kind of object | `objects/` (a subclass of `Object`); its record in `widgets/objectrecord/` |
| add or change a property | the struct in `widgets/objectrecord/propertygroups.hpp` and one line in its `fields()` list (that saves and compares it), its editor in `properties/`, the group in `properties/propertygroup.hpp` |
| add a shape | the recipe in [*Extending the strip editor*](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/SPECIFICATION.md#a-shape); a ready-made outline of an existing kind is one row of `shapeTemplates()`, a new kind one entry in `k_shapes` plus a template, both in `widgets/objectrecord/shapes.cpp` |
| change what is written to a balloon's SVG | `Svg::write()` in `widgets/objectrecord/recordsvg.cpp`, and the map above |
| change a texture (Rough) | its filter in `styleDefs()` (`recordsvg.cpp`), the balloon in parts in `Svg::write()` (`roughFill`), and its `reach` in `styles.cpp`, all from its `rough…` fields; the Marker look is the fields' defaults, the Ink look `inkRough()`; its rows in `k_roughRows` (`properties/textureeditor.cpp`) |
| change or add an effect (the shadow) | a field of `EffectProperties`, or of the `Shadow` sub-group every shadow shares (`propertygroups.hpp`); drawn from `shadowOf()`'s `ShadowPaths` (the caster moved, and a band to draw over it, never a union) with `shadowPaint()` or `shadowLayerPaint()` (`styles.cpp`), by the painter's `paintShadow()` and `Svg::write()`'s `shadowElements()`, its reach in `shadowReach()` (within `styleMargin()`), a filter one in `hasFilter()` (`blursShadow()`); a fading halftone's marks by `halftoneMarks()`, filled by the painter's `fillMarks()`; its rows in `properties/shadowrows.hpp` (`ShadowRows`), laid out by `properties/effectseditor.cpp` |
| change or add a pattern (a Paint's) | its entry in `k_patterns` and its marks in `patternCell()` (`styles.cpp`); drawn by `Painter::paintBrush()` (`recordpainter.cpp`) and `patternDefs()` (`recordsvg.cpp`) from that one cell; its rows in `PaintRows` (`properties/paintrows.hpp`), the same in the Fill, Line, Effects and Text sections, offering what the group's key table lists; a fill's fade is `fadeTone()` and `fillTone()`, drawn clipped to the silhouette, and its cross in shape editing `fadeHandles()`/`dragFadeHandle()` (drawn by `SelectionChrome`) |
| change or add a lettering effect | a field of `TextProperties` (`propertygroups.hpp`), a Paint or a `Shadow` under keys of its own; drawn only in `Painter::paintLettering()` (`recordpainter.cpp`) and `letteringElements()`/`letteringDefs()` (`recordsvg.cpp`), in drawing order: shadow, outline, letters; its reach in `boundsOf()` (`silhouette.cpp`), a band the letters own in `partAt()`, a filter in `hasFilter()`; its rows in `properties/texteditor.cpp` over `FieldRows`, `PaintRows` and `ShadowRows` |
| change where the words sit | `lettering.cpp` alone: `textSafeArea()` (the paddings), `textOutline()` (centred, then down; the clip), `fits()`, `paddingsToFit()`, `textAnchorFor()`; the text area's arrows `textAreaHandles()`/`dragTextAreaHandle()`, appended by `BubbleObject::shapeHandles()` and drawn by `SelectionChrome` |
| change the brush or the dry brush | its strokes (`brushInk()`; `drybrushInk()`, its corners `cornersOf()`, the parts it follows `silhouetteParts()`) and their reach (`brushReach()`, `drybrushReach()`) in `styles.cpp`, along `EdgeWalk` and `smoothNoise()` (`edgewalk.*`; `loopedNoise()`, a period's worth round a whole loop); its rows in `k_brushRows`, `k_drybrushRows` (`properties/styleeditor.cpp`); its width is the line's stroke width |
| change the flash | its strokes (`flashInk()`) in `styles.cpp`; a parameter is a `flash…` member of `StyleProperties` plus its line in `fields()`, and its panel row in `k_flashRows` (`properties/styleeditor.cpp`), built by `FieldRows` (`properties/fieldrows.hpp`); its direction per shape is `flashStretch` in `shapes.cpp` |
| add a line or a texture | a value in `StyleProperties::Line` (move `k_lastLine`) or `TextureProperties::Kind` (move `k_lastKind`) and an entry in `styles.cpp`'s table; a texture's filter in `styleDefs()`, its rows in `properties/textureeditor.cpp` |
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
