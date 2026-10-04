# History and undo

Why a project has exactly one undo history, what one step carries, how an undo shows itself, and the
interleavings to try before believing it.

> **Status — built.** `MainWindow` owns one `QUndoStack` per project, keyed by `ProjectItem::uid` and
> alive for the session; it is the active stack while either of that project's docks is in front.

## One history per project, owned by no window

`MainWindow` owns a `QUndoGroup` and, per project, **one** stack. `setActiveStack()` follows dock
visibility, so Ctrl+Z applies to whatever project the artist is looking at — but both of a project's
windows, the project dock and its strip editor, activate the **same** stack. What the window decides is
the *project*, never which half of the work is undoable.

The stacks are keyed by `ProjectItem::uid` and live for the session. A stack owned by a widget dies when
the widget does, and the project dock used to be destroyed on close — taking the history with it, and
taking with it the machinery an open strip editor was still sending edits to. Those edits were accepted
on screen and dropped. The dock now hides instead; only removing the project, or closing the workspace,
drops its history, and a command that outlives its project holds a `QPointer` and does nothing.

**Why not one history per window.** Because the obvious argument for splitting — *Ctrl+Z must show its
own effect; pressing it in the Output tab should not quietly rewind a balloon three screens away* —
buys that at a worse price. Reorder the pages, move a balloon, press Ctrl+Z in the project dock: with
two histories the **reorder** is undone, not the balloon. The artist has just undone the second-to-last
thing they did. That is harder to explain than "Ctrl+Z undid something in the other window", and no
editor behaves that way.

Nobody else splits either. Blender has had one linear `UndoStack` per file since 2.8, whose entries are
**typed steps** — memfile, mesh, sculpt, text, image; the per-mode feel comes from a step encoding only
its own domain, not from a second stack. Image editors keep one history per image, shared by every view of it.
Photoshop, Krita and Figma keep one per document. VS Code is per *buffer*, which looks per-view only
because each view is a different document. Where a tool lets you undo something off-screen, it mitigates
by **showing what will be undone** — which is the section below.

## An undo takes you to what it changed

`Project::historyStepApplied(EditScope, uids)` is emitted by the restores and by nothing else: an edit
is already on screen in the window it was made in, so only undo and redo need announcing. `MainWindow`
resolves the scope to a dock — the project dock, or that project's strip editor — and hands it to
`showDockAttention()`, which shows it, raises it, focuses it, and outlines it for about a second and a
half.

**The outline appears only when that dock was not already the focused one.** That condition is the whole
effect: a flash on the window being looked at teaches nothing, and a flash that fires every time stops
being read at all. The colour is the palette's highlight — "the colour this theme uses for *look here*"
is exactly the question being asked — and the outline is a click-through child widget that fades itself
out and deletes itself, so there is nothing to clean up and nothing to unset.

It lives beside `DockTitleBar` rather than inside the strip editor, because every dock in this
application has the same need and none of it is editor-specific.

## What a step carries

One command per **settled** edit:

| Signal | Meaning | History |
|---|---|---|
| `changed()` | a control is moving — live preview | none |
| `committed()` | the control settled, or a discrete action fired | **one step** |

A per-keystroke or per-mouse-move history is unusable, so geometry is reported on mouse release and text
edits are debounced. This is already how the existing panels behave; the framework turns a copied idiom
into machinery.

A command holds the **whole of its half** before and after — `OverlayState` for a lettering step, the
library's project snapshot for a project one — rather than a description of what changed. Restoring a
known-good state is one code path however the edit was made; replaying a description is one path per kind
of edit, and the kinds keep arriving.

It holds the project as a `QPointer`, never a raw one: the stack outlives the widget, so a command whose
project has actually been removed does nothing rather than reaching into freed memory.

## Typed steps over one document

`ProjectSnapshotCommand` and `OverlaySnapshotCommand` share one stack and are undone in the order they
were made. What is typed is their **reach**, and that is where the value is: restoring the lettering does
not reload the project, restoring the project does not rewind the lettering, and neither command has to
know what the other did.

Making that true took work, because the library's project snapshot carries the overlays — they are part
of the project:

- **A project step** snapshots the library's project state and no authoring records. On restore it lifts
  the overlays out and puts them back, so undoing a page reorder cannot rewind every bubble to where it
  stood at the time of the reorder.
- **A lettering step** carries `OverlayState` — `stripOverlays` plus the authoring records, typed rather
  than serialised — and touches nothing else.

Two properties then hold for free:

- **Deleting an input does not delete objects.** They become *unanchored* and are preserved, so every
  editor command still has its subject. See [[Inputs and anchoring|Development-Anchoring]].
- Undoing an editor *delete* after its page has gone re-creates the object **unanchored**, which is
  correct rather than broken.

Nothing is cleared when the project changes structurally. That is a judgement, not a proof, so it comes
with a list.

## Undo moves the selection

Dock attention says *where*; the selection says *what*. Undoing or redoing selects whatever the step
touched and scrolls it into view, in the canvas and in the object list — a long chapter is exactly where
an undone edit sits three screens away, and a selection that changes off-screen is no better than no
selection at all.

**The objects are found by diffing the two overlay states**, in `Project::restoreOverlayState()`, rather
than being tracked per operation. So every kind of edit reports what it moved without any of them being
taught to, and a kind added later reports correctly on the day it is added. Records are compared
alongside placements: a text edit rewrites a bubble's asset, and reading that as "changed" through the
placement alone would rest on the hash having settled.

The signal is emitted **before** the state reaches the views, which is the part worth remembering. It
arms `Editor::selectAfterFeed()` and the feed that follows consumes the arming — the objects do not exist
in the editor until that feed builds them. It is the same shape as `m_selectNewOverlay`, which has always
had to wait for the round trip because the library mints a new object's uid; the difference is that this
one can name what it wants and that one cannot.

Two cases fall out rather than being handled:

- **A step that removed everything it touched** — an undone placement, a redone delete — finds nothing
  standing and clears the selection instead of pointing at a ghost.
- **A step whose objects are already in front of you** moves nothing: `ensureVisible()` and
  `scrollToItem()` are both no-ops on something already visible, the same "don't shout at someone who is
  already looking" rule the outline follows.

A list rather than a single uid, because one step can touch several objects — today the first survivor is
selected; when multi-selection lands (T7) the rest are already being carried.

## What to try when this lands

Each row is one interleaving of the two step kinds, with the expected result stated so that a wrong one
is recognisable rather than merely surprising.

| | Do this | Expect |
|---|---|---|
| 1 | Place a balloon on page 4 → delete input 4 → **undo** | the input comes back first (it was the last edit); the balloon is untouched and re-anchored |
| 2 | Delete input 4 → place a balloon → **undo** | the balloon goes, the page list does not move |
| 3 | Reorder pages → move a balloon → **undo, undo** | the balloon returns to where it was, then the page order does — last edit first, both times |
| 4 | Delete input 4 → delete the unanchored balloon → **undo, undo** | the balloon returns unanchored, then page 4 comes back and it re-anchors to it |
| 5 | With the strip editor focused, undo a page reorder | the project dock comes to the front and is outlined |
| 6 | With the strip editor focused, undo a balloon move | it undoes in place — **no outline**, because you are already looking at it |
| 7 | Close the project dock, letter for a while, undo several times | every step is there; the project dock reappears only when a step of its kind is undone |
| 8 | **Replace file…** on page 4 → undo/redo across it | nothing unanchors in either direction |
| 9 | Leave objects unanchored → Render | the gate appears; each of its four buttons does what it says |
| 10 | Move a balloon → scroll three pages away → **undo** | the strip scrolls back to it, and it is selected in the canvas and in the object list |
| 11 | Place a balloon → **undo** | it is gone and nothing is selected — not a ghost row, not the previous selection |
| 12 | Edit a balloon's text → **undo** | the balloon is selected; the object panel shows the restored text |

Rows 3 and 4 are the ones that demonstrate the single history: everything undoes in the order it was
done. Rows 5 and 6 demonstrate the attention rule, and 6 is the one that fails loudest if the "already
focused" test is wrong. Rows 10–12 demonstrate the selection: 10 that it reaches off-screen, 11 that it
lets go when there is nothing left to hold.

## The hole this closed

Every mutation is still fire-and-forget through a signal, becoming real only when `MainWindow` round-trips
it back — that part is unchanged and fine. What was not fine is that the round trip ended at a widget that
could be destroyed. With the project dock closed there was nowhere to push, so the edit was **declined,
silently**: the editor kept the edited state, showed it, and diverged from the model until the next feed.

The intent was right and the missing half was telling anyone. Tying the history and the editing machinery
to the session rather than to a window removes the case instead of announcing it.

<!-- moved from docs/SPECIFICATION.md, lines 443-532 -->
## One history per project — in full

- **A project has one history, and it belongs to no window.** `MainWindow` owns it, keyed by
  `ProjectItem::uid` and alive for the session; the `QUndoGroup` makes it the active stack while either
  of that project's docks — the project dock or its strip editor — is in front. One rather than one per
  window because both edit the same document in the same train of thought: with a history per window,
  Ctrl+Z reaches past the last thing done to undo the one before it, which is a stranger thing to
  explain than an undo whose effect is elsewhere.
  - **The answer to "undo did something I cannot see" is to show it, not to split the history.**
    `Project::historyStepApplied(EditScope, uids)` is emitted by the restores only — an edit is already
    on screen where it was made — and names both the dock that shows the step and the objects it moved.
    `showDockAttention()` raises and focuses that dock, outlining it for about a second and a half
    **only when it was not already the focused dock**; a flash on the window being looked at teaches
    nothing and would cost the effect its meaning.
    - **The objects are named by diffing the two overlay states**, not tracked per operation, so every
      kind of edit reports what it moved without any of them being taught to. Records are compared
      alongside placements: a text edit rewrites a bubble's asset, and reading that as "changed"
      through the placement alone would rest on the hash having settled.
    - The signal is emitted **before** the state reaches the views: it arms `Editor::selectAfterFeed()`,
      and the feed that follows is what consumes the arming — the objects do not exist in the editor
      until that feed builds them. The first named object still standing is selected and scrolled into
      view in the canvas and the object stack; a step that removed everything it touched clears the
      selection instead of pointing at a ghost. `ensureVisible()` moves nothing that is already
      visible, so an undo of what is in front of you stays perfectly still.
  - **A step still reaches only into its own half of the document**, which is what keeps restores cheap
    and stops two steps treading on each other. `fullSnapshot()` carries the library's project snapshot
    and no authoring records; `applyProjectSnapshot()` lifts the overlays out and puts them back around
    the restore, because the library's snapshot carries them as part of the project. `OverlayState` —
    `stripOverlays` plus the authoring records — is the other half, typed rather than serialised, and
    the two halves of *it* are never split from each other: an overlay's record says which file renders,
    its record says what that file contains.
  - **Which half a step covers is decided by what the operation changes**, not by which window triggered
    it: *Clear text & bubbles* is a button on the project dock and records an overlay step.
  - **Closing a dock keeps everything.** A project dock hides rather than being destroyed, because an
    open strip editor goes on sending it edits that need its records, its overlay directory and its
    history. Removing the project drops its history, and so does closing the workspace; both snapshot
    commands hold a `QPointer` so one that outlives its project does nothing rather than reaching into
    freed memory.
- **Advisories: the application says what is set up wrongly, and offers the way out.** `Advisories`
  (owned by `MainWindow`) holds every standing advisory, keyed `"<condition>/<project uid>"` — by uid
  and never by index, since removing a project shifts every index after it. An `Advisory` carries a
  level, four words for its badge, the sentence behind it, and **the action that fixes it**: *"grade not
  run"* is an annoyance, *"grade not run — turn the step on"* is help.
  - **A condition is derived, so it is re-evaluated and never remembered.** `refreshAdvisoriesFor()`
    recomputes everything this window can observe about one project and raises or withdraws to match,
    called from anything that changes a project rather than from each place that could make one true —
    the arrangement where a condition is eventually forgotten and a badge outlives its cause. Re-raising
    an unchanged advisory is silent, which is what makes calling it on every edit affordable.
  - **A thing that merely happened is not an advisory.** *"Converted 2 texts to bubbles"* can never stop
    being true, so nothing could withdraw it; those belong in the status bar's temporary message, which
    expires by itself and needs no registry.
  - **One condition today:** *N objects unanchored* (Error — an overlay whose anchor names no page, or
    names a page not in the input list; its action opens the strip editor with them picked out, and its
    resolution deletes them).
  - **An advisory carries a way to look and, separately, a way to resolve.** The action is one click on
    a chip. The resolution may destroy work, so it is only ever offered inside a question — never on a
    chip.
  - **The render gate is one rule: a render stops and asks while any Error stands for the chapter.**
    Every button is an advisory's — each one's action (which ends the render) and resolution (which
    renders afterwards) — plus *Render anyway* and *Cancel*, which is the default. A resolution returns
    `RenderGate::Again`, which re-runs `startRender()` from the top: deleting objects changed the chapter
    every earlier derivation was made from. The gate sits after "up to date" and before the settings
    question, and a batch does not ask — it skips the chapter and the summary says why.
  - **The surface is a widget, `AdvisoryBar`, and there are two hosts.** `MainWindow` keeps one in the
    status bar; the strip editor keeps one along its own bottom edge, live **only while its dock is
    floating** — a floating dock is a top-level window with no status bar, and maximised it covers the
    one behind it, so the advisories would be missing from the window where the work is done. The rule
    is the owner's: `MainWindow` connects `QDockWidget::topLevelChanged` to
    `Editor::setAdvisoriesActive()`, because a widget cannot know what other surfaces its window has.
  - **One chapter at a time** — the one whose dock was last raised, or failing that the one selected in
    the project list. Chips are ordered worst first; one whose advisory carries an action is clickable
    and says so with a pointing-hand cursor. The bar is exactly as wide as its chips, so where it sits
    is the host's to state — bottom right in both, the corner permanent status items live in. A bar with
    nothing to say takes no room at all, margins included.
- **A page is its uid, not its file, and removing one says what it strands.**
  - **Replace file…** on an input tile swaps the file and keeps the uid, so nothing anchored to the page
    unanchors. The swap is `ProjectEditor::replaceInputFile()`, the library's, because the project's
    lookup tables are keyed by path. A file that is already another page is refused — case-insensitively,
    the way adding files de-duplicates — since a rescan matches by path and would fold the two.
  - **Removing inputs goes through one `Project::removeInputs()`**, for *Clear* and *Remove* alike. When
    objects are anchored to a page being removed, the confirmation says how many and offers *Remove, keep
    them* (the default) or *Remove with the objects*; the latter is **one undo step** — a `QUndoStack`
    macro around the project step and the overlay step.
  - **Re-anchor to ▸** on the selection lists every page as `p.NN — file name`, current one checked, and
    changes only the anchor: the object keeps its offset from the page top. Pages are listed, never
    pre-chosen, because a guess could only go on position and position is what a deletion shifts.
- **An event is told once; a condition is shown until it is fixed.** A badge is derived from state, so
  whoever raises it re-evaluates and clears it — *unanchored*, *grade not run*. *"Converting hid 2
  tails"* has already happened and nothing can make it stop being true, so it is not a badge: the strip
  editor emits `noted()`, and the main window shows it in the status bar's **temporary message area**,
  which expires on its own. The advisories keep the bar's right-hand side, where a badge lives exactly
  as long as its condition does.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Inputs and anchoring|Development-Anchoring]] · [[Property groups|Development-Strip-Editor-Properties]]
