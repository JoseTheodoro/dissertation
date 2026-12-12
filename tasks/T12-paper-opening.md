# T12: Paper opening

**Status:** draft, waiting for D6 and D7. **Requirement:** R19. **Estimate:** 2–3h. **PR title:** `feat: add an article opening to paper notes`.

## User story

As a researcher, I start a paper with its title, authors and abstract, and it looks like an article from the first screen.

## Starting point (AS-IS)

- `dissertation-paper` only makes the title smaller and centered. Its fixture has one sentence.
- `> [!abstract]` is a built-in callout, so it shows a teal box and an icon. `> [!authors]` is unknown to Obsidian and shows a blue box.
- The title is 30px and a section heading 25px, so they look almost equal.

## Scope

- **D6:** inside paper notes only, show `authors` (names in the title, affiliation in the body) centered, and `abstract` slightly indented. Neither has a box or icon.
- **D7:** inside paper notes only, reduce H2 to about 1.25 and H3 to about 1.08. Pick the values from captures.
- Extend the `Paper` fixture and `Templates/Paper.md`: authors, abstract, contributions, one theorem with proof, an empty results table and limitations. Placeholders only.
- Update SPEC §4.2 and §5.1, the README and `MANUSCRIPT-CONVENTIONS.md`.

A prototype of both worked in both views and modes on 2026-12-12. It was not kept in the repository.

Out of scope: two columns, conference styles, and these callouts outside paper notes.

## Acceptance (AC19)

1. In both views and modes, authors and abstract have no box or icon, and all text meets §3.1 contrast.
2. Title, H2, H3 and body are clearly different sizes in a 1396px and a 360px pane.
3. Outside paper notes, `abstract` looks as it does today.
4. In Default, every name and the abstract are readable.
5. K1 to K7 pass.

## Evidence and stop

Captures in both views and modes, with sizes in `validation/results.md`. Stop after the local diff and handoff.
