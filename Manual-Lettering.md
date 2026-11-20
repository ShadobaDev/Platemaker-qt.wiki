# Lettering

How the **Text** panel of the strip editor spaces the letters of a balloon or a piece of text.
The panel shows the lettering of whatever is selected; with several objects selected, a row whose
values differ shows *Mixed*, and changing it sets the new value on all of them.

## Line spacing

The distance from one line to the next, as a percentage of the font's own (**100 %**). It only
changes the gaps *between* lines: at 130 % each gap grows, the lettering grows by those gaps, and
centred text opens up and down from its middle. Nothing is added above the first line or under the
last, so a single line does not move. The range is 25 % to 400 %.

Line spacing belongs to the whole text: letters you select in the text box cannot have their own.

## Letter spacing

Room added between letters (tracking), in thousandths of the font size (**‰**): **0** is the font's
own spacing, **100** adds a tenth of the size after every letter, a negative value pulls the letters
together. The range is −500 ‰ to 1000 ‰.

The room goes only between letters, never after the last letter of a line, so centred text stays
centred and **Fit to text** fits the letters, not empty space.

Select letters in the text box to give just them their own spacing. Because it is measured in the
font size, the same value opens bigger letters more: 100 ‰ on 60 px letters is 6 px, on 120 px
letters 12 px.

## Kerning

A font can come with *kerning pairs*: corrections to the distance between particular pairs of
letters that look too far apart otherwise. In **AV**, **WA**, **To** or **LT** the second letter
tucks under the first. **Kerning** (on by default) uses those corrections; off, every letter takes
its plain width, as if no pair had one.

Turn it off for a font whose pairs look wrong, or when you want even, mechanical spacing.

**Some fonts show no difference.** Kerning only moves pairs the font itself lists. Many comic and
hand-lettering fonts, and every monospaced font, list none, so the switch changes nothing there.
That is the font, not Platemaker. To check a font, type **AVATAR** or **WAVY**: if the pairs do not
move when you switch, the font has no kerning.

Kerning belongs to the whole text; letters in another font, set in the text box, follow the same
setting.

---

**See also:** [[Manual overview|Manual]] · [[Workspaces|Manual-Workspaces]] (workspace fonts)
