# Dissertation — Vertical implementation plan

**Status:** T01 to T04 are complete, and v1.0 is ready for personal use on the tested Mac. See the [retrospective](docs/V1.0-RETROSPECTIVE.md).

**Baseline:** SPEC v1.0. **Method:** tracer bullets; one task = one reviewable PR. Each task must leave an installable theme and a usable demo note. Run in order; no mandatory P1/P2 features.

| Task | User-visible increment | Depends on | Estimated active effort | Gate | Status |
|---|---|---|---|---|---|
| [T01](T01-installable-theme.md) | Install and write a note in Paper/Graphite | — | 2–4h | AC01; initial AC02/AC08/AC11 | PASS |
| [T02](T02-editorial-writing.md) | Write a full chapter with large number and native focus | T01 | 3–5h | AC02, AC03, AC04, AC07 (prose) | PASS after two fixes in the closing run |
| [T03](T03-scientific-writing.md) | Write scientific text with math, proofs, tables and figures | T02 | 3–5h | AC05, AC06, AC07 (stress), AC08 | PASS; wide inline math is a known limit |
| [T04](T04-starter-vault-release.md) | Start a complete manuscript from a starter vault | T03 | 2–4h | AC01–AC11 final evidence | PASS for personal use |

Total planning range: 10–18 hours of active engineering for personal use. Assumes reusable native behavior, no major compatibility blocker and human validation access. Estimates are not promises. If time is constrained, stop after the first usable slice and write in ordinary Markdown. The remaining tasks improve presentation without changing existing source content.

## Workflow

- Copy the package into a new repository (or existing dedicated theme repository, without overwriting unrelated files).
- Run Claude Code from the repository root. Ask it to execute one named task using `START.md`.
- Review diff and actual visual evidence before authorizing the next task. A task that needs unavailable GUI verification is not accepted until a human verifies or explicitly approves a scope change.
- Each task includes implementation and its own documentation/evidence rather than deferring all validation to the end.

## Deferred backlog (not part of v1.0 P0)

P1: single-note print/review styles, optional Style Settings, additional actual OS/mobile verification. P2: separate export pipeline (Pandoc + LaTeX) with validated academic submission profiles. No plugin or compiler as part of this work.

## Open after v1.0

**Before a public release**

- [x] Confirm the author name and the license: Theodoro, MIT.
- [x] Choose the GitHub account and which files to publish: `JoseTheodoro/dissertation`, everything.
- [x] Make the first commit.
- [x] Make a 512×288 version of `screenshot.png`, the size Obsidian recommends.
- [ ] Create a GitHub release and submit it at community.obsidian.md.

**Housekeeping**

- [ ] Move the task files to `tasks/`, as SPEC §2 says, and update the links above. Delete the duplicate `T01-installable-theme (1).md`.
- [x] Correct the README: roots and large brackets also fail to wrap, not only fractions.

**Candidates for v1.1**

None of these is approved or started. Evidence is in the [retrospective](docs/V1.0-RETROSPECTIVE.md).

- Line length after a full chapter of real writing.
- Layout for wide math (UX-001).
- Numeral for appendices and parts without the chapter class.
- Space around captions, and below paper and bibliography titles.
- Title size in narrow panes.
