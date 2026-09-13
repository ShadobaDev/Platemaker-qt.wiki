# History and undo

Why the strip editor gets an undo stack of its own, what one command carries, and the interleavings to
try before believing it.

> **Status — specification (T3).** Today the editor has no stack at all: every edit is a signal to
> `MainWindow`, which pushes onto the project's stack — and, with the project dock closed, silently
> declines the edit while the editor keeps showing it.

## One stack per context

`MainWindow` already owns a `QUndoGroup`. Each project dock registers its own `QUndoStack` and
`setActiveStack()` follows dock visibility, so Ctrl+Z applies to whatever the artist is looking at.

The strip editor joins that group on the same terms. Nothing new is invented.

**Why not share the project's stack.** Because undo must show its own effect. Pressing Ctrl+Z while
looking at the Output tab must not quietly rewind a balloon three screens away — the artist would see
nothing happen and press it again.

## What a command carries

One command per **settled** edit:

| Signal | Meaning | History |
|---|---|---|
| `edited()` | a control is moving — live preview | none |
| `committed()` | the control settled, or a discrete action fired | **one step** |

A per-keystroke or per-mouse-move history is unusable, so geometry is reported on mouse release and text
edits are debounced. This is already how the existing panels behave; the framework turns a copied idiom
into machinery.

A command holds the subject's uid and the property set before and after. It does **not** hold a pointer:
a command whose subject no longer exists does nothing rather than assuming, which is the cheap safety net
that makes the rest of this page safe.

## Undo moves the selection

Undoing or redoing selects whatever the step touched, as most editors do. It is how the artist sees what
just happened, and it is the difference between undo being trustworthy and undo being a guess.

## Two stacks over one document

The editor's stack holds *move bubble#7*. The project's holds *remove page 3*. They can be undone in any
order, which is the classic hazard of splitting history — so it is worth being explicit about why it is
safe here.

- **Deleting an input does not delete objects.** They become *unanchored* and are preserved. Every
  editor command therefore still has its subject. See [[Inputs and anchoring|Development-Anchoring]].
- **Placements are page-relative fractions plus an anchor uid.** No editor command stores a value
  derived from the project's page list, so no editor command can be invalidated by that list changing.
  The two stacks write disjoint state.
- Undoing an editor *delete* after its page has gone re-creates the object **unanchored**, which is
  correct rather than broken.

The editor's stack is therefore **not cleared** when the project changes structurally. That is a
judgement, not a proof, so it comes with a list.

## What to try when this lands

Each row is one interleaving of the two stacks, with the expected result stated so that a wrong one is
recognisable rather than merely surprising. If any of these misbehaves, the answer is to clear the
editor's stack on a structural change after all.

| | Do this | Expect |
|---|---|---|
| 1 | Place a balloon on page 4 → delete input 4 → **editor undo** | the balloon goes; no crash; the project's history untouched |
| 2 | Place a balloon on page 4 → delete input 4 → **project undo** | page 4 returns and the balloon is anchored and placed exactly as before — its uid came back with the page |
| 3 | Delete input 4 → delete the unanchored balloon in the editor → **project undo**, then **editor undo** | page 4 is back and the balloon returns anchored to it |
| 4 | Reorder pages in the project → **editor undo** of an earlier move | the balloon lands relative to its own page, wherever that page now is |
| 5 | **Replace file…** on page 4 → editor undo/redo across it | nothing unanchors in either direction |
| 6 | Leave objects unanchored → Render | the gate appears; each of its four buttons does what it says |
| 7 | Undo anything in the editor | the selection moves to what was undone |

Row 4 is the one that demonstrates the argument: page-relative placement is what makes the two histories
independent, so it is the row to watch most closely.

## The hole this closes

The editor currently cannot see any undo stack. Every mutation is fire-and-forget through a signal and
only becomes real when `MainWindow` round-trips it back. With the project dock closed there is no stack
to push onto, so the edit is **declined — silently**: the viewer keeps the edited state, shows it, and
diverges from the model until the next feed.

The intent was right; the missing half was telling anyone. Owning a stack removes the case entirely.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Inputs and anchoring|Development-Anchoring]] · [[Property groups|Development-Strip-Editor-Properties]]
