# Obsidian on PocketMage — Roadmap

## Vision

An **Obsidian-compatible vault reader/editor** for PocketMage — not an Obsidian clone. Desktop Obsidian is an Electron app (Chromium + V8); there is nothing to port to an ESP32-S3 with 2 MB PSRAM. But Obsidian's data model is just a folder of `.md` files with `[[wikilinks]]`, and everything else (backlinks, tags, search, graph) is a derived index over those files. That model maps directly onto PocketMage's SD card. This roadmap builds a **local-first linked markdown notebook**: vault, wikilinks, backlinks, tags, daily notes, search — with Obsidian-compatible syntax so the same vault syncs cleanly between PocketMage and desktop Obsidian (SD card is the sync boundary).

The app ships as a **native OS app** (like Journal/Lexicon), compiled into the PocketMage firmware. Instant app switching, direct reuse of the existing TXT markdown editor, and the link index stays warm in PSRAM across app switches.

## Architecture decisions (do not relitigate)

1. **Native OS app now, Bazaar (OTA) port later.** Sideloaded Bazaar apps are separate firmware images: launching one reboots the device, and OS apps (including `TXT.cpp`) are compiled out of OTA builds (`#if !OTA_APP`), so a Bazaar build would need its own copy of the editor. Build native first; a Bazaar port is a future idea gated on the native app being proven (see Cuts / Future ideas).

2. **New `OBSIDIAN` AppState, registered via the standard 6-file checklist:**
   - `Code/PocketMage_V3/include/globals.h:39` — add to `AppState` enum; add the three prototypes (`OBSIDIAN_INIT()`, `processKB_OBSIDIAN()`, `einkHandler_OBSIDIAN()`).
   - `Code/PocketMage_V3/src/PocketMageV3.cpp` — add cases to both dispatch switches: `applicationEinkHandler()` (~line 18) and `processKB()` (~line 70); marker comments `// ADD APP CASES HERE`.
   - `Code/PocketMage_V3/src/globals.cpp` — add name + icon to `appStateNames[]` / `appIcons[]`.
   - `Code/PocketMage_V3/src/OS_APPS/HOME.cpp` — launch aliases in `commandSelect()` (line 32).
   - `Code/PocketMage_V3/src/UTILS.cpp` — restore case in `loadState()` so the app survives sleep/wake.
   - New file `Code/PocketMage_V3/src/OS_APPS/OBSIDIAN.cpp`, modeled on `JOURNAL.cpp` (188 lines — the minimal native-app template: state enum, `volatile bool newState`, `processKB_X()` polls `KB().updateKeypress()`, `einkHandler_X()` draws when flagged).

3. **Reuse TXT.cpp's editor via a new `OBSIDIAN_MODE` — never fork it.** The codebase already proves this pattern with `JOURNAL_MODE` (`TXT.cpp:54` enum, `TXT_INIT_JournalMode()` at `TXT.cpp:2083`, return-to-caller checks at `TXT.cpp:1840`). Forking 2285 lines of cursor/wrap/render logic would double maintenance. Obsidian-specific editor additions (wikilink rendering, link-follow, save hook) go into TXT and benefit it generally.

4. **Vault = `/notes` on SD; index = `/sys/obsidian/`.** TXT already defaults to `/notes` (existing notes become the vault with zero migration). Derived data (the index) lives *outside* the vault so the vault stays a pure folder of markdown and stale indexes never cross the sync boundary. The `JOURNAL` app and `/journal/` remain untouched.

5. **Custom compact binary index — not SQLite.** SQLite-on-ESP32 costs ~100–300 KB flash and tens of KB heap for queries that are all trivial exact-match lookups and list sorts. The codebase precedent is compact sidecar files (`/sys/SDMMC_META.txt`). The index is always disposable: the vault is the only source of truth, and a full rebuild is always available.

6. **Production hardware only (2 MB PSRAM).** Index allocations follow TXT's pattern (`#if BOARD_HAS_PSRAM` → `ps_malloc`, `TXT.cpp:200`). On non-PSRAM builds (PM_BETA) the Obsidian app gates off with a clear message rather than degrading.

## Index design spec (the centerpiece)

### Files — `/sys/obsidian/`
- **`index.bin`** — snapshot. Written wholesale only at rebuild/compaction, always via write-to-`index.new`-then-rename (crash-safe: power loss leaves the old snapshot intact).
- **`index.log`** — append-only delta log. One CRC-guarded record per save/create/delete/rename. Replayed over the snapshot at app load; a torn tail record (length/CRC mismatch) is dropped, never parsed. Compacted (snapshot rewritten, log truncated) when >64 KB or >200 records, at a quiet moment (app entry or post-save).

### Snapshot format (little-endian binary)
```
Header: magic 'PMIX' | version u8 | flags u8 | noteCount u16 | nameCount u16
        | edgeCount u32 | tagPostCount u32 | poolBytes u32 | crc32 of body
Pool:   concatenated (u8 len, bytes) strings — lowercased note basenames,
        tag names, vault-relative dir paths (deduped)
Names:  nameId -> pool offset (u32) — all link targets, incl. unresolved "ghosts"
Files:  per note: nameId u16 | dirId u16 | mtime u32 | size u32 | flags u8
        (fileId = array position)
Links:  grouped by source: srcFileId u16 | count u16 | [dstNameId u16 ...]
Tags:   grouped by source: srcFileId u16 | count u16 | [tagNameId u16 ...]
```

**Link targets are interned names, not fileIds.** Obsidian semantics require links to nonexistent notes ("ghosts") to survive and auto-resolve when the note is later created. Resolution (nameId → fileId, case-insensitive basename match) is computed at load and patched on create/rename/delete.

**Deliberately NOT stored:** heading lists (the outline view parses the already-loaded `Document`; `[[Note#Heading]]` anchors are re-parsed from raw editor text at follow time and resolved by scanning the target note on open — a file read that happens anyway), link line numbers (backlink positions found by scanning the opened Document), and full-text terms (no inverted index — see Search below).

### In-RAM layout
Flat arrays, single allocation each, in PSRAM: string pool + name offsets (~35 KB), file table (~13 KB), forward edges (~20 KB), tag postings (~12 KB), name→file resolution (~4 KB) ≈ **85 KB for a 1000-note vault**. Cap: **1500 notes**. Derived reverse maps (backlinks by nameId, notes by tagId) also PSRAM-resident. Expected snapshot size ≈ 110 KB on SD for 1000 notes.

### Incremental update on save
`obsidianOnSave(path)` — a hook in TXT's save path alongside the existing `writeMetadata()` call:
1. Re-run the streaming extractor over the just-saved file **from SD** (never from the wrapped 64-char `Line` array, so wrap-splitting can't corrupt tokens; rebuild and incremental share one extraction code path).
2. Diff against the note's in-RAM forward postings; update edges/tags/mtime in place.
3. Append one self-contained log record (strings, not ids, so replay works against an older snapshot): `u16 len | u8 type | fileId | mtime | links… | tags… | crc8`.
4. `NEW`/`DEL`/`REN` records are appended by the vault browser's file operations (REN carries old+new path).

Concurrency is a non-issue: all mutation happens on the core-1 loop task inside the save path; the core-0 e-ink task only reads render state.

### Staleness (out-of-band edits)
SD is the sync boundary, so edits happen off-device. Entering USB MSC mode (or an SD remount) sets an NVS dirty flag; the next Obsidian launch runs an mtime/size diff walk against the file table (stat-only for unchanged files; FAT's 2 s mtime granularity is fine) and re-extracts only changed/added files, dropping deleted ones. Full rebuild remains available from the menu and is the fallback for any corruption or invariant violation.

## Phase roadmap

Ordered so every phase ends with a usable increment on-device, and the risky centerpiece (the index) is de-risked before features depend on it.

| Phase | Theme | Usable increment | Tasks |
|-------|-------|------------------|-------|
| 0 | Foundation | Vault browser + editor, no index code | [01](01-app-scaffold.md) → [02](02-vault-browser.md) → [03](03-txt-obsidian-mode.md) |
| 1 | Index core | Trustworthy persistent index; recent-files list; first-run rebuild UX | [04](04-md-extractor.md), [05](05-index-format.md) → [06](06-index-rebuild.md) → [07](07-index-incremental.md) → [08](08-index-staleness.md) |
| 2 | MVP linking — "this is Obsidian" | Wikilinks, backlinks, quick switcher, tags | [09](09-wikilink-render-follow.md) → [10](10-backlinks-pane.md), [11](11-quick-switcher.md), [12](12-tag-browser.md) |
| 3 | Daily notes + structure | Daily-note workflow, outline, heading deep links | [13](13-daily-notes.md), [14](14-outline-deeplinks.md) |
| 4 | Search | Ranked content search, then regex | [15](15-search-content.md) → [16](16-search-regex.md) |
| 5 | Editor delight | Vim mode | [17](17-vim-mode.md) |

Dependency spine: 01 → 02 → 03; 04/05 can start in parallel with Phase 0; 09 gates all Phase 2–3 user-facing features.

## Explicit cuts / future ideas

| Cut | Rationale |
|-----|-----------|
| Live / global graph view | Force-directed layout + e-paper full-refresh is a fundamentally bad pairing. |
| Static local graph (note + 1-hop neighbors) | **Future idea** — feasible as a single full-refresh render fed by the in-RAM index; deferred to keep the roadmap lean. |
| Bazaar (OTA) port | **Future idea** — "native now, Bazaar later." A port needs its own editor copy (OS apps are `#if !OTA_APP`), accepts reboot-per-launch UX, and cold-loads the index from SD each session. Revisit once the native app is proven. |
| Plugins / themes / CSS | Obsidian plugins are JS against Electron APIs; a parallel ecosystem, not a port. |
| Sync | SD card is the sync boundary; sync the card's contents externally. |
| Embeds `![[...]]`, images, attachments, canvas | Rendering cost and scope; plain-text links still round-trip safely. |
| Inverted full-text index | ~10× index size and ~5× complexity for vaults small enough to scan in seconds. Revisit if vault >5 MB or search pain. |
| Frontmatter beyond `tags:` | Aliases noted as future; everything else ignored (but preserved byte-for-byte on save). |
| Checkbox-toggle UX, folding, multi-vault | TASKS app exists; folding is editor scope-creep; one vault (`/notes`) configurable later. |

## Conventions for implementers

- **Each task file in this folder is the spec** for one PR-sized unit. Follow its acceptance criteria literally; they are phrased as observable device behavior or verifiable code properties.
- **Both PlatformIO envs must build** (`PM_PRODUCTION`, `PM_BETA`) for every task, even though features are PSRAM-gated.
- **Pure logic gets host-runnable unit tests** (extractor, index format, regex engine) — a native test harness, not device-only testing.
- Follow existing idioms: `JOURNAL.cpp` app shape, `#if BOARD_HAS_PSRAM` + `ps_malloc` allocation, `KB().updateKeypress()` polling, `TOUCH().updateScroll()`, `EINK()`/`OLED()` singletons, NVS `Preferences` namespace `"PocketMage"` for settings, never `listDir()` (10-file cap, `config.h:15`) — use a FILEWIZ-style directory walk.
- Never store derived data inside the vault; `/sys/obsidian/` only.
