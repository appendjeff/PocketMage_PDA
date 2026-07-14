# 04 — Markdown Extractor

**Goal:** A streaming extractor that pulls wikilinks and tags out of markdown content with bounded memory.

**Phase:** 1 · **Dependencies:** none (parallel with Phase 0)

## Design notes

- Pure function over a byte stream: `bool extractNoteMeta(Stream& in, NoteMeta& out)` — no display, SD-path, or app-state dependencies, so it is host-testable.
- Extracts:
  - `[[target]]`, `[[target|alias]]`, `[[target#heading]]` — record the **target basename only**, lowercased. Anchors and aliases are *not* stored (they're re-parsed from raw editor text at follow time; see CLAUDE.md index spec).
  - Inline `#tags` (letter/digit/`-`/`_`/`/` after `#`, not preceded by a word character — so `C#5` and URL fragments don't count).
  - Frontmatter `tags:` (both `tags: [a, b]` and YAML list form), only in a leading `---` block.
- Skips fenced code blocks (``` and ~~~) and inline code spans — links/tags inside them are ignored.
- Reads in **512-byte chunks with carry-over** for tokens spanning chunk boundaries (keep the last partial token's bytes; a token longer than 64 bytes is discarded, matching the editor's `LINE_CAP`).
- Fixed-size output: cap links per note at 64, tags at 32; overflow increments a counter in `NoteMeta` rather than growing or crashing. No `String` concatenation in the hot loop.
- Place in the PocketMage lib (e.g. `lib/PocketMage/src/pocketmage_mdextract.cpp`) so both rebuild (06) and incremental (07) share it.
- **Host-side tests required:** a native PlatformIO env or plain C++ harness feeding crafted buffers through a mock Stream, including chunk-boundary splits of `[[`, `]]`, `#tag`, and fence markers.

## Out of scope

Index storage (05), any UI. Heading extraction (deliberately never stored — see CLAUDE.md).

## Acceptance criteria

- [ ] Host-runnable tests cover: plain links, aliases, anchors, inline tags, frontmatter tags, code-fence/inline-code exclusion, and tokens split across the 512-byte chunk boundary — all passing.
- [ ] Extractor memory use is bounded and independent of input size (fixed buffers only; verify no heap growth across a large input).
- [ ] A pathological 100 KB file (wall-to-wall links) completes on-device without a watchdog trip (`vTaskDelay(1)` pets in the loop, matching `pocketmage_sd.cpp:42`'s pattern).
- [ ] `[[link]]` inside a fenced code block or inline code span is ignored.
- [ ] Link/tag overflow beyond the caps is counted, not dropped silently or overflowed.
