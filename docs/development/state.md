# cyrius-chelly-beach-dash — State

Volatile per-release snapshot. Refresh every release. CLAUDE.md links here for live state.

## Version

- **Current**: 0.1.0 (scaffold)
- **Cyrius toolchain**: 5.7.24 (pinned in `cyrius.cyml [package].cyrius`)
- **Genesis repo**: agnosticos 2026.4.27

## Milestone status

- M0 — Scaffold: **done** (2026-04-28)
- M1 — Engine spike: not started
- M2 — Flappy Bird of beach-runners: not started
- M3 — Combo grammar: not started
- M4 — Dunes: not started
- M5 — Polish / content: not started

## Surface area

- Lines of Cyrius (src/): ~10 (placeholder main + test)
- Tests: scaffold defaults (`tests/cyrius-chelly-beach-dash.tcyr` + bcyr/fcyr stubs) — pass on `cyrius test`
- Hazard families implemented: 0 / 3 planned for v0.4
- Combo grammar: not started
- Save format version: n/a (no saves yet)

## Dependencies (active)

- Cyrius stdlib (vendored via `cyrius init`): syscalls, alloc, fmt, io, str, string, vec, args, process, assert

## Dependencies (planned, not yet wired)

- mabda — rendering
- kiran — engine
- impetus — physics
- shravan — audio
- hisab — math
- sigil — high-score signing

## Build

- `cyrius build src/main.cyr build/cyrius-chelly-beach-dash` — clean
- Release size (`CYRIUS_DCE=1`): not yet measured

## Sister project

- [`cyrius-chellys-beach-adventure`](https://github.com/MacCracken/cyrius-chellys-beach-adventure) — slots-variant B2B demo. Separate game, shared characters and beach-theme palette.

## Library lane

- 2D sprite / AI / state — alongside `cyrius-nba-jam` and `cyrius-grapevine`. Not pulled ahead of either in priority.
