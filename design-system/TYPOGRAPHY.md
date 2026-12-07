# Typography

Statuses are defined in [PRINCIPLES](PRINCIPLES.md).

> **Source Sans 3 was first rendered on 2026-12-06**, as the variable font, version 3.052. Captures named `source-sans` show it. All older captures show the system font.

## Typefaces

| Role | Typeface | Fallback | Status |
|---|---|---|---|
| Manuscript | Source Sans 3 | Source Sans Pro, then system sans | AS-IS, and so is the fallback |
| Interface | Inter | System sans | AS-IS |
| Code | JetBrains Mono | System monospace | AS-IS |
| Math | The math engine's own | None | AS-IS |

- **Inter comes with Obsidian.** No installed copy was found on the test Mac, and the app ships the font. A native app would have to bundle it or choose another interface font.
- **Math is never forced into the sans serif.** Approved in SPEC §3.2.
- **Unicode math typed in prose uses the text font.** `ℝ` looks smaller than its neighbors, in the fallback font and in Source Sans 3 alike.

## Scale

Sizes are relative to the manuscript text, so everything grows together. Text size was tested from 12 to 30px.

| Role | Ratio | At 17px | Weight | Line height |
|---|---|---|---|---|
| Chapter numeral | 4.24 | 72px | 300 | 1 |
| Numeral, narrow | 3 | 51px | 300 | 1 |
| H1 | 2.12 | 36px | 600 | 1.15 |
| H2 | 1.47 | 25px | 600 | 1.3 |
| H3 | 1.18 | 20px | 600 | 1.3 |
| H4 | 1 | 17px | 600 | 1.3 |
| H5, H6 | 0.94 | 16px | 600 | 1.3 |
| Body | 1 | 17px | 400 | 1.65 |
| Code | 0.88 | 15px | 400 | 1.5 |
| Caption, footnote | 0.82 | 14px | 400 | Not specified |

- **AS-IS:** the ratios and line heights are in use. The numeral, H1, body leading and captions were measured.
- **TO-BE:** 17px as the real default. In Obsidian it is only a recommended setting, because the app controls the size.
- **AS-IS:** the numeral is a true Light (300) in Source Sans 3. Obsidian rendered 300 as ExtraLight (200) until the theme set the font's weight axis directly. A native app should check the rendered weight too.

## Text setting

Approved in SPEC §3.2 and followed by the theme:

- Text is aligned left, never justified on screen.
- Authored headings are never forced into capitals.
- Paragraphs are separated by space, not by a first-line indent.
- Bold and italic stay available to the author.

## Line length

- **Approved:** `72ch`, as a typographic target and not a character count. `ch` is the width of the digit zero.
- **AS-IS:** in Source Sans 3 the column is 608px wide. Eleven full lines, in English and Portuguese, hold 77 to 88 characters, 82 on average.
- **AS-IS:** with the system font it is 771px wide, and three full lines hold 93 to 103 characters.
- **AS-IS:** the author can turn the limit off, or opt out for one note.
- **Rule learned:** measure the column once, in the manuscript font. When each line measured its own `ch`, code blocks came out narrower than prose.

**TYP-H1 (HYPOTHESIS):** 72ch is slightly too wide for long reading. A common guideline is 45 to 75 characters, and 72ch gives 82. In Source Sans 3, 60ch would give about 68 and 64ch about 73, scaled from the 72ch measurement. A narrower column also makes equations scroll sooner. *Test:* write and read at 72ch and at 64ch, as [T05](../tasks/T05-writing-baseline.md) describes.

## Chapter opening

The signature of the system: a modern ClassicThesis.

```text
                                        02     light, gray, flush right

Theoretical Foundations                        semibold, flush left
──────────────────────────────────────────     thin rule, full column

Body text begins here.
```

**AS-IS**

- The numeral sits above the title, inside the text column. It never floats over content.
- It is text typed by the author. `1`, `02`, `100`, `IV` and `A` all work.
- Without a numeral, no space is reserved.
- The title is the real heading, and the numeral stays out of the outline.
- Below about 600px of pane width, the numeral shrinks to 51px. It follows the pane, not the window.

**AS-IS (host):** the gap between numeral and title is 14px when reading and 28px when writing. The larger one comes from a visible blank source line. A new app needs one value.

**TYP-H2 (TO-BE, approved 2026-12-06 as D5, T10, if the editor is not disturbed):** the title should also shrink in narrow panes. At 360px a long title fills six lines and [outweighs the numeral](../validation/screenshots/t02-paper-narrow-reading.png). *Test:* try an H1 ratio between 1.6 and 1.8 at 360px.

**TYP-H3 (HYPOTHESIS):** weight 300 keeps the numeral quiet and readable in Source Sans 3. *Test:* compare 200, 300 and 400 in both modes.

## Other openings

| Kind | Title | Status |
|---|---|---|
| Part | 2.8, extra space | AS-IS |
| Paper | 1.76, centered | AS-IS |
| Abstract | 1.47 | AS-IS |
| Cover | 2.12, centered, extra space | AS-IS |
| Appendix | Same as chapter | AS-IS |

The behavior is approved in SPEC §4.2. The exact ratios were chosen during implementation.

**TYP-H4 (TO-BE, approved 2026-12-06 as D4, T09):** paper and bibliography titles need more space below when reading. The gap is 14px in a paper and 9px in a bibliography, against 28px in a chapter. *Test:* compare with 28px.
