# 14 — Outline View & Heading Deep Links

**Goal:** A header outline of the open note with jump-to-heading, plus `[[Note#Heading]]` links that land on the heading.

**Phase:** 3 · **Dependencies:** [03](03-txt-obsidian-mode.md), [09](09-wikilink-render-follow.md)

## Design notes

- **No index involvement** — headings are deliberately not indexed (see CLAUDE.md). Both features operate on the already-loaded `Document`.
- **Outline view:** entered from the editor (FUNC-key action). Walk `document.lines[]` collecting heading lines — `line.type` is already `'1'`/`'2'`/`'3'` from `loadMarkdownFile()` (`TXT.cpp:1317`). Render as an indented list (H2/H3 inset); touch-bar scroll; Enter sets `topVisibleLine` to the chosen heading and returns to the editor.
- **Deep links:** in 09's follow flow, after opening the target note, scan its `Document` for a heading line whose text loosely matches the anchor — case-insensitive, ignoring punctuation, Obsidian-style loose matching. Wrapped headings: match against the first `Line` of the heading (headings ≤ 64 chars cover the practical case).
- Missing heading → land at top of note with an OLED notice ("heading not found"), not an error state.
- Outline of a maximum-size document (4000 lines) must not allocate per-heading heap objects — collect line indices into a fixed array (cap ~128 headings, overflow indicated).

## Out of scope

H4–H6 (the editor only styles H1–H3), block references (`[[Note#^block]]`), folding.

## Acceptance criteria

- [ ] The outline lists the open note's H1–H3 headings in document order with level indentation; Enter jumps the editor to that heading.
- [ ] `[[Note#Heading]]` opens Note scrolled so the heading is at/near the top of the screen.
- [ ] Anchor matching is case-insensitive and tolerant of punctuation differences.
- [ ] A missing heading degrades to top-of-note with an OLED notice.
- [ ] Opening the outline on a 4000-line document causes no heap-allocation spike (fixed buffers; verify via free-heap logging).
