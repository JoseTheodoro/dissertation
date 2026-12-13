# Dissertation — Product & Technical Specification

**Version:** 1.0.0 (specification)  
**Status:** §§1–9 are the v1.0 contract, implemented and released. §10 covers v1.1: R15 to R22 are approved, and R13 and R14 wait for T05.  
**Product:** Dissertation, an Obsidian theme and optional starter vault  
**Tagline:** The interface should be silent. The ideas should speak.

## 1. Purpose and scope

Enable an author to start and sustain doctoral-level scientific writing in Obsidian immediately. Prioritize long-form writing, mathematics, formal reasoning and editorial clarity. Kanon, a programming-language and neuro-symbolic synthesis research manuscript, is a suitable demonstration context, but the theme must not depend on its content, terminology, directory names or author identity. Examples are synthetic and do not assert research results.

Success: an author can install the theme, open the example vault or an existing vault, create a chapter, write/edit prose and scientific notation, navigate using native controls and read the same note in an editorial layout. The source remains ordinary Markdown. No migration or companion service is required.

### 1.1 Scope and priorities

| ID | Priority | Deliverable |
|---|---|---|
| R01 | P0 | Installable CSS theme with Paper and Graphite, native navigation and accessible focus |
| R02 | P0 | Source Sans 3 manuscript typography; responsive continuous reading/writing column; native settings and fallback fonts |
| R03 | P0 | Explicit large chapter numeral and heading treatment inspired by ClassicThesis; regular notes unchanged semantically |
| R04 | P0 | Reading View, Live Preview, and unbroken Source Mode; native focus workflow |
| R05 | P0 | Scientific callouts, quotations, lists, MathJax, code and algorithms |
| R06 | P0 | Booktabs-inspired tables, images, captions, footnotes, bibliography presentation, links and native diagrams |
| R07 | P0 | Optional starter vault, chapter/front-matter templates, installation documentation and test fixtures |
| R08 | P0 | Manual verification in a real Obsidian desktop app, accessibility, offline behavior, safe uninstall and fallback |
| R09 | P1 | Print-friendly styles for single-note review; no official submission guarantee |
| R10 | P1 | Optional Style Settings integration, only after the P0 release |
| R11 | P2 | Separate future Pandoc/LaTeX publication pipeline, not implemented here |

Out of scope: TypeScript plugin, TUI, editor engine, custom focus commands, database, cloud, telemetry, AI features, build framework, automatic counters or global numbering, citation resolution, bibliography generation, cross-document pagination, automatic table of contents with page numbers, PDF compiler, community submission. Do not implement these to solve a styling limitation.

## 2. Architecture and installation contract

CSS-only theme. `theme.css` is directly editable and loadable. Markdown templates and fixtures use native Obsidian features. No package manager, build, CDN, external runtime assets or mandatory plugins. No scripts run inside Obsidian. Core plugins File Explorer and Outline may be enabled by the user using native settings; do not alter their configuration programmatically.

Target: desktop first (macOS primary validation), native layout preserved on Windows/Linux; mobile must remain usable, with actual device results reported separately from resized desktop checks. Minimum supported Obsidian version is determined by the first verified installation, not assumed. Record app version, installer version if available, OS, viewport and date. Do not claim untested compatibility. Set `minAppVersion` in manifest to the oldest version actually validated or a conservative tested baseline, with rationale.

Install: copy `manifest.json` and `theme.css` into `<vault>/.obsidian/themes/Dissertation/`; select Dissertation in Settings → Appearance → Themes. Restart/reload when necessary per official instructions. Never overwrite user settings or an existing installation without approval. Validate in a disposable vault. The starter vault is optional; never copy its configuration over an existing vault.

Required implementation tree (spec files remain in repository):

```text
AGENTS.md
SPEC.md
TASKS.md
tasks/
README.md
LICENSE                 # only after owner confirms license; not a local-use blocker
manifest.json
theme.css
screenshot.png         # actual verified app capture, not a mockup
screenshots/           # actual captures for the README and the theme listing
example-vault/
  00 - Front Matter/
  01 - Chapters/
  02 - Appendices/
  03 - Bibliography/
  04 - Research Notes/
  05 - Assets/
    Figures/
  Templates/
  README.md
validation/
  manual-checklist.md
  results.md
  screenshots/         # actual captures, no private data
```

Manifest: name `Dissertation`, initial theme version `1.0.0` (not release-ready until P0 passes), author supplied/confirmed by repository owner; do not invent a personal URL, author or funding URL. Use a neutral local-development placeholder if necessary and document it as a public-release blocker. Repository code license is a proposed MIT license, pending owner approval; do not copy GPL template source. The example vault and CSS are original work. No community submission or release publishing without explicit authorization.

## 3. Design system (normative defaults)

Principles: editorial rather than dashboard-like; quiet, flat, neutral; no gradients, ornamental shadows, glass effects, fake paper boundaries or colored heading hierarchy. Native affordances remain obvious. Preserve semantic status colors (errors, warnings, destructive actions), user highlights, authored diagram colors and accessibility signals where needed. Monochromatic refers to the theme identity, not destructive removal of meaningful content color.

### 3.1 Color tokens

Define private custom properties with prefix `--diss-`; map to documented Obsidian variables where available. Keep separate light/dark values. Check contrast in context including interaction states.

| Token | Paper | Graphite |
|---|---|---|
| canvas | #FFFFFF | #191919 |
| sidebar | #F7F7F7 | #141414 |
| surface | #F2F2F2 | #242424 |
| ink | #222222 | #E5E5E5 |
| muted | #666666 | #A3A3A3 |
| border (decorative) | #DDDDDD | #383838 |
| control-border (meaningful) | #767676 | #858585 |
| accent | #333333 | #D0D0D0 |
| on-accent | #FFFFFF | #191919 |
| chapter-number | #737373 | #A3A3A3 |
| selection | #E2E2E2 | #414141 |
| focus-ring | #555555 | #BDBDBD |

Text: WCAG 2.2 AA contrast ≥ 4.5:1 normal, ≥ 3:1 large; meaningful non-text indicators ≥ 3:1 against adjacent colors. Decorative dividers are exempt. Links must remain distinguishable without relying exclusively on color (underline at least for prose links; keep unresolved-link indication). Focus outlines and active item markers must not disappear. Respect native accent customization when practical; default screenshot uses neutral accent. If overriding accent variables, verify actual buttons, hover, selection and focus contrast; do not rely on a single token mapping assumption.

### 3.2 Typography

| Role | Preferred stack | Default size/weight |
|---|---|---|
| Manuscript | `"Source Sans 3", "Source Sans Pro", system-ui, sans-serif` | 17px / 400 |
| Interface | `"Inter", system-ui, sans-serif` | native interface size (~13px desktop) / 400–500 |
| Code | `"JetBrains Mono", ui-monospace, SFMono-Regular, Consolas, monospace` | 0.88em / 400 |
| Math | native MathJax | native math glyphs, do not force sans-serif |
| Chapter numeral | manuscript stack | 4.24em (~72px at 17px) / 300 |
| H1 | manuscript stack | 2.12em (~36px) / 600. In chapters and appendices, 1.7em (~29px) in panes below about 600px |
| H2 | manuscript stack | 1.47em (~25px) / 600 |
| H3 | manuscript stack | 1.18em (~20px) / 600 |
| H4 | manuscript stack | 1em (~17px) / 600 |
| H5–H6 | manuscript stack | 0.94em (~16px) / 600 |
| Caption/footnote | manuscript stack | 0.82em (~14px) / 400 |

Size ratios relative to effective manuscript size; native font-size adjustment and zoom must work. Use native font variables (e.g. `--font-text-theme`) rather than overriding all font properties or application zoom. Set font size default via documented variable only if compatible with user overrides. Body line height 1.65; H1 1.15, H2–H6 1.3; paragraph spacing 0.8em in Reading View. Use vertical padding/native CM variables instead of changing CodeMirror line margins. No forced all-caps for authored headings, no justified text on screen. Preserve bold, italic and inline emphasis. Font weights must degrade gracefully.

Fonts installed locally by the user (no font binaries included in this specification or required in the repo). Source Sans 3 is the preferred font and should be installed for the intended look; fallback is functional immediately without it. README must give links to official upstream font releases and instructions for installation/restart and checking computed font; do not silently download fonts or use a remote `@import`. Bundling fonts is deferred; if ever proposed, license and offline packaging require explicit review.

### 3.3 Spacing and workspace

Spacing scale: 4, 8, 12, 16, 24, 32, 48 CSS px, preferably relative to font scale for content. Content width `72ch` as a typographic target, not a measured character count. Respect Obsidian's Readable line length setting: when disabled, do not force the narrow width. With that setting enabled, use native width mechanism if possible, center content, use 16–48px responsive side padding, cap at available pane width. `dissertation-wide` opts out of narrow width only for the note, preserving safety padding. At narrow widths (≤ 600 CSS px available pane or viewport where native selectors permit), prefer 12–16px padding, 2.8–3.2em chapter numeral, no document-level horizontal scroll. Large tables/code/math may scroll within their own region; never clip content silently.

Preserve tab headers, File Explorer, Outline, backlinks, native properties, status bar and ribbon; simplify with tokens rather than hiding controls. Focus workflow: user collapses sidebars/ribbon using existing Obsidian commands/settings and enables readable line length. No custom toggle, no CSS-only fake button, no `display:none` on navigation/focus targets. Native fullscreen is optional. File Explorer selected item: subtle background and/or visible marker; keyboard focus distinct from selection. Ordinary notes must not acquire a false manuscript title or chapter number.

## 4. Authoring contract and chapter layout

All semantic information lives in Markdown, not CSS pseudo-content, filenames, frontmatter inference or counters. Native `cssclasses` selects presentation only. Manual numbering is intentional. One file per chapter is the default starter-vault convention, not a theme requirement.

### 4.1 Canonical chapter source

```markdown
---
cssclasses:
  - dissertation-chapter
---

> [!chapter-number] 02

# Theoretical Foundations

## 2.1 Formal Systems

A formal system provides a framework for explicit reasoning.

> [!definition] Definition 2.1 — Formal System
> Let $S=(L,A,R)$, where $L$ is a language, $A$ is a set of axioms,
> and $R$ is a set of inference rules.
```

Large chapter numeral is the explicit title of a native custom callout, not derived from YAML `chapter` or CSS `attr()` on frontmatter. It must be editable in Live Preview/Source and meaningful without the theme. No duplicated generated number. Within chapter, appendix and part notes only, render the callout as a right-aligned unboxed numeral, remove its decorative icon and avoid reserving empty body space. Native editing affordances must remain functional. Place H1 underneath with a single subtle separator; generous spacing before chapter title, ordinary H2/H3 rhythm. No fixed height or absolute positioning over content. Chapter numeral `02` is an example; accept `1`, `12`, `100`, `IV`, `A` and long title wrapping. Outline includes the real H1. Use native Settings → Appearance → Show inline title OFF in example instructions if duplicate filename title is distracting; never hide every inline title globally. A note with no numeral must have no empty header. If an installed version does not support the chosen title-only callout in a mode, keep the literal numeral readable and report the limitation; do not fabricate parity or introduce JS. Verify feasibility early in T02; fallback may use a real Markdown heading/paragraph only after owner approves a change to this contract.

### 4.2 Document classes

| Class | Required behavior |
|---|---|
| `dissertation-chapter` | Large explicit numeral, editorial H1, numbered sections authored manually |
| `dissertation-cover` | Centered title and actual authored metadata; no Stanford branding or implied affiliation |
| `dissertation-abstract` | Quiet single-column heading and body; no artificial page height |
| `dissertation-acknowledgments` | Standard editorial prose |
| `dissertation-dedication` | Restrained centered prose when class applied |
| `dissertation-part` | Larger heading/spacing, optional explicitly authored Roman numeral, shown like a chapter's (§4.1) |
| `dissertation-bibliography` | Compact bibliography; hanging indent for ordinary bibliography paragraphs when safely scoped |
| `dissertation-appendix` | Chapter-like headings, manual appendix identifiers, optional numeral (§4.1) |
| `dissertation-paper` | Editorial article presentation, one column. Centered title at 1.76em, H2 at 1.25em, H3 at 1.08em; `authors` and `abstract` blocks (§5.1) |
| `dissertation-wide` | Expanded content column, may be combined with another class |

Reading View and Live Preview should be visually consistent where native rendering permits. Source Mode preserves syntax, text editing, selection, cursor positioning and line wrapping. Visual parity is not required for raw syntax. Only suppress redundant decorative icons on known scientific non-foldable callouts; do not hide collapse controls or editable source. Do not restyle properties, unrelated plugins or every nested heading via broad selectors.

## 5. Scientific components

### 5.1 Native callouts

Use Obsidian custom callouts and scope selectors to `data-callout` values observed in the target app. Explicit title/number is mandatory when a numbered block is desired. Unknown and built-in callouts retain native semantics and usability. No new parser or plugin.

| Identifiers | Visual grammar |
|---|---|
| `definition`, `axiom`, `theorem`, `lemma`, `proposition`, `corollary`, `conjecture` | Semibold label, restrained thin rule or subtle left border; body normal or authored italics |
| `proof` | Plain editorial text, bold label; author writes end-of-proof symbol. A typed `$\square$` that ends the proof aligns right |
| `hypothesis`, `research-question`, `limitation`, `contribution` | Neutral typographic label with modest emphasis |
| `example`, `remark`, `algorithm` | Subtle surface or divider, consistent rhythm |
| `caption` | Small, muted, unboxed authored caption; scoped to exact identifier |
| `chapter-number` | Special layout only in chapter, appendix and part notes (see §4) |
| `authors`, `abstract` | Special layout only in paper-class notes: centered names with muted affiliation, and a slightly indented abstract. Elsewhere they stay native |

```markdown
> [!theorem] Theorem 2.1 — Composition
> The composition of two total functions is total.

> [!proof] Proof
> For each $a \in A$, both $f(a)$ and $g(f(a))$ are defined.
>
> $$ (g\circ f)(a)=g(f(a)) $$
>
> $\square$
```

In every block above except `caption` and `chapter-number`, the label sits closer to its text (0.25rem) than one paragraph to the next.

Use native inline math `$...$`, display math `$$...$$`, and Mermaid when already supported by the app. Preserve native accessibility/interaction and avoid styling MathJax glyphs or diagram internals globally. Display math centered by default if supported; long expressions remain readable using native overflow or locally scrollable wrapper. Do not claim validation of mathematical correctness.

### 5.2 Tables, listings, figures, references

Tables: header semibold, top/header-bottom/bottom horizontal rules in Reading View; no vertical rules or zebra striping by default. Preserve editing handles/controls in Live Preview, Markdown alignment and numeric alignment authored by the user. Tabular figures where available. Do not guess whether a column is numeric. Long cells wrap when possible; wide tables scroll horizontally locally.

Code: monospace, compact line-height (~1.5), quiet surface, no line-number invention; native copy/scroll behavior preserved. Syntax highlighting may use neutral weights/shades but must remain legible; preserve native semantic colors if removing them harms usability. Algorithms use native fenced code inside a callout; no algorithm compiler. Preserve indentation and long lines.

Figures: local Markdown image or Obsidian embed, aspect ratio preserved, max-width 100% within note; no upscaling requirement. Caption is a separate explicit `caption` callout (or plain italic paragraph if preferred), not extracted from alt text or filename. Keep alt text available. Example:

```markdown
![Illustrative pipeline](../05%20-%20Assets/Figures/pipeline.svg)

> [!caption] Figure 2.1 — Illustrative pipeline (synthetic example).
```

Footnotes: native Markdown `[^1]` and `[^1]: ...`; keep reference/backlink clickable, readable small type. Bibliography: manually authored entries; no invented citations, BibTeX processing or citation manager integration. Native internal links, backlinks, external links, list markers, task boxes, block quotes, inline code and search highlights must remain usable.

## 6. Starter vault

Provide sample notes in English, README in English or Portuguese (Portuguese preferred for local use), with placeholders for author and institution; no assertion of affiliation, degree or accepted dissertation. Include: Title Page, Abstract, Acknowledgments, Dedication (optional), Contents (explicit links, no page numbers); Introduction, Theoretical Foundations, Related Work, Methodology, Architecture, Evaluation, Conclusion; Appendix A; References; a Research Note; original local SVG figure; Chapter, Paper, Research Note and Literature Review templates. All numbered content is explicit. Templates contain no invented factual citations or scientific results. Use relative Markdown links for portability where possible; test native links in Obsidian. Include at least one richly populated stress-test note in the vault with all component types, long prose, Portuguese accents, Unicode math, long code line, wide table, large equation, nested list, links and an image. Include separate ordinary note without `cssclasses` and long-title chapter. Do not distribute workspace/session files, credentials, caches, plugins or private content. The vault must work under Obsidian Default as well as Dissertation.

## 7. Implementation constraints and quality gates

- Prefer documented CSS variables and low-specificity selectors. Inspect actual DOM in Obsidian DevTools when selectors are necessary. Record version and selectors used for CodeMirror-specific behavior. No undocumented selector assumptions presented as verified.
- No universal layout reset, `!important` by default, fixed page height, overlay intercepting editing, generated essential text, remote URL assets or CSS animations that distract. Any narrowly scoped exception must be justified in the validation log.
- Keep `theme.css` readable and organized: tokens; workspace; typography/editor; document layouts; scientific blocks; tables/media; responsive; optional print. Avoid obvious comments, but document non-obvious compatibility workarounds briefly.
- Preserve native text selection, cursor, undo/redo, typing, keyboard shortcuts, IME, links, hover and search. No modifications to note content or vault configuration by the theme.
- No custom settings UI; user uses native Appearance controls. Style Settings is optional P1; P0 must function without it.
- Review on paper is P1: scoped `@media print`, black text on white, no chrome, no fixed page-height hack; retain math/tables and avoid truncation. Verify using the actual native PDF/print path if implemented. Native export may not honor every CSS rule. No claim of Stanford compliance.

### 7.1 Acceptance matrix (P0)

| ID | Verification | Pass condition |
|---|---|---|
| AC01 | Install in clean vault; activate Paper and Graphite; reopen app | Native theme switch works; no additional plugin or build; offline works |
| AC02 | Inspect font and body settings; install preferred font or test fallback; change font size and zoom | Source Sans 3 used when available; sensible fallback; user settings work; 1.65 leading baseline |
| AC03 | Open chapter sample in Reading and Live Preview; edit numeral and heading; test missing/long numeral and title | Explicit numeral prominent, right aligned, no overlap/duplication; H1 semantic; raw source editable |
| AC04 | Write/undo/redo/select, navigate outline, collapse/reopen sidebars, switch views | Native behavior intact; Source Mode visible/editable; focus workflow works |
| AC05 | Exercise all scientific callouts, including collapsed native note, proof, math, fenced code, diagram | Content readable in both modes; interactions preserved; no fabricated numbering |
| AC06 | Table, large equation, long code, figure/caption, footnote, bibliography, links | Nothing silently clipped; local overflow; click targets work; native table editing survives |
| AC07 | Narrow pane ~360 CSS px; desktop ~1440×900; split panes; text zoom | No note-level horizontal scrolling for ordinary prose; no overlaps; controls accessible |
| AC08 | Check normal/large text, selection, focus, active controls, links against actual backgrounds in both modes | WCAG targets in §3; focus visible; semantics not color-only |
| AC09 | Open starter vault, create note from template manually or native Templates, follow internal links, switch to Default | Files usable; no missing sample assets; content independent of theme |
| AC10 | Disable theme/remove theme from disposable vault; compare note bytes or Git diff | Notes unchanged, no user-data mutations, default theme restored |
| AC11 | Examine manifest and CSS; inspect network behavior offline; review docs and screenshots | No external runtime resources; accurate metadata, documented tested versions, real screenshots and honest limitations |

For the personal-use P0 release, all applicable checks must PASS on the primary actual desktop environment. Resized panes are not mobile device verification; mark actual mobile/other OS checks NOT RUN if unavailable. A critical P0 check marked BLOCKED/NOT RUN means not release-verified; provide exact manual reproduction instructions and request human verification. A CSS-only mockup, static HTML recreation or screenshot generated outside the real application is not evidence of native behavior.

### 7.2 Evidence and release

Each task produces one reviewable PR (or local diff if no remote authority), a short evidence report, changed files, tested app/OS, PASS/FAIL/BLOCKED/NOT RUN, deviations and reproduction steps. Capture actual Paper and Graphite Reading View and Live Preview by completion, plus narrow pane and stress fixtures. Save screenshots only from disposable demo vault. Do not create fake screenshot placeholders. `validation/results.md` records each AC and evidence path; `validation/manual-checklist.md` is repeatable. Never publish or create remote PR automatically unless requested. Local development can proceed with owner/license placeholders; public distribution needs confirmed author, license and release metadata.

## 8. Reference basis and non-conformance boundary

- Linderman Lab, [LL_dissertation_template](https://github.com/lindermanlab/LL_dissertation_template): inspiration for chapter numeral, hierarchy and scientific structures; independent CSS implementation, not a port of GPL source.
- Stanford, [Format Requirements for Your Dissertation or Thesis](https://studentservices.stanford.edu/my-academics/earn-my-degree/graduate-degree-progress/dissertations-and-theses/prepare-your-work-0): publication context, not the on-screen design contract. Source Sans 3 is a screen design choice and is not listed as an accepted submission typeface in Stanford's published checklist. Actual submission requires a separately validated PDF, correct font, margins and pagination.
- Obsidian: [Build a theme](https://docs.obsidian.md/themes/build), [Theme guidelines](https://docs.obsidian.md/Themes/App%20themes/Theme%20guidelines), [CSS variables](https://docs.obsidian.md/Reference/CSS%20variables/About%20styling), [Submit a theme](https://docs.obsidian.md/themes/app-themes/submit-theme), [Callouts](https://help.obsidian.md/callouts), [Properties](https://help.obsidian.md/properties).
- Fonts: [Source Sans 3](https://github.com/adobe-fonts/source-sans/releases), [Inter](https://rsms.me/inter/), [JetBrains Mono](https://www.jetbrains.com/lp/mono/).
- Accessibility: [WCAG 2.2](https://www.w3.org/TR/WCAG22/), especially contrast minimum, non-text contrast and focus visible.

## 9. Implementation order

T01 (installable baseline) → T02 (writing and chapter) → T03 (science) → T04 (starter vault and release validation). See `TASKS.md` and `tasks/`. No task may introduce mandatory P1/P2 scope. Estimated 10–18 hours of active engineering for a personal-use MVP, assuming access to actual Obsidian for inspection/validation. This is not a delivery promise. Reduce nonessential cosmetic work before reducing editing safety or scientific readability.

## 10. Version 1.1 (draft)

Sections 1–9 stay in force. A requirement in §10.3 becomes part of the contract only when the owner records its decision in §10.4. The task that implements it then updates §§1–9. Status words are defined in [PRINCIPLES](design-system/PRINCIPLES.md#how-to-read-a-status).

### 10.1 Direction (TO-BE, approved by the owner on 2026-12-06)

- Scientific writing comes first. The theme is a working tool before it is a research project.
- The theme is the first Dissertation product and the research environment for a future native macOS app on Apple Silicon.
- v1.1 preserves the validated v1.0 behavior.
- Evaluate a separate overflow strategy for math ([UX-001](UX-LEARNINGS.md)). Evaluation is approved; a wider layout is not.

### 10.2 Baseline to preserve (AS-IS)

The baseline is tag `1.0.0`, commit `ff324bb`. Evidence is in the [final acceptance matrix](validation/results.md#final-acceptance-matrix).

Every task that changes `theme.css` repeats these checks in a disposable vault, with Source Sans 3 at 17px:

| ID | Check | Pass condition |
|---|---|---|
| K1 | Source | v1.0 notes need no edits, and their bytes are unchanged after viewing |
| K2 | Editing | Accented typing, undo, redo and selection work around the changed element, in Live Preview and Source Mode |
| K3 | Width | The stress note does not scroll sideways in panes of 360 and 1396px, in both rendered views |
| K4 | Appearance | Real captures of the changed element in both views and both modes, compared by eye with the version before the task |
| K5 | Isolation | `Ordinary Note` and an embedded chapter change only where the task says so |
| K6 | Access | Focus rings are visible, and changed colors meet §3.1 |
| K7 | Fallback | All text and numbers are readable in the Default theme; no `!important`, `@import` or `url()` in the CSS |

### 10.3 Proposed requirements

| ID | Outcome for the author | Task | Needs | Changes in §§1–9 if approved |
|---|---|---|---|---|
| R12 | The theme is proven in real writing, and friction is recorded | T05 | Nothing | None |
| R13 | The line length suits a full day of reading | T06 | T05, D1 | §3.3: `72ch` |
| R14 | A long inference rule can be read without leaving the text | T07 | T05, D1, D2 | §3.3 and §4.2: one opt-in class |
| R15 | Appendices and parts can open with a numeral of their own | T08 | D3 | §4.1 and §5.1: numeral only in chapter notes |
| R16 | Spacing shows which object a caption or title belongs to | T09 | D4 | None; §3.3 gives no value for these gaps |
| R17 | A long chapter title does not outweigh its numeral in a narrow pane | T10 | D5 | §3.2: H1 at `2.12em` |
| R18 | A wide numbered equation does not make the note scroll sideways | T11 | Nothing | None; fixes a defect against §3.3 |
| R19 | A paper opens with title, authors and abstract, in a clear hierarchy | T12 | D6, D7 | §4.2 and §5.1: `authors`, and `abstract` in paper notes |
| R20 | Labels sit with their statements, and a proof visibly ends at the right | T13 | D8, D9 | §5.1: position of the typed mark |
| R21 | The author can refer to theorems, equations and sources | T14 | Nothing | None; documentation |
| R22 | A chapter or paper exports to a PDF that can be sent as it is | T16 | Nothing | §1: R09 moves from P1 to done for PDF export |

**D1 and D2 are linked.** A narrower prose column makes equations scroll sooner, so line length is decided first.

### 10.4 Owner decisions

| ID | Question | Recommendation | Decide | Decision |
|---|---|---|---|---|
| D1 | Keep `72ch` (about 82 characters), or use `64ch` (about 73)? | None until both have been used | After T05 | Pending |
| D2 | May display math be wider than prose? | Only as an opt-in per note, and only if `dissertation-wide` is not enough | After T05 | Pending |
| D3 | May `dissertation-appendix` and `dissertation-part` show the large numeral? | Yes. Existing notes with both classes look the same | Any time | **Yes**, 2026-12-06 |
| D4 | May captions sit closer to their object, and paper and bibliography titles get more space below? | Yes | Any time | **Yes**, 2026-12-06 |
| D5 | May the chapter title shrink in narrow panes, as the numeral does? | Yes, if it can be done without disturbing the editor | Any time | **Yes**, on that condition, 2026-12-06 |
| D6 | In paper notes, may `authors` become a new block and the built-in `abstract` lose its box and icon? | Yes, in paper notes only | Any time | **Yes**, 2026-12-12 |
| D7 | In paper notes, may H2 and H3 be smaller (about 1.25 and 1.08)? | Yes | Any time | **Yes**, 2026-12-12 |
| D8 | May labels sit closer to their text in scientific blocks? | Yes | Any time | **Yes**, 2026-12-12 |
| D9 | May a typed `$\square$` at the end of a proof align right, using an internal MathJax attribute? | Yes. If the attribute changes, the mark returns to today's position | Any time | **Yes**, 2026-12-12 |

A "no" closes the task without code. That is a valid result.

### 10.5 Acceptance (v1.1)

| ID | Task | Pass condition |
|---|---|---|
| AC12 | T05 | The real-vault check is recorded, at least five writing sessions are logged, and D1 and D2 are decided |
| AC13 | T06 | The approved width is measured in both rendered views, and prose and code share one column |
| AC14 | T07 | With the opt-in, a wide inference rule fits a 1396px pane in both views and the note does not scroll sideways. Without it, notes look like the approved T06 result |
| AC15 | T08 | `A` and `I` appear as large numerals with only their own class, and notes without a numeral reserve no space |
| AC16 | T09 | In Reading View, the gap above a caption is at most half the gap below it. Paper and bibliography titles have 28px below |
| AC17 | T10 | In a 360px pane, the long-title fixture has a visibly larger numeral than title, in both views. Wide panes are unchanged |
| AC18 | T11 | A wide numbered equation scrolls in its own block in panes of 360 and 1396px, and its number can be reached. Nothing else moves |
| AC19 | T12 | Authors and abstract have no box or icon in paper notes, and title, sections and body are clearly different sizes |
| AC20 | T13 | Labels are closer to their text than paragraphs are to each other, and the typed mark is flush right in both rendered views |
| AC21 | T14 | Every documented reference opens its target and shows it on hover |
| AC22 | T16 | In the exported PDF, note layouts are kept, headings and labels stay with their text, and no page is empty. The screen does not change |

K1–K7 also apply to AC13–AC20. Each task lists its exact steps.

### 10.6 Not in v1.1

Everything out of scope in §1.1, the native app, page numbers and running headers in PDF, Style Settings (R10) and export (R11). Wide inline math stays a documented limit: use `$$`. Release `1.1.0`, requested by the owner on 2026-12-12, has R16 and R18 to R21. R12 to R15 and R17 stay open.
