# LaTeX references

What Dissertation learned from LaTeX, and where it chose differently. Sources were read on 2026-12-06. Only facts and conventions are used here, and no code was copied. Statuses are defined in [PRINCIPLES](PRINCIPLES.md).

## Sources

| Source | Version read | License | Used for |
|---|---|---|---|
| [classicthesis](https://ctan.org/pkg/classicthesis), André Miede | 4.8, style file | GPL 2 or later | Chapter opening, hierarchy |
| [LL_dissertation_template](https://github.com/lindermanlab/LL_dissertation_template), Linderman Lab | `main`, based on classicthesis 4.2 | GPL 2 or later | Dissertation structure |
| [booktabs](https://ctan.org/pkg/booktabs) | Manual | LPPL 1.3c | Tables |
| [amsthm](https://ctan.org/pkg/amsthm) | User guide | LPPL 1.3c | Formal statements |
| [Stanford format requirements](https://studentservices.stanford.edu/my-academics/earn-my-degree/graduate-degree-progress/dissertations-and-theses/prepare-your-work-0) | Web page | Not applicable | Submission context only |

The two GPL projects are visual references. Implementations must be written independently.

## Chapter opening

| Aspect | ClassicThesis 4.8 (default style) | Dissertation | Status |
|---|---|---|---|
| Numeral size | 70pt | 4.24 × text, 72px at 17px | AS-IS |
| Numeral color | 55% gray, about `#8C8C8C` | `#737373` in Paper, for more contrast | AS-IS |
| Numeral place | In the page margin, beside the title | Above the title, flush right in the column | AS-IS |
| Numeral face | Palatino, or Euler as an option | Source Sans 3 Light | AS-IS |
| Title | Letter-spaced capitals | Semibold, as typed by the author | AS-IS |
| Rule | Below the title | Below the title | AS-IS |

**Why the numeral moved:** a screen pane may have no margin, and SPEC §4.1 rules out placing it over content.

**Kept:** one large quiet numeral, one title, one thin rule and generous space.

**LTX-H1 (HYPOTHESIS):** on a wide window, a native app could put the numeral in the margin, closer to the original. *Test:* compare both positions at 1440px and while resizing.

## Section hierarchy

| Level | ClassicThesis | Dissertation |
|---|---|---|
| Section | Letter-spaced small capitals | Semibold, 1.47 |
| Subsection | Italic, text size | Semibold, 1.18 |

ClassicThesis separates levels by letterform. Dissertation uses size and weight, which keeps the author's capitalization.

## Text width

ClassicThesis sets a 336pt text block on A4. With 10pt text, that is 33.6 times the text size. The Dissertation column is 36 times with Source Sans 3 and 45 times with the system font. See `TYP-H1` in [TYPOGRAPHY](TYPOGRAPHY.md).

## Tables

| booktabs | Dissertation | Status |
|---|---|---|
| Never use vertical rules | None when reading | AS-IS |
| Never use double rules | None | AS-IS |
| Outer rules 0.08em, inner 0.05em | All 1px | HYPOTHESIS `SCI-H4` |
| Units go in the column heading | Good advice for authors | Not enforced |
| Write 0.1, not .1 | Good advice for authors | Not enforced |

## Formal statements

amsthm has three styles. The table shows the types its guide normally assigns to each one.

| amsthm style | Types in the guide | Dissertation |
|---|---|---|
| plain: italic text | Theorem, lemma, corollary, proposition, conjecture | Formal statement, upright unless the author uses italics |
| definition: upright text | Definition, axiom | Formal statement |
| definition: upright text | Hypothesis, question | Research statement |
| definition: upright text | Example, algorithm | Illustration |
| remark: upright, no extra space | Remark | Illustration |

Two differences matter:

- **Grouping.** amsthm groups by emphasis. Dissertation groups by role in the research: what is proven or defined, what is being investigated, and what illustrates.
- **End of proof.** amsthm adds the mark automatically. In Dissertation the author types it. See `SCI-H3` in [SCIENTIFIC-COMPONENTS](SCIENTIFIC-COMPONENTS.md).

## Submission is a separate problem

The screen design is not a submission format. Stanford's page lists these requirements:

- Standard fonts. Times New Roman is preferred, and Source Sans 3 is not listed.
- Text at 10, 11 or 12pt, in black.
- Line spacing of one and a half or double.
- US Letter, with a 1.5 inch inner margin and 1 inch elsewhere.

Dissertation makes no claim of compliance. An export through Pandoc and LaTeX is a P2 idea in the SPEC. If it is built, structure should carry over and appearance should come from the institution's template.
