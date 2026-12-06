# T01 — Installable Paper / Graphite theme

**Depends on:** none. **Estimate:** 2–4h. **PR title:** `feat: deliver installable monochrome Obsidian theme`.

## User story

As a researcher, I can activate Dissertation in a clean Obsidian vault and immediately write a note in a quiet, monochromatic workspace, switching between light and dark without installing plugins.

## Scope

Implement `manifest.json`, directly loadable `theme.css`, minimal `README.md`, a disposable example vault with a normal prose note, and validation records. Map Paper/Graphite palette, interface and manuscript font stacks, native focus/selection/link states and basic heading/body variables. Keep defaults for editor layout where not yet implemented; no chapter-specific styling or scientific customizations in this task. Provide local preferred-font instructions and confirm fallback. Keep author/license placeholders honest (SPEC §2). No build step. Record real app/version and manifest baseline when available.

## Acceptance

- AC01: install and activate in actual Obsidian, change light/dark, close/reopen, with community plugins disabled.
- Initial AC02: verify computed preferred font when installed, otherwise fallback and README instructions; record native font-size adjustment behavior.
- Initial AC08: check contrast of actual primary/secondary text, sidebar selection, links and keyboard focus in both modes.
- Initial AC11: parse manifest JSON, verify required files and no external runtime imports/URLs; test offline when possible.
- The same note opens in Reading View, Live Preview and Source Mode; typing and native shortcuts work.

## Evidence and stop condition

Two actual screenshots (Paper and Graphite) if GUI is available, validation/results.md entries, install steps in README. If app unavailable, mark native checks NOT RUN, use a provisional explicitly documented manifest baseline, and supply human instructions. Do not mark T01 accepted before required checks pass. Stop after the local diff and handoff.
