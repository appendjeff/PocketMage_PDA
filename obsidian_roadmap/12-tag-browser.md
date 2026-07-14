# 12 — Tag Browser

**Goal:** Browse all tags in the vault with note counts, drilling into a newest-first note list per tag.

**Phase:** 2 · **Dependencies:** [05](05-index-format.md), [07](07-index-incremental.md)

## Design notes

- Entered from the Obsidian menu.
- **Level 1:** all tags from the PSRAM-resident tag reverse map (notes by tagId), each with its note count, sorted by count descending (alphabetical toggle optional). Touch-bar scroll, Enter drills in.
- **Level 2:** notes carrying the selected tag, mtime-sorted newest first (same row format as the quick switcher). Enter opens in the editor; back returns to the tag list.
- Frontmatter `tags:` and inline `#tags` both count (the 04 extractor already merges them).
- **Nested tags** (`#project/pocketmage`) are treated as flat strings initially — no hierarchy UI. Note this limitation in the level-1 header or help text.

## Out of scope

Tag hierarchy/rollup counts, tag renaming across the vault, tag autocomplete in the editor.

## Acceptance criteria

- [ ] All tags across the vault appear with correct note counts.
- [ ] A note tagged both in frontmatter and inline is counted once per tag, and both sources contribute tags.
- [ ] Selecting a tag lists its notes newest-first; Enter opens the note; back returns to the tag list.
- [ ] Counts update after saving a note that adds or removes a tag (incremental, no rebuild).
- [ ] A vault with zero tags shows an explicit empty state.
