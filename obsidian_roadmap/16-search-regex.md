# 16 — Regex Search

**Goal:** A regex mode layered onto content search, using a tiny vendored engine with a documented syntax subset.

**Phase:** 4 · **Dependencies:** [15](15-search-content.md)

## Design notes

- **Engine:** vendor a tiny C matcher in the spirit of `kokke/tiny-regex-c` into `lib/third_party/` (respecting its license). Supported subset: `. ^ $ * + ? [...] [^...] \w \W \d \D \s \S` and literal escapes. **Explicitly not `std::regex`** — its flash/stack cost is disqualifying on this target.
- **Matching model:** per-line, applied during the same streaming scan as 15 — buffer each line (cap at, say, 512 bytes; longer lines match against the first 512) and run the matcher. This sidesteps cross-chunk regex state entirely.
- **UX:** a leading `/` on the query (or a mode toggle key) switches to regex mode; the OLED indicates the mode. Invalid patterns (unbalanced `[`, trailing `\`) report an error on the OLED instead of scanning.
- Regex applies to the content-scan band only; title/tag instant hits remain literal.
- Document the supported syntax in an in-app help line and in this file's implementation notes.
- **Host-side tests** for the matcher against a table of pattern/input/expect cases, including the date pattern class (e.g. `\d\d\d\d-\d\d-\d\d`) and pathological patterns (no exponential blowup — the engine must be linear-ish or input-capped).

## Out of scope

Capture groups, alternation `|`, `{n,m}` counted repetition, multi-line patterns, replace.

## Acceptance criteria

- [ ] `\d\d\d\d-\d\d-\d\d`-class patterns within the subset find all matching notes across the vault.
- [ ] An invalid pattern reports a clear error and never starts (or hangs) a scan.
- [ ] A regex scan of a multi-MB vault completes without watchdog trips, and remains cancellable.
- [ ] The supported-syntax list is visible in-app (help text) and matches the engine's actual behavior.
- [ ] Host-runnable matcher tests pass, including pathological-pattern time bounds.
