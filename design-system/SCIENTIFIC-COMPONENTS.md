# Scientific components

Statuses are defined in [PRINCIPLES](PRINCIPLES.md). The source syntax is in [MANUSCRIPT-CONVENTIONS](MANUSCRIPT-CONVENTIONS.md).

## Rules for every component

1. The author writes the label and the number.
2. The written label carries the meaning. Rules and surfaces only support it.
3. Wide content wraps or scrolls in its own area.
4. Anything that scrolls can be reached by keyboard and shows a focus ring.
5. The component stays readable as plain text.

## Text blocks

**AS-IS:** all the types below are readable in both views and both modes.

| Family | Types | Look |
|---|---|---|
| Formal statement | definition, axiom, theorem, lemma, proposition, corollary, conjecture | Light side rule, semibold label |
| Research statement | hypothesis, research question, limitation, contribution | Darker side rule, semibold label |
| Argument | proof | Plain text, semibold label |
| Illustration | example, remark, algorithm | Soft surface, semibold label |
| Caption | caption | Small, muted, no box |
| Paper opening | authors, abstract | In papers only: centered names, muted affiliation, slightly indented abstract |

- Body text is upright. Italics are the author's choice.
- Labels sit on their own line above the text, closer to it than one paragraph to the next.
- Blocks can be collapsed. A collapsed block keeps its label and its control.
- General notes and warnings keep their own color and icon.

**SCI-H2 (HYPOTHESIS):** readers can tell formal and research statements apart by the side rule. The light rule has a contrast of only 1.36 in Paper and 1.50 in Graphite. *Test:* hide the labels and ask three readers to sort the blocks.

**SCI-H3 (AS-IS, since T13):** the end-of-proof mark sits at the right end of the last line. The author types `$\square$` after the last word, or `\tag*{$\square$}` in a last equation. On a line of its own it also goes right, but takes an extra line. See the [comparison](../validation/screenshots/t13-paper-reading-before-after.png).

## Mathematics

| Behavior | Status |
|---|---|
| Inline and display math use the math engine's own font | AS-IS |
| Display math is centered | AS-IS |
| Long display math scrolls in its own block | AS-IS; with an equation number, since T11 |
| Long inline math wraps at operators | AS-IS (host) |
| Wide inline math (`\dfrac`, roots, large brackets) scrolls the whole note | AS-IS (host); breaks principle P4 |
| Equation numbers are typed with `\tag` and sit at the right. In a wide equation, the number shows only after scrolling | AS-IS (host) |

### UX-001: long equations interrupt reading

The owner noticed this while writing inference rules: long equations break the flow and force switching between writing and reading. [UX-LEARNINGS](../UX-LEARNINGS.md) has the original note.

| Part | Status |
|---|---|
| Long equations stay inside their own block | AS-IS since T03 |
| The future editor supports separate layout limits for prose and scientific components | TO-BE for the app (UX-001) |
| Math is wider than prose by default | HYPOTHESIS `SCI-H1` |

**SCI-H1 (HYPOTHESIS):** letting math exceed the prose column reduces mode switching. A prototype fit the test equation in a 1227px block. In the writing view, the note then scrolled sideways by 151px, for a reason nobody investigated. The prototype used the system font. In Source Sans 3 the column is 163px narrower, so equations scroll sooner. Extra width cannot help when the pane is no wider than the column. *Test:* write a real section with inference rules using three strategies (scroll, wider block, line breaking) and count the mode switches.

**Gap in the evidence:** UX-001 is about long inference rules, but the only rule in the stress note is short and never overflows. The long fixture is a polynomial. A rule is one large fraction, so breaking it at operators may not be possible. T07 adds a wide rule before testing any layout.

## Tables

| Behavior | Status |
|---|---|
| Three horizontal rules: top, below the header, bottom | AS-IS when reading |
| No vertical rules or stripes | AS-IS when reading |
| Full grid while editing | AS-IS (host), kept on purpose |
| Semibold header and authored alignment | AS-IS |
| Digits of equal width | AS-IS |
| Wide tables scroll in their own area | AS-IS |

The grid was kept because native cell editing, row and column dragging, and undo all work with it. Whether a grid is the best editing cue is untested.

**SCI-H4 (HYPOTHESIS):** outer rules slightly heavier than the header rule, as in booktabs, would frame tables better. All three are 1px today. *Test:* compare on Retina and standard displays.

## Figures and captions

| Behavior | Status |
|---|---|
| Figures keep their proportions and shrink to fit | AS-IS |
| Captions are typed, separate from the alternative text | AS-IS |
| Captions come after the figure or table | AS-IS |
| Figures and captions align left | AS-IS |
| Authored colors are preserved | AS-IS |

**SCI-H5 (AS-IS when reading, since T09):** a caption sits closer to its own object than to what follows. At 17px, the gap is 17px below a table and 14px below a figure, with at least 34px after the caption. A wide table also has its scrollbar in between. In Live Preview both gaps are still equal, because blank source lines set them. See the [comparison](../validation/screenshots/t09-paper-reading-before-after.png).

**SCI-H6 (HYPOTHESIS):** figures with a white background are too bright in Graphite. Any fix must leave authored colors intact. *Test:* compare the original, a softer frame and an author-supplied dark version.

## Code and algorithms

| Behavior | Status |
|---|---|
| Soft surface, monospace, line height 1.5 | AS-IS |
| Neutral syntax: semibold keywords, muted strings and comments | AS-IS |
| Long lines wrap | AS-IS (host) |
| Copying a block keeps all its lines | AS-IS |
| An algorithm is a labeled block that contains code | AS-IS |
| No generated line numbers | AS-IS |

Contrast was measured. Whether neutral syntax helps or hurts when reading code has not been tested.

## Notes and references

| Behavior | Status |
|---|---|
| Footnotes link both ways and use small type | AS-IS |
| Links are underlined; links to missing notes are dashed | AS-IS |
| Links to theorems, equations, tables, figures and sources show them on hover | AS-IS (host) |
| Quotations have a thin side rule and upright text | AS-IS |
| Bibliography entries have a hanging indent | AS-IS when reading |
| Diagrams render from text | AS-IS (host) |
