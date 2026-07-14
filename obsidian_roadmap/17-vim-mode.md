# 17 — Vim Mode

**Goal:** A modal (NORMAL/INSERT) editing layer for the TXT editor — off by default, zero impact when disabled.

**Phase:** 5 · **Dependencies:** [03](03-txt-obsidian-mode.md) (benefits all TXT modes, so only the editor-hosting groundwork is required)

## Design notes

- **Architecture:** an input-translation layer *in front of* `editor(inchar)` (`src/OS_APPS/TXT.cpp:1713`), keyed off a mode flag. In INSERT mode (and whenever the feature is disabled) every key passes through untouched; in NORMAL mode keys translate to cursor/edit operations implemented against TXT's existing cursor and `Document` primitives. TXT internals stay untouched apart from the interception point.
- **Scope of commands:**
  - Motions: `h j k l`, `w b`, `0 $`, `gg G`
  - Enter INSERT: `i a o O`
  - Operators: `x`, `dd`, `yy`, `p` (single-line yank buffer is sufficient)
  - Return to NORMAL: the keyboard has no ESC — pick a key (recommend a single back-key (12) tap, with double-tap or FUNC+back preserving the old exit behavior) and document it in code and help text.
- **Mode indicator:** OLED shows `-- NORMAL --` / `-- INSERT --` (the OLED is the perfect vim statusline; e-ink stays untouched on mode switches).
- **Setting:** `VIM_MODE` bool in NVS (`Preferences` `"PocketMage"`), toggled from SETTINGS (`settingCommandSelect()`), default **off**.
- Applies to all TXT modes (TXT app, `JOURNAL_MODE`, `OBSIDIAN_MODE`) uniformly — it's an input-layer feature, not an Obsidian feature; it must not interfere with mode-specific back/save handling when disabled.
- **Yank buffer:** one `Line`-sized static buffer; no register system.

## Out of scope

VISUAL mode, counts (`3dd`), `/` in-editor search, `:` ex commands, undo (TXT has no undo system to build on — a future task if ever), multi-line yank.

## Acceptance criteria

- [ ] With `VIM_MODE` off, editor behavior is byte-identical to today in all three TXT modes (no added latency, no changed key handling).
- [ ] With it on: all listed motions and operators work on-device, including at document edges (first/last line, empty lines).
- [ ] The NORMAL/INSERT indicator is always visible on the OLED while editing, and the NORMAL-return key is documented in help text.
- [ ] The toggle persists across reboots (NVS) and is reachable from SETTINGS.
- [ ] `p` after `dd`/`yy` restores the line correctly, including its markdown style type.
- [ ] Both PlatformIO envs build; no regressions in JOURNAL/OBSIDIAN back/save flows with vim on or off.
