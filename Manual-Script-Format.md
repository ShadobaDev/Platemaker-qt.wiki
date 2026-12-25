# The script file format

How to write a chapter's script for Platemaker by hand, or have a language model write it, so that
**Import…** reads it. What Platemaker does with the file is in [[Script|Manual-Script]].

A script file is XML. Its schema, [`docs/script.xsd`](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/script.xsd),
lets an XML editor check the file and suggest what comes next as you type: in VS Code, the *XML*
extension by Red Hat fetches it from the address every script names on its fourth line. The
format's example, [`docs/script-format.pmscript.xml`](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/script-format.pmscript.xml),
is a script that describes itself in its notes. It is read by Platemaker's tests, so it is always a
file Platemaker reads without a problem. **Help → Save the Script Schema and an Example…** writes
both into a folder you choose, for an editor or a language model without the internet.

## The file

- **Text:** UTF-8, or UTF-16 with its byte order mark. Any script: Chinese, Arabic, emoji.
- **Line endings:** any.
- **Name:** Platemaker's own files are `<project name> [<project id>].pmscript.xml`. **Import…**
  reads a file of any name.
- **Not a script:** a file that is not XML, or whose element is not `<script>`, is not read at all.
  Platemaker says so, and the Action panel gives the line and the reason.

## The elements

```xml
<?xml version="1.0" encoding="UTF-8"?>
<script xmlns="https://github.com/ShadobaDev/Platemaker-qt/script"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="https://github.com/ShadobaDev/Platemaker-qt/script https://raw.githubusercontent.com/ShadobaDev/Platemaker-qt/main/docs/script.xsd"
        chapter="Chapter 3">
  <note>Mara is calmer after page 3.</note>

  <page number="1" file="01_singles.png" id="file-9a2c">
    <text speaker="Mara" id="3f9c0a5e21d7b4c8">It is Wednesday, my dude.</text>
    <text>
      <note>check the timing</note>
      Or
      Thursday?
    </text>
    <text kept-out="yes">BLAM</text>
  </page>
</script>
```

- `<script>` holds its notes, then its pages in the strip's order.
- `<page>` holds its notes, then its panels and texts in reading order.
- `<panel>` holds its notes, then what the comic's panel shows: who, where, seen from where. It is
  never lettered, and is optional. It stands *before* the texts said in it, not around them: the texts
  after it belong to it, up to the next `<panel>`.
- `<text>` holds its notes, then its words: one balloon's or caption's.
- `<note>` is your comment, on any of the four: shown in Platemaker, never lettered. A reminder of
  your own is a note too: `<note>todo: check the name</note>`.

Anything else (another element, another attribute, words between texts) is left out, and
**Import…** tells you its line.

## The attributes

| Element | Attribute | Written by | Meaning |
|---|---|---|---|
| `script` | `chapter` | Platemaker | The project's name, for the reader |
| `script` | `page-size`, `page-margins`, `page-dpi` | Platemaker, or you | The page the chapter is drawn on, set on the [[Storyboard|Manual-Storyboard]] page: `1600x7680` in pixels without the margins; the margins at the top, right, bottom and left, `300 300 300 300`; its resolution, `300`. Left out while it is the project's first canvas profile |
| `page` | `number` | Platemaker | The page's number in the strip, for the reader |
| `page` | `file` | Platemaker | The page's image, for the reader |
| `page` | `id` | Platemaker | The strip page it is bound to |
| `page` | `cut` | Platemaker | Where the page ends on the [[Storyboard|Manual-Storyboard]] page, once that is cut into pages: below the lowest edge of its panels, in per cent of the strip's width |
| `page` | `template` | Platemaker | The PSD made of the page to draw on, under the workspace's `templates` folder: `Chapter 02/Chapter 02_003.psd` |
| `panel` | `gap`, `left`, `width`, `height` | Platemaker, or you | Its frame on the [[Storyboard|Manual-Storyboard]] page, in per cent of the strip's width (`30%`): its top below what is above it (below zero: beside or over it), its left edge, its size. Left out: 30, 5, 90 and 130 % |
| `panel` | `border` | Platemaker, or you | `no`: no line round its frame |
| `text` | `speaker` | you | Who says it: shown beside the text, never lettered |
| `text` | `kept-out` | you | `yes`: words kept out of the script on purpose (a sign, a sound effect) |
| `text` | `id` | Platemaker | The balloon's words it is bound to, in hex |

## A text's lines

A text's line breaks are where the lettering breaks its lines, so they are kept. The spaces that
indent the file are not:

- Blank lines at either end of a text are dropped; blank lines inside it are kept.
- When every line of a text starts with the same spaces, they are the file's indentation and are
  dropped. This is how Platemaker writes a text of several lines.
- When the lines start differently, every space is kept as written. Write such a text from the start
  of its lines, as the example's last text shows.
- So the same spaces at the start of every line of a text are never kept: they would move no line
  against another.
- Write `<` and `&` as `&lt;` and `&amp;`.

## Writing a new script

- One `<page>` per comic page, one `<text>` per balloon or caption, and, if you like, one `<panel>` per
  panel before its texts.
- Not divided into pages yet? One `<page>` with all its panels and texts.
- Write no `id`, `number`, `file` or `chapter`. Platemaker writes them when a text gets its balloon
  and a page is bound; an invented `id` binds nothing or the wrong thing.
- Pages without attributes are lined up with the strip's pages in order; you bind them in Platemaker.
- Break a text's lines where the lettering should break them.
- `speaker`, `kept-out` and notes are optional.

```xml
<page>
  <panel>Mara at the table, seen from the door. Early morning, low sun.</panel>
  <text speaker="Mara">It is Wednesday, my dude.</text>
  <text speaker="Ben">Or Thursday?</text>
  <panel>Close on the cup.</panel>
</page>
```

A Platemaker older than the panels reads the texts of such a file as ever and says it left something out;
if it saves the file, the panels are gone.

## Asking a language model

Give the model the schema, the format's example and the manuscript, and ask, for instance:

```
Convert the manuscript below into a Platemaker script that is valid against the attached schema
(script.xsd), following the attached example file. One <page> per comic page, one <text> per speech
balloon or caption, with speaker="<name>" when the speaker is known. Keep the text's line breaks.
Write no id, number, file or chapter attributes and no notes. Output only the XML file, in UTF-8.
```

Then import the file into the project's script: **Import…** in the script editor.
