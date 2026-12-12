---
cssclasses:
  - dissertation-chapter
---

> [!chapter-number] 99

# Scientific Stress Test

Every value, name and claim in this note is synthetic. It exists to test the layout, not to report research.

## 99.1 Formal Blocks

> [!definition] Definition 99.1 — Formal System
> Let $S=(L,A,R)$, where $L$ is a language, $A$ is a set of axioms, and $R$ is a set of inference rules.

> [!axiom] Axiom 99.1 — Identity
> For every $x$, $x = x$.

> [!theorem] Theorem 99.1 — Composition
> *The composition of two total functions is total.*

> [!proof] Proof
> For each $a \in A$, both $f(a)$ and $g(f(a))$ are defined.
>
> $$ (g\circ f)(a)=g(f(a)) $$
>
> $\square$

> [!proof] Proof (mark after the last word)
> The mark sits at the end of the last line, whether the proof is one line long or, like this one, wraps onto a second line. $\square$

> [!proof] Proof (mark in the last equation)
> The equation carries the mark in place of a number.
>
> $$
> (g\circ f)(a)=g(f(a)) \tag*{$\square$}
> $$

> [!proof] Proof sketch
> A formula that is not a mark stays in the text: $a \in A$

> [!lemma] Lemma 99.1
> A lemma supports a later result.

> [!proposition] Proposition 99.1
> A proposition states a smaller result.

> [!corollary] Corollary 99.1
> A corollary follows from a theorem.

> [!conjecture] Conjecture 99.1
> A conjecture is stated without proof.

## 99.2 Research Blocks

> [!hypothesis] Hypothesis 1
> A placeholder hypothesis.

> [!research-question] Research Question 1
> Does the label stay quiet but easy to find?

> [!limitation] Limitation
> A placeholder limitation.

> [!contribution] Contribution
> A placeholder contribution.

> [!example] Example 99.1
> An example sits on a subtle surface.

> [!remark] Remark
> A remark does the same.

> [!algorithm] Algorithm 99.1 — Linear Search
> ```python
> def search(items, target):
>     for index, item in enumerate(items):
>         if item == target:
>             return index
>     return None
> ```

## 99.3 Native Callouts

> [!warning] Native warning
> Built-in callouts keep their color and icon.

> [!note]- Collapsed note
> This text appears after expanding the note.

> [!theorem]- Collapsed theorem
> A foldable scientific block keeps its fold control.

## 99.4 Mathematics

Inline math such as $\alpha + \beta = \gamma$ follows the prose, and Unicode works too: ∀x ∈ ℝ, x² ≥ 0.

$$
\frac{\Gamma \vdash e_1 : \tau_1 \to \tau_2 \qquad \Gamma \vdash e_2 : \tau_1}{\Gamma \vdash e_1\; e_2 : \tau_2}
$$

$$
F(x) = a_0 + a_1 x + a_2 x^2 + a_3 x^3 + a_4 x^4 + a_5 x^5 + a_6 x^6 + a_7 x^7 + a_8 x^8 + a_9 x^9 + a_{10} x^{10} + a_{11} x^{11} + a_{12} x^{12} + a_{13} x^{13} + a_{14} x^{14} + a_{15} x^{15} + a_{16} x^{16}
$$

The sentence after a long equation should keep the normal column.

Equation numbers are typed with `\tag`. The first fits the column and the second does not.

$$
(g\circ f)(a)=g(f(a)) \tag{99.1}
$$

$$
G(x) = b_0 + b_1 x + b_2 x^2 + b_3 x^3 + b_4 x^4 + b_5 x^5 + b_6 x^6 + b_7 x^7 + b_8 x^8 + b_9 x^9 + b_{10} x^{10} + b_{11} x^{11} + b_{12} x^{12} \tag{99.2}
$$

## 99.5 Code

```python
# A comment and one deliberately long line.
MESSAGE = "This string is long on purpose so that the line cannot fit in the column and has to wrap or scroll without losing any text at the end: END"

def total(values):
    return sum(value for value in values if value > 0)
```

```
Plain block without a language
    keeps its indentation
```

## 99.6 Tables

| Case | Count | Ratio |
|:-----|------:|:-----:|
| A | 1 | 0.10 |
| B | 11 | 0.25 |
| C | 111 | 0.50 |

> [!caption] Table 99.1 — Synthetic values with authored alignment.

| Identifier | First measure | Second measure | Third measure | Fourth measure | Fifth measure | Sixth measure | Seventh measure | Eighth measure | Ninth measure | Tenth measure | Last column |
|---|---|---|---|---|---|---|---|---|---|---|---|
| row-with-a-long-name | 1000000 | 2000000 | 3000000 | 4000000 | 5000000 | 6000000 | 7000000 | 8000000 | 9000000 | 10000000 | LAST |

## 99.7 Figures

![Three boxes joined by arrows: Input, Check, Output](../05%20-%20Assets/Figures/pipeline.svg)

> [!caption] Figure 99.1 — Illustrative pipeline (synthetic example).

```mermaid
flowchart LR
  A[Input] --> B{Check}
  B -->|yes| C[Output]
  B -->|no| A
```

## 99.8 Prose Elements

Long prose is the main job of this theme, so one paragraph here has to run for many lines. A reader who follows an argument needs a steady column, even spacing and no sudden change of weight or color. The eye should return to the start of each line without searching for it, and emphasis such as *italic* or **bold** should stand out only as much as the author intended. Nothing in this paragraph is a research claim. It exists to be read slowly, at the size and width you would use for a full day of writing, so that small problems have time to become noticeable.

Um parágrafo em português cumpre o mesmo papel: a acentuação, o til e a cedilha precisam manter o peso e a altura das demais letras, mesmo em construções longas como esta, que não traz conclusão alguma além da própria extensão.

> A block quotation keeps the size of the surrounding text and is set apart by a thin rule.

1. Primeira etapa, com acentuação: análise, método, conclusão.
2. Second step
   - Nested item
     - Deeper item
       - Deepest item

- [ ] Open task
- [x] Finished task

A footnote reference sits here.[^1] A second one follows.[^long]

Links: [Theoretical Foundations](../01%20-%20Chapters/02%20Theoretical%20Foundations.md), [[References]], [[Missing Note]] and [Obsidian Help](https://help.obsidian.md).

[^1]: A short footnote.
[^long]: A longer footnote, written to wrap onto a second line so that its size and leading can be judged against the body text above it.
