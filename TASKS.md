# Dissertation — Vertical implementation plan

**Status:** v1.0 (T01 to T04) is complete and [released on GitHub](https://github.com/JoseTheodoro/dissertation/releases/tag/1.0.0). Release [1.1.0](https://github.com/JoseTheodoro/dissertation/releases/tag/1.1.0) adds T09 and T11 to T14; [1.1.1](https://github.com/JoseTheodoro/dissertation/releases/tag/1.1.1) adds T15. [1.2.0](https://github.com/JoseTheodoro/dissertation/releases/tag/1.2.0) adds T08, T10 and T16. T05 to T07 stay open. See the [retrospective](docs/V1.0-RETROSPECTIVE.md).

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

P1: optional Style Settings, additional actual OS/mobile verification. P2: separate export pipeline (Pandoc + LaTeX) with validated academic submission profiles. No plugin or compiler as part of this work.

## Open after v1.0

**Before a public release**

- [x] Confirm the author name and the license: Theodoro, MIT.
- [x] Choose the GitHub account and which files to publish: `JoseTheodoro/dissertation`, everything.
- [x] Make the first commit.
- [x] Make a 512×288 version of `screenshot.png`, the size Obsidian recommends.
- [x] Create a GitHub release. Its `theme.css` and `manifest.json` match commit `ff324bb`.
- [x] Create release 1.1.0 with the paper improvements. Checks are in [results](validation/results.md#release-110).
- [x] Submit the theme at [community.obsidian.md](https://community.obsidian.md/themes/dissertation). The review of 1.1.1 passed on 2026-12-12.
- [ ] Install it from inside Obsidian, then add that option to the README. The app's theme list did not have it yet at 21:39 on 2026-12-12.

**Housekeeping**

- [ ] Move the task files to `tasks/`, as SPEC §2 says, and update the links above. Delete the duplicate `T01-installable-theme (1).md`.
- [x] Correct the README: roots and large brackets also fail to wrap, not only fractions.

## v1.1 plan (draft)

Requirements, decisions and acceptance criteria are in [SPEC §10](SPEC.md#10-version-11-draft). One task is one reviewable PR, and each leaves an installable theme.

| Task | What the author gets | Needs | Who | Estimate | Gate | Status |
|---|---|---|---|---|---|---|
| [T05](tasks/T05-writing-baseline.md) | A theme proven in real writing, with friction recorded | Nothing | Owner | Normal writing time | AC12 | Started 2026-12-06 |
| [T06](tasks/T06-prose-measure.md) | A comfortable line length | T05, D1 | Agent | 1h | AC13 | Waiting |
| [T07](tasks/T07-long-math.md) | Long inference rules readable in place | T05, D1, D2; T06 if D1 changes the width | Agent | 3–5h | AC14 | Waiting |
| [T08](tasks/T08-appendix-part-numerals.md) | Large numerals in appendices and parts | D3 | Agent | 1–3h | AC15 | PASS |
| [T09](tasks/T09-ownership-spacing.md) | Captions and titles that clearly belong to their content | D4 | Agent | 1–2h | AC16 | PASS |
| [T10](tasks/T10-narrow-titles.md) | Balanced chapter openings in narrow panes | D5 | Agent | 1–3h | AC17 | PASS |
| [T11](tasks/T11-numbered-equations.md) | Numbered equations that stay in the column | Nothing | Agent | 1–2h | AC18 | PASS |
| [T12](tasks/T12-paper-opening.md) | A paper with title, authors and abstract | D6, D7 | Agent | 2–3h | AC19 | PASS |
| [T13](tasks/T13-proof-rhythm.md) | Theorems and proofs that are easier to scan | D8, D9 | Agent | 1–3h | AC20 | PASS |
| [T14](tasks/T14-reference-guide.md) | Working references to theorems, equations and sources | Nothing | Agent | 1–2h | AC21 | PASS |
| T15 | No warnings in the directory review, with the same look | Nothing | Agent | 1–2h | [Results](validation/results.md#t15-warnings-from-the-directory-review) | PASS |
| [T16](tasks/T16-pdf-export.md) | A PDF that can be sent as it is | Nothing | Agent | 3–5h | AC22 | PASS |

- T08 to T14 do not depend on T05 or on each other. T12 to T14 are for papers.
- An agent cannot run T05 and must not start a waiting task until its decision is recorded in SPEC §10.4.
- Writing comes first. If time is short, do T05 and skip the rest.
