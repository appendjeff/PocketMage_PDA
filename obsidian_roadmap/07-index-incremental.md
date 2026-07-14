# 07 — Incremental Index Updates

**Goal:** Keep the index current on every save and file operation via an append-only log, replayed at load and compacted at a threshold.

**Phase:** 1 · **Dependencies:** [03](03-txt-obsidian-mode.md), [05](05-index-format.md), [06](06-index-rebuild.md)

## Design notes

- Give `obsidianOnSave(path)` (the no-op hook from 03) its real body:
  1. Re-run the 04 extractor over the just-saved file **from SD** — extraction always operates on serialized content, never the wrapped `Line[65]` array, so it shares one code path with rebuild.
  2. Diff against the note's current in-RAM forward postings; update edges/tags/mtime in place (replacing a note's posting block and memmoving the tail of a 20 KB array is acceptable).
  3. Append one **self-contained** log record to `/sys/obsidian/index.log`: `u16 len | u8 type=UPD | path | mtime | link strings | tag strings | crc8`. Strings, not ids, so replay works even against an older snapshot.
- `NEW` / `DEL` / `REN` records: appended from the vault browser's file-op chokepoint (02). `REN` carries old + new path; renames must keep the renamed note's outgoing links intact and re-point resolution for inbound links (ghost mechanics from 05 handle this naturally).
- **Replay at load:** snapshot first, then log records in order. A torn tail record (len/CRC mismatch) is dropped silently — everything before it applies.
- **Compaction:** when the log exceeds 64 KB or 200 records, serialize in-RAM state via 06's write-`index.new`-rename path and truncate the log. Run at a quiet moment: app entry or immediately post-save, never mid-typing.

## Out of scope

Out-of-band edit detection (08).

## Acceptance criteria

- [ ] Saving a note that adds `[[X]]` makes X's backlink set reflect it immediately (query in-RAM) **and** after a reboot with no rebuild (log replay).
- [ ] Deleting a note removes it from queries; renaming keeps its outgoing links intact and inbound `[[oldname]]` links become ghosts while `[[newname]]` resolves.
- [ ] 250 successive saves trigger exactly one compaction, and all queries remain correct before and after it.
- [ ] A log whose final record is torn (truncated write) loads cleanly, applying all records before the tear.
- [ ] Save latency with the hook active remains acceptable: no visible added delay beyond the existing save/metadata write (target <500 ms extra for a typical note).
