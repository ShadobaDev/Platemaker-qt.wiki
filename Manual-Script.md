# Script

A chapter's **script** is its text without the pictures: every balloon's and caption's words, page
by page, in a plain text file you can also edit in any text editor. Platemaker keeps it beside the
strip, compares the two, and moves text either way one difference at a time, the way a file
comparison tool (Meld, WinMerge) moves lines. Nothing is synchronised behind your back: the strip is
what renders, the script is what you write, and you decide each change.

A script is optional. A chapter lettered straight on the strip never needs one.

## Opening it

- **View → Script editor** (**Ctrl+Shift+E**) opens the current project's script in a tab.
- The **Script** card on a project's Workflow map opens it too.

A project with no script shows **Create script**: it makes one empty page-box for each page of the
project (the project needs pages first). Balloons the strip has already are its words *only on the
strip*: **All →** in Sync strip takes them all into the script.

## Page-boxes and text-boxes

The script is a column of **page-boxes**, one for each page, each headed by the page it stands for
(*Page 3 — 03_short_crowded.png*). A page-box holds **text-boxes**, one for each words: a balloon
with two text areas is two text-boxes.

Type in a text-box to change its text; each pause in typing is one step of **Edit → Undo**. A
page-box's or text-box's **⋮** menu (or a right-click) adds, deletes and moves them; the **≡** grip
drags one to another place.

- A page-box **bound** to a page follows it: add, remove or reorder the project's pages and the
  script follows. A page removed from the strip leaves its page-box *waiting* until the page comes
  back or you delete the page-box.
- A **free** page-box has no page yet: a script written ahead of the art, or pages imported from a
  file. It says which page it is *lined up with*, only as a hint. Bind it with **Bind to page** in
  its menu, or **Bind a script page** in an empty page-box's menu, or by dragging it by its grip onto a
  page of the strip (in *Sync strip*) or onto the middle of an empty page-box.
- **Keep out of the script** marks words the script leaves out on purpose: a sign in the art, a
  sound effect. They are never shown as a difference.

## The file

The script lives next to the workspace, in `scripts/<project name> [<project id>].pmscript.txt`,
and is saved with the workspace. Edit it in another program and Platemaker reads it again; if you
had changed the script here too, it asks which one to keep, and saves the other beside it as a copy.

The file is plain text (Notepad, TextEdit and a Google Docs `.txt` export all work). As Platemaker
writes it, with its pages bound and its texts given balloons:

```
# chapter: Chapter 3

####################################
## page: 1
## file: 01_singles.png
## page-id: file-9a2c

+----------------------------------+
+ id: 3f9c0a5e21d7b4c8
+ speaker: Mara

It is Wednesday, my dude.

+----------------------------------+

Or Thursday?
```

`page-id` binds a page-box to its page and `id` binds a text-box to its words: leave them as they
are, they are how Platemaker knows which balloon a text belongs to. Every line and key, and how to
write a script by hand or with a language model, is in [[The script file format|Manual-Script-Format]].

**Export a copy…** writes the script to a file of your choice, for another program or another
person.

## Importing a file

**Import…** reads a script file, or any plain text, and opens it beside the project's script in a
**diff**: the project's script on the left, the file on the right, read only. The file itself is
never written.

A text with no separators is divided where you say: at each blank line, at each line, or not at all
(a page is one text). Lines that could be separators inside a text are asked about first.

Texts pair by their `id`, then by being the same or one rewritten, then by order; pages pair by
their `page-id`, then by sharing most of their texts. A page of the file with no page in the
project is placed only when you place it: **←** on its header puts it after the page its previous
page went to (so a whole chapter lands at the end, in order), or drag it between two page-boxes.
To merge it into a page the project has, drag one of its texts by ≡ onto that page-box: the two
pages then pair by that text, and the rest of its texts get their **←**.

**Apply** makes all you took one step of the project's undo history; **Cancel** leaves the script
as it was.

## Sync strip: the script beside the strip

The **Script** button on the strip editor's toolbar, or the **Sync strip** card on the Workflow
map, puts the script beside the strip: the strip on the left, the script on the right, each page
level with its page-box and each text-box level with its balloon where there is room.

Clicking into a text-box selects its balloon on the strip; selecting balloons frames their
text-boxes. **Script** again ends the comparison.

## Reading a diff

Both diffs, the import and Sync strip, show the same way. Between the two sides a **gutter** joins
each pair of pages and each pair of texts:

| Colour | Means |
|---|---|
| grey | in step |
| blue | **text differs**: the words that differ are highlighted in the text-box |
| orange | **page differs**: the text stands on another page |
| green wedge | only one side has it, the wedge pointing to where it would go |
| red | in an import: only the file has it, and taking it brings it in |

Each text-box carries its state as a badge and the arrows it allows. **Differences only** hides
what is in step; **Previous** and **Next** (**Alt+↑**, **Alt+↓**) go from one difference to the
next and pick it: its text-box is framed and its balloon selected. A difference already in view is
only picked; one out of view is brought to the middle, both sides following. With none picked yet,
**Alt+↓** goes to the first difference and **Alt+↑** to the last.
The map at the right edge shows both sides whole, a lane each at one scale, with the differences in
the colours above and the part in view framed: click or drag on a lane to bring that side there.
With **Scroll together** on, the sides stand level, page by page, and scrolling one scrolls the
other. Off, each side stands as its texts make it and scrolls alone: in an import, scroll a page
only the file has beside the script's page it belongs to, then drag its texts across. The gutter
still joins what goes together.

## The arrows

Every arrow is one undo step. **Alt+←** and **Alt+→** press the arrows of the difference **Next**
or **Previous** went to, once.

- **→** takes what the strip (or the file) says into the script. On a strip's words that no
  text-box has, it adds them to the script.
- **←** gives the strip what the script says: a changed text goes into its balloon with its
  lettering kept where its letters are; a text on another page moves its balloon there.
- **←** on a text **only in the script** makes its balloon: on its page, in the Balloon tool's
  current look, fitted to the text and selected. It stands level with its text-box, below or beside
  the balloons already there so each is easy to grab, and never off the page. A text-box on a free
  page-box has no ← until its page-box is bound.
- **All ←** and **All →** do every difference at once. **All ←** also makes the balloons of every
  text only in the script, one after another by the same rule.

## Dragging a text onto the strip

In Sync strip, drag a text-box that has no balloon by its **≡** grip onto the strip. Only its own
page lights, and only there can it land:

- let go: a new balloon, centred where you let go;
- hold it over a balloon for a second until the balloon lights red, then let go: the text goes into
  that balloon, into its empty text area if it has one, or else into a new text area added to it.

---

**See also:** [[Lettering|Manual-Lettering]] · [[Projects|Manual-Projects]] · [[Menu reference|Manual-Menu-Reference]]
