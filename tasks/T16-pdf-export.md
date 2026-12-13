# T16: PDF export

**Depends on:** nothing; approved 2026-12-12. **Requirement:** R22, from R09. **Estimate:** 3–5h. **PR title:** `feat: style PDF export`.

## User story

As a researcher, I export a chapter or a paper to PDF and send it to a reader without fixing the layout by hand.

## Starting point (AS-IS)

Seen in real exports from Obsidian 1.15.1, at A4:

- The export has no `.markdown-preview-sizer` and no `.el-*` classes, so title pages, papers, chapters and bibliographies lose their layout.
- Section headings and block labels can end a page, away from their text.
- An algorithm splits between pages.
- Wide equations and tables are cut, with a printed scrollbar.

Obsidian already switches to the light mode by itself.

## Scope

- Give the export the same title, centering and hanging indent as Reading View.
- Keep headings, labels, captions, statements and short tables with what they belong to.
- Use black text.
- Explain Landscape and Downscale in the README for wide content.

Out of scope: page numbers, running headers, a table of contents, joining notes, and any claim of meeting a university format.

## Acceptance (AC22)

1. Cover, chapter, appendix, part, paper and bibliography keep their layout in the PDF.
2. No page ends with a section heading or a block label, and no caption starts one.
3. A very long table, proof, example or algorithm does not produce an empty page.
4. With Landscape, the wide table and both long equations of the stress note are complete.
5. The export from Graphite has a white page.
6. Nothing changes on screen.
