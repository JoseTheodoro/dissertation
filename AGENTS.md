# AGENTS.md — Dissertation

## Mission

You are implementing an Obsidian theme for an author who wants to write a doctoral dissertation now. Deliver usable increments, not a platform. The interface should be silent; the ideas should speak.

## Source of truth

Read `SPEC.md`, `TASKS.md`, and the active file under `tasks/` before editing. SPEC v1.0 is normative; tasks narrow it. If a conflict or a technical impossibility appears, explain it with evidence; do not silently change a product decision. Approved user decisions: Dissertation; Source Sans 3 manuscript; monochromatic Paper/Graphite; ClassicThesis-inspired large explicit chapter numeral. Preserve these.

## Non-negotiable constraints

- CSS + Markdown only; zero mandatory plugins, build systems, package managers, JS/TS runtimes, remote assets, telemetry or backend.
- Use native Obsidian behavior; no custom editor, parser, automatic numbering or citation engine.
- Prefer official CSS variables and low-specificity selectors. Inspect target DOM before relying on internal classes. Never claim a selector was tested without evidence.
- Do not modify real manuscript content, existing vault settings, user files, global Obsidian configuration or install fonts/plugins without explicit permission. Use a disposable demo vault. Do not run destructive commands or publish/push/create remote PRs unless authorized.
- Preserve editing, accessibility, semantics, Markdown portability, native controls and fallback behavior. Do not hide meaningful content or rely on generated essential text. Never remove focus outlines. Avoid broad overrides and `!important`; document any necessary exception.
- No fabricated screenshot, test result, app version, author, licensing claim, scientific evidence or citations. Use placeholders for demo research. Do not copy ClassicThesis/GPL code.
- Keep CSS direct and maintainable, with short comments only for non-obvious reasons/compatibility. Avoid redundant comments or abstractions. No speculative extension points.

## Session workflow

1. Inspect repo (`git status --short`, current branch, existing files). Preserve unrelated changes. Read active task and prerequisites. If no task specified, choose first incomplete task in dependency order; if no prior evidence exists, start T01.
2. Check available Obsidian app and disposable vault. Record version/OS only if observed. Use official docs and DevTools when possible. Do not install software or change user environment without approval. If GUI access is missing, implement what can be checked statically and produce exact human validation steps; mark native checks NOT RUN/BLOCKED.
3. State a short execution plan and expected acceptance evidence. Implement the smallest complete vertical slice. Do not implement the next task or P1/P2 features opportunistically.
4. Run relevant checks: parse manifest JSON, inspect CSS, validate local asset/link paths as applicable; verify in actual Obsidian when available. Use a parser/linter only if already available and useful; no tooling dependency for the theme. For each CSS change, verify both color modes and both rendered views where relevant; also test Source Mode editing. Distinguish visual inspection from automated assertions.
5. Update `validation/results.md` with task, app/OS/viewport, exact checks, PASS/FAIL/BLOCKED/NOT RUN, evidence paths, deviations and remaining human steps. Do not mark a required check PASS based solely on visual mockup or static source. Capture screenshots only from a real demo vault if access permits.
6. Review diff against task scope and SPEC; check no secrets/private notes, no generated junk or unrelated changes. Stop after this task and report. One task = one reviewable PR, not necessarily one commit. If remote actions are not authorized, leave a local diff and propose PR title/body. Use a separate branch/worktree only if appropriate and safe; never discard existing changes.

## Acceptance rules

A task is implementation-complete when scoped files are ready and code review checks are done. It is accepted only when required evidence passes. If app validation cannot run, explicitly report implementation complete / acceptance pending; do not label it release-ready. Do not begin dependent work automatically after unresolved critical failures. Owner can review and authorize a temporary fallback or continuation.

## Response / PR handoff format

- Task ID and outcome: ACCEPTED / IMPLEMENTATION COMPLETE — ACCEPTANCE PENDING / BLOCKED.
- Summary of user-visible behavior and files changed.
- Acceptance checks: ID, result, concrete evidence or reason not run.
- Screenshots or paths (real only), app version and OS if known.
- Decisions, limitations, remaining human verification and risks.
- Next task recommendation (do not execute unless requested).

Keep responses direct and in Portuguese unless owner requests otherwise. Code, identifiers, fixture labels and commit/PR titles in English. Prefer a small diff over a sophisticated architecture.
