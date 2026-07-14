# 06 — Index Rebuild

**Goal:** Full-vault scan producing a fresh snapshot, with progress UI, cancellation, and crash safety.

**Phase:** 1 · **Dependencies:** [02](02-vault-browser.md), [04](04-md-extractor.md), [05](05-index-format.md)

## Design notes

- Recursive vault walk (reuse 02's walker) → run the 04 extractor per `.md` file (512 B chunked reads; never whole-file `readFileToString` buffering) → build in RAM → serialize.
- **Crash safety:** write to `/sys/obsidian/index.new`, then rename over `index.bin`; truncate `index.log` last. Power loss at any point leaves the previous snapshot intact.
- **Triggers:** first run (no snapshot on SD), a menu action ("Rebuild index"), corruption fallback from 05, and 08's staleness path.
- **Progress UX:** OLED counter (`n/total files`, `OLED().oledWord()`/progress-bar pattern) during the scan; e-ink summary (notes / links / tags counts) at the end. Wrap SD work in the existing `SDActive` + full-speed-CPU pattern (see `drawJMENU` in JOURNAL.cpp for precedent) and pet the watchdog in the loop.
- **Cancellation:** back key (12) checked between files; cancel leaves the old snapshot untouched and returns to the menu.
- Expected duration: a few-MB vault ≈ 10–30 s.

## Out of scope

Incremental updates (07), staleness detection (08).

## Acceptance criteria

- [ ] First launch with no `index.bin` offers/starts a rebuild and lands in a working app with a populated index.
- [ ] Rebuilding a ~300-note vault completes and reports note/link/tag counts on the e-ink summary.
- [ ] Killing power mid-rebuild leaves the previous `index.bin` intact and loadable (rename-last verified).
- [ ] Rebuild is cancellable via the back key between files without corrupting the on-SD or in-RAM state.
- [ ] OLED shows live progress throughout; no watchdog trips on a large vault.
