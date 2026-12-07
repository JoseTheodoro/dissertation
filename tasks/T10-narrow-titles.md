# T10: Chapter titles in narrow panes

**Depends on:** D5. **Requirement:** R17. **Estimate:** 1–3h. **PR title:** `feat: scale chapter titles in narrow panes`.

## User story

As a researcher working beside a PDF or another note, I see a balanced chapter opening in a narrow pane.

## Starting point (AS-IS)

- In a 360px pane, the long-title fixture fills six lines and [outweighs the numeral](../validation/screenshots/t02-paper-narrow-reading.png). That capture uses the system font, so repeat it in Source Sans 3 first. If the title no longer dominates, report it and ask the owner whether to continue.
- The numeral shrinks through a container query on its own callout. A title cannot do the same, because an element cannot query itself. The container would have to be an ancestor.

## Scope

1. **Test the risk first.** Try the container on an ancestor in both views. In Live Preview that element belongs to the editor, so check the cursor, selection, scrolling and wide tables before styling anything.
2. Below the width where the numeral shrinks, set the chapter and appendix H1 between 1.6 and 1.8em. Pick the value from captures.
3. Update SPEC §3.2 and `TYP-H2`.

If the container disturbs the editor, stop and report. Do not use a window media query, because split panes would get the wrong size.

Out of scope: other headings, other note classes and wide panes.

## Acceptance (AC17)

1. In a 360px pane, `Long Title Chapter` has a title of at most 1.8em (30.6px at 17px) below a 51px numeral, in both views.
2. In one window, a narrow split shrinks the title and a wide split does not.
3. The numeral and the title change size at the same pane width, within 20px.
4. In a 1396px pane, the title is still 36px.
5. Text sizes of 12, 17, 24 and 30px cause no overlap.
6. K1 to K7 pass, with K2 repeated in a long note while scrolling.

## Evidence and stop

Captures of narrow, split and wide panes in both views and modes. Record the chosen ancestor and its side effects in `IMPLEMENTATION-LEARNINGS.md`. Stop after the local diff and handoff.
