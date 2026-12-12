# T11: Numbered equations stay in the column

**Depends on:** nothing. **Requirement:** R18. **Estimate:** 1–2h. **PR title:** `fix: keep wide numbered equations inside the column`.

## User story

As a researcher, I number an equation with `\tag` and the note does not scroll sideways, however long the equation is.

## Starting point (AS-IS)

- In Reading View, an equation with `\tag` wider than the column makes the whole note scroll sideways: by 519px in a 360px pane, with the stress note. This breaks SPEC §3.3 and principle P4.
- MathJax writes a minimum width on a numbered equation, so the theme's scroll rule has no effect on it.
- Live Preview contains the equation natively.
- No fixture had a numbered equation, so v1.0 testing missed this.

## Scope

- Add a short and a wide numbered equation to `Scientific Stress Test`.
- Scroll a wide numbered equation inside its own block in Reading View, with one scrollbar and a focus ring.

Out of scope: equations without a number, inline math, wider math (T07), equation references (T14), and keeping the number in view while scrolling.

## Acceptance (AC18)

1. The stress note does not scroll sideways in panes of 360 and 1396px, in both rendered views.
2. The wide equation has one scrollbar. Scrolled to the end, its number is fully visible.
3. The keyboard reaches the wide equation, shows a ring and scrolls it. The short one is not an extra Tab stop.
4. A wide numbered equation inside a callout also scrolls by itself.
5. Nothing else in the stress note moves.
6. K1 to K7 pass.

## Evidence and stop

Captures before and after, in both views and modes, with measurements in `validation/results.md`. Stop after the local diff and handoff.
