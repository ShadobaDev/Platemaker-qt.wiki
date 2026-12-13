# The script file format

How to write a chapter's script for Platemaker by hand, or have a language model write it, so that
**Import…** reads it without a question. What Platemaker does with the file is in [[Script|Manual-Script]].

The format's example, [`docs/script-format.pmscript.txt`](https://github.com/ShadobaDev/Platemaker-qt/blob/main/docs/script-format.pmscript.txt),
is a script that describes itself: each of its comments says what the lines around it are. It is read
by Platemaker's tests, so it is always a file Platemaker reads without a problem. Copy it and fill it in,
or give it to a language model as the pattern to follow.

## The file

- **Text:** UTF-8, with or without a byte order mark. UTF-16 and UTF-32 are read too when they start
  with their byte order mark (Notepad's *Unicode*). Any script: Chinese, Arabic, emoji.
- **Line endings:** any. LF, CRLF, a lone CR, or a mix, read alike.
- **Name:** any. `.txt` is fine; Platemaker's own files end in `.pmscript.txt`.

## The lines

A line's meaning depends on where it stands:

```
page separator   #####                  five or more #, nothing else but spaces after them
text separator   +---+                  +, three or more -, +, nothing else but spaces after them
details          # key: value           the chapter's: the file's first lines
                 ## key: value          a page's: right after its separator
                 + key: value           a text's: right after its separator
blank line                              ends the details; what follows is the text
text             anything else          its line breaks kept
```

- The details of a separator are the lines right after it, up to the first blank line. A detail is
  `key: value`, a comment `[[like this]]`, or any other line, which is kept as written.
- A key is ASCII letters, digits, `-` and `_`, starting with a letter; any case. The value is any
  text.
- A comment of several lines opens with the block's prefix and `[[` alone on a line (`## [[`) and
  closes with the prefix and `]]` alone (`## ]]`). The lines between may be anything but a separator.
- Text before the first page separator belongs to a first page; a page's first text needs no text
  separator.
- After the blank line, a line starting with `#` or `+` is text. Only a line that is a separator
  needs `%t:` before it to be text: `%t:#####` is the text `#####`.
- A separator with text right above and right below it is reported when the file is imported, in case
  it was meant as text. Put a blank line before each separator.
- Blank lines at either end of a text are dropped; blank lines inside it are kept.

## The keys

| Where | Key | Written by | Meaning |
|---|---|---|---|
| chapter | `chapter` | Platemaker | The project's name, for the reader |
| page | `page` | Platemaker | The page's number in the strip, for the reader |
| page | `file` | Platemaker | The page's image, for the reader |
| page | `page-id` | Platemaker | The strip page it is bound to |
| text | `id` | Platemaker | The balloon's words it is bound to, in hex |
| text | `speaker` | you | Who says it: shown beside the text, never lettered |
| text | `script` | you | `no`: words kept out of the script on purpose (a sign, a sound effect) |
| any | anything else | you | Kept where it is: your own notes (`+ todo: check the name`) |

## Writing a new script

- Write the separators: one page separator per page, one text separator per balloon's text, a blank
  line before each. A file without them is plain text, and **Import…** asks how to divide it.
- Write no `id`, `page-id`, `page` or `file`. Platemaker writes them when a text gets its balloon and
  a page is bound; an invented one binds nothing or the wrong thing.
- Pages without details are lined up with the strip's pages in order; you bind them in Platemaker.
- Break a text's lines where the lettering should break them.
- `speaker` and your own keys are optional.

## Asking a language model

Give the model the format's example file and the manuscript, and ask, for instance:

```
Convert the manuscript below into a Platemaker script, following the attached example file exactly.
One page separator (####################################) per comic page, one text separator
(+----------------------------------+) per speech balloon or caption, a blank line before each.
After a text separator write "+ speaker: <name>" when the speaker is known, then a blank line, then
the text with its line breaks. Write no comments and no id, page-id, page or file keys.
Output only the file, as plain UTF-8 text.
```

Then import the file into the project's script: **Import…** in the script editor.
