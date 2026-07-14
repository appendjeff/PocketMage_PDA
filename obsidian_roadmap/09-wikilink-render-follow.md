# 09 — Wikilink Rendering & Follow

**Goal:** Render `[[wikilinks]]` in the editor and navigate them, including create-on-follow for notes that don't exist yet.

**Phase:** 2 · **Dependencies:** [03](03-txt-obsidian-mode.md), [05](05-index-format.md) (resolution)

## Design notes

- **Rendering:** in `drawLineEink()`'s inline scanner (`src/OS_APPS/TXT.cpp:318`, inline styling at ~374–392), detect `[[...]]` spans in `line.text`: hide the brackets, render the target (or the alias for `[[target|alias]]`) underlined — same approach as the existing bold/italic char-scan. Links inside code lines/spans are not linkified.
- **Wrap safety:** teach `findWrapIndex()` (`TXT.cpp:537`) not to split inside a `[[...]]` token (token capped at 64 chars = `LINE_CAP`; a longer link may split and simply renders unstyled). This keeps rendering per-`Line` simple.
- **Follow interaction:** a link-nav mode entered with FUNC+Enter: links on the visible screen highlight; the touch bar / arrow keys cycle between them; Enter follows; back exits the mode. Alias and `#heading` anchor are parsed from the raw line text at follow time (anchors are not in the index — see CLAUDE.md).
- **Resolution:** basename → path via the 05 query API (case-insensitive). Ghost target → OLED prompt "create note?"; on confirm, create `<target>.md` in the vault root and open it (index picks it up via 07's NEW record).
- **Back-stack:** a small ring buffer (~10 entries of path + scroll position) in `OBSIDIAN.cpp` statics; back inside `OBSIDIAN_MODE` pops the stack before falling out to the browser.

## Out of scope

Backlinks pane (10), heading-anchor scroll-to (14 handles `#heading` landing; here following an anchored link may land at top of note).

## Acceptance criteria

- [ ] `[[Note Name]]` renders underlined with brackets hidden; `[[target|alias]]` shows only the alias.
- [ ] Following a link opens the target note; back returns to the source note at the same scroll position (stack depth ≥ 10 hops).
- [ ] Following a ghost link offers creation; after creating, the new note opens and the link resolves from then on.
- [ ] Links inside code blocks/spans render as plain text and are not followable.
- [ ] Typing latency and partial-refresh cadence in the editor are visibly unchanged with rendering active.
- [ ] A `[[...]]` token never wraps mid-token for links ≤ 64 chars.
