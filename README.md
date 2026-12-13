# Dissertation

![A chapter with a large numeral, a definition, a numbered equation, a theorem and its proof, in Paper mode](screenshots/chapter-paper.png)

A quiet, monochrome Obsidian theme for writing dissertations and papers in Computer Science and Math. It styles chapters, theorems, proofs, equations, algorithms and captions, in a light mode (Paper) and a dark one (Graphite).

It is only CSS: no plugins, no build and nothing loaded from the internet. Your notes stay plain Markdown.

Current release: [1.1.1](https://github.com/JoseTheodoro/dissertation/releases/tag/1.1.1), tested in a single environment (see [Compatibility](#compatibility)).

## Screenshots

| Paper | Graphite |
|---|---|
| ![Chapter in Paper mode](screenshots/chapter-paper.png) | ![Chapter in Graphite mode](screenshots/chapter-graphite.png) |
| ![Paper with title, authors and abstract, in Paper mode](screenshots/article-paper.png) | ![The same paper in Graphite mode](screenshots/article-graphite.png) |

Hover over a reference to see the theorem without leaving the sentence:

![A theorem shown in a preview next to its link](screenshots/reference-preview.png)

The fonts in these images are Source Sans 3 and Inter. See [Fonts](#fonts).

## Installation

1. In your vault folder, create `.obsidian/themes/Dissertation/`.
2. Copy `manifest.json` and `theme.css` into it.
3. In **Settings → Appearance → Themes**, select **Dissertation**. If it is not listed, restart Obsidian.

To update, copy both files again.

### Start from the sample vault

The sample vault is optional. It has a title page, abstract, contents, seven chapters, an appendix, references and four templates.

1. Copy `example-vault/` somewhere else and open the copy as a vault.
2. Install the theme in it, as above.
3. Open the `README` note, which explains how to create a chapter.

If you already have a vault, copy only the `Templates` folder.

### Uninstall

Switch back to the Default theme and delete the `Dissertation` folder. Your notes do not change.

## Recommended settings

- **Font size: 17.** Obsidian controls this value and stores it on each device, so the theme does not set it.
- **Show inline title: off**, if the file name repeats the title of the note.
- **Editor → Properties in document: Hidden**, if you do not want to see `cssclasses` at the top of each chapter.

A color chosen in **Accent color** replaces the gray of the theme.

## Write a chapter

Start the note like this:

```markdown
---
cssclasses:
  - dissertation-chapter
---

> [!chapter-number] 02

# Theoretical Foundations

## 2.1 Formal Systems
```

You type the numeral yourself. It can be `1`, `100`, `IV` or `A`, and nothing is numbered automatically. To edit it in Live Preview, click on it. If you do not want a numeral, delete the whole callout line; with only the number missing, Obsidian shows "Chapter number".

### Note classes

| Class | Effect |
|---|---|
| `dissertation-chapter` | Large numeral on the right, and a title with a line below |
| `dissertation-appendix` | Same as a chapter, with a numeral such as `A` |
| `dissertation-part` | Larger title with more space. The numeral, such as `I`, is optional |
| `dissertation-cover` | Centered title page |
| `dissertation-abstract` | Smaller title |
| `dissertation-acknowledgments` | Normal prose |
| `dissertation-dedication` | Centered text |
| `dissertation-bibliography` | Compact entries, with a hanging indent in Reading View |
| `dissertation-paper` | Article: centered title, authors, abstract and smaller section headings |
| `dissertation-wide` | Uses the full width of the pane. Can be combined with the others |

Notes without these classes look like ordinary notes. `example-vault/` has an example of each class.

### Scientific blocks

```markdown
> [!theorem] Theorem 2.1 — Composition
> The composition of two total functions is total.

> [!proof] Proof
> For each $a \in A$, both $f(a)$ and $g(f(a))$ are defined. $\square$
```

| Identifiers | Appearance |
|---|---|
| `definition`, `axiom`, `theorem`, `lemma`, `proposition`, `corollary`, `conjecture` | Light line on the side |
| `hypothesis`, `research-question`, `limitation`, `contribution` | Darker line on the side |
| `proof` | Plain text with a bold label |
| `example`, `remark`, `algorithm` | Soft background |
| `caption` | Small caption, written right below the table or figure |
| `authors`, `abstract` | Only in papers: centered authors, with the institution in the body of the block, and an indented abstract |

To close a proof, type `$\square$` after the last word, and the theme moves it to the right edge. If the proof ends with a display equation, use `\tag*{$\square$}` inside the equation.

You type the title and number of each block. Other Obsidian callouts keep their color and icon.

Display equations (`$$`) and wide tables scroll inside their own space. Long inline formulas (`$`) wrap at operators. Wide fractions, roots and large parentheses (`\left( … \right)`) do not wrap and can make the note scroll sideways, so use `$$` for them.

For logical satisfaction, prefer `\vDash` and `\nvDash`. In Obsidian 1.15.1, `\models` looks too small and `\not\models` misplaces the negation stroke, in any theme.

In the sample vault, `04 - Research Notes/Scientific Stress Test.md` shows all of this together.

### Cite and refer

Give the target an identifier and link to it. On hover, Obsidian shows the theorem, equation or source without leaving the sentence. In Live Preview, hold `Cmd` (`Ctrl` on Windows and Linux). This is an Obsidian feature and needs the **Page preview** core plugin on.

| For | On the target | In the text |
|---|---|---|
| Theorem, algorithm or table | `^thm-1` on its own line after the block, with an empty line before and after | `[Theorem 1](#^thm-1)` |
| Equation | `\tag{1}` inside it, and `^eq-1` after it in the same way | `[(1)](#^eq-1)` |
| Figure | `^fig-1` at the end of the image line | `[Figure 1](#^fig-1)` |
| Source, by author | `^author-a` at the end of the entry in `References` | `([Author A, Year](References.md#^author-a))` |
| Source, by number | The same | `\[[1](References.md#^author-a), [2](References.md#^author-b)\]` |

- Adjust the path to `References.md` to match the folder of your note.
- In numeric citations, keep the backslashes before the outer brackets. Without them, the link breaks in Live Preview.
- Identifiers are visible in Live Preview and hidden in Reading View.
- The numbers are your own text. If you renumber a theorem, correct its links too.

For algorithms with math, use a numbered list inside `algorithm`, because code blocks do not show formulas. Numbering restarts at each level.

`04 - Research Notes/Layout Fixtures/Paper.md` has examples ready to copy.

### Export to PDF

Run the command **Export to PDF**. The PDF keeps the layout of the note, on a white page, even if you write in Graphite. Headings, labels and captions stay with their text.

- Turn off **Include file name as title**, because the note already has its title.
- If a wide table or equation is cut, turn on **Landscape** or lower **Downscale percent**.
- Obsidian exports one note at a time, without page numbers.

### Focus on writing

1. Keep **Settings → Editor → Readable line length** on.
2. Collapse the sidebars with the buttons in the top corners of the window, or with the commands **Toggle left sidebar** and **Toggle right sidebar**.
3. If you like, turn off **Settings → Appearance → Show ribbon** and use your system's full screen.

## Fonts

The theme works without installing anything. For the intended look, install these fonts on your system and restart Obsidian. Source Sans 3 matters most:

- Text: [Source Sans 3](https://github.com/adobe-fonts/source-sans/releases)
- Interface: [Inter](https://rsms.me/inter/), already included in Obsidian 1.15.1
- Code: [JetBrains Mono](https://www.jetbrains.com/lp/mono/)

To check which font is in use, open DevTools (`Cmd+Option+I` on macOS, `Ctrl+Shift+I` on Windows and Linux), inspect a paragraph and look at **Computed → Rendered Fonts**. A font chosen in **Appearance → Text font** takes priority over the theme's font.

## Compatibility

Tested only in Obsidian 1.15.1 on macOS 27.2.1. That is why `minAppVersion` is 1.15.1; earlier versions were not tested, and neither were Windows, Linux or mobile. Results are in [validation/results.md](validation/results.md).

## License

[MIT](LICENSE), © 2026 Theodoro. The fonts are not included and have their own licenses.
