# Advisories and badges

How the application tells the artist that something is set up in a way that will not do what they meant
— without a modal dialog, and without a warning nobody can clear.

> **Status — specification (T4).** `QStatusBar` exists in `mainwindow.ui` and is currently unused;
> `widgets/badge/` does not exist yet, and the badge painting described below lives inside
> `profilepickerdialog.cpp`.

## An advisory

```cpp
struct Advisory {
    enum class Level { Info, Warning, Error };
    Level   level;
    QString text;          //!< four words, for the badge
    QString detail;        //!< the tooltip: what is wrong, and why
    QString actionText;    //!< optional — what to do about it
    std::function<void()> action;
};
```

**The action travels with the warning.** *“grade not run”* is an annoyance; *“grade not run —
**turn the step on**”* is help. An advisory that cannot say what to do about itself is usually not worth
raising.

## The registry belongs to the application

```cpp
class Advisories : public QObject {   // owned by MainWindow
    void raise(Key, Advisory);        // idempotent per key — re-raising replaces
    void clear(Key);
signals:
    void changed();
};
```

It is **not** part of the tool framework, and the reason is concrete: a tool only notices that the grade
will not run once you are in the strip editor, but the condition it reports is set in the Workflow tab.
Whoever can observe the condition raises it.

Emitters: the workflow map, the strip editor's tools, the render preflight. The status bar subscribes
and knows nothing about any of them. Keys make raising idempotent, so a condition re-evaluated on every
change does not accumulate duplicates.

## Levels

| Level | Tone | Example | Effect on a render |
|---|---|---|---|
| **Error** | red | *3 objects unanchored* | **stops and asks** |
| **Warning** | yellow | *a grade is set but its render step is off* | none |
| **Info** | blue | — | none |
| *neutral* | palette | *blend · muted · Shout* — the reporting badges on object rows | none |

"Stops and asks" is a property of the level rather than a special case, so the render gate is one rule —
*prompt while any Error stands* — rather than a growing list of checks. It asks rather than refuses; see
[[Inputs and anchoring|Development-Anchoring]] for the prompt.

## Conditions, and things that merely happened

This is the distinction that decides what is a badge at all.

- A **condition** is derived from state, so whoever raised it re-evaluates and clears it. *Objects
  unanchored* and *grade not run* are conditions: they disappear when the artist fixes them, and nothing
  has to remember to clear them.
- An **event** has no condition to re-evaluate. *“Conversion dropped 2 tails”* already happened; nothing
  can make it stop being true, so nothing can clear it.

Events are therefore **not badges**. They go to the status bar's temporary message area —
`showMessage(text, 5000)` — while badges live on the right through `addPermanentWidget()`. The lifetime
question answers itself: a message expires, a badge is recomputed.

```
┌──────────────────────────────────────────────────────────────────────────┐
│ Converted 2 texts to bubbles.     (⛔ 3 objects unanchored) (⚠ grade not run) │
└──────────────────────────────────────────────────────────────────────────┘
  temporary, expires                          permanent, recomputed
```

No memory or CPU readout. Qt offers neither portably, and an empty status bar is not a problem needing a
solution.

## `widgets/badge/`

Badge painting exists today inside `profilepickerdialog.cpp` as a delegate. A delegate paints inside an
item view; a status bar needs a widget. The extraction serves both:

```cpp
struct Badge {
    QString text;
    QString detail;                //!< the tooltip
    QColor  fill;                  //!< the only one a caller must supply
    QColor  fill2;                 //!< invalid → flat; valid → a vertical gradient
    QColor  border;                //!< invalid → fill.darker(150)
    QColor  textColour;            //!< invalid → black or white, by the fill's luminance
};

void     paintBadge(QPainter&, QRect, const Badge&);   // used by the item delegate
QWidget* makeBadge(const Badge&);                      // used by the status bar
```

**Four colours, three of them optional**, each defaulting from the fill — which is what keeps every
existing call site compiling and looking identical, since today's badge is exactly `{ text, colour }`
and today's painter already derives the border as `colour.darker(150)`. Setters and getters for each,
so a caller can override one without restating the rest.

It also fixes a bug on the way. The current painter writes the chip's label in a literal
`QColor(0x11,0x11,0x11)`, commented *“dark text on the light chip”* — a hardcoded colour in an
application that has none anywhere else, correct only for as long as every chip stays light. A red error
badge would print unreadable dark on dark. Choosing black or white from the fill's luminance is one line
and removes the assumption.

The four semantic tones are defined in **exactly one place**, derived against `QPalette::Base` so they
read in both light and dark themes. Nothing else in the codebase names a badge colour.

### Tooltips

Per-badge tooltips are the part that does not exist today, and the reason is worth recording: a
delegate-painted badge is not a widget, so `setToolTip()` has nothing to attach to. An item view has to
answer `QEvent::ToolTip` itself and work out which badge is under the cursor. That belongs in the shared
code once, not in each view that grows badges.

A badge's `text` is four words; its `detail` is the sentence explaining what is misconfigured and what
to do. Neither is optional for an Error.

## Tool availability

```cpp
Tool::availability() → Available | Unavailable(reason)
```

Greys a tool and explains itself in a tooltip. It is one line in the base class and is declared, but has
**no implementation on day one**: its obvious candidate — greying the grade tool when its render step is
off — turns out to be unnecessary, because the preview is ungraded too and therefore nothing lies. A
badge says it better than a disabled control, and greying would also remove the convenience that
touching the grade turns its step on.

The first tool that genuinely cannot run will bring its own reason.

---

**See also:** [[Strip editor|Development-Strip-Editor]] · [[Inputs and anchoring|Development-Anchoring]] · [[Architecture|Development-Architecture]]
