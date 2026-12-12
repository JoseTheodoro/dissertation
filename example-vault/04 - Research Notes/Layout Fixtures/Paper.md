---
cssclasses:
  - dissertation-paper
---

# Placeholder Paper Title, Long Enough to Show How It Wraps

> [!authors] First Author, Second Author and Third Author
> Placeholder Institution and Another Placeholder Institution

> [!abstract] Abstract
> This synthetic abstract tests the opening of an article. It makes no claim and reports no result. It has inline math, such as $f : A \to B$, and runs for a few lines so that its width and its distance from the first section can be judged.

## 1 Introduction

An article uses the same single column as a chapter, with a smaller centered title and smaller section headings. This paragraph is long enough to compare the body text with the abstract above it.

A citation can name the author ([Author A, Year](../../03%20-%20Bibliography/References.md#^author-a)) or use numbers \[[1](../../03%20-%20Bibliography/References.md#^author-a), [2](../../03%20-%20Bibliography/References.md#^author-b)\]. References work the same way: [Theorem 1](#^thm-1), [(1)](#^eq-1), [Algorithm 1](#^alg-1) and [Table 1](#^tab-1).

### 1.1 Contributions

> [!contribution] Contribution 1
> A placeholder contribution.

## 2 Main Result

> [!theorem] Theorem 1 — Composition
> *The composition of two total functions is total.*

^thm-1

> [!proof] Proof
> For each $a \in A$, both $f(a)$ and $g(f(a))$ are defined. $\square$

$$
(g\circ f)(a)=g(f(a)) \tag{1}
$$

^eq-1

> [!algorithm] Algorithm 1 — Worklist
> 1. $W \gets \{e_0\}$
> 2. **while** $W \neq \emptyset$ **do**
>     1. remove $e$ from $W$
>     2. **if** $\Gamma \vdash e : \tau$ **then return** $e$
> 3. **return** fail

^alg-1

## 3 Evaluation

#### Measures

| Measure | Baseline | This work |
|:--------|---------:|----------:|
| First measure | – | – |
| Second measure | – | – |

^tab-1

> [!caption] Table 1 — Results (empty on purpose).

## 4 Limitations

> [!limitation] Limitation
> A placeholder limitation.
