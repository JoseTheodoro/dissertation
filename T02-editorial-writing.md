# T02 — Editorial chapter writing

**Depends on:** T01. **Estimate:** 3–5h. **PR title:** `feat: add editorial chapter layout and writing experience`.

## User story

As a researcher, I can write a full chapter, see the ClassicThesis-inspired large chapter numeral, and switch between writing and reading without losing editing functionality.

## Scope

Implement SPEC §3.2–4 typography, responsive continuous column, native readable-line-length behavior and focus workflow instructions. Create chapter fixture with canonical `chapter-number` custom callout and explicit H1; implement scoped numeral treatment first and test title-only callout feasibility in the actual app. Add long-title/missing-numeral and ordinary note fixtures. Implement note classes from §4.2; add representative layout fixtures as needed. Preserve native inline title setting, Source Mode, property visibility and editor interactions. Do not change note metadata automatically. No pagination or automatic numbering.

## Acceptance

- AC02: verify Source Sans 3 preference/fallback, heading ratios, 1.65 body leading and native font size/zoom controls.
- AC03: chapter numeral appears as large, right-aligned text in Reading View and rendered Live Preview. Edit numeral and title; test `1`, `02`, `100`, `IV`, `A`, missing numeral and wrapping long titles. No empty phantom heading; actual H1 in Outline.
- AC04: keyboard typing, selection, undo/redo, view switching, outline navigation and native sidebar collapse/reopen. Raw syntax remains editable in Source Mode.
- AC07 (prose): test regular desktop pane, narrow ~360px pane and split panes; no clipping or note-level horizontal overflow; inspect font-size changes.
- Ordinary note does not inherit chapter treatment. Wide note opts out of narrow width. No change to existing manuscript bytes.

## Evidence and stop condition

Capture actual Paper/Graphite chapter screens in Reading View and Live Preview; narrow pane, long title, and relevant Source Mode evidence. Record DevTools findings and selectors actually used. If title-only callout cannot satisfy mode parity, preserve authored number visibility and report blocker with a proposed alternative; obtain owner approval before changing canonical authoring syntax. No plugin workaround. Stop after local diff and handoff.
