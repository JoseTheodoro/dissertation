# T05: Writing baseline

**Run by:** the owner. **Depends on:** nothing. **Requirement:** R12. **Code changes:** none.

## User story

As a researcher, I write my dissertation in the v1.0 theme and find out what really interrupts me, so that v1.1 fixes only that.

## Before you start

- Back up your vault, then do steps 1 to 4 of **Real vault** in the [manual checklist](../validation/manual-checklist.md).
- **Turn off plugins that restyle notes.** Theme School with **Live on** replaces the theme's width, fonts, text size and several colors, and it also overrides the snippet below. Disable it and reopen Obsidian. Sessions logged with it on do not count.
- Set **Font size** to 17.
- **This repository is public.** Keep the log in your own vault. Bring only conclusions here, with no manuscript text.

## Log

Write as usual for at least five sessions. After each one, add a row:

| Session | Width | Pane | Formal notation? | Switches to Reading View | Cause of each | Other friction |
|---|---|---|---|---|---|---|
| 1 | 72ch | full / split | yes / no | 0 | | |

For each long equation that bothers you, note its kind (inference rule, sum, other), whether it is inside a callout, and whether `dissertation-wide` solves it.

Zero switches is a useful result. Do not look for problems.

## Compare line lengths

Use 72ch for at least two sessions and 64ch for at least two. Include some long reading in each. No theme change is needed. Create `.obsidian/snippets/measure.css` in your vault and turn it on in **Settings → Appearance → CSS snippets**:

```css
body {
  --file-line-width: 64ch;
}

/* Keeps the chapter numeral at full size in the narrower column. */
@container (min-width: 31em) and (max-width: 33em) {
  .dissertation-chapter .callout[data-callout="chapter-number"] > .callout-title {
    --callout-title-size: 4.24em;
  }
}
```

Turn it off to return to 72ch. Tested in a disposable vault: the column goes from 608 to 541px in both views, and the numeral stays at 72px in a wide pane.

## Decide

- **D1:** which width do you prefer after using both?
- **D2:** proposed threshold, to be changed only before you start: UX-001 is frequent if math caused a switch in at least half of the sessions with formal notation. If it is rare, or if `dissertation-wide` is enough, answer "no" and close T07.

## Acceptance (AC12)

- [ ] The real-vault result is in `validation/results.md`: app version, macOS version, and any plugin or snippet conflict.
- [ ] Five sessions are logged, with at least two at each width.
- [ ] New observations are in `UX-LEARNINGS.md`, in the UX-001 format.
- [ ] D1 and D2 are recorded in SPEC §10.4.

## Stop

If the theme gets in the way of writing, switch to Default, keep writing and record what happened. The text matters more than the test.
