# cyrius-chelly-beach-dash

**Chelly's Beach Dash** — 2.5D arcade beach-runner in [Cyrius](https://github.com/MacCracken/cyrius). Trick-combo dash across the beach to the pier.

A LIGHT\*OCEAN\*STUDIOS title.

## Concept

A dog runs across a sun-warmed beach toward her owner waiting at the end of the pier. Tail-wag and leap combos chain across dune jumps; boardwalk crabs, gulls, and driftwood are the hazards.

Mechanical inspiration: *Skate or Die* (Electronic Arts, 1987) — reimplementation from observation, not a port. A 38-year-old NES-era title, mechanical-only homage; no source, no ROM, no trademark imagery touched. See [`docs/adr/0001-mechanical-homage-from-observation.md`](docs/adr/0001-mechanical-homage-from-observation.md).

## Library position

Sits alongside [`cyrius-nba-jam`](https://github.com/MacCracken/cyrius-nba-jam) and [`cyrius-grapevine`](https://github.com/MacCracken/cyrius-grapevine) in the 2D sprite / AI / state lane of the Cyrius game library. Tooling investment compounds across the lane.

Consumer-facing arcade cousin of [`cyrius-chellys-beach-adventure`](https://github.com/MacCracken/cyrius-chellys-beach-adventure) (the slots-variant B2B platform demo) — same characters, separate game.

## Scope discipline

v0.2.0 is the smallest beach-runner loop that's actually a game — one lane, one jump, one hazard family, one pier finish. The full trick-combo / dune-system / multi-hazard catalog accretes through later versions. See [`docs/development/roadmap.md`](docs/development/roadmap.md).

## Build

```sh
cyrius deps
cyrius build src/main.cyr build/cyrius-chelly-beach-dash
cyrius test
```

## License

GPL-3.0-only.
