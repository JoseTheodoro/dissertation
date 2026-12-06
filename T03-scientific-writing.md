# T03 — Scientific writing components

**Depends on:** T02. **Estimate:** 3–5h. **PR title:** `feat: style native scientific writing components`.

## User story

As a researcher, I can author mathematical expressions, formal definitions, theorems, proofs, code, tables, images and references in native Markdown and read them as a coherent scientific manuscript.

## Scope

Implement SPEC §5 custom callouts with exact identifiers, native math and diagram layout, Booktabs-inspired tables, code and algorithm blocks, explicit caption treatment, footnotes, bibliography layout, quotations, lists, links. Add a synthetic stress fixture with every scientific callout and both inline/display math, a long expression, fenced code including long lines, wide table, original local SVG, Mermaid, footnotes, nested lists, task boxes, Portuguese accented text and links. Preserve ordinary and folded built-in callouts, selection, copy and table editing handles. Never generate semantic numbers or validate scientific truth. No bibliography manager or math parser.

## Acceptance

- AC05: all listed scientific callouts, native collapsed/expanded callout, inline/display MathJax, proof and algorithm, fenced code and native Mermaid remain readable and interactive in actual app.
- AC06: Booktabs-style table in Reading View; native editor controls in Live Preview; numeric alignment honored; figure has aspect ratio and readable caption; footnote backlinks and prose links work; bibliography readable. Wide elements locally scroll or safely wrap, never silently clip.
- AC07 (stress): narrow and split panes and increased font size with wide table/equation/code; no ordinary note-level overflow or overlaps.
- AC08: actual text/controls/focus contrast in both color modes, including scientific blocks and links; native semantic statuses remain recognizable.
- Source Mode and theme-off behavior retain literal content and native semantics; no invented equation, theorem or citation numbering.

## Evidence and stop condition

Actual stress note captures in both views and modes; narrow/overflow evidence, manual checklist/results, unresolved limitations with reproduction steps. Do not change canonical Markdown format to cover CSS limitations without owner approval. Stop after local diff and handoff.
