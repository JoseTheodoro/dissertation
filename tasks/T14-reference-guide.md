# T14: Guide to references, equations and algorithms

**Depends on:** nothing; approved 2026-12-12. **Requirement:** R21. **Estimate:** 1–2h. **PR title:** `docs: explain references, numbered equations and algorithms`.

## User story

As a researcher, I link to a theorem, an equation or a source, and check it without leaving the sentence.

## Starting point (AS-IS)

These already work in Obsidian 1.15.1 with no CSS. Seen on 2026-12-12 in a disposable vault, but the project does not document them:

| Need | Source | Result |
|---|---|---|
| Refer to a theorem | `^thm-1` on its own line after the block, then `[[#^thm-1\|Theorem 1]]` | The link shows the theorem on hover |
| Refer to an equation | `^eq-1` after it, then `[[#^eq-1\|(1)]]` | The same, with its number |
| Cite a source | `^author-a` at the end of the entry, then a link to it | The entry on hover |
| Number an equation | `\tag{1}` | Number at the right; typed, never counted |
| Algorithm with math | A numbered list inside `algorithm` | Math works, unlike in a code block |

Limits: block IDs are visible in Live Preview, and nested algorithm steps restart at 1.

## Scope

- Document the five patterns and both limits in the README and `MANUSCRIPT-CONVENTIONS.md`, and close the matching items in **Not decided**.
- Add one example of each to the vault.
- Test square brackets around a citation. `[[…|[1]]]` left the closing bracket outside the link.

Out of scope: CSS, automatic numbering, citation processing and plugins.

## Acceptance (AC21)

1. Every documented example works when copied: the link opens the target, and hover shows it.
2. Block IDs do not appear in Reading View.
3. In Default, the same links work.

## Evidence and stop

Results in `validation/results.md`. Stop after the local diff and handoff.
