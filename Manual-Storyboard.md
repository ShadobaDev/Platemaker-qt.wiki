# Storyboard

The **Storyboard** page lays a chapter out before it is drawn: each panel of the [[script|Manual-Script]] is a
frame on a strip, one under another, with the script on its right and, on its left, the settings and the list of pages. It is optional: a chapter that starts from
drawn pages never needs one.

Open it from the switch at the top right (**Storyboard**), or from the **Storyboard** card on the Workflow map.

## The strip and the script

The two sides are one thing. Every panel of the script has its frame, in the script's order, and there is no
frame without a panel. Pick a panel on one side and it is picked on the other; double-click a frame to
describe it. **Add panel** adds one after the picked one, to the script and the strip at once.

A frame shows its number, what the panel shows, and its words as balloons, about as large as the
Balloon tool letters them on a strip published 800 px wide. They are only there to show how much room the
words need: a balloon that reaches out of its frame is a frame too small for it.

## Placing a frame

| To | Do |
|---|---|
| Move it | drag it, or pick it and press the arrows (10 px) |
| Resize it | drag an edge or a corner |
| Move or resize it alone | hold **Alt**: what is below stays where it is |
| Take a drag back | **Esc** before letting go; afterwards **Edit → Undo** |
| Give it exact measures | **Panel** on the left, once a frame is picked |

- **What is below follows.** A frame has no place of its own down the strip, only its *gap* to what is
  above it. Make one taller, or add one between two others, and the rest moves down by itself.
- **Side by side:** give the second a gap below zero (as tall as the first), or drag it up beside it.
- **Sticking:** a frame dragged near a side or the middle of the strip stands exactly there.
- **Border** off: no line is drawn round the panel. It still ends at its frame, shown dashed.

The boxes count in pixels of your drawing: the width set in **Page to draw on**. A new panel is as large as three to a page of
1600 × 7680.

The wheel scrolls, **Ctrl** + wheel zooms, the middle button drags the view, and **Fit** makes the strip as
wide as the view.

## The page to draw on

**Page to draw on**, on the left, is the canvas you will draw the chapter's pages on: its size without the margins, its margins and its
resolution. **Like** takes them from a [[canvas profile|Manual-Canvas-Profiles]]. Until you change something it
is the project's first canvas profile, or 1600 × 7680 px with margins of 300 px at 300 dpi when the project has none.
It is kept with the chapter, so each may have its own.

## Cutting it into pages

**Cut into pages**, over the list of pages, splits the storyboard into the pages you will draw on. What would come out is said
under the button before you press it, and follows every setting:

| Setting | Meaning |
|---|---|
| **Page to draw on → Height** | The height to aim at |
| **Cutting → Gaps may change by** | How much a page's gaps may shrink or grow together, so that it comes out at a size you already have. `0 %` leaves every gap as you made it |
| **Cutting → Longest side**, **Largest canvas** | What your drawing program can open, margins included. Procreate's limit depends on the iPad. These, like the gaps, are remembered for all your chapters |

- **A page ends between two panels, never through one.** Panels that touch, overlap or stand side by side stay on
  one page.
- **Sizes you have come first:** the heights of the canvas profiles with the width and the margins you set. A new size is
  used only where it brings pages clearly nearer to the height you asked for.
- **A panel too tall for the limits** is named, and nothing can be cut until you make it shorter.
- **The last page** may end in empty room.

Each page of the script then holds the panels of one page to draw. Pages of the script that already stand for a page of
the strip are drawn: they keep their panels and their height, and only what is around them is cut again. So do pages that have
a PSD to draw on (below); **Remove cuts** first, and they are cut anew too.

A dashed line shows where each page ends, with the page's height and the canvas profile of that size, *new size* when there is
none, or *too tall* past the limits. Drag it to move the cut: it stays between its two panels, and sticks to the sizes you have.
A panel made taller afterwards makes its own page taller; the other pages stay as they are. **Cut again** brings
the pages back to their sizes; **Remove cuts** takes the lines away.

The list on the left has a row for each page. Click one to go to that page on the strip.

## The PSD files to draw on

**Make PSD files**, under the list, makes a file for each ticked page, to open in Procreate or any program that reads PSDs:

| Layer, from the top | What is on it |
|---|---|
| *Layer* | Nothing, to draw on. Only when the canvas profile asks for it (**Empty layer** in [[Templates|Manual-Templates]]) |
| *Guide* | The page's panels with their numbers, what they show and their words, in blue. Hide it when you are done |
| *Template* | The background and the margins, as in the profile's own template |

They are kept beside the workspace, in `templates/<project's name>/`, numbered as the pages are: `Chapter 02_001.psd`. **Open
folder** goes there. A page's file keeps its name: a page put in later between 003 and 004 is `Chapter 02_003b.psd`.

- **Canvas profiles.** A page of a size you have no profile for gets one, like the project's first but for its size, and
  the drawn page is then recognised by it when you add it.
- **How each file stands** is said in the list: *not made*, *up to date*, *outdated* with what has changed since (a panel, the
  canvas), *file missing*, or *drawn* once the page is in the strip. Those that need making are ticked for you.
- **A file changed in another program is never written over.** The new one goes beside it, as `Chapter 02_003 (2).psd`, and Platemaker tells you.
- **Undo** in the chapter takes back what its script says of the files. The files stay, and so do the new canvas profiles: they are
  the workspace's, and are undone or deleted there.
- They are left out of an exported [[package|Manual-Packages]], as they can be made again from the script.

## Adding the pages you drew

Export them at the size of their canvas, margins included, and add them on the **Pages** page as any others. Which page is which is yours to
say, on the [[Script|Manual-Script]] page. Platemaker only compares: a page of a size that no page of the
storyboard has, or more pages than it has, brings up the *Pages unlike the storyboard* notice at the bottom of the window.

## Where it is kept

In the script's own file, with each panel (see [[The script file format|Manual-Script-Format]]): the storyboard is saved,
undone, exported and packed with the script. A panel whose frame you never touched has the default one, and
nothing is written for it.

---

**See also:** [[Script|Manual-Script]] · [[Projects|Manual-Projects]] · [[Canvas profiles|Manual-Canvas-Profiles]]
