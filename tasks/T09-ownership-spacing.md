# T09: Spacing that shows what belongs together

**Depends on:** D4. **Requirement:** R16. **Estimate:** 1–2h. **PR title:** `feat: tie captions and titles to their content`.

## User story

As a reader, I see at a glance which table a caption describes and where a paper or bibliography begins.

## Starting point (AS-IS)

- In Reading View, the caption of Table 99.1 is about as far from its own table as from the next one. See the [capture](../validation/screenshots/t03-source-sans-paper-reading.png).
- The space below the title is 14px in a paper and 9px in a bibliography, against 28px in a chapter.
- `pipeline.svg` has about 47px of its own white space above and below the drawing. Measure from the image edge, not from the boxes.

## Scope

- In Reading View, bring captions closer to the table, figure or diagram above them.
- In Reading View, set 28px (1.65rem) below paper and bibliography titles.
- Live Preview shows blank source lines, so it cannot match. It must not get worse.

Out of scope: caption size, color or position, centering, and the table rules.

## Acceptance (AC16)

1. In `Scientific Stress Test`, Reading View, the gap above each caption is at most half the gap below it. Record the pixels for the table and the figure.
2. Captions do not touch or overlap the horizontal scrollbar of a wide table. Test with a temporary caption below the wide table.
3. `Paper` and `References` have 28px below the title at a 17px text size.
4. Chapter, appendix, part, cover and abstract titles have the same spacing as before this task.
5. Live Preview gaps are equal to or smaller than before for captions, and unchanged for titles.
6. K1 to K7 pass.

## Evidence and stop

Captures before and after, with measurements in `validation/results.md`. Update `SCI-H5` and `TYP-H4`. Stop after the local diff and handoff.
