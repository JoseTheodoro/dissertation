# Tokens

Names describe a role, not a place in any application. Statuses are defined in [PRINCIPLES](PRINCIPLES.md).

## Color

**AS-IS.** All values are approved in SPEC §3.1 and in use.

| Token | Paper | Graphite | Role |
|---|---|---|---|
| `canvas` | `#FFFFFF` | `#191919` | Manuscript background |
| `sidebar` | `#F7F7F7` | `#141414` | Navigation background |
| `surface` | `#F2F2F2` | `#242424` | Code, examples, algorithms |
| `ink` | `#222222` | `#E5E5E5` | Text and headings |
| `muted` | `#666666` | `#A3A3A3` | Captions, secondary text, table rules |
| `border` | `#DDDDDD` | `#383838` | Decorative lines only |
| `control-border` | `#767676` | `#858585` | Lines that carry meaning |
| `accent` | `#333333` | `#D0D0D0` | Links, primary buttons |
| `on-accent` | `#FFFFFF` | `#191919` | Text on accent |
| `chapter-number` | `#737373` | `#A3A3A3` | Chapter numeral |
| `selection` | `#E2E2E2` | `#414141` | Selected text background |
| `focus-ring` | `#555555` | `#BDBDBD` | Keyboard focus |

Use these hex values as the reference. The captures carry a color profile that shifts them: the Paper numeral samples as `#686868`.

### Contrast

Calculated from the tokens. Where results.md measured the same pair in the app, the values match.

Required: 4.5 for text, 3 for large text and meaningful lines.

| Foreground | On | Paper | Graphite | Note |
|---|---|---|---|---|
| `ink` | `canvas` | 15.91 | 13.96 | |
| `ink` | `surface` | 14.21 | 12.32 | |
| `ink` | `selection` | 12.28 | 8.10 | |
| `muted` | `canvas` | 5.74 | 6.97 | |
| `muted` | `surface` | 5.13 | 6.15 | |
| `muted` | `selection` | **4.43** | **4.05** | Fails for text |
| `accent` | `canvas` | 12.63 | 11.40 | |
| `on-accent` | `accent` | 12.63 | 11.40 | |
| `chapter-number` | `canvas` | 4.74 | 6.97 | |
| `control-border` | `canvas` | 4.54 | 4.76 | |
| `control-border` | `selection` | 3.51 | **2.77** | Fails in Graphite |
| `focus-ring` | `canvas` | 7.46 | 9.36 | |
| `border` | `canvas` | 1.36 | 1.50 | Decorative |
| `surface` | `canvas` | 1.12 | 1.13 | Decorative |

Rules that follow:

- **Selected text switches to `ink`.** AS-IS for editor text and internal links.
- **`border` and `surface` never carry meaning alone.** A written label must say the same thing.
- **No control outline on `selection` in Graphite** unless it gets a stronger color. This comes from the calculation and has not been seen in the app.
- **There is no color fainter than `muted` for text.** AS-IS.
- **A custom accent needs a readable label.** AS-IS for one dark purple and one yellow accent.

## Spacing

**Approved scale (SPEC §3.3):** 4, 8, 12, 16, 24, 32 and 48px, preferably relative to the text size inside the manuscript.

The theme uses the values below. `rem` means the manuscript text size, 17px by default.

| Use | Value | At 17px |
|---|---|---|
| Between paragraphs | 0.8rem | 13.6px |
| Above the chapter numeral | 2rem | 34px |
| Below the chapter title rule | 1.65rem | 28px |
| Below paper and bibliography titles | 1.65rem | 28px |
| Above and below a caption, added to the gap its object leaves | 0.2rem and 2rem | 3.4 and 34px |
| Title to its rule | 0.35 of the title size | 12.6px |
| Block label to its text | 0.25rem | 4.3px |
| Side rule to block text | 1rem | 17px |
| Inside surface blocks | 0.75rem by 1rem | 12.8 by 17px |
| Page side padding | 2.6% of the pane, from 16 to 48px | |

- **AS-IS:** these values are in `theme.css` and appear in the captures, though most distances were not measured one by one.
- **Note:** several do not land on the approved scale, because they follow the text size.
- **TOK-H1 (HYPOTHESIS):** spacing based on the line height (28.05px) would give a steadier rhythm than the px scale. *Test:* set the same chapter both ways and compare them blind.

## Strokes and corners

| Use | Value | Status |
|---|---|---|
| Title rule | 1px `border` | AS-IS |
| Table rules | 1px `muted` | AS-IS |
| Formal block side rule | 2px `border` | AS-IS |
| Research block side rule | 2px `control-border` | AS-IS |
| Focus ring | 2px `focus-ring`, 2px away | AS-IS |
| Scientific block corners | Square | AS-IS |
| Code block corners | 4px | AS-IS (host) |

## Values inherited from Obsidian

The theme never set these, yet they shape what the captures show. They were read from the stylesheet inside the installed app. A new implementation has to choose its own values, and these are only a starting point.

| Property | Host value |
|---|---|
| Letter spacing, H1 to H6 | -0.015, -0.011, -0.008, -0.005, -0.002 and 0em |
| Space above headings | 2.5 × paragraph spacing (34px at 17px) |
| Space around blocks | 1em |
| Bold text | Regular weight + 200 |
| Table line height | 1.3 |
| Minimum table column | 6ch |
| Long code lines | Wrap |
| List item spacing | 0.075em |
| Quotation rule | 2px, upright text |
| Interface text | 13px |

**TOK-H2 (HYPOTHESIS):** the tight heading letter spacing was chosen for another typeface and may not suit Source Sans 3. It looks acceptable in the first captures, but was not compared. *Test:* compare the host values with zero in a Source Sans 3 specimen.
