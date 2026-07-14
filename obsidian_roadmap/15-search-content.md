# 15 — Content Search

**Goal:** Vault-wide search: instant title/tag hits from the index, followed by a streaming full-content scan, ranked with newest-first tie-breaking.

**Phase:** 4 · **Dependencies:** [02](02-vault-browser.md) (walker), [05](05-index-format.md) (ranking metadata)

## Design notes

- Entered from the Obsidian menu; query typed on the OLED, scan starts on Enter.
- **Two-stage results:**
  1. **Instant (index):** basename matches and tag matches render on the e-ink immediately, before any file is opened.
  2. **Streaming (content):** every vault `.md` is read in 512-byte chunks with boundary carry-over (reuse 04's chunking approach); case-insensitive literal match; hits append to the list progressively (batch e-ink updates every N hits or M files — never per-hit refresh).
- **Ranking bands:** title > tag > content; within each band, mtime descending (newest first). Content hits show the note name + folder.
- **Progress + cancel:** OLED shows `n/total files`; back key cancels mid-scan, keeping hits found so far. Expected 5–15 s for a few-MB vault; pet the watchdog.
- Selecting a content hit opens the note and scrolls to the first match (scan the loaded `Document`, same approach as 10's jump-to-occurrence).
- **No inverted full-text index** — an explicit cut (see CLAUDE.md); revisit if the vault exceeds ~5 MB or scan time becomes painful.

## Out of scope

Regex (16), multi-term/boolean queries, match-context snippets in the result list, search-and-replace.

## Acceptance criteria

- [ ] Title and tag hits appear before the content scan reads its first file.
- [ ] Results are ordered title > tag > content, newest-first within each band, with no duplicate rows for a note matching multiple bands.
- [ ] A match spanning a 512-byte chunk boundary is found.
- [ ] The scan is cancellable mid-flight via the back key, retaining hits found so far.
- [ ] Selecting a content hit opens the note scrolled to the first match.
- [ ] OLED progress runs throughout; no watchdog trips on a multi-MB vault.
