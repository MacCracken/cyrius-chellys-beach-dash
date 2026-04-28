# ADR 0001 — Mechanical homage from observation, not port

**Status**: Accepted
**Date**: 2026-04-28

## Context

*Skate or Die* (Electronic Arts, 1987) is the mechanical inspiration for Chelly's Beach Dash. EA still owns the IP. AGNOS's standing rule is "no ROM, no source, no asset contact" for any inspired-by title in the Cyrius game library — same discipline that shaped *cyrius-doom* (Carmack-relicensed source still not used; observation-only), *cyrius-nba-jam* (Midway/WB-IP), and *cyrius-super-plumber-twins* (Nintendo IP).

## Decision

- **No EA source, no ROM, no extracted assets.** All design traces to publicly documented sources: gameplay video, manual scans, design writeups, contemporaneous reviews.
- **Mechanical homage only.** Trick-combo grammar, half-pipe-as-vertical-system, hazard-dodge-as-skill-axis — these are mechanics, not assets. Mechanics are not copyrightable in the way sprites and trademarks are.
- **No EA-specific names, characters, level titles, or marks.** Rodney Recloose, Lester (the announcer), the EA logo, "Skate or Die" itself as in-game text — all out. The game is *Chelly's Beach Dash*, not a *Skate or Die* clone branded otherwise.
- **EA-IP distinctiveness bar is relaxed.** *Skate or Die* is a 38-year-old NES-era title; the mechanical-homage discipline is the relevant constraint, not strict-imitation-avoidance. (Compare ADR 0002's vineyard-sim distinctiveness bar in `cyrius-grapevine`, which is *stricter* because Stardew Valley is a current commercial product — different vintage, different bar.)

## Mechanical mapping

| Skate or Die concept | Chelly's Beach Dash analog |
| --- | --- |
| Trick combos | Tail-wag / leap combos |
| Half-pipe | Dune jumps (vertical-axis air time) |
| Urban hazards | Boardwalk crabs, seagulls, driftwood |
| Finish line | Owner reunion at the pier |
| Skater character | Chelly (Black Bichpoo) |

The grammar is *Skate or Die*-shaped; the surface — beach, dog, dunes, pier — is original.

## Consequences

- The game's character and setting are AGNOS-original; the mechanical loop is in the lineage of *Skate or Die*.
- Reviewers / press will note the homage; that's expected and welcome. The framing is "inspired by," not "clone of."
- This ADR should be read alongside `cyrius-doom`'s observation-only discipline and `cyrius-nba-jam`'s reimplementation-from-observation precedent. Same principle, different IPs.
- If a future v1.x feature surfaces that *would* require EA-specific assets or trademarks (e.g., a "Skate or Die mode"), this ADR refuses it. Refusal is the design.

## See also

- Genesis: `docs/design-patterns.md` §0 (Refusal as Architecture)
- Sibling: `cyrius-doom` (Carmack-relicensed source still not used)
- Sibling: `cyrius-nba-jam` (Midway/WB IP, observation-only)
