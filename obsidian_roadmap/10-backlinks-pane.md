# 10 — Backlinks Pane

**Goal:** A full-screen list of every note that links to the current note, with jump-to-source.

**Phase:** 2 · **Dependencies:** [07](07-index-incremental.md), [09](09-wikilink-render-follow.md)

## Design notes

- Entered from the editor (e.g. a FUNC-key action) for the currently open note, or from the browser for the selected note.
- Fed by the PSRAM-resident reverse map (backlinks by nameId, built in 05). All `[[target]]`, `[[target|alias]]`, and `[[target#heading]]` forms count — the index stores the target name regardless of alias/anchor.
- List rows: source note basename + directory, mtime-sorted newest first. Touch-bar scroll, Enter opens.
- **Jump-to-occurrence:** the index stores no line numbers. After opening the source note (its `Document` is now loaded), scan the raw line text for the first `[[target` occurrence (case-insensitive) and set `topVisibleLine` to put it on screen. Wrap-split links (>64 chars) may miss — degrade to top-of-note.
- Opening a backlink pushes onto 09's back-stack so the user can return to the pane's origin.

## Out of scope

Unlinked mentions (Obsidian's fuzzy "mentions" feature), context-snippet previews in the list (basename + folder is enough for a 320×240 screen).

## Acceptance criteria

- [ ] The pane for note X lists every note containing `[[X]]` in any form (plain, aliased, anchored) and nothing else.
- [ ] Opening a backlink lands within one screen of the linking line for links ≤ 64 chars.
- [ ] The list updates after an incremental save that adds or removes a link (no rebuild needed).
- [ ] Back from an opened backlink returns to the backlinks pane, and back again to where the pane was opened from.
- [ ] A note with zero backlinks shows an explicit empty state, not a blank screen.
