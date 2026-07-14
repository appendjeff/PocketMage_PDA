# 01 — App Scaffold

**Goal:** Register `OBSIDIAN` as a native OS app with a stub menu screen, wired into every OS touchpoint.

**Phase:** 0 · **Dependencies:** none

## Design notes

Model the app on `src/OS_APPS/JOURNAL.cpp` (188 lines): an internal state enum, `volatile bool newState`, `OBSIDIAN_INIT()` sets `CurrentAppState = OBSIDIAN` + keyboard mode + `newState = true`, `processKB_OBSIDIAN()` polls `KB().updateKeypress()`, `einkHandler_OBSIDIAN()` draws when `newState`/`updateScreen` is set.

The registration checklist is mechanical but scattered across six files — do all of them:

1. `include/globals.h:39` — add `OBSIDIAN` to the `AppState` enum; add prototypes for the three entry points.
2. `src/PocketMageV3.cpp` — add a `case OBSIDIAN:` to `applicationEinkHandler()` (~line 18) and `processKB()` (~line 70), at the `// ADD APP CASES HERE` markers.
3. `src/globals.cpp` — add name + icon to `appStateNames[]` / `appIcons[]` (note: these arrays are hand-ordered for the HOME grid, not index-matched to the enum).
4. `src/OS_APPS/HOME.cpp` — launch aliases in `commandSelect()` (line 32), e.g. `"obsidian"`, `"obs"`, and the next free number.
5. `src/UTILS.cpp` — add a `case` in `loadState()` (~lines 258–285) so the app is restorable after sleep/wake and wake-key launchable.
6. New file `src/OS_APPS/OBSIDIAN.cpp`, guarded `#if !OTA_APP` like its siblings.

The stub screen: e-ink menu listing the planned entry points (Browse, Recent, Search, Daily — inert for now), status bar via `EINK().drawStatusBar()`, OLED feedback via `OLED().oledWord()`. On non-PSRAM builds (`BOARD_HAS_PSRAM == 0`), show a "requires production hardware" message instead of the menu.

**Icon:** needs a new bitmap in `include/assets.h` following the existing app-icon format.

## Out of scope

Any vault/file logic (02), any index code (05+). The menu items may be dead labels.

## Acceptance criteria

- [ ] Typing `obs` (or `obsidian`) at the HOME prompt launches the app; the HOME grid shows its name and icon.
- [ ] The back key (keycode 12) returns to HOME.
- [ ] With the app open, letting the device deep-sleep and waking restores the Obsidian app via `loadState()`.
- [ ] E-ink shows the stub menu with the standard status bar; OLED shows app feedback while inside.
- [ ] `PM_BETA` (non-PSRAM) build compiles and the app shows the hardware-gate message instead of crashing.
- [ ] Both PlatformIO envs build warning-clean for the new/changed files.
