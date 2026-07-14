# 11 — Quick Switcher

**Goal:** Type-to-filter note opener with newest-first ranking; empty query doubles as the recently-edited list.

**Phase:** 2 · **Dependencies:** [05](05-index-format.md), [07](07-index-incremental.md)

## Design notes

- Entered from the Obsidian menu (and ideally a FUNC shortcut from anywhere in the app).
- **Input UX:** the query is typed on the OLED (existing `OLED().oledLine()` live-typing pattern); the e-ink shows the top ~10 matches. E-paper can't repaint per keystroke comfortably — update the e-ink list on Enter or on a short debounce (~500 ms idle), and document the choice in the code.
- **Matching:** case-insensitive against basenames in the in-RAM file table. Rank bands: exact > prefix > substring; **within a band, mtime descending** (newest first — an explicit product requirement).
- **Empty query:** show the file table sorted by mtime descending — this *is* the "recently edited files" feature.
- Enter on a selection opens the note in the editor (via 03), pushing the current location onto 09's back-stack if inside a note.
- Directory shown next to ambiguous basenames.

## Out of scope

Full-text matching (15), fuzzy/subsequence matching (substring is enough at this scale), creating notes from the switcher (possible future addition; 09's ghost-create covers the main flow).

## Acceptance criteria

- [ ] Typing a query and confirming shows matching notes ranked exact > prefix > substring.
- [ ] Two notes matching in the same band order newest-modified first.
- [ ] An empty query lists the most recently edited notes, newest first.
- [ ] Enter opens the selected note in the editor; back returns to wherever the switcher was invoked from.
- [ ] The OLED shows the query live while typing; the e-ink list updates on the documented cadence (Enter or debounce), never per-keystroke full refreshes.
