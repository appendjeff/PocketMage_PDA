# 03 — TXT Obsidian Mode

**Goal:** Host TXT.cpp's editor inside the Obsidian app via a new `OBSIDIAN_MODE`, with a save hook for the index.

**Phase:** 0 · **Dependencies:** [01](01-app-scaffold.md), [02](02-vault-browser.md)

## Design notes

Mirror the existing `JOURNAL_MODE` precedent exactly:

- Add `OBSIDIAN_MODE` to `enum TXTState_NEW` (`src/OS_APPS/TXT.cpp:54`).
- Add `TXT_INIT_ObsidianMode(String path)` modeled on `TXT_INIT_JournalMode()` (`TXT.cpp:2083`): `initDocMemory()`, load the given file, set `CurrentTXTState_NEW = OBSIDIAN_MODE`. Unlike `TXT_INIT` (which hardcodes a `/notes` fallback, ~`TXT.cpp:2068`), the path always comes from the caller.
- Extend the return-to-caller branches that currently check `!= JOURNAL_MODE` (`TXT.cpp:1833`, `1840`, `1845`, `1862`): in `OBSIDIAN_MODE`, back/save must return to the Obsidian app (re-enter its browser state), not `HOME_INIT()`.
- Add the hook `void obsidianOnSave(const String& path)` — declared in `globals.h`, defined in `OBSIDIAN.cpp`, called from `saveMarkdownFile()`'s call sites in the `OBSIDIAN_MODE` path (next to the existing `writeMetadata()` call). **No-op body until task 07.**
- Obsidian's own navigation state (current directory, selection, later the back-stack) lives in `OBSIDIAN.cpp` statics so it survives the round-trip through TXT — same trade JOURNAL makes with the shared `document` global.

**Risk:** TXT's globals (`doc_ptr`, cursor, scroll) are shared across all modes. That is the accepted cost of reuse; nothing Obsidian-specific may be stored in TXT statics.

## Out of scope

Wikilink rendering or following (09), any real body for `obsidianOnSave` (07).

## Acceptance criteria

- [ ] Editing and saving a note opened from the Obsidian browser behaves identically to the TXT app (headers, wrap, fonts, scrolling).
- [ ] Back from the editor returns to the Obsidian browser with the prior directory and selection intact — not to HOME.
- [ ] `obsidianOnSave` fires exactly once per save with the correct absolute path (verify via serial log).
- [ ] Opening the same file from FILEWIZ or the TXT app still behaves exactly as before (no regression to `TXT_` or `JOURNAL_MODE` flows).
- [ ] Both PlatformIO envs build.
