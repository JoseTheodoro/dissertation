# T13: Theorem and proof rhythm

**Status:** draft, waiting for D8 and D9. **Requirement:** R20. **Estimate:** 1–3h. **PR title:** `feat: tighten formal blocks and align the proof mark`.

## User story

As a mathematician, I see each label with its statement, and I find where a proof ends by looking at the right edge.

## Starting point (AS-IS)

- A label is as far from its own text as one paragraph from the next.
- The typed `$\square$` stays on the left, either after the last word or on a line of its own.
- Obsidian 1.15.1 exposes the source of a formula as `data-latex`, so CSS can find the typed mark. This is an internal detail and may change.

## Scope

- **D8:** reduce the space between the label and the text in all scientific blocks except captions.
- **D9:** when `$\square$` is the last element of a proof, align it right. The author still types it, and nothing is generated.
- Add proofs to the stress note that end in text, in a line of its own and in an equation.
- Update SPEC §5.1 and `SCI-H3`.

In a prototype on 2026-12-12, each block got 9px shorter and the mark lined up right, in panes of 360 and about 1350px. A proof ending in another formula was not affected.

Not tried: a proof that ends in display math. `\tag*{$\square$}` may already solve it without CSS.

## Acceptance (AC20)

1. The label is closer to its text than one paragraph to the next, for every block type, in both rendered views.
2. The mark is flush right in both rendered views, and only `$\square$` is affected.
3. If the mark does not fit on the last line, it moves to the next one without overlap.
4. Without the CSS, or if Obsidian changes `data-latex`, the mark stays where it is today.
5. K1 to K7 pass.

## Evidence and stop

Captures in both views and modes, with gaps in `validation/results.md`. Stop after the local diff and handoff.
