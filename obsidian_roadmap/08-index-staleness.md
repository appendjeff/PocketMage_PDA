# 08 — Index Staleness Detection

**Goal:** Detect vault edits made off-device (USB mass storage, SD card swaps) and re-sync the index cheaply.

**Phase:** 1 · **Dependencies:** [06](06-index-rebuild.md), [07](07-index-incremental.md)

## Design notes

- All on-device writes flow through the 07 hooks, so the log is authoritative **until** the SD card is exposed externally. Set an NVS dirty flag (`Preferences`, key e.g. `OBS_DIRTY`) whenever:
  - USB MSC mode is entered (`src/OS_APPS/USB.cpp`), and
  - the SD card is remounted/reinserted.
- On the next Obsidian launch with the flag set: run an **mtime/size diff walk** — recursive walk (02's walker), stat each `.md`, compare against the index's file table. FAT's 2 s mtime granularity is acceptable.
  - Changed or added files → re-extract (04) and update in RAM + log records.
  - Missing files → `DEL` records.
  - Unchanged files → no content read at all (stat only).
- Show progress on the OLED; the walk is the cheap path — full rebuild (06) remains available from the menu and is the fallback for anything suspicious.
- If the user declines the rescan, show a persistent "index stale" indicator in the app's status area until they accept or rebuild.

## Out of scope

Filesystem watching (impossible on FAT/SD), detecting edits that preserve both mtime and size (accepted blind spot; manual rebuild covers it).

## Acceptance criteria

- [ ] Edit a note over USB MSC → on the next Obsidian entry the rescan runs and the note's new links/tags are queryable without a manual rebuild.
- [ ] Files added or deleted externally appear in / disappear from the file table (visible via recent-files or quick-switcher once those exist).
- [ ] A rescan of an unchanged 1000-note vault completes in <10 s with OLED progress shown.
- [ ] Declining the rescan leaves a visible "index stale" indicator, and accepting later clears it.
- [ ] The dirty flag survives a reboot (NVS) and is cleared only after a successful rescan or rebuild.
