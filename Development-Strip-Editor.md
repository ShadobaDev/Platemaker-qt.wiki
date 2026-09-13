# Strip editor — the tool framework

How the strip editor is put together: what a tool is, what an object is, and which panel is allowed
to talk about which.

> **Status — mostly specification.** **T1 has landed**: `SkinProperties`, `StripEdit::SkinEditor`,
> `PropertyGroupEditor` and the first test target exist. Everything else on this page and the four that
> follow is planned. They specify increments **T1–T4**; the editor as it ships today has a four-value `Tool` enum and
> a single properties panel. Pages describing what exists are marked as such, and each section below
> says plainly what is current and what is planned. Later increments (nesting, the tool registry,
> roles at runtime, multi-selection) are sketched here but deliberately not specified — see
> [Increments](#increments).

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
| **Object** | a uid at top level, a local handle when nested | a bubble, imported artwork, the strip, a page, a tail |
| **Property** | none — a field | `fill`, `fontPixelSize`, `bend` |
| **Property group** | a name and a struct | `SkinProperties`, `TextProperties`, `TailProperties` |
| **Role** | a name, matched across kinds | *position*, *text colour*, *typeface* |
| **Tool** | one rail entry; **stateless** | Bubble, Text, Colour, Eyedropper, Grade |
| **Mode** | none — a state, not an entry | the default select/move state; view panning |
| **Advisory** | a key | *“3 objects unanchored”* |

There is **no separate type for a nested object**. A tail is an `Object` whose parent is a bubble; a
page is an `Object` whose parent is the strip. Nesting is a position in the tree, not a kind of thing.

What separates a **nested object** from a **property group** is one test: *can there be several of it,
and can one be deleted?* A tail can — which is why a tail cannot be deleted today, there being no way
to say which one. A fill colour cannot. A bubble's text cannot either: there is exactly one, and it can
be emptied but not removed, so it is a group.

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
│  ⓪ TOP BAR — document & view: seams, zoom, fit, render preview, undo     │
├───────────────┬──────────────────────────────────┬───────────────────────┤
│ ① TOOL        │                                  │ ③ OBJECT STATE        │
│   SELECTION   │                                  │  bubble#7             │
│   (rail)      │                                  │  ▸ Placement          │
│ ▣ ▣ ▣ ▣       │          ② STRIP / CANVAS        │  ▾ Skin      [Shout]  │
│ ▣ ▣           │                                  │     [fill] [stroke]   │
├───────────────┤    selection chrome, handles,    │  ▸ Text               │
│ ④ TOOL VIEW   │    placement ghost               ├───────────────────────┤
│  preset ▾     │                                  │ ⑤ OBJECT STACK (tree) │
│  [the groups  │                                  │  ▸ 🗨 "Nie wiem…"     │
│   it fills]   │                                  │  ▪ logo.svg           │
│  ■/□ colours  │                                  │  ▸ ▬ STRIP            │
├───────────────┴──────────────────────────────────┴───────────────────────┤
│ ready.                        (⛔ 3 objects unanchored) (⚠ grade not run) │
└──────────────────────────────────────────────────────────────────────────┘
```

| Region | Subject | Empty when |
|---|---|---|
| ⓪ Top bar | the document and the view | never |
| ① Rail | — | never |
| ② Canvas | the strip | never |
| ③ **Object state** | **the selection** | nothing selected, or the selection has nothing in common |
| ④ **Tool view** | **the active tool's options** | the tool has none |
| ⑤ **Object stack** | the document | never — the strip is always there |
| ⑥ **Status bar** | the document | nothing to report |

Three rules follow, and they are the whole answer to the duplicated panel:

- **③ and ④ may use the same editor class, never the same instance, and never the same subject.**
  ④ is bound to what the tool will make; ③ is bound to what is selected.
- **③ belongs to the selected object, whichever tool is active.** Selecting a tool that authors nothing
  does not empty it and does not hide it. Hiding it resizes the canvas, which makes the strip jump
  sideways when the tool changes; that was fixed on 2026-09-12 and must not come back.
- **④ belongs to the active tool.** "What the next object will be" is the most common kind of tool
  option, not the only kind — a transform tool's snapping settings live there too.

## Where a tool becomes visible

A tool has **two faces**. The colour tool is the clearest case: in ③ it edits the selection's fill and
stroke; on the rail it carries the application's colour pair and applies it to whatever you click. One
tool, one property group, two bindings.

| Surface | A tool contributes | A property group contributes | An object contributes |
|---|---|---|---|
| ① Rail | its icon, always | — | — |
| ④ Tool view | its tool-view face while active | the groups a preset fills, and the preset badge | — |
| ③ Object state | its editor face, bound to the selection | its section | which groups exist; the breadcrumb |
| ⑤ Object stack | — | reporting badges (blend, muted, preset) | a row each, nested |
| ② Canvas | placement ghost, rubber band, cursor | — | selection chrome, handles |
| ⑥ Status bar | advisories it raises | — | advisories about it |
| Context menu | tool actions, *Convert to ▸*, *Re-anchor to ▸* | *apply this group* | delete, reorder |

## Selection

Selection is a **set of paths** — `strip/bubble#7/tail#2` — shown in three places at once and always
agreeing: the tree row, the canvas chrome, and a breadcrumb at the top of ③. With several objects
selected the breadcrumb reads `3 objects` and hovering lists them.

Canvas clicks select **outermost first**: click a bubble and you get the bubble; click again, or click a
tail handle, and you get the tail.

Nested objects carry a **GUI-local handle**, never a workspace uid — uids belong to the library and a
tail is not independently addressable there. An index alone is not enough: deleting tail 0 renumbers
tail 1, so anything holding "tail 1" would follow the wrong one. A session-local counter, never
persisted, closes that.

## Increments

Specified in detail on the pages below:

| | Increment | Ends with |
|---|---|---|
| **T1** ✅ | The **first** property group becomes a struct — Skin — with its own editor cut out of the bubble panel, and its ownership test | identical behaviour, the contract proven once |
| **T2** | The remaining groups, each arriving with its own editor; the bubble panel becomes an assembly and disappears; ③ becomes collapsible sections; ④ becomes the tool's options | the seat enum is deleted |
| **T3** | The editor's own `QUndoStack`, joined to the existing `QUndoGroup` | undo is visible where it happens |
| **T4** | Advisories, `widgets/badge/`, the status bar, and the render gate | a render can no longer silently drop lettering |

Sketched here, specified when each approaches: **T5** nesting (tails and pages become objects, the stack
becomes a tree), **T6** the tool registry and the two-faced tools, **T7** roles and multi-selection at
runtime, **T8** presets re-seated, tree rows, the context menu.

T4 sits earlier than its dependencies would require. It is the only item in this plan that prevents a
*wrong deliverable* rather than an awkward one, and it depends on nothing above it.

## Pages in this section

| Page | Covers |
|---|---|
| [Property groups](Development-Strip-Editor-Properties) | The structs, ownership, roles, the write contract, the tests |
| [Object state and tool view](Development-Strip-Editor-Panels) | What ③, ④ and ⑤ contain, presets and their badge |
| [History and undo](Development-Strip-Editor-History) | The editor's own stack, what a command carries |
| [Advisories and badges](Development-Advisories) | The registry, the status bar, `widgets/badge/` |
| [Inputs and anchoring](Development-Anchoring) | Replacing a page, unanchored objects, the render gate |

---

**See also:** [[Architecture|Development-Architecture]] · [[Contributing|Development-Contributing]] · [[Rendering|Manual-Rendering]]
