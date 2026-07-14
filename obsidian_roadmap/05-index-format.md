# 05 — Index Format & Core

**Goal:** The binary snapshot format, in-RAM index structures, and load/save with corruption detection.

**Phase:** 1 · **Dependencies:** [04](04-md-extractor.md) (shares record structs)

## Design notes

Implements the snapshot format specified in [CLAUDE.md → Index design spec](CLAUDE.md#index-design-spec-the-centerpiece): `PMIX` header with CRC32, interned string pool, name table, file table, forward link postings grouped by source, tag postings grouped by source. File: `/sys/obsidian/index.bin`.

- **In-RAM structures:** flat arrays (single allocation each, never per-node heap objects): pool, name-offset table, file table, forward edges, tag postings, nameId→fileId resolution array. Derived **reverse maps** (backlinks by nameId, notes by tagId) built at load.
- **Allocation:** `#if BOARD_HAS_PSRAM` → `ps_malloc` with `malloc` fallback, matching `TXT.cpp:200`'s `initDocMemory()` pattern. Caps: 1500 notes, ~24 k edges. Exceeding a cap is a reported error state, not a truncation.
- **Ghost links:** link targets are nameIds; names without a matching file resolve to none and auto-resolve when a matching note appears (resolution recomputed at load, patched on create/rename/delete).
- **Corruption handling:** magic/version/CRC checked on load; any mismatch → refuse the snapshot and report "rebuild required" state (06 provides the rebuild). Never parse a bad snapshot into partial state.
- Query API for later tasks: resolve name→file, forward links of file, backlinks of name, notes with tag, file table sorted by mtime.
- **Host-side tests required** for round-trip fidelity and corruption cases (shares the harness from 04).

## Out of scope

Rebuild scanning (06), the delta log (07), any UI beyond an internal status struct.

## Acceptance criteria

- [ ] Round-trip: build an index in RAM from synthetic data → save → load → all query API results identical.
- [ ] A truncated or bit-flipped snapshot is detected (CRC/magic) and rejected with a "rebuild required" status — never partial garbage.
- [ ] Heap/PSRAM budget documented in the header comment and verified by `ESP.getFreeHeap()`/`ESP.getFreePsram()` logging: ≤120 KB PSRAM for a 1000-note synthetic vault.
- [ ] Snapshot for the 1000-note synthetic vault (~10 links + 5 tags/note) is ≤150 KB on SD.
- [ ] Ghost-link resolution: a link to a nonexistent name resolves to none; after adding a file with that basename and recomputing, it resolves to the file.
