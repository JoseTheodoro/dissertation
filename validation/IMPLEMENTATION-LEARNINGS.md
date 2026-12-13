# Implementation learnings: T01 to T04

Technical knowledge from building the theme. Written on 2026-12-06 when T03 closed and updated the same day for v1.0. Everything here was seen in Obsidian 1.15.1 (Electron 43.8.9, MathJax 4.1.3) on macOS 27.2.1, unless it says otherwise.

Each finding uses one of five labels:

- **Observed fact:** measured or seen in the app, its DOM or its stylesheet.
- **Validated decision:** a choice we made, with a test that supports it.
- **Hypothesis:** a belief or design preference that has not been tested.
- **Technical limitation:** something Obsidian, MathJax or CSS does not let the theme change.
- **Unresolved issue:** a known gap that needs work or an owner decision.

Tables without a label column hold observed facts. Line numbers refer to [`theme.css`](../theme.css) at 377 lines. Test results are in [`results.md`](results.md), captures are in [`screenshots/`](screenshots/), and the release view is in [`V1.0-RETROSPECTIVE.md`](../docs/V1.0-RETROSPECTIVE.md).

## The five lessons that matter most

1. Obsidian's variables cover most of the theme. Most selectors exist for layout, focus and contrast gaps.
2. The same Markdown produces two different DOMs, so most layout rules are written twice.
3. A length in `ch` or `em` means something different in each element. This caused one regression and nearly caused a second.
4. Reading View does not contain long equations. This is the cause of the sideways scroll behind [UX-001](../UX-LEARNINGS.md).
5. Claims made without measuring were the least reliable part of the work (see 8.2).

## 1. Architecture and design decisions

**1.1 Private tokens feed native variables.** `--diss-*` tokens hold the palette, and native variables point to them (lines 1–87).
- Validated decision: both modes share one mapping block. Contrast was measured on the rendered result, not only on the tokens.

**1.2 The accent is set as HSL.** (lines 15–40)
- Observed fact: the accent picker writes `--accent-h`, `--accent-s` and `--accent-l` inline on `body`.
- Validated decision: setting the same three variables keeps the picker working. A dark purple and a yellow accent both kept readable button labels in each mode.

**1.3 Layout depends on `cssclasses`, never on file names or metadata.**
- Validated decision: an ordinary note gets no chapter styling, and neither does the host of an embedded chapter. The embedded chapter keeps its own look, because Obsidian puts the class on the embedded view (results, v1.0 audit).

**1.4 The chapter numeral is a title-only callout.** (lines 173–205)
- Observed fact: both rendered views produce the same markup, with no empty content block.
- Validated decision: the number stays editable, appears under the Default theme and is absent from the Outline.

**1.5 The numeral responds to the pane, not the window.**
- Validated decision: a container query on the callout gives 51px in panes up to 600px and 72px in wide ones, including splits.
- Validated decision (T10, 2026-12-12): the title needs an ancestor as its container. It is the element that carries the note class: `.markdown-preview-view` in Reading View and `.markdown-source-view` in Live Preview. Both sit outside `.cm-editor`.
- Observed fact: cursor, click, selection, typing, undo, scrolling and wide tables gave the same results with and without that container, in a chapter of 908 lines. Obsidian's own container queries for properties and Bases have nearer containers, so they did not change.
- Technical limitation: hover previews, PDF export and a chapter embedded in an ordinary note have no such container, so their title keeps 2.12em.

**1.6 Scientific blocks share one neutral base.** (lines 259–328) Three small variations sit on top: side rule, surface and caption.
- Validated decision: all 16 block types are readable in both views and modes.
- Hypothesis: the lighter and darker side rules are enough to tell formal results from research statements. No reader has tested this.

**1.7 Live Preview tables keep the native grid.** (lines 336–351)
- Validated decision: cell editing, adding a row and dragging rows and columns all work, and undo restores the text.
- Hypothesis: the grid makes empty cells easier to find than horizontal rules alone.

## 2. Specification versus implementation

| SPEC | Implementation | Reason | Status |
|---|---|---|---|
| §3.2: manuscript at 17px | Recommended in the README | Obsidian always sets the size inline | Technical limitation |
| §3.2: paragraph spacing `0.8em` | `0.8rem` | `em` would grow with each heading | Validated decision |
| §3.2: Source Sans 3 | Rendered in all three modes | Installed by the owner after T03 | Validated decision |
| §3.2: numeral weight 300 | Weight axis set directly (line 185) | Obsidian rendered 300 as 200 | Validated decision |
| §4.2: part spacing | Padding, not margin (lines 230–234) | Obsidian removes the first heading's top margin | Validated decision |
| §3.1: muted is the only secondary text color | Also used for `--text-faint` | Native faint gray is about 2.3:1 on white | Validated decision |
| §3.1: selection color | Kept; selected text switches to ink | Muted text measured 4.43 and 4.05 on it | Validated decision |
| §4.2: appendix | Needs the chapter class too for a numeral | §4.1 limits the numeral to chapter notes | Unresolved issue: owner may revise the SPEC |
| §4.2: part with optional Roman numeral | Number typed in the heading | Same limit as above | Unresolved issue: owner may revise the SPEC |
| §4.2: bibliography hanging indent | Reading View only | Avoids touching editable lines | Hypothesis: an editor version was never tried |
| §5.1: built-in callouts keep native semantics | Titles use ink; icon and background keep color | Orange title was hard to read in Paper | Validated decision |
| §5.2: syntax colors | Neutral; keywords bold | Legibility on the code surface | Contrast is validated; usefulness while coding is a hypothesis |
| §7: separate responsive section | Responsive rules sit beside what they change | Only one query exists | Observed fact |
| §2: `tasks/` | T01 to T04 are in the root; v1.1 tasks are in `tasks/` | The owner put the first four there | Unresolved issue |

## 3. Obsidian limitations

**3.1 A theme cannot set the default font size.**
- Technical limitation: the app writes `--font-text-size` on `body` at startup. The value is kept in local storage per device, and the vault's `baseFontSize` is only read when that is empty.

**3.2 Reading View lets long equations escape.**
- Technical limitation: without our rule, the test equation made the whole note scroll 692px sideways in a 360px pane. Live Preview contains it natively.

**3.3 Focus outlines are reset globally.**
- Technical limitation: the app has `:focus { outline: none }`. It restores a ring for buttons and inputs, but not for links or scrollable blocks.
- Validated decision: lines 101–106 restore it.

**3.4 Reading View renders only the visible sections.**
- Technical limitation: elements further down are missing from the DOM until scrolled to. This affects tests, and also any CSS that relies on neighboring sections.

**3.5 Editing a table rewrites its Markdown.**
- Technical limitation: changing one cell realigned every row of that table. This is native behavior, and one undo sequence restored the original.

**3.6 Settings opens in its own window.**
- Technical limitation: the theme applies there too, but scripts looking in the main document find nothing.

**3.7 A callout with no title gets a default one.**
- Technical limitation: `> [!chapter-number]` with no number shows "Chapter number".

**3.8 Light weights of a variable font can be wrong.**
- Technical limitation: with the variable Source Sans 3, every weight from 200 to 399 rendered as 200. Weights from 400 up were distinct.
- Validated decision: `font-variation-settings: "wght" 300` gives a true Light, and did not change the numeral's width in the system font.
- Hypothesis: static font files would not need this. They were not tested.

**3.9 The first heading loses its top margin.**
- Technical limitation: in Reading View, a top margin on the first H1 computes to 0. Padding works.
- Technical limitation (T16, 2026-12-12): PDF export builds another DOM, `.print > .markdown-preview-view > div`, without `.markdown-preview-sizer` or the `.el-*` classes. Layout rules need a selector for it.
- Observed fact: with `break-after: avoid` on H1, a long unbreakable block after the title left the first page empty.

## 4. Selectors and variables

### Reliable

| Item | Why |
|---|---|
| `--background-*`, `--text-*`, `--interactive-*`, `--link-*`, `--nav-item-*` | Worked as named in every surface tested |
| `--font-text-theme`, `--font-interface-theme`, `--font-monospace-theme` | The user's own font choice comes first in the stack |
| `--h1-size` to `--h6-size`, with weights and line heights | Same result in Reading View, Live Preview and Source Mode |
| `--file-margins-x` with a percentage | Resolves against the pane, so splits adapt |
| `--callout-*` and `.callout[data-callout="…"]` | Same markup in both rendered views |
| `.markdown-preview-view` and `.markdown-source-view` | `cssclasses` are added to these elements |
| `.is-live-preview` | Keeps layout rules out of Source Mode |

### Unreliable or surprising

| Item | Problem |
|---|---|
| `--file-line-width` in `ch` | Applied to each editor line as well as the column, so it was measured in each line's own font |
| `--line-height-normal` on `body` | Also changes interface text; we set it on the two note views |
| `--table-border-width` alone | First column, last column, header and last row have their own variables, already resolved on `body` |
| `--toggle-thumb-color` | Always white, so it vanished on the light Graphite accent |
| `.el-div` | Holds callouts and display math. The comment on line 290 mentions only callouts |
| `[class^="el-"]` | Works only while `el-` is the first class on the section |
| `.HyperMD-*`, `.cm-*`, `.el-*`, `.MathJax` | Internal names, seen in 1.15.1 only |

- Hypothesis: the internal names are the most likely to break in an app update. No other version was tested.

## 5. Reading View, Live Preview and Source Mode

| Topic | Reading View | Live Preview | Source Mode |
|---|---|---|---|
| Structure | One section per block | One line per source line, plus widgets | One line per source line |
| Paragraph gap | Margin | Blank source line | Blank source line |
| Numeral to title gap at 17px | 14px | 28px | Not rendered |
| Callouts | Rendered | Rendered until the cursor enters | Raw text |
| Long display math | Needs our rule | Contained natively | Raw text |
| Tables | Three horizontal rules | Editable grid with handles | Raw text |
| Embedded notes | Reading View markup | Reading View markup | Not checked |

- Observed fact: the two rendered views cannot match exactly, because Live Preview shows the blank lines between blocks.
- Validated decision: editor lines change only through padding, border and alignment, never margins. Cursor movement through the numeral worked as expected.
- Observed fact: clicking a rendered callout selects its source. The Default theme does the same.

## 6. Typography and math

**6.1 The intended font arrived late.**
- Observed fact: Source Sans 3 was first rendered after T03. The 72ch column is 608px wide with it, and 771px with the system font.
- Observed fact: eleven full lines held 77 to 88 characters, 82 on average.
- Hypothesis: a column of about 64ch would read better. Only the author can judge this over a full chapter.
- Observed fact: Inter ships inside Obsidian. It was not installed on the test Mac.

**6.2 Unicode math in prose depends on the text font.**
- Observed fact: `ℝ` rendered smaller than the text around it, in the system font and in Source Sans 3. MathJax symbols did not have this problem.

**6.3 Inline math wraps at operators, but not inside a group.**
- Observed fact: in a 360px pane, a long sum broke at its operators and the note did not scroll.
- Technical limitation: a full-size fraction (`\dfrac`), a square root and a `\left( … \right)` group did not break. The note scrolled sideways by 215 to 225px.
- Observed fact: an ordinary `\frac` is set smaller inline, so 14 terms fit in 312px. T03 measured another fraction, 476px wide, that did overflow.
- Hypothesis: making inline math scroll would contain these cases but disturb the baseline of every formula. This was reasoned from CSS rules, not tried.

**6.4 Display math scrolls instead of wrapping.**
- Validated decision: lines 372–377 keep the scroll inside the equation, and the block shows a keyboard focus ring.
- Hypothesis: MathJax 4 may be able to break display equations across lines. That is a setting, not CSS, so a theme cannot turn it on.

- Observed fact (T11, 2026-12-12): an equation with `\tag` ignored this rule, because MathJax writes a minimum width inline on it. Its parent, `.math-block`, scrolls instead. MathJax marks only these equations with `width="full"`, so the rule can leave the others alone.
- Observed fact: the inner element needs `overflow: clip`. With `visible` or `auto`, a 4px vertical overhang made every short numbered equation an extra Tab stop.

**6.5 Inline math slightly overhangs its line.**
- Observed fact: after we removed the last paragraph's margin inside callouts, those with inline math grew vertical scrollbars.

**6.6 `\models` uses a fallback glyph.**
- Technical limitation: in MathJax 4.1.3 as shipped with Obsidian 1.15.1, `\models` becomes U+22A7, drawn small in a fallback font. `\not\models` puts the slash against the symbol before it. The Default theme does the same.
- Observed fact: `\vDash`, `\nvDash` and `\not\vDash` render correctly. Found in the owner's real writing (T05), not by the fixtures.

## 7. Workarounds and technical debt

**7.1 Tests are not repeatable from the repository.**
- Unresolved issue: checks ran through temporary DevTools scripts. Only the manual checklist, the results and the captures were kept. Section 7.5 records how to rebuild them.

**7.2 Workarounds in the theme**

| Lines | Workaround | Risk |
|---|---|---|
| 38–40 | Arithmetic picks a dark or white label for the accent | Hard to read; relies on how Obsidian handles light accents |
| 108–113 | Selection color limited to editor lines and internal links | A global rule could expose the hidden text layer of PDFs (reasoned from the stylesheet, not seen) |
| 160–164 | Editor lines reset the column width | Relies on the outer column still limiting the width |
| 279–288 | Vertical overflow hidden in scientific callouts | Could trim tall content that overhangs; none seen |
| 290–293 | Extra space above headings after `.el-div` | Also applies after display math |
| 359–365 | Code size moved from `code` to `pre` | Needed for equal leading in both views |

**7.3 Repetition**
- Observed fact: callout names are listed in several selectors, so a new block type means editing up to three lists.
- Observed fact: most layout rules exist once per rendered view.

**7.4 Not tested**
- App: other versions, Windows, Linux, mobile, real input methods (IME).
- Surfaces: print, Canvas, right-to-left text, high-contrast mode. A hover preview was seen once, by accident, and looked right.
- The owner's real vault, with its plugins and snippets.
- Captures without `source-sans` or `t04` in the name show the system font. Those from T01 and T02 also predate the T03 changes.

**7.5 How the app was tested**

A second Obsidian ran beside the owner's, on a copy of `example-vault/`, driven through the DevTools protocol:

```bash
HOME="$T/home" /Applications/Obsidian.app/Contents/MacOS/Obsidian \
  --user-data-dir="$T/profile" --remote-debugging-port=9333 \
  --disable-backgrounding-occluded-windows --disable-renderer-backgrounding
```

`$T` is a temporary folder, and `$T/profile/obsidian.json` lists only the test vault. Add `--proxy-server=127.0.0.1:9` to test offline.

| Trap | What to do |
|---|---|
| Reading View stops rendering when the window is hidden | Use the two `--disable-*` flags |
| The mouse opens hover previews, which catch clicks and typing | Turn off the core plugin **Page preview** |
| An old view can still be in the DOM after a file opens | Wait until the active view shows the right file |
| Sections below the fold are missing from the DOM | Use a very tall viewport |
| At 404px wide, an open sidebar causes false overflow | Collapse both sidebars first |
| The isolated app can freeze waiting for the macOS Keychain (seen on 2026-12-07) | Add `--use-mock-keychain` |
| Setting `--font-text-size` by hand leaves `rem` at 16px | Set `baseFontSize` and call `app.updateFontSize()` |
| Scripted typing lands after the block if the test window has no focus, in any theme | Turn on `Emulation.setFocusEmulationEnabled` in the DevTools protocol |
| The test window can take the keyboard from the person at the Mac | Compare note bytes at the end, and avoid running while someone types |
| Hover previews are missed after a short wait | Wait 1.5s; with 1.1s, whole runs found none |
| Live Preview remembers the cursor, so a clicked equation stays open in later captures | Restart the app before comparing images |
| Captures carry a color profile | Never read token colors from pixels |
| `getComputedStyle` reports the requested font weight | Compare text width, or check the rendered font |

## 8. What worked and what did not

### 8.1 Worked

- **Reading the app's stylesheet first.** It revealed the inline font size, the white toggle and the focus reset before any CSS was written.
- **A second Obsidian instance** with its own profile and home folder. The owner's session and vault list were never touched.
- **Testing the risky part first.** The title-only callout was checked before T02 was built on it.
- **Measuring before styling.** The 692px overflow was recorded with no math rule in place, so the fix could be proven.
- **Comparing widths at several weights.** It exposed the wrong numeral weight, which computed styles reported as correct.
- **Looking at full captures.** Table borders, narrow code blocks and stray scrollbars were all found by eye, after the measurements had passed.

### 8.2 Did not work

| Attempt | Result | What replaced it |
|---|---|---|
| `72ch` on every editor line (T02) | Code blocks narrower than prose, unnoticed until T03 | Lines use 100% of the column |
| `border-width: 0` on table cells | Outer borders stayed; native rules are more specific | Five table variables set to 0 |
| Removing the last margin in callouts | Vertical scrollbars beside inline math | Hidden vertical overflow and a little padding |
| `line-height: 1.5` on `pre` alone | Looser leading than Live Preview | Code size set on `pre` |
| Sidebar color for example blocks | Almost invisible in Graphite | Surface color |
| Wider math blocks (prototype only) | Equation fit in both views, but Live Preview scrolled 151px sideways; cause not investigated | Left for the owner to decide |
| Setting 17px through the vault config | Reopened at 16px | The Settings slider |
| Top margin on cover and part titles (T02) | No effect in Reading View, unnoticed until the T02 closing run | Padding |
| Marking the bibliography PASS by citing T02 | T02 had no such check | Tested in the T02 closing run |
| Measuring one inline fraction and calling it the only exception | Roots and large brackets overflow too | Section 6.3 |
| Stating that inline math never wraps | Wrong, and published in the README until it was measured | Corrected with 6.3 |

## 9. Reusable patterns and components

**Patterns**
- Private tokens that feed native variables (1.1).
- A container query on the component itself (1.5).
- Percentage padding that follows the pane (line 124).
- Child selectors that keep embedded notes out of a layout (lines 207, 230 and 252).
- Local scroll plus a visible focus ring for anything wider than the column.
- A second cue besides color: underlined links, dashed unresolved links, semibold active file.

**Scientific components**

| Component | Types | Look |
|---|---|---|
| Formal statement | definition, axiom, theorem, lemma, proposition, corollary, conjecture | Light side rule |
| Research statement | hypothesis, research-question, limitation, contribution | Darker side rule |
| Argument | proof | Plain text, bold label |
| Illustration | example, remark, algorithm | Soft surface |
| Caption | caption | Small, muted, unboxed |
| Chapter opening | chapter-number and H1 | Large light numeral, title, thin rule |

- Validated decision: every label and number is typed by the author, so nothing is lost in Source Mode or the Default theme.

## 10. Implications for a native macOS app

Everything in this section is a hypothesis unless marked as a fact. Nothing here is planned work, and it adds nothing to the theme's scope.

- **Separate width rules for prose and blocks.** Observed fact: in the prototype, the long equation fit once its block could exceed the prose column. A native editor could give math, tables and code their own limits, which is what UX-001 suggests.
- **One layout for writing and reading.** Two DOMs caused much of the duplication here. A single layout engine would avoid it, and might reduce the mode switching UX-001 describes.
- **Line breaking for display math.** Choosing the math engine should include testing this, along with wide inline fractions.
- **Column width measured once**, in the manuscript font, rather than per element.
- **Bundled fonts.** Observed fact: the intended typeface was missing on the author's own Mac through three tasks, then rendered at the wrong weight. Bundling needs a license review.
- **Block types as data.** One list of types and looks would replace the repeated selectors.
- **Plain Markdown as the file format.** Observed fact: the same notes work under another theme with no loss. Keeping that would let an author move between Obsidian and the app.
- **Automated visual tests from the start.** Several defects here were visible but passed numeric checks.

## Open questions for the owner

All three are unresolved issues:

1. Is a line of about 82 characters comfortable over a full chapter?
2. Should math be allowed to exceed the prose column?
3. Should appendices and parts get a numeral without the chapter class?
