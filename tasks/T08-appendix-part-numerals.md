# T08: Numerals for appendices and parts

**Depends on:** D3. **Requirement:** R15. **Estimate:** 1–3h. **PR title:** `feat: support large numerals in appendices and parts`.

## User story

As a researcher, I open Appendix A or Part I with the same large numeral as a chapter, using only the class that describes the note.

## Starting point (AS-IS)

- The numeral rules (`theme.css`, lines 173–205) apply only inside `.dissertation-chapter`.
- `Appendix A` therefore uses two classes. `Part I` types its number in the title.
- Part titles have 4rem of padding above them (lines 230–238). With a numeral on top, that padding would separate the two.

## Scope

- Extend the numeral to `dissertation-appendix` and `dissertation-part`. The source stays `> [!chapter-number] A`.
- Keep the numeral optional. A part without one looks as it does today.
- Remove the extra class from `Appendix A`, and add a part fixture with the numeral `I` under `Layout Fixtures`. Leave `Part I` as the case without a numeral.
- Update SPEC §4.1 and §5.1, the README class table and `MANUSCRIPT-CONVENTIONS.md`.

If the part spacing cannot be solved in both views, deliver appendices only and report it.

Out of scope: generated numbers, new callout names and numerals for other classes.

## Acceptance (AC15)

1. With only its own class, each fixture shows a light, right-aligned numeral: 72px in a wide pane and 51px in a 360px pane, in both views.
2. A note with both the chapter and appendix classes looks the same as before this task.
3. An appendix without a numeral reserves no space. `Part I` looks the same as before this task.
4. The gap between numeral and title in a part matches a chapter in the same view.
5. The Outline lists the title and not the numeral. Clicking the numeral opens its source.
6. K1 to K7 pass.

## Evidence and stop

Captures of the fixtures in both views and modes, gaps and sizes in `validation/results.md`. Stop after the local diff and handoff.
