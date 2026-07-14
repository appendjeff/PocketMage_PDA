# 02 — Vault Browser

**Goal:** A vault-scoped recursive `.md` browser with open / create / rename / delete, scrolled by the touch bar.

**Phase:** 0 · **Dependencies:** [01](01-app-scaffold.md)

## Design notes

- Vault root stored in NVS `Preferences` (namespace `"PocketMage"`), key e.g. `VAULT_DIR`, default `/notes` (TXT's existing default — zero migration).
- **Never use `listDir()`** — it's hard-capped at 10 entries (`MAX_FILES`, `include/config.h:15`). Write a dedicated recursive walker following FILEWIZ's pattern: `src/OS_APPS/FILEWIZ.cpp:20` (`MAX_CACHED_FILES 200`), its `FileObject{address,name,extension,type}` struct (~line 40), and its `openNextFile()` iteration (~line 103). FILEWIZ already recognizes `.md` (type `'T'`, ~line 70).
- Paginate per-directory rather than caching the whole tree, so deep vaults never blow past a fixed cache.
- Filter the listing to `.md` (and optionally `.txt`); hide dotfiles and `/sys`.
- Scroll via `TOUCH().updateScroll(count, selection)`; select/open with Enter; file ops (new/rename/delete) behind a FUNC-key action menu, using `PM_SDAUTO()` ops (`delFile`, `renFile`) so the metadata sidecar stays in sync.
- New-note flow: prompt for a name on the OLED (`oledLine` typing pattern), create `<name>.md` in the current directory, then open it in the editor (via 03 once it lands; until then, `TXT_INIT(path)` is acceptable scaffolding).
- File create/rename/delete must be routed through a single chokepoint function — task [07](07-index-incremental.md) will hook `NEW`/`DEL`/`REN` index records onto it.

## Out of scope

Editor hosting/return-to-browser (03), any index integration (07), quick switcher (11).

## Acceptance criteria

- [ ] The browser lists `.md` files under `/notes` including files in subdirectories (folders navigable).
- [ ] Selecting a file opens it in the editor; leaving the editor returns to the browser with the prior selection intact (full behavior lands with 03; until then opening via `TXT_INIT` is acceptable).
- [ ] A new-note action creates `<name>.md` in the current directory and opens it.
- [ ] Rename and delete work and are reflected in the listing immediately.
- [ ] A directory with more than 200 files paginates or otherwise indicates truncation — never silently drops entries or crashes.
- [ ] Non-`.md`/`.txt` files and the `/sys` tree are not shown.
