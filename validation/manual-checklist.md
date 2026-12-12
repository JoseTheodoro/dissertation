# Manual checklist

Use a disposable copy of `example-vault/`, never a real manuscript vault.

## T01

1. Install the theme as described in `README.md`, with community plugins off.
2. Select Dissertation, then switch **Base color scheme** between Light and Dark. Both stay monochrome.
3. Quit and reopen Obsidian. The theme is still active.
4. Open `Ordinary Note` in Reading View, Live Preview and Source Mode.
5. In both editing modes: type accented text, undo, redo, select all, `Cmd+B`, `Cmd+F`.
6. Change **Font size**. Body text and headings scale together.
7. Press `Tab` through Reading View and use the arrow keys in File Explorer. The focus ring is always visible.
8. Go offline and reopen the vault. Nothing changes.
9. Select the Default theme. Its colors return and the note is unchanged.

With Source Sans 3 installed:

10. Restart Obsidian and inspect a paragraph in DevTools. **Computed → Rendered Fonts** shows Source Sans 3.

## T02

1. Open `02 Theoretical Foundations` in Reading View and Live Preview. The numeral is large, right-aligned and above the title.
2. In Live Preview, click the numeral, change it to `100`, `IV` and `A`, then undo everything.
3. Open `Long Title Chapter` and `Unnumbered Chapter`. Nothing overlaps and there is no empty numeral space.
4. Open the Outline. It lists the H1, and clicking an entry moves to it.
5. Collapse and reopen both sidebars.
6. Shrink the pane to about 360px, then split it. The numeral gets smaller and prose never scrolls sideways.
7. Zoom with `Cmd +` and `Cmd -`, and change **Font size**.
8. Turn **Readable line length** off. The text fills the pane. Turn it back on.
9. Open `Wide Chapter`. It fills the pane even with the setting on.
10. Open `Ordinary Note`. It has no chapter styling.

With Source Sans 3 installed:

11. Repeat T01 step 10, then check that the numeral is light and the column width feels right.

## T03

Use `Scientific Stress Test`.

1. Compare Reading View and Live Preview in both color modes. Every block is readable and no number is added by the theme.
2. Expand and collapse the note and theorem in 99.3.
3. Scroll the long equation and the wide table sideways to the end. The note itself does not move.
4. Press `Tab` until the equation and the table each show a focus ring, then scroll them with the arrow keys.
5. Copy a code block and paste it elsewhere. Lines and indentation are intact.
6. In Live Preview, edit a table cell, add a row, drag a column, then undo everything.
7. Click a footnote reference and its return arrow. Click each link in 99.8.
8. Repeat steps 1 and 3 in a 360px pane and with **Font size** at 24.
9. Switch to Source Mode, then to the Default theme. All text and numbers are still there.

## T04

Use a fresh copy of `example-vault/`, with no `.obsidian` folder.

1. Go offline, install the theme and select it. Reopen the vault once in Light and once in Dark.
2. Open `README`, then `Contents`. Click every link in `Contents`.
3. Turn on the core plugin **Templates** and choose the `Templates` folder.
4. Create a note in `01 - Chapters` and run **Templates: Insert template → Chapter**. Change the `00`.
5. Duplicate `Templates/Chapter.md` by hand. The result is the same.
6. Open `05 Architecture` and `06 Evaluation`. The figure and the table appear.
7. Repeat the T01, T02 and T03 lists.
8. Select the Default theme. All text, numbers and figures are still there.
9. Delete `.obsidian/themes/Dissertation` and reopen. Compare the notes with the repository, apart from the ones you created or edited.

## T09

In Reading View, with **Font size** at 17.

1. `Scientific Stress Test`, 99.6 and 99.7: each caption is clearly closer to its own table or figure than to what follows.
2. Add a caption below the wide table. It does not touch the scrollbar. Undo.
3. `Paper` and `References`: the space below the title looks like the space below a chapter title.

## T11

1. `Scientific Stress Test`, 99.4, Reading View, in a narrow pane: only the long equation scrolls, not the note. Scroll it to the end and see (99.2).
2. Press Tab through 99.4. The focus ring appears on the long equations and skips (99.1).
3. In Live Preview, click the long numbered equation, edit it and undo.

## T12

1. Create a note from `Templates/Paper.md`. Authors and abstract have no box or icon, in both views and both modes.
2. The title, section, subsection and body text are clearly different sizes, also in a narrow pane.
3. In Live Preview, type with accents in the author names and in the abstract. Undo.
4. In a note without `dissertation-paper`, `> [!abstract]` keeps its color and icon.

## T13

1. `Scientific Stress Test`, 99.1 and 99.2, in both views: each label is clearly closer to its own text than to anything else.
2. The four proofs: the mark is at the right edge in the first three. The formula in **Proof sketch** stays in the text.
3. In Live Preview, click a mark. The source of the proof opens. Edit, then undo.

## T14

1. `Paper`, section 1, Reading View: hover each link. The source, theorem, equation, algorithm or table appears.
2. Click each one. It opens the target and highlights it.
3. Repeat step 1 in Live Preview, holding Cmd.
4. No `^name` is visible in Reading View.

## Real vault

For the vault you write in. Back it up first. No step here needs to change existing notes.

1. Select Dissertation. Set **Font size** to 17, and clear any custom **Text font** and **Accent color**.
2. Open a long note you know well, in both color modes. Nothing is missing or unreadable.
3. Turn off Theme School, or any other plugin that restyles notes. If something still looks wrong, turn off CSS snippets, then community plugins, one at a time. Note which one caused it.
4. Write for a few minutes in a new note with accents and dead keys. Undo works.
5. While writing a chapter, note each switch between writing and reading, and why (UX-001).
6. After a full chapter, decide whether the line length is comfortable.

## After an Obsidian update

Internal class names may change. Use a copy of `example-vault/`.

1. `02 Theoretical Foundations`: the numeral is large, light and right-aligned, with a rule below the title, in both views.
2. `Part I` and `Title Page`: there is clear space above the title in Reading View.
3. `Scientific Stress Test` in a 360px pane: the long equation and the wide table scroll, and the note does not.
4. The same note: tables have three rules in Reading View and a grid in Live Preview.
5. Press `Tab` through links and the long equation. The focus ring is visible.

## Known limits

These are expected and are not failures:

- Wide inline math (`\dfrac`, roots, large brackets) can make a narrow note scroll sideways. Use `$$`.
- A `chapter-number` callout with no number shows "Chapter number". Delete the whole line instead.
- Live Preview has more vertical space than Reading View.
