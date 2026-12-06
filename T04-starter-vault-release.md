# T04 — Starter vault and personal-use release validation

**Depends on:** T03. **Estimate:** 2–4h. **PR title:** `feat: ship dissertation starter vault and verified local installation`.

## User story

As a researcher, I can copy Dissertation into my own vault or open an optional starter vault, choose a chapter template and begin writing immediately with no additional tools.

## Scope

Complete SPEC §6 starter vault and templates, check relative links/assets, include all front matter and chapter placeholders, appendix, bibliography and research note. Create final installation/use/fallback/uninstall README. Maintain `validation/manual-checklist.md` and results for AC01–AC11. Include actual screenshot.png and real visual evidence if app access permits; no generated/fake placeholders. Inspect manifest and document owner/license/public-distribution blockers. Package for manual local installation without a build. No community submission, git push, release publication, P1 print/Style Settings or P2 export. Preserve optional core Templates setup instructions, no forced configuration.

## Acceptance

- AC01–AC08: rerun the full P0 desktop matrix against final theme, including fonts, both modes/views, actual editing, native focus and stress fixtures.
- AC09: open the complete vault, create a chapter using the template manually or native Templates, navigate Contents and verify sample assets; switch to Default and verify Markdown remains usable.
- AC10: uninstall/deactivate in disposable vault; compare Markdown/asset bytes or Git diff before/after and verify no changes; native Default restored.
- AC11: manifest valid, no runtime network imports, README accurate, no private settings/content, verified screenshots, honest supported version/OS and limitations. Run actual offline check. Record mobile/other OS NOT RUN when unavailable; resized desktop is not mobile device verification.
- Personal-use release requires all applicable P0 checks PASS on primary desktop. No public release until author/license confirmed; no Stanford-compliance claims.

## Evidence and stop condition

Final checklist and results, actual screenshot paths, version/OS/viewport, install walkthrough, and explicit readiness verdict. If GUI unavailable or P0 check fails, mark implementation complete / acceptance pending or blocked with exact remaining checks. Do not call the artifact verified. Stop and hand off.
