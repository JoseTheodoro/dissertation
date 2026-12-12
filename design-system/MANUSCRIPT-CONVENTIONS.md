# Manuscript conventions

How a manuscript is written down, so that any tool can open it. Statuses are defined in [PRINCIPLES](PRINCIPLES.md).

## The file is the manuscript

Approved in SPEC §4 and AS-IS in the theme:

- Sources are plain Markdown files with local assets.
- Every number, label and caption is text in the file.
- Metadata selects a presentation. It never holds content.
- File and folder names carry no meaning.
- Viewing never changes a file. Notes were byte-identical after each round of testing.

**One chapter per file** is the default convention, not a rule.

The notation below comes from Obsidian's Markdown. Its quote-based blocks degrade well: a tool that does not know them still shows a quotation with the label and text. This portability was tested with Obsidian's Default theme, but not in other Markdown tools.

## Chapter

```markdown
---
cssclasses:
  - dissertation-chapter
---

> [!chapter-number] 02

# Theoretical Foundations

## 2.1 Formal Systems
```

- The numeral is optional. To omit it, delete the whole line.
- Each chapter has one H1, which is its title.
- Section numbers are typed in the headings.

`cssclasses` is an Obsidian property name. What matters to the design system is the document kind it selects.

## Document kinds

| Kind | Value | Intent | Status |
|---|---|---|---|
| Chapter | `dissertation-chapter` | Numeral, title, rule | AS-IS |
| Wide | `dissertation-wide` | Full pane width, combines with other kinds | AS-IS |
| Ordinary note | none | No manuscript styling | AS-IS |
| Appendix | `dissertation-appendix` | Chapter-like title | AS-IS |
| Part | `dissertation-part` | Larger title and spacing | AS-IS |
| Cover | `dissertation-cover` | Centered title and authored details | AS-IS |
| Abstract | `dissertation-abstract` | Quiet title | AS-IS |
| Acknowledgments | `dissertation-acknowledgments` | Standard prose | AS-IS; needs no rule of its own |
| Dedication | `dissertation-dedication` | Centered prose | AS-IS |
| Bibliography | `dissertation-bibliography` | Compact entries, hanging indent when reading | AS-IS |
| Paper | `dissertation-paper` | Article in one column, with authors and abstract | AS-IS |

Each kind has a sample note in `example-vault/`. The appendix sample also uses the chapter kind.

**MAN-H1 (TO-BE, approved 2026-12-06 as D3):** appendices and parts get a numeral from their own kind. Today an appendix must also be marked as a chapter, because SPEC §4.1 limits the numeral to chapters. *Task:* [T08](../tasks/T08-appendix-part-numerals.md).

## Scientific blocks

```markdown
> [!theorem] Theorem 2.1 — Composition
> The composition of two total functions is total.

> [!proof] Proof
> For each $a \in A$, both $f(a)$ and $g(f(a))$ are defined.
>
> $\square$
```

End a proof with `$\square$` after the last word, or with `\tag*{$\square$}` if it ends in a display equation.

Label pattern: **Type Number — Name**. The number and the name are optional.

Identifiers: `definition`, `axiom`, `theorem`, `lemma`, `proposition`, `corollary`, `conjecture`, `proof`, `hypothesis`, `research-question`, `limitation`, `contribution`, `example`, `remark`, `algorithm`, `caption`.

A paper opens with two more blocks, styled only in paper notes:

```markdown
> [!authors] First Author and Second Author
> Institution

> [!abstract] Abstract
> One short passage.
```

Identifiers stay in English. Labels can be in any language: `> [!theorem] Teorema 2.1 — Composição`.

## Math, figures, tables and notes

| Element | Source |
|---|---|
| Inline math | `$...$` |
| Display math | `$$...$$`, also for wide fractions, roots and large brackets |
| Satisfaction (⊨, ⊭) | `\vDash` and `\nvDash`; Obsidian 1.15.1 draws `\models` and `\not\models` badly |
| Figure | `![Description](relative/path.svg)` |
| Caption | `> [!caption] Figure 2.1 — Text.`, right after the figure or table |
| Table | Markdown table; the author sets the alignment |
| Footnote | `[^1]` and `[^1]: Text.` |
| Link | Relative Markdown links are preferred |
| Equation number | `\tag{1}` inside the equation, typed by the author |
| Algorithm with math | A numbered list inside an `algorithm` block; nested steps restart at 1 |
| Bibliography entry | One paragraph per entry, typed by the author |

The description of a figure is for people who cannot see it. The caption is for everyone, so they should not be the same text.

## References and citations

A target gets a typed identifier, and the text links to it. Obsidian opens the target on click and shows it on hover.

```markdown
> [!theorem] Theorem 1 — Composition
> The composition of two total functions is total.

^thm-1

By [Theorem 1](#^thm-1), as in ([Author A, Year](References.md#^author-a)).
```

| Target | Identifier |
|---|---|
| Block, equation or table | On its own line after it, between blank lines |
| Figure or bibliography entry | At the end of the same line |

- The link text is typed, so it must be corrected by hand after renumbering.
- Numeric citations need escaped outer brackets: `\[[1](References.md#^author-a)\]`. Without the backslashes, two citations in one pair of brackets break in Live Preview.
- `^name` is Obsidian notation. Other Markdown tools may show it as text and open the file without finding the target. This was not tested.

## Numbering

- **Approved for the theme:** all numbering is manual and intentional. Nothing is counted or renumbered.
- **Pattern in the samples:** blocks, figures and tables use `chapter.item`. Each type keeps its own sequence.
- **MAN-H2 (HYPOTHESIS):** an app could point out duplicate or skipped numbers without changing the text. *Test:* renumber a real chapter by hand and record the errors and the time it takes.

## Not decided

- Automatic cross-references, equation numbers and citations.
- A machine-readable order of files. The starter vault uses a Contents note with typed links.

The theme leaves out automatic numbering and citation processing on purpose. That does not settle the question for a future app.
