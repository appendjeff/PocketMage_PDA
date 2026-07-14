# 13 — Daily Notes

**Goal:** An Obsidian-compatible daily-note workflow: today's note one action away, prev/next-day breadcrumbs, and `[[YYYY-MM-DD]]` links that resolve into the daily folder.

**Phase:** 3 · **Dependencies:** [03](03-txt-obsidian-mode.md), [09](09-wikilink-render-follow.md)

## Design notes

- **Location:** `<vault>/daily/YYYY-MM-DD.md` — Obsidian-compatible naming so date wikilinks work identically on desktop. Folder name NVS-configurable (default `daily`).
- **"Today" action** on the Obsidian menu (alias `today` from HOME too, via `commandSelect()`): create-if-missing, then open. If `<vault>/templates/daily.md` exists, seed new daily notes from it. Date from the RTC (`RTClib` is already a dependency).
- **Breadcrumb navigation** inside a daily note: FUNC+←/→ jumps to the previous/next **existing** daily note (skip gaps); OLED shows the target date while cycling. Detection: current file matches the `daily/` + date-name pattern.
- **Date-link resolution:** in 09's follow flow, a target matching `YYYY-MM-DD` that doesn't resolve to any file resolves into the daily folder — create-on-follow prompts to create `daily/YYYY-MM-DD.md`. This makes Jeff's heavy `[[2026-07-13]]`-style linking work end-to-end.
- **The JOURNAL app and `/journal/YYYYMMDD.txt` remain untouched** — they are a separate feature; do not migrate or bridge them in this task.

## Out of scope

Calendar-grid picker UI, periodic notes (weekly/monthly), journal→daily migration tooling (possible future task).

## Acceptance criteria

- [ ] "Today" from the Obsidian menu opens today's note, creating it (from the template when present) on first use of the day.
- [ ] Prev/next-day navigation from a daily note reaches every existing daily note in order and skips missing days without error.
- [ ] Following `[[2026-07-13]]` from any note opens `daily/2026-07-13.md`, offering creation if absent.
- [ ] Newly created daily notes are indexed immediately — backlinks from date links appear in the target's backlinks pane.
- [ ] The JOURNAL app's behavior and files are byte-for-byte unaffected.
