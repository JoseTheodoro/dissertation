# T07: Long math in the reading flow

**Depends on:** T05, D1 and D2, plus T06 if D1 changes the width. **Requirement:** R14. **Estimate:** 3–5h. **PR title:** `feat: add opt-in wide layout for display math`.

## User story

As a researcher, I write and check a long inference rule without switching views or losing my place in the argument.

## Starting point (AS-IS)

- Long display math scrolls inside its own block in both views.
- `dissertation-wide` widens the whole note, prose included.
- A T03 prototype made only the math wider. It fit, but Live Preview then scrolled sideways by 151px. Nobody found the cause, and the prototype code was not kept.
- The stress note has no long inference rule, which is the case UX-001 describes.

## Scope

If D2 is "no", close this task without code. Otherwise:

1. **Add the missing fixture:** a synthetic inference rule about 900px wide, once in plain text flow and once inside a `definition` callout. Measure both before writing any CSS.
2. **Find the cause of the 151px scroll.** Limit this to one hour. If it stays unexplained, stop and report.
3. **Build the opt-in.** Proposed class: `dissertation-wide-math`. It lets top-level display math use the pane width, while prose keeps its column.

Constraints:

- Without the class, nothing changes.
- Both rendered views must work. A Reading View version alone would encourage the mode switching this task wants to reduce.
- Do not hide overflow on the note to mask the scroll.
- Change editor lines only through padding, border and alignment, never margins.

Out of scope: math inside callouts, inline math, tables, code, MathJax settings and line breaking. If T05 shows that most long rules sit inside callouts, report it before step 3, because this design would not help.

## Acceptance (AC14)

1. With the class, in a 1396px pane with both sidebars collapsed, the top-level rule is fully visible in both views. The note does not scroll sideways.
2. The paragraphs around it keep the approved prose width.
3. In a 360px pane and a two-way split, math that does not fit scrolls inside its own block and shows a focus ring.
4. In Live Preview, click the equation, edit it, undo, and move through it with the arrow keys.
5. Without the class, the same note matches the version before this task.
6. K1 to K7 pass.
7. The owner writes one real section with the class and says whether switching decreased.

## Evidence and stop

Widths and sideways scroll before and after, captures in both views and modes, and the cause of the 151px scroll in `IMPLEMENTATION-LEARNINGS.md`. A negative result also answers `SCI-H1` and `APP-H2`, so record it. Stop after the local diff and handoff.
