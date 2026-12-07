# Strip editor — the tool framework

How the strip editor is put together: what a tool is, what an object is, and which panel is allowed
to talk about which. To **add** a tool, a shape or a kind of object, the file-by-file recipes are in
[*Extending the strip editor*](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/SPECIFICATION.md#extending-the-strip-editor) in the
repository; this page is the why behind them. Where each part lives in the code is the
[[code map|Development-Strip-Editor-Code-Map]].

> **Status — built.** The property groups and their editors, the tool registry, both panels, the preset
> store, one history per project, advisories, multi-selection with roles, and the object stack as a tree
> whose rows include the strip, its pages and a bubble's words and tails.

## Why there is a framework at all

The symptom was cosmetic: the editor showed what looked like the same panel twice, once under the tool
rail and once on the right. The cause was not.

Objects in this editor are a type hierarchy. Tools are an `enum` and six `if` statements in one
function, so **a tool has nowhere to keep what it is about to make**. The only class able to hold that
state was the properties panel, so the panel was instantiated twice — once bound to the selection, once
standing in as the tool's memory — and told apart by an enum naming which panel it was sitting in.

A widget that knows which panel it is in is a layering violation, and this one produced two identical
panels. The framework exists to give the tool somewhere to live, so the panel does not have to be it.

## Vocabulary

These five words are used precisely throughout this section.

| Noun | Identity | Example |
|---|---|---|
| **Object** | a uid at top level, an element id when nested | a bubble, imported artwork, the strip, a page, a tail, words |
| **Property** | none — a field | `fill`, `pixelSize`, `bend` |
| **Property group** | a name and a struct | `SkinProperties`, `TextProperties`, `TailProperties` |
| **Role** | a name, matched across kinds | *position*, *text colour*, *typeface* |
| **Tool** | one rail entry; **stateless**, so it is a row in a table rather than a class | Select, Pan, Colour correction, Bucket paint, Colour picker, Speech bubble, Artwork, Text, Add mask object, Censor; while a mask is selected, Mask brush, Mask shape, Mask lasso, Magic wand |
| **Mode** | none — a state, not an entry | the default select/move state; view panning |
| **Advisory** | a key | *“3 objects unanchored”* |

There is **no separate type for a nested object**. A tail and words are elements of their object's
composition (`Composition`), each with an id of its own; a page is a row of the strip. Nesting is a position in
the tree, not a kind of thing.

What separates a **nested object** from a **property group** is one test: *can there be several of it,
and can one be deleted?* A tail can, so a tail is selected and deleted on its own. Words can too (all but the
last), so they are picked on their own and get their own OBJECT STATE. A fill colour cannot, and neither can
a words' lettering: there is exactly one per words, so it is a group.

**Tools are stateless; objects carry state.** A tool that appears to remember something — the preset it
will apply, the primary colour — is holding a *reference* to something stored elsewhere: the preset
library, or the application's colour pair.

## Layers

Five concerns, and one rule that keeps them apart.

| | Layer | Owns | May know about |
|---|---|---|---|
| **L0** | Object model | objects, nesting, identity, z-order | the library's models; **no widgets** |
| **L1** | Property model | groups, roles, field ownership, `applyTo` | L0; **no widgets** |
| **L2** | Property editors | one widget per group | L1 and Qt; **not which panel it is in** |
| **L3** | Tool framework | the registry, activation, canvas input routing | L0–L2 |
| **L4** | Surfaces | which region hosts which editor, bound to which subject | L2, L3 |
| **L5** | History | commands, the undo stack | L0, L1 |

**Arrows point down.** The layering violation that produced the duplicated panel was an L2 widget
carrying an enum describing its L4 position. If an editor must look different in one region, the region
asks it to be compact; the editor does not ask where it is.

L1 stays free of `QWidget` for a second reason: it makes the ownership tests plain console tests. See
[[Property groups|Development-Strip-Editor-Properties]].

## The regions

```
┌──────────────────────────────────────────────────────────────────────────┐
│  TOP BAR — document & view: seams, zoom, fit, render preview, undo       │
├───────────────┬──────────────────────────────────┬───────────────────────┤
│ COMMON TOOLS  │                                  │ OBJECT STATE          │
│ ▣ ▣ ▣ ▣     │                                  │  bubble#7             │
│ ▣ ▣          │          CANVAS                  │  ▸ Placement          │
│ ■/□ colours   │                                  │  ▾ Skin      [Shout]  │
├───────────────┤    selection chrome, handles,    │     [fill] [stroke]   │
│ SPECIALIZED   │    placement ghost               │                       │
│ ▣ ▣ ▣ ▣     │                                  │                       │
├───────────────┤                                  │                       │
│ TOOL OPTIONS  │                                  ├───────────────────────┤
│  preset ▾     │                                  │ OBJECT STACK (tree)   │
│  [the groups  │                                  │  ▸ 🗨 "Text…"         │
│   it fills]   │                                  │  ▪ logo.svg           │
│               │                                  │  ▸ ▬ STRIP            │
├───────────────┴──────────────────────────────────┴───────────────────────┤
│ ready.                    (⛔ 3 objects unanchored) (⚠ 2 fonts missing) │
└──────────────────────────────────────────────────────────────────────────┘
```

| Region | Subject | Empty when | Code |
|---|---|---|---|
| Top bar | the document and the view | never | `editor.ui` |
| Common tools | — | never | `toolrail/` |
| Specialized tools | the tools the selection calls for: the mask tools while one mask is selected | no such selection (it says what would fill it) | `toolrail/` |
| Canvas | the strip | never | `canvas/`, and what is on it in `objects/` |
| **Object state** | **the selection** | nothing selected, or the selection has nothing in common | `objectstate/` |
| **Tool options** | **the active tool's options** | the tool has none | `tooloptions/` |
| **Object stack** | the document | never — the strip is always there | `objectstack/` |
| **Status bar** | the document | nothing to report | the main window's |

The folders are under `widgets/stripeditor/`; the [[code map|Development-Strip-Editor-Code-Map]] lists
their files and what each may include.

Three rules follow, and they are the whole answer to the duplicated panel:

- **OBJECT STATE and TOOL OPTIONS may use the same editor class, never the same instance, and never
  the same subject.** TOOL OPTIONS is bound to what the tool will make; OBJECT STATE is bound to what
  is selected.
- **OBJECT STATE belongs to the selected object, whichever tool is active.** Selecting a tool that authors nothing
  does not empty it and does not hide it. Hiding it resizes the canvas, which makes the strip jump
  sideways when the tool changes; that was fixed on 2026-09-12 and must not come back.
- **TOOL OPTIONS belongs to the active tool.** "What the next object will be" is the most common kind of tool
  option, not the only kind — a transform tool's snapping settings live there too.

## Where a tool becomes visible

A tool has **two faces**. The colour tool is the clearest case: in OBJECT STATE it edits the selection's fill and
stroke; on the rail it carries the application's colour pair and applies it to whatever you click. One
tool, one property group, two bindings.

| Surface | A tool contributes | A property group contributes | An object contributes |
|---|---|---|---|
| Tool rail | its icon: always (common), or while the selection calls for its set (specialized) | — | — |
| Tool options | its options page while active | the groups a preset fills, and the preset badge | — |
| Object state | its editor face, bound to the selection | its section | which groups exist; the breadcrumb |
| Object stack | — | reporting badges (blend, unanchored, preset) | a row each, nested |
| Canvas | placement ghost, rubber band, cursor | — | selection chrome, handles |
| Status bar | advisories it raises | — | advisories about it |
| Context menu | tool actions, *Convert to ▸*, *Re-anchor to ▸* | *apply this group* | delete, reorder |

## Selection

Selection is `SelectionModel`'s (`objects/selection.*`): objects in pick order, tails by element id, words, the
strip or a page — shown in three places at once and always agreeing: the tree row, the canvas chrome, and the
header of OBJECT STATE, which names the subject (*Tail 2*, *Words 1*, *3 objects*).

Canvas clicks select **outermost first**: click a bubble and you get the bubble; press a tail's handle and you
get the tail; in a selected bubble with several words, press one's text and you get those words.

**Selection belongs to the canvas, not to a tool.** Every object is selectable, movable and resizable
under every tool — a tool decides what a *placement* creates, never whether what is already there can be
touched. The one exception is an unanchored object, which is not on the strip and so has nothing to be
selected on.

Nested objects carry an **element id**, never a workspace uid — uids belong to the library and a tail is
not independently addressable there. An `ElementId` (`composition/elementid.hpp`) is a random positive 63-bit
number, minted by `ElementId::mint()` and only compared, never ordered or read for meaning. It is unique in its
project and kept for the element's life: through the other tails or words being added or removed, a chain's join
or split, an undo. `reissueIds()` keeps it unique where compositions come in — the workspace read (the first on
the strip keeps an id; the files of the others are rewritten once the folder is held), an object created (a
duplicate holds its original's ids), a file imported, a split's new pieces — and gives a fresh id only to an
element whose id is taken, the references to it (a words' seat, a tail's root, a bridge's far body) following.
A tail's edge is dealt from its `stream`, not from its id, so a new id never changes how it draws. A selection
whose element is gone after an undo or a feed moves up to its object.

## Pages in this section

| Page | Covers |
|---|---|
| [Code map](Development-Strip-Editor-Code-Map) | Which folder holds which region, what may include what, how the parts talk |
| [Property groups](Development-Strip-Editor-Properties) | The structs, ownership, roles, the write contract, the tests |
| [Object state and tool options](Development-Strip-Editor-Panels) | What OBJECT STATE, TOOL OPTIONS and OBJECT STACK contain, presets and their badge |
| [History and undo](Development-Strip-Editor-History) | One history per project, its scopes, dock attention |
| [Advisories and badges](Development-Advisories) | The registry, the status bar, `widgets/badge/` |
| [Inputs and anchoring](Development-Anchoring) | Replacing a page, unanchored objects, the render gate |

---

**See also:** [[Architecture|Development-Architecture]] · [[Contributing|Development-Contributing]] · [[Rendering|Manual-Rendering]]
