# Validation results

## T01 — Installable Paper / Graphite theme

- Date: 2026-12-06
- App: Obsidian 1.15.1 (installer 1.15.1, Electron 43.8.9)
- OS: macOS 27.2.1
- Viewport: 1440×900, emulated through DevTools
- Vault: disposable copy of `example-vault/`, community plugins off

The app ran as a second instance with its own profile and home folder, driven through the DevTools protocol. Typing and shortcuts were sent as DevTools input events. Theme and font size were changed through the controls in the Settings window, with scripted change events.

| Check | Result | Evidence |
|---|---|---|
| AC01 install, activate, light/dark, reopen | PASS | Theme persisted after quitting and reopening, once in each mode |
| AC02 fallback font | PASS | Source Sans 3 is not installed; body text rendered in SF (`.SF NS`) |
| AC02 preferred font | NOT RUN | Source Sans 3 is not installed; checklist step 10 |
| AC02 interface and code fonts | PASS | Rendered as Inter Variable and JetBrains Mono |
| AC02 font size setting | PASS | At 17px: leading 28.05px (1.65), H1 36.04px. At 20px: 33px and 42.4px. 17px persisted after reopening |
| AC02 app zoom | NOT RUN | Belongs to the full AC02 check in T02 |
| AC08 text, links, sidebar | PASS | Table below |
| AC08 keyboard focus | PASS | Ring seen on links, checkboxes, buttons and File Explorer in both modes |
| AC11 manifest and CSS | PASS | JSON parses; no `@import`, `url()`, remote address or `!important` |
| AC11 offline | PASS | Reopened with traffic sent to a dead proxy; a test request failed and the theme loaded |
| Reading, Live Preview, Source Mode | PASS | Same note opened in all three, in both modes |
| Typing and shortcuts | PASS | Accented text, undo, redo, extend selection, select all, bold, find and `Cmd+E`. Run in Graphite, in Live Preview and Source Mode |
| Disable theme (early AC10) | PASS | Default colors returned; note byte-identical to the repository copy |

### Contrast

Measured from computed colors in the app.

| Pair | Paper | Graphite |
|---|---|---|
| Body text | 15.91 | 13.96 |
| Secondary text on sidebar | 5.36 | 7.30 |
| Active file in sidebar | 12.75 | 12.32 |
| Link | 12.63 | 11.40 |
| Unresolved link | 5.74 | 6.97 |
| Selected text | 12.28 | 8.10 |
| Primary button label | 12.63 | 11.40 |
| Focus ring on canvas | 7.46 | 9.36 |
| Checkbox border on canvas | 4.54 | 4.76 |

Links are underlined and unresolved links are dashed. The active file is also semibold, because its background alone is a faint cue.

### Screenshots

In `screenshots/`, all from the disposable vault:

- `t01-paper-reading.png`, `t01-paper-live-preview.png`
- `t01-graphite-reading.png`, `t01-graphite-live-preview.png`
- `t01-paper-focus-link.png`, `t01-paper-focus-explorer.png`
- `t01-graphite-focus-link.png`, `t01-graphite-focus-explorer.png`

### Decisions and limitations

- The theme cannot default to 17px. Obsidian always writes `--font-text-size` inline on `body`, so the README recommends the setting instead.
- Muted text measured 4.43 (Paper) and 4.05 (Graphite) on the selection color. Selected editor text and internal links now use the ink color.
- `--text-faint` uses the muted color, because the native faint gray is below 4.5:1.
- Custom accents still work. A dark purple and a yellow accent both kept a readable button label in each mode.
- Selectors beyond variables: text inputs, `.checkbox-container.is-enabled`, `a:focus-visible`, `.cm-line ::selection`, `.internal-link::selection`, `.markdown-preview-view` and `.markdown-source-view`. All were checked in 1.15.1.
- `minAppVersion` is 1.15.1 because it is the only version tested.
- The manifest author is a placeholder and there is no license yet. Both block public release.
- Windows, Linux and mobile: NOT RUN.

## T02 — Editorial chapter writing

Same date, app, OS and isolated setup as T01. Viewports: 1440×900 and 404×900, the second giving a 360px pane.

| Check | Result | Evidence |
|---|---|---|
| Title-only callout feasibility | PASS | Reading View and Live Preview render the same callout markup, with no empty content block. Authoring syntax unchanged |
| AC02 ratios and leading | PASS | At 17px: numeral 72.08px, H1 36.04px, body leading 28.05px (1.65) |
| AC02 font size and zoom | PASS | 12, 17, 24 and 30px at both widths; app zoom levels -1, 0 and 2 set through Electron |
| AC02 fallback font | PASS | Same fallback as T01 |
| AC02 preferred font | NOT RUN | Source Sans 3 is not installed; checklist step 11 |
| AC03 numeral display | PASS | `1`, `02`, `100`, `IV` and `A` sit flush right in Live Preview; `02`, `100`, `IV` and `A` also in Reading View |
| AC03 editing | PASS | Clicking the numeral opens its source. Numeral and title edited, then undone to the original text |
| AC03 missing numeral, long title | PASS | No reserved space without the callout; the gap between numeral and title holds at every width |
| AC03 Outline | PASS | Lists the real H1 and excludes the numeral |
| AC04 Outline, sidebars, views | PASS | Outline click moved the cursor to 2.2; collapsing both sidebars widened the pane from 796 to 1396px, and the left one reopened |
| AC04 right sidebar reopen | PASS | Checked during the T03 closing run: the pane went from 1396 to 1096px and back |
| AC04 typing and undo | PASS | Accented typing, arrow keys through the numeral, and undo in Live Preview. Redo and selection shortcuts were covered in T01 |
| AC04 Source Mode | PASS | Raw syntax shown with no chapter layout; editing was covered in T01 |
| AC07 prose | PASS | No horizontal overflow at pane widths of 360, 465 (three-way split), 600 and 1396px |
| Ordinary and embedding notes | PASS | No chapter styling leaks into an ordinary note, or into a note that embeds a chapter |
| Wide note | PASS | 1308px column in a 1396px pane; the default column is 771px with the fallback font |
| Readable line length off | PASS | Column grew to 1024px in a 1096px pane |
| Note bytes | PASS | All vault notes identical to the repository after testing |

Numeral contrast, calculated from the rendered color in Paper and the token in Graphite: 4.74 and 6.97.

### Screenshots

In `screenshots/`, with **Show inline title** off:

- `t02-paper-reading.png`, `t02-paper-live-preview.png`
- `t02-graphite-reading.png`, `t02-graphite-live-preview.png`, `t02-graphite-source.png`
- `t02-paper-long-title.png`, `t02-paper-no-numeral.png`, `t02-paper-split.png`
- `t02-paper-narrow-reading.png`, `t02-paper-narrow-live-preview.png`

The `Embed Test` note visible in the sidebar was a temporary test note and is not in the repository.

### DevTools findings

- `cssclasses` are added to `.markdown-preview-view` and `.markdown-source-view`.
- Reading View selectors: `.markdown-preview-sizer > .el-h1 > h1`, `.el-p > p` and `[class^="el-"]`. Child selectors keep embedded notes out of the layout.
- Live Preview selectors: `.is-live-preview`, `.cm-line` and `.HyperMD-header-1`. Only padding, border and alignment change, never line margins.
- Numeral: `.callout[data-callout="chapter-number"]`, `.callout-title`, `.callout-title-inner` and `.callout-icon`.
- The numeral shrinks through a container query on the callout, so it follows the pane and not the window.

### Decisions and limitations

- The numeral layout applies only in `dissertation-chapter` notes, as SPEC §4.1 says. `Appendix A` therefore uses both classes.
- A callout with no number shows Obsidian's own default title, "Chapter number".
- Live Preview has more space around the title than Reading View, because it shows the blank source lines.
- The bibliography hanging indent is limited to Reading View, so it does not interfere with editing.

## T03 — Scientific writing components

Same date, app, OS and isolated setup as T01. Fixture: `Scientific Stress Test`. Viewports were up to 9000px tall so that every section rendered.

| Check | Result | Evidence |
|---|---|---|
| AC05 scientific callouts | PASS | All 16 identifiers in SPEC §5.1, other than `chapter-number`, render in both views and modes |
| AC05 folding | PASS | Native note and foldable theorem expanded and collapsed by click; both keep icon and arrow |
| AC05 math, code, Mermaid | PASS | Inline and display math, proof, algorithm, fenced code and diagram all render |
| AC05 copy code | PASS | The button passed the full five-line block to the clipboard call, which was intercepted to leave the system clipboard alone |
| AC06 tables in Reading View | PASS | Three horizontal rules, no vertical rules, authored alignment kept |
| AC06 tables in Live Preview | PASS | Cell edited, `Tab` to the next cell, row added, all undone. Drag handles present |
| AC06 dragging rows or columns | PASS | One row and one column moved with the mouse; alignment followed the column, and undo restored the text |
| AC06 figure and caption | PASS | 640×160 figure scales to a 313px column; captions 13.94px |
| AC06 footnotes and links | PASS | Reference and return arrow jump to each other; a relative Markdown link opened its note |
| AC06 external and wikilink clicks | PASS | The wikilink opened `References`. The external link requested the right address; the request was intercepted, so no browser opened |
| AC06 bibliography | PASS | From T02, not retested |
| AC07 stress | PASS | No note-level sideways scroll at 360px (17 and 24px text), 600px, 1396px (24px text) and in a two-way split, in both views |
| AC08 contrast | PASS | Table below |
| AC08 focus | PASS | Long equation and wide table show a focus ring in both modes |
| Source Mode | PASS | Raw callouts and tables |
| Default theme | PASS | Every authored title and number still shown |
| Note bytes | PASS | All vault notes identical to the repository after testing |

### Contrast

Lowest value across Reading View and Live Preview.

| Text | Paper | Graphite |
|---|---|---|
| Scientific block title | 15.91 | 13.96 |
| Text on example surface | 14.21 | 12.32 |
| Native warning title | 14.31 | 11.93 |
| Caption | 5.74 | 6.97 |
| Footnote marker | 5.74 | 6.97 |
| Dimmest code token | 5.13 | 6.15 |

### UX-001 — long equations

- **Reproduced.** In Reading View, Obsidian does not contain a long equation. In a 360px pane the whole note scrolled sideways by 692px.
- **Fixed in T03.** The equation now scrolls inside its own block, as Live Preview already did.
- **Wider math blocks: tried, not included.** A test style let the equation use a 1227px block instead of the 771px column. In Reading View it fit completely. In Live Preview it fit too, but the note scrolled sideways by 151px. It cannot help when the pane is no wider than the column.
- **Owner decision.** Wider math blocks would change the single-column layout in the SPEC. `dissertation-wide` already gives a whole note the full pane.

### Screenshots

In `screenshots/`. Each long view is split into parts 1 and 2:

- `t03-paper-reading-*.png`, `t03-paper-live-preview-*.png`
- `t03-graphite-reading-*.png`, `t03-graphite-live-preview-*.png`
- `t03-paper-narrow-reading.png`, `t03-paper-narrow-live-preview.png`

### Decisions and limitations

- **T02 regression fixed.** `72ch` was measured in each line's own font, so Live Preview code blocks were narrower than prose. All lines now share the 771px column.
- Syntax highlighting is neutral: keywords are bold, comments and strings are muted.
- Titles of native callouts use the ink color, because the orange warning title was hard to read in Paper. Icons and backgrounds keep their color.
- Live Preview tables keep the native grid, which makes cells easier to edit.
- Long code lines wrap, as they do natively.
- Long inline math wraps at operators (MathJax 4.1.3). A wide inline fraction cannot wrap: in a 360px pane, a 476px fraction made the note scroll sideways by 147px in both views. The README recommends display math for that case. An earlier version of this entry wrongly said inline math never wraps; it had not been measured.
- New selectors: `.callout-content`, `.el-div`, `.el-table`, `.math-block`, `mjx-container`, `.token.keyword`, `.cm-keyword` and `.HyperMD-codeblock`. All were seen in the 1.15.1 DOM or stylesheet.

## Design system documentation

Date: 2026-12-06. Documentation only: no theme, SPEC or vault file changed, and Obsidian was not run.

| Check | Result | Evidence |
|---|---|---|
| Token contrast recalculated | PASS | Matches the T01, T02 and T03 values for the same pairs |
| `manifest.json` parses; no `!important`, `@import` or `url()` in the CSS | PASS | Static check |
| Records compared with task claims | FAIL | Two gaps below |

- **Bibliography (T03, AC06):** the PASS cites T02, but T02 has no such check and there is no capture. Treat it as NOT RUN.
- **Layout classes (T02):** cover, part, abstract, acknowledgments, dedication and paper have sample notes but no recorded check.
- **Inter (T01, AC02):** no installed copy was found. Obsidian ships the font, which explains why it rendered.
- **Line length:** three full lines in `t02-paper-reading.png` hold 93, 100 and 103 characters, with the fallback font.

To close the first two: open `References`, `Title Page`, `Part I`, `Abstract`, `Acknowledgments`, `Dedication` and `Paper` in Reading View and Live Preview, in both modes, and record the result.

## T02 closing run — Source Sans 3

Date: 2026-12-06. Same app, OS and kind of isolated setup as T01, with Source Sans 3.052 (variable) installed by the owner. Text size 17px.

| Check | Result | Evidence |
|---|---|---|
| AC02 preferred font | PASS | Reading View body is Source Sans 3 Regular and H1 is SemiBold. The numeral uses the same family in both views |
| AC02 numeral weight | PASS after fix | 300 rendered exactly like 200. Now a true Light in both views and modes; the numeral's width with the fallback font did not change |
| Column | PASS | 608px. Eleven full lines hold 77 to 88 characters, 82 on average |
| Layout classes | PASS | Bibliography, cover, part, abstract, acknowledgments, dedication, paper and appendix, in both views and modes |
| Cover and part spacing | PASS after fix | Reading View ignored the space above the title. It is now 68px, as in Live Preview |
| AC06 bibliography | PASS | Hanging indent of 25.5px in Reading View, plain lines in Live Preview. Replaces the unsupported T03 entry |
| AC07 stress | PASS | No sideways note scroll at 360 and 1396px, in both views, Paper only |
| Note bytes | PASS | Compared after the main run; all vault notes identical to the repository |

Two CSS changes, both to meet the SPEC:

- `font-variation-settings: "wght" 300` on the chapter numeral.
- Padding instead of top margin on cover and part titles, because Obsidian removes the top margin of the first heading.

Notes:

- The "Design system documentation" gaps about bibliography and layout classes are closed.
- The narrower column makes long equations scroll sooner, which matters for UX-001.
- Typing, undo and focus were not repeated, since neither change touches them.
- The `Measure Test` note in the sidebar was temporary and is not in the repository.

Screenshots: `t02-source-sans-{paper,graphite}-{reading,live-preview}.png`, `t02-source-sans-{paper,graphite}-layouts.png` (assembled from 16 real captures each, Reading View on the left) and `t03-source-sans-paper-reading.png` (cropped).

## T04 — Starter vault and personal-use release

- Date: 2026-12-06
- App: Obsidian 1.15.1 (Electron 43.8.9), macOS 27.2.1, Apple Silicon
- Vault: fresh copy of `example-vault/` with no settings, community plugins off
- Network: all traffic sent to a dead proxy for the whole run
- Viewports: 1440×900 and 404×900 (a 360px pane), taller when a full note had to render

The app ran as a second instance with its own profile. Clicks and typing were sent as DevTools input events. Theme, color mode, font size and layout settings were changed through the app's internal functions, not by clicking in Settings; T01 covers those controls.

| Check | Result | Evidence |
|---|---|---|
| AC01 install, modes, reopen, offline | PASS | Theme, mode and 17px kept after reopening, once in each mode |
| AC02 fonts, size, zoom | PASS | Source Sans 3 from the T02 closing run. Sizes 12, 17, 24 and 30px; zoom -1, 0 and 2 |
| AC03 chapter | PASS | Numeral edited to `1`, `12`, `100`, `IV` and `A` in Live Preview, always flush right and above the title. 72px, or 51px in a 360px pane |
| AC04 editing | PASS | Accented typing, undo, redo, selection, select all, bold and find, in Live Preview and Source Mode |
| AC04 navigation | PASS | Outline click moved to 2.2. Both sidebars collapsed and reopened |
| AC05 scientific blocks | PASS | All types render, with 14 formulas and the diagram. Note and theorem fold and unfold in both views. Copy passed all five lines to an intercepted clipboard call |
| AC06 tables, figures, notes | PASS | Cell edited, row added, all undone. Figure keeps its proportions. Footnote link and return arrow work, and so do both kinds of internal link |
| AC07 widths | PASS | No sideways note scroll in 24 combinations: four text sizes, panes of 360, 600 and 1396px, both views. Same in a two-way split |
| AC08 contrast | PASS | Lowest visible text in Reading View: 5.13 in Paper and 6.15 in Graphite, apart from the large numeral at 4.74 in Paper |
| AC08 focus | PASS | Equations, table, links, footnotes, checkboxes and properties show a ring in both modes |
| AC09 links | PASS | All 14 links in `Contents` clicked. Every internal link resolves, except the two left unresolved on purpose |
| AC09 template | PASS | Chapter template inserted with the native Templates plugin; the note matches the template |
| AC09 Default theme | PASS | Every label and number shown; figure and table load |
| AC10 uninstall | PASS | Theme folder removed and app reopened with Default. All vault files identical to the repository, after deleting the template test note |
| AC11 manifest, CSS, network | PASS | JSON parses; no `!important`, `@import` or `url()`. The only remote request was the test probe, which failed |
| AC11 documents | PASS | READMEs updated; `screenshot.png` is a real capture |
| Windows, Linux, mobile, real IME | NOT RUN | Not available |

**Verdict: ready for personal use on the tested Mac.** Not ready for public release: the manifest author is a placeholder and there is no license.

### Notes

- Not repeated from T03: dragging table rows and columns, and clicking an external link.
- Live Preview contrast was scanned too. The scan reported hidden syntax characters as 1.0, so T03 remains the reference there.
- Known limit: a wide inline fraction can still make a narrow note scroll sideways.
- An early run typed into Obsidian's hover preview by mistake and changed two notes in the disposable vault. The vault was restored and the affected checks were repeated.
- The task files are in the repository root, so the `tasks/` links in `TASKS.md` do not resolve. They were left where the owner put them.

### Screenshots

`t04-paper-introduction.png` (same as `screenshot.png`), `t04-graphite-introduction.png`, `t04-paper-contents.png`, `t04-graphite-live-preview.png` and `t04-default-theme.png`. The `08 From Template` note in some of them was temporary.

## v1.0 closing audit

Date: 2026-12-06. Same app, OS and isolated setup as T04. `theme.css` was not changed (SHA-1 `6153e8bb`, 377 lines). This section closes gaps left by earlier runs.

| Check | Result | Evidence |
|---|---|---|
| Body font in all modes | PASS | Source Sans 3 Regular in Reading View, Live Preview and Source Mode. Only Reading View had been confirmed |
| Interface and code fonts | PASS | Inter Variable and JetBrains Mono |
| Table row and column drag | PASS | One of each moved, alignment followed, undo restored the text |
| External link | PASS | Click requested the right address; the request was intercepted |
| Contrast, Live Preview and Source Mode | PASS | Lowest text: 5.13 in Paper, 6.15 in Graphite. The large numeral is 4.74 in Paper |
| Embedded notes | PASS | Host and embedded note each keep their own layout, in both directions |
| Appendix class alone | As designed | Title rule shown; the numeral stays at 17px without the chapter class |
| Callout with no number | Known limit | Shows "Chapter number" |
| Wide inline math at 360px | **Known limit, wider than recorded** | `\dfrac`, a square root and `\left( … \right)` made the note scroll sideways by 215 to 225px. Two ordinary `\frac` formulas fit |
| Note bytes | PASS | Vault identical to the repository after the main audit run |
| Owner's vault | Installed, NOT TESTED | Theme files identical to the repository. Activation, plugins and snippets were not checked |
| Local links in documents | PASS after fix | The four task links in `TASKS.md` pointed to a missing folder |

### Final acceptance matrix

| ID | Result | Main evidence | Limits |
|---|---|---|---|
| AC01 | PASS | T01, T04 | |
| AC02 | PASS | T02 closing run, T04, this audit | 17px is a setting, not a theme default |
| AC03 | PASS | T02, T04 | |
| AC04 | PASS | T01, T02, T04 | Real input methods (IME) not tested |
| AC05 | PASS | T03, T04 | |
| AC06 | PASS | T03, T02 closing run, this audit | Wide inline math can scroll the note |
| AC07 | PASS | T02, T03, T04 | Passes for ordinary prose and the stress note, not for wide inline math |
| AC08 | PASS | T01, T03, T04, this audit | High-contrast mode not tested |
| AC09 | PASS | T04 | |
| AC10 | PASS | T04 | |
| AC11 | PASS | T01, T04 | Author is a placeholder and there is no license |

Earlier entries stay as written. Where they disagree with this section, this section is current.

## Public release preparation

Date: 2026-12-06. No theme change, and Obsidian was not run.

- The owner chose the MIT license and the author name Theodoro. `LICENSE` and `manifest.json` are updated, which closes the AC11 limit in the matrix above.
- `screenshot.png` is the same T04 capture, reduced to 512×288.
- The README now names every kind of inline math that does not wrap.

## v1.1 specification

Date: 2026-12-06. Documentation only: `theme.css`, `manifest.json` and the vault did not change, and Obsidian was not run.

| Check | Result | Evidence |
|---|---|---|
| Release matches the repository | PASS | SHA-256 of `theme.css` and `manifest.json` in GitHub release `1.0.0` equals the local files |
| Token contrast recalculated | PASS | 13 of the 14 pairs in `TOKENS.md` match. `on-accent` on `accent` was not repeated; its colors are the same as `accent` on `canvas` |
| Local links in documents | PASS | 61 links and their anchors resolve, vault excluded |
| AC12 to AC17 | NOT RUN | v1.1 has not started |

Found while reading the fixtures:

- The stress note has no long inference rule, which is the case UX-001 describes. T07 adds one.
- `pipeline.svg` has white space of its own, so it exaggerates the gap above its caption.

## T05: preparation

Date: 2026-12-06. Obsidian 1.15.1, macOS 27.2.1, 17px text, isolated instance with a copy of `example-vault/`. `theme.css` did not change. The owner's vault was only read (settings and plugin files, no notes).

| Check | Result | Evidence |
|---|---|---|
| Width snippet | PASS | Column 608px without it and 541px with it. Prose and code match in both rendered views, and the stress note does not scroll sideways |
| Numeral at 64ch | PASS after fix | The first snippet shrank it in a wide pane. Now 72px in a 1396px pane and 51px in a 360px pane, in both rendered views |
| Theme School 0.2.1, **Live on** | **CONFLICT** | With an unedited preset, it sets 47 variables inline on `body`: 700px column, 16px text, system font, purple accent. The width snippet has no effect |
| Owner's vault, settings | Conflict likely | Dissertation is selected and identical to `1.0.0`, but Theme School is enabled with **Live on**. Its effect there was not observed |
| Other two plugins | No conflict found | Stylesheets read; not run |
| Real-vault steps 1 to 4, writing sessions | NOT RUN | Owner |
| Note bytes | PASS | Disposable notes identical to the repository |

If Theme School was on when UX-001 was noticed, the theme was not being shown as designed. T05 should confirm the observation without it.

## T05: real vault

Date: 2026-12-07. Obsidian 1.15.1. Evidence: one capture from the owner, who replied "OK". It shows manuscript text, so it is not stored here.

| Check | Result | Evidence |
|---|---|---|
| Theme School conflict | Closed | The plugin is no longer installed (settings read) |
| Long note in Paper | PASS | Source Sans 3, neutral colors, a column of about 608px and 28px leading, which matches 17px text |
| Plugins still on | No conflict seen | Latex Suite and Typeset |
| Long note in Graphite; accents, dead keys and undo | NOT CONFIRMED | Not visible in the capture |
| `\not\models` | Host defect | The slash is misplaced in Dissertation and in Default, reproduced in an isolated vault. `\nvDash` is correct |
| Writing sessions | 0 of 5 logged | |

## T09: spacing that shows what belongs together

- Date: 2026-12-07
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus a temporary `Caption Test` note. Isolated instance, offline
- Change: two rules in `theme.css`, Reading View only

Gaps in pixels, from box edges:

| Caption below | Above, before | Above, now | Below, before | Below, now |
|---|---|---|---|---|
| Table 99.1 (stress note) | 27.5 | 17 | 27.5 | 47.6 |
| Figure 99.1 (stress note) | 13.9 | 13.6 | 13.9 | 34 |
| Mermaid diagram | 13.9 | 3.4, plus the diagram's own padding | 13.9 | 34 |
| Code block | 15 | 15 | 13.9 | 34 |
| Wide table, from its last rule | 42.5 | 32 | 13.9 | 34 |
| Wide table, from its scroll area | 13.9 | 3.4 | 13.9 | 34 |

| Check | Result | Evidence |
|---|---|---|
| AC16 captions | PASS | The gap above is at most half the gap below for both captions in the stress note |
| AC16 wide table | PASS | The caption does not touch the scrollbar. Measured from the last rule, the gap is not half, because the scrollbar takes 15px |
| AC16 titles | PASS | 28px in `Paper` (was 13.6) and `References` (was 8.5). Chapter, appendix, part, cover, abstract, acknowledgments and ordinary titles did not change |
| AC16 Live Preview | PASS | All gaps unchanged. Paper captures are identical; Graphite differs by 27 pixels, at most 4 of 255 levels |
| K1 source | PASS | All notes identical to the originals after testing |
| K2 editing | PASS | Accented text, undo, redo and selection in a caption, in Live Preview and Source Mode |
| K3 width | PASS | No sideways note scroll in panes of 360 and 1396px, at 17 and 24px text, in both rendered views. See the [correction](#correction-text-sizes-in-t09-to-t15) |
| K4 appearance | PASS | Captures below, in both views and modes |
| K5 isolation | PASS | Ordinary title and embedded chapter unchanged. An embedded paper gets the new title gap, as expected |
| K6 access | PASS | The wide table shows its focus ring in both modes, and the ring does not cover the caption. No color changed |
| K7 fallback | PASS | Every caption and number shown in Default; no `!important`, `@import` or `url()` |

The first try (no margin above, 28px below) was replaced: the caption touched the scroll area of a wide table, and the code block missed the limit by 1px.

Screenshots, assembled from real captures with the old version on the left: `t09-{paper,graphite}-reading-before-after.png` and `t09-{paper,graphite}-live-preview-before-after.png`. Also `t09-{paper,graphite}-titles.png` (each note in Reading View, then Live Preview) and `t09-focus.png`.

## T11: numbered equations stay in the column

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus a temporary `Math Probe` note. Isolated instance, offline
- Change: one rule and one focus selector in `theme.css`, and two numbered equations in the stress note

Sideways scroll of the note in Reading View:

| Note and pane | Before | Now |
|---|---|---|
| Stress note, 360px | 519px | 0 |
| Stress note, 1396px | 0; the equation ran 240px past the column | 0; the equation stays in the column |

| Check | Result | Evidence |
|---|---|---|
| AC18 width | PASS | No sideways scroll at 360 and 1396px, in both rendered views |
| AC18 scrollbar and number | PASS | One scrollbar. At the end of the scroll, (99.2) is fully visible |
| AC18 keyboard | PASS | Tab reaches the wide equation, the arrow keys scroll it, and the short one is skipped, as before |
| AC18 callout | PASS | A wide numbered equation in a theorem scrolls by itself. Before, the whole block scrolled |
| AC18 nothing else moves | PASS | Every section of the stress note has the same position and height, to 0.1px |
| K1 source | PASS | All notes identical to the originals after testing |
| K2 editing | PASS | Accented text, undo, redo and selection inside the equation, in Live Preview and Source Mode. A click opens its source |
| K3 width | PASS | Also at 24px text. See the [correction](#correction-text-sizes-in-t09-to-t15) |
| K4 appearance | PASS | Captures below. Live Preview is pixel-identical in both modes |
| K5 isolation | PASS, one difference | The fix applies to every note, as §3.3 requires. In Live Preview, an embedded note gets 12px more above a wide numbered equation, and 15px for its scrollbar. `Ordinary Note` was not opened; it has no math |
| K6 access | PASS | Focus ring visible in both modes. No color changed |
| K7 fallback | PASS | Both numbers shown in Default; no `!important`, `@import` or `url()` |

**Known limit:** the number of a wide equation is out of view until the reader scrolls.

Two earlier versions were replaced, because short numbered equations became extra Tab stops.

Screenshots, from real captures with the old version on the left: `t11-{paper,graphite}-reading-before-after.png` and `t11-{paper,graphite}-live-preview-before-after.png`. Also `t11-focus.png` (Paper, then Graphite).

The same session tried the ideas behind T12 to T14 in a temporary snippet. Those are prototypes, not results; AC19 to AC21 are NOT RUN.

## T12: paper opening

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus temporary notes for folding and embedding. Isolated instance, offline
- Change: `authors` and `abstract` blocks and smaller H2 and H3 in paper notes; a longer `Paper` fixture; a new `Templates/Paper.md`

| Level in a paper | Before | Now |
|---|---|---|
| Title | 29.9px | 29.9px |
| H2 | 25px | 21.3px |
| H3 | 20.1px | 18.4px |
| H4 and body | 17px | 17px |
| Abstract | 17px | 16px |

| Check | Result | Evidence |
|---|---|---|
| AC19 no box or icon | PASS | Both blocks, both views and modes. A foldable abstract keeps its icon and control, like other blocks |
| AC19 hierarchy | PASS | Sizes above, the same at 360 and 1396px |
| AC19 contrast | PASS | Lowest: 5.74 in Paper and 6.97 in Graphite, for the affiliation |
| AC19 outside papers | PASS | `abstract` and `authors` stay native in an ordinary note |
| AC19 Default | PASS | Names, institution and abstract are readable |
| K1 source | PASS | All notes identical to the originals after testing |
| K2 editing | PASS | One odd result came from the test itself; see below |
| K3 width | PASS | `Paper` at 360 and 1396px, with 12, 17 and 24px text, in both rendered views. See the [correction](#correction-text-sizes-in-t09-to-t15) |
| K4 appearance | PASS | Captures below |
| K5 isolation | PASS | Seven other notes, the stress note included, have identical positions, sizes and colors in both rendered views |
| K6 access | PASS | Contrast above. Focus rules did not change |
| K7 fallback | PASS | No `!important`, `@import` or `url()` |
| Template | PASS | Inserted with the native Templates plugin; the note matches the template |

**Odd result, probably explained in T13.** Once, scripted typing in the author names gave an unexpected text, which the script did not record. In T13 the same symptom came from a test window without keyboard focus, in the Default theme too.

**Known limit:** an ordinary note embedded in a paper shows its `abstract` and `authors` in the paper style, because it inherits from the host, as heading sizes already do.

Screenshots, from real captures with the old version on the left: `t12-{paper,graphite}-reading-before-after.png` and `t12-{paper,graphite}-live-preview-before-after.png`. Also `t12-narrow.png`, at 360px (Paper, then Graphite; Reading View, then Live Preview).

## T13: theorem and proof rhythm

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus a temporary `T13 Probe` note. Isolated instance, offline
- Change: two rules in `theme.css`, replacing one from T12, and three proofs in the stress note

Gap between a label and its text, the same at 360 and 1396px:

| Block | Before | Now |
|---|---|---|
| Text blocks | 13.6px | 4.3px |
| Algorithm with code | 15px | 4.3px |
| Block that starts with display math, Reading View | 13.6px | 11.9px, the margin of the equation |
| Caption and native callouts | 13.6px | 13.6px |
| Between two paragraphs, for comparison | 13.6px | 13.6px |

| Check | Result | Evidence |
|---|---|---|
| AC20 labels | PASS | Table above, for all block types, in both rendered views |
| AC20 mark | PASS | 0px from the right edge and level with the last line, in both rendered views. Also right on a line of its own. In a last equation, `\tag*` puts it there without our CSS |
| AC20 only the mark | PASS | Another formula, a mark in an earlier paragraph, a native note and text outside a proof are not affected |
| AC20 mark does not fit | PASS | It moves to the next line, without overlap, in both rendered views |
| AC20 fallback | PASS | With `data-latex` removed, the mark returns to the text |
| K1 source | PASS | Notes identical to the originals after the checks in this table. See **Stray input** |
| K2 editing | PASS | Accented text, undo, redo and selection in a proof, a label and a theorem, in Live Preview and Source Mode. Clicking the mark opens its source |
| K3 width | PASS | Stress note at 360 and 1396px, with 12, 17 and 24px text, in both rendered views. See the [correction](#correction-text-sizes-in-t09-to-t15) |
| K4 appearance | PASS | Captures below |
| K5 isolation | PASS | Seven notes with no scientific block except captions have identical positions, sizes and colors. `Paper` changes as expected |
| K6 access | PASS | No color or focus rule changed. A folded proof opens |
| K7 fallback | PASS | Every mark shown in Default; no `!important`, `@import` or `url()` |

**Focus and scripted typing.** The app was started 12 times, four per theme. The first scripted edit went after the block in 3 of 4 starts with Default, 4 of 4 with the T12 theme and 4 of 4 with this one, always in a window without focus. All 25 edits with focus were right, so the cause is the test and not the theme.

**Stray input.** During those runs, the characters `ldes:` appeared in the disposable copy. No script types them. They were probably typed by a person while the test window had focus. No repository file was affected.

**Known limit:** if the last paragraph of a proof has text after `$\square$`, the mark still moves right, because CSS cannot see that text.

Screenshots, from real captures with the old version on the left: `t13-{paper,graphite}-reading-before-after.png` and `t13-{paper,graphite}-live-preview-before-after.png`. Also `t13-narrow.png`, at 360px (Paper, then Graphite; Reading View, then Live Preview), and `t13-mark-next-line.png`.

## T14: references, equations and algorithms

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus a temporary note with 14 link formats. Isolated instance, offline
- Change: documentation, examples in `Paper` and identifiers in `References`. `theme.css` did not change

| Check | Result | Evidence |
|---|---|---|
| AC21 hover | PASS | All 7 links in `Paper` show the right target, in both rendered views, in Dissertation and in Default. Live Preview was tested with Cmd held |
| AC21 click | PASS | All 7 open the right note and highlight the target, in view, in both themes. Tested in Reading View |
| AC21 identifiers hidden | PASS | None visible in Reading View |
| Figure identifier | PASS | Hover and click, in the temporary note |
| Width | PASS | `Paper` does not scroll sideways at 360 and 1396px, in both rendered views |
| Note bytes | PASS | All notes identical to the originals after testing |
| Paper template | NOT RUN | The mark moved to the last line, as documented. The template was not inserted again |
| Ctrl on Windows and Linux; other Markdown tools | NOT RUN | Not available |

Citation formats that were rejected:

| Source | Problem |
|---|---|
| `[[References#^author-a\|[1]]]` | The closing bracket stays outside the link |
| `[[[References#^author-a\|1]]]` | The link points to a note that does not exist |
| `[[1](…), [2](…)]` | Live Preview shows the raw source. Escaping the outer brackets fixes it |

**About the test.** Several hover runs found no preview at all, and later runs with a longer wait found all of them. The wait is the likely cause, but it was not isolated.

Screenshots: `t14-hover.png` (Paper, then Graphite) and `t14-{paper,graphite}-references.png` (Reading View, then Live Preview).

## Release 1.1.0

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus the temporary T14 note. Theme folder deleted and installed again from `manifest.json` and `theme.css`

| Check | Result | Evidence |
|---|---|---|
| Version | PASS | Obsidian lists Dissertation 1.1.0 |
| Width and content | PASS | 28 notes, in both rendered views and both modes, at 360 and 1396px: none is empty or scrolls sideways |
| Paper template | PASS | Opened in Reading View; the proof mark is flush right. It was not inserted through the Templates command again |
| Note bytes | PASS | All notes identical after testing |
| T05 writing sessions | NOT RUN | 0 of 5 logged. The owner chose to release first |
| Windows, Linux, mobile | NOT RUN | Not available |

On the same day, the co-author lines were removed from all commit messages, so commit hashes changed and tag `1.0.0` moved to `ff324bb`. The files in every commit are the same.

### Public images

Captured on 2026-12-12 from release 1.1.0, in the same setup, in Reading View. The text comes from three demo notes that exist only in the disposable vault.

- `screenshots/*.png`: 1200×800, reduced from captures at twice the size. The status bar is cropped out.
- `screenshot.png`: 1024×576, twice the size Obsidian recommends (512×288), so it stays sharp. It joins two captures of the same note, Paper on the left and Graphite on the right. The theme page crops the cover to about 3:2, so the side margins are wide. The first version, at 512×288, lost the numeral and the start of each line.

## T15: warnings from the directory review

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus four temporary notes. Isolated instance, offline
- Change: `theme.css` only. The look should stay the same

The review of 1.1.0 had no errors and four warnings:

| Warning | Change |
|---|---|
| `:has` (2 places) | The proof mark floats by itself, and every display equation in Reading View scrolls in its block |
| `mjx-container`, `mjx-math` | The class `.MathJax` and the attribute `data-latex`, on the same elements |
| `text-indent` | An empty `::before` with a negative margin |

| Check | Result | Evidence |
|---|---|---|
| Layout | PASS | 31 notes, in both rendered views, at 360 and 1396px, compared before and after. Text, blocks, tables and the mark have the same position and size, to 0.1px. Only inner MathJax boxes differ |
| Captures | PASS | Remaining differences are the tab title and text smoothing. One old capture, `03 Related Work`, came out corrupted; its measurements match |
| Wide equations | PASS | At both widths the note does not scroll sideways, the equation scrolls to its end, and no vertical bar appears |
| Keyboard | PASS | Tab stops only at the same two wide equations, the arrow keys scroll them, and the focus ring shows in both modes |
| Proof mark | PASS | 0px from the right edge in both rendered views. Without `data-latex` it stays inline |
| K2 editing | PASS | Accented text, undo, redo and selection, in Live Preview and Source Mode |
| K3 width | PASS | Stress note at 12, 17 and 24px text. See the [correction](#correction-text-sizes-in-t09-to-t15) |
| K7 fallback | PASS | Every proof mark shows in Default |
| Note bytes | PASS | All notes identical after testing |
| Directory review | PASS | The public page shows 1.1.1 as "Passed"; 1.1.0 was "Satisfactory" |

Screenshot: `t15-focus.png` (Paper, then Graphite).

## T16: PDF export

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus temporary notes with many page breaks. Isolated instance, offline
- Method: Obsidian's own PDF export, started by a script without the save dialog. Pages were viewed as images, and their text was checked by a script

| Check | Result | Evidence |
|---|---|---|
| AC22 layouts | PASS | Title page, dedication, chapter, appendix, part, paper and references, at A4 |
| AC22 breaks | PASS | 14 PDFs, 48 pages: no section heading or label ends a page, and no caption starts one. Also at Letter, for the long note |
| AC22 long blocks | PASS | A table of 55 rows, a proof of two pages, and an example and an algorithm of 60 steps: no empty page |
| AC22 wide content | PASS | In Landscape at 95%, the 12-column table and both long equations are complete. In portrait at 100% they are still cut, with a visible scrollbar |
| AC22 Graphite | PASS | White page, black text |
| AC22 screen | PASS | Stress note: same position and size for every block, in both rendered views, at 360 and 1396px |
| Note bytes | PASS | All notes identical after testing |
| Printing on paper, A3, A5, Legal, mobile export | NOT RUN | |

Earlier versions were replaced. Keeping every table whole left the first page empty when a long table followed the title. Hiding the scrollbar cut long equations without any sign.

**Known limits.** If an algorithm longer than a page comes right after the title, the title stays alone on the first page. A section heading right below another has a little more space than on screen.

Screenshots, old then new for each page: `t16-paper-references-before-after.png` and `t16-breaks-before-after.png`.

## T08: numerals for appendices and parts

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`. Isolated instance, offline

| Check | Result | Evidence |
|---|---|---|
| AC15 numeral | PASS | `A` and `I` with only their own class: 72.1px in a 1396px pane and 51px in a 360px pane, weight 300, aligned to the right edge, in both views |
| AC15 both classes | PASS | Chapter plus appendix: same sizes and positions as before, in 4 views |
| AC15 no numeral | PASS | Plain appendix and `Part I`: same sizes and positions as before, in 4 views |
| AC15 gap in a part | PASS | Live Preview: 41.6px, as in a chapter. Reading View: 6.6px, against 8.6px in a chapter. Before the fix it was 96 and 74.6px |
| AC15 Outline and click | PASS | Headings list only the title. Clicking the numeral opens its source, and the title keeps its spacing |
| K1 | PASS | The theme changed no note. Only the extra class in `Appendix A` was removed by hand |
| K2 | PASS | Accented typing, undo, redo and selection in numeral and title, in Live Preview and Source Mode |
| K3 | PASS | No sideways scroll at 360 and 1396px in either view, stress note included |
| K4 | PASS | `t08-numerals-paper.png`, `t08-numerals-graphite.png` |
| K5 | PASS | In an ordinary note the callout stays at 17px. An embedded part shows its numeral, as an embedded chapter does |
| K6 | PASS | No color or focus rule changed |
| K7 | PASS | Numeral and title are readable in Default |
| PDF | PASS | Appendix and part exported at A4, with the same opening as on screen |

The 2px left in Reading View come from the larger title font of a part.

**Known limit.** The smaller space applies after any callout right above a part title, not only a numeral, because CSS cannot tell them apart there without `:has()`, which the directory review flags.

## T10: chapter titles in narrow panes

- Date: 2026-12-12
- App: Obsidian 1.15.1, macOS 27.2.1, Source Sans 3 at 17px
- Vault: disposable copy of `example-vault/`, plus a chapter of 908 lines. Isolated instance, offline

| Check | Result | Evidence |
|---|---|---|
| Starting point | Confirmed | In Source Sans 3, the long title filled five lines at 36px and still outweighed the 51px numeral |
| Editor risk | PASS | Same results before and after, at 360 and 1396px: click position, selection, accented typing, undo, redo, 30 lines of arrow keys, scrolling to the end, and width of wide tables |
| AC17 narrow | PASS | Title 28.9px (1.7em) in four lines, numeral 51px, in both views. Appendix too |
| AC17 split | PASS | One window, panes of 1008 and 432px: 36 and 28.9px |
| AC17 switch | PASS | Title and numeral change at the same width in Reading View, and within 16px in Live Preview, at 12, 17, 24 and 30px text |
| AC17 wide | PASS | 36px at 1396px |
| AC17 text sizes | PASS | No overlap at 12, 17, 24 and 30px |
| K1 | PASS | All notes identical after testing |
| K2 | PASS | Also typed in the title itself, in Live Preview and Source Mode |
| K3 | PASS | 8 notes, 4 text sizes, panes of 360 and 1396px, both views: 128 views with no sideways scroll |
| K4 | PASS | `t10-titles-{paper,graphite}.png`, `t10-split.png`. In the Paper file, the old version comes before each narrow capture |
| K5 | PASS | Paper, part and bibliography titles unchanged. A chapter embedded in an ordinary note keeps 36px |
| K6 | PASS | No color or focus rule changed |
| K7 | PASS | Numeral and title are readable in Default |
| PDF | PASS | The five pages of the stress note are identical to those of T16 |

**Known limits.** Source Mode keeps 36px, because the numeral is plain text there. Hover previews and embedded chapters also keep it.

## Correction: text sizes in T09 to T15

Found on 2026-12-12, during T10. The scripts for T11, T12, T13 and T15 changed the text size through a setting that Obsidian ignores after its first start. Their checks at 12 and 24px really ran at 17px, so those results were not valid when recorded. The script for T09 was not kept, so its 24px result is also in doubt.

All were repeated with the current theme, this time reading the rendered size in every view. The stress note, `Paper`, `References` and five other notes have no sideways scroll at 12, 17, 24 and 30px, in panes of 360 and 1396px, in both rendered views. The stress note also passes at 600px. **Result: PASS.**

## Release 1.2.0

- Date: 2026-12-12
- Content: T08, T10 and T16

| Check | Result | Evidence |
|---|---|---|
| Directory review of the branch | PASS | **Review branch** on `feat/t10-narrow-titles`, commit `27c3451`, run and reported by the owner |
| Files since that review | PASS | `theme.css` is the same; `manifest.json` changed only its version |
