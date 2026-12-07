# Desktop hypothesis

Why a native app might be worth building, and what to learn first. Nothing here is scheduled, and it adds nothing to the theme's scope. Statuses are defined in [PRINCIPLES](../design-system/PRINCIPLES.md).

## The hypothesis

> A native editor with a single layout for writing and reading, and separate width limits for prose and scientific blocks, lets an author stay in the text longer than Obsidian with the Dissertation theme.

**It is wrong if** the author switches modes just as often, or if the theme with a small change removes the problem.

The evidence so far is one observation by one author ([UX-001](../UX-LEARNINGS.md)). That is enough to experiment, but not enough to build.

## From theme to app

```text
Dissertation for Obsidian v1.0          working product (AS-IS)
        |
        +-- Engineering research        design system, technical learnings
        +-- UX research                 writing the Kanon dissertation
        |
Validated product knowledge             requirements grounded in experience
        |
Dissertation for macOS                  native, Apple Silicon (not started)
```

Engineering research has results. UX research has one observation, so it is the bottleneck, and [T05](../tasks/T05-writing-baseline.md) is the next step.

**Proposed rule, not approved yet:** a finding becomes validated product knowledge when it has all four of these.

1. It was seen in real writing, more than once.
2. Its cause is known: the design, Obsidian or the author's setup.
3. The cheapest fix in the theme was tried or ruled out.
4. The owner recorded a decision.

UX-001 does not meet the rule yet.

## Already decided

| Decision | Source |
|---|---|
| The target is a native macOS app for Apple Silicon | Owner |
| The theme is the first product and the research environment for the app; scientific writing comes first | Owner, 2026-12-06 |
| The design system is its foundation and does not depend on Obsidian | Owner |
| Source Sans 3 by default, monochromatic identity, ClassicThesis-inspired chapter opening | Owner, AGENTS |
| Separate layout limits for prose and scientific components | Owner, UX-001 |

All of these are TO-BE. No app code exists.

## What the theme taught us

| Learned in Obsidian | Question for the app |
|---|---|
| The same text is laid out by two systems, so most layout rules exist twice | Can one layout serve writing and reading? |
| Long equations escaped the page in one view only | Who owns overflow: the block or the page? |
| Column width was measured differently in each line | Can it be measured once, in the manuscript font? |
| The intended typeface was missing through three tasks, then rendered at the wrong weight | Should the app include its fonts? |
| Heading spacing and letter spacing came from the host | Which values do we choose for ourselves? |
| Several visible defects passed the numeric checks | How do we compare images from day one? |
| Adding a block type means editing several lists | Can block types be a single table of data? |

## Hypotheses

| ID | Hypothesis | Wrong if |
|---|---|---|
| APP-H1 | A single layout reduces mode switching | The author still wants a separate reading view |
| APP-H2 | Scientific blocks wider than prose keep the reading flow | Width changes distract more than scrolling does |
| APP-H3 | Breaking long equations across lines beats scrolling | Broken inference rules are harder to read |
| APP-H4 | Plain Markdown is enough as the file format | References or numbering need data that Markdown cannot hold |
| APP-H5 | Apple's text system can edit prose and math blocks in one flow | Cursor, selection, undo or IME fail around blocks |
| APP-H6 | Bundled fonts give every author the intended look | The license review or the added size rules it out |

## Technical facts to start from

Read in the official documentation on 2026-12-06. None of this has been tried here.

- [NSTextLayoutManager](https://developer.apple.com/documentation/appkit/nstextlayoutmanager) handles custom text layout, from macOS 12.
- [NSTextAttachmentViewProvider](https://developer.apple.com/documentation/appkit/nstextattachmentviewprovider) places a view inside text, from macOS 12. It is a candidate for math and tables.
- [MathJax 4](https://docs.mathjax.org/en/v4.0/output/linebreaks.html) can break display equations across lines. The page does not say whether fractions can break.
- [Source Sans 3](https://github.com/adobe-fonts/source-sans), [Inter](https://github.com/rsms/inter) and [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) use the SIL Open Font License 1.1. Bundling still needs the review required by SPEC §3.2.

The language, interface framework, math engine and minimum macOS version are all undecided.

## Experiments, cheapest first

Stop when an answer makes the next step unnecessary.

| # | Experiment | Answers | Needs |
|---|---|---|---|
| 1 | Write and read in Source Sans 3 at 72ch and at 64ch (T05). The font itself is [already verified](../validation/results.md) | TYP-H1 | The author |
| 2 | Write a real section in the theme and note each mode switch and its cause (T05) | Is UX-001 frequent? | The author |
| 3 | Show the same inference rules three ways: scroll, wider block, broken lines. T07 covers the first two in Obsidian | SCI-H1, APP-H2, APP-H3 | A static mockup, as design input only |
| 4 | Build a throwaway editor for one chapter with prose, one equation and one theorem | APP-H1, APP-H5 | Owner approval |
| 5 | Open and save the example vault in that editor and compare bytes | APP-H4 | Experiment 4 |

Experiment 4 should test the riskiest part first: cursor, selection, undo, accented typing and VoiceOver around a math block. Appearance comes later.

## What the app must not lose

- Files that open in Obsidian and in any text editor.
- Access to the raw source.
- Unchanged bytes when nothing was edited.
- Offline use, with no account or telemetry.
- Full keyboard access and visible focus.
- Control over font, size and zoom.

These come from the [approved principles](../design-system/PRINCIPLES.md#approved-principles). Byte preservation was verified in the theme and is a goal for the app.

## Not part of this hypothesis

Cloud sync, collaboration, AI features, a plugin system, citation management and PDF submission. Each would need its own evidence.
