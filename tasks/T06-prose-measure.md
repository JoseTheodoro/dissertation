# T06: Prose line length

**Depends on:** T05 and D1. **Requirement:** R13. **Estimate:** 1h. **PR title:** `feat: set manuscript line length from writing evidence`.

## User story

As a researcher, I read and write for hours in a column whose width I chose from experience.

## Starting point (AS-IS)

`--file-line-width: 72ch` in `theme.css`, line 122. In Source Sans 3 at 17px, that is 608px and about 82 characters per line.

## Scope

If D1 keeps `72ch`, close this task without code. Otherwise:

- Change that value, and the matching `72ch` in SPEC §3.3.
- **Lower the numeral threshold** (`@container (max-width: 33em)`, line 201). It is 561px at 17px text, wider than a 64ch column (541px), so the numeral would shrink to 51px in every pane. `31em` worked in the T05 snippet. The switch then happens near a 560px pane instead of 600px, so update the comment too.
- Leave `.cm-line` (lines 160–164) and `dissertation-wide` as they are.
- The new width applies to ordinary notes too, as `72ch` does today.
- Update the line length section of `design-system/TYPOGRAPHY.md`.

Out of scope: font size, leading and math width.

## Acceptance (AC13)

1. Open `Scientific Stress Test` in a 1396px pane. The column has the same approved width in Reading View and Live Preview.
2. In Live Preview, code blocks are as wide as prose.
3. Count the characters in at least ten full lines, in English and Portuguese. Record the range and the average.
4. The numeral is 72px in a 1396px pane and 51px in a 360px pane, in both views.
5. `Wide Chapter` still fills the pane. Turning **Readable line length** off still removes the limit.
6. Record which fixture equations now scroll. T07 needs this.
7. K1 to K7 pass.

## Evidence and stop

Captures before and after, in both views and modes, plus measurements in `validation/results.md`. Stop after the local diff and handoff.
