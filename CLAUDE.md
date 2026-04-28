# cyrius-chelly-beach-dash — Claude Code Instructions

> **Core rule**: this file is **preferences, process, and procedures** — durable rules that change rarely. Volatile state (current version, milestone status, hazard count, level count, save-format version) lives in [`docs/development/state.md`](docs/development/state.md). Do not inline state here.

## Project Identity

**cyrius-chelly-beach-dash** — 2.5D arcade beach-runner in Cyrius. Trick-combo dash across the beach to the pier.

- **Type**: Binary (game)
- **License**: GPL-3.0-only
- **Language**: Cyrius
- **Version**: `VERSION` at project root is source of truth
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Studio banner**: LIGHT\*OCEAN\*STUDIOS
- **Library position**: 2D sprite/AI/state lane (same as cyrius-nba-jam, cyrius-grapevine)
- **Sister project**: [cyrius-chellys-beach-adventure](https://github.com/MacCracken/cyrius-chellys-beach-adventure) — same characters, separate game (slots-variant B2B demo)

## Goal

Ship a small, sharp, replayable arcade beach-runner that carries Cyrius into the trick-combo arcade genre. Mechanical inspiration is *Skate or Die* (EA, 1987) — homage-from-observation, not port. Consumer-facing standalone game.

## Current State

> Volatile state lives in [`docs/development/state.md`](docs/development/state.md).

## Scaffolding

Scaffolded 2026-04-28 via `cyrius init cyrius-chelly-beach-dash`.

## Quick Start

```sh
cyrius deps
cyrius build src/main.cyr build/cyrius-chelly-beach-dash
cyrius test
CYRIUS_DCE=1 cyrius build src/main.cyr build/cyrius-chelly-beach-dash
```

## Key Constraints

- **Reimplementation from observation, not port.** No EA / *Skate or Die* source, ROMs, or assets touched. Mechanics trace to documented public sources (gameplay video, manual scans, design writeups). EA-IP distinctiveness bar is relaxed — 38-year-old NES-era title, mechanical-only homage. See ADR 0001.
- **Ship the smallest real game first.** v0.2.0 = one lane, one jump, one hazard family, one pier finish. Full trick-combo catalog accretes across versions. Magnum-opus framing belongs to v1.0+, never v0.1. See ADR 0003.
- **Beach-runner scope-discipline is load-bearing.** No skate park. No urban setting. No half-pipe-as-bowl. The dunes ARE the half-pipe re-encoded. Any proposal to "add a city level" / "add a skate-rival" / "add boss fights" violates the design.
- **Same characters as the slots variant.** Chelly (Black Bichpoo) is the player character. Mykala (GSD/Chow mix) appears as sidekick / bonus character. Designs stay coherent across both Chelly's Beach Adventure projects. (See genesis private memory for character handling.)
- **Same warm golden-hour beach theme as the slots variant.** Visual palette continuity across the brand.
- **No FFI, no ML-assisted art, no ROM/source-derived anything.** Same rule as rest of AGNOS.

## Development Process

### Work Loop

1. Pick next item from `docs/development/roadmap.md`
2. Implement against (planned) mabda / kiran / impetus / shravan
3. `cyrius build` → `cyrius test` → run binary
4. Playtest — arcade feel is playtest-gated (jump weight, combo timing, hazard read)
5. Update CHANGELOG + `state.md` on milestone boundary

### Closeout Pass

1. Full test suite green
2. Manual full-run playthrough (start → pier)
3. `cyrius lint` clean
4. `CYRIUS_DCE=1 cyrius build` — release size in CHANGELOG + `state.md`
5. Version triple in sync (`VERSION`, `cyrius.cyml`, CHANGELOG header)

## Key Principles

- **Tight loop > big level catalog.** A 90-second run that's perfect beats a 12-level run that's loose.
- **Read before reaction.** Hazards must be visible early enough to react — no cheap-deaths.
- **Combos are the depth, not the skill floor.** New player can finish a level on jumps alone; combo system is the mastery axis.
- **Cozy register over hostile register.** Failure composts (retry-friendly). Beach is warm, not punishing.
- **Sister-character is real, not skin.** Mykala has her own behavior — she isn't a recoloured Chelly.

## Rules (Hard Constraints)

- **Read genesis repo CLAUDE.md first** (`/home/macro/Repos/agnosticos/CLAUDE.md`)
- **Do not commit or push** — user handles git
- **NEVER use `gh` CLI** — curl to GitHub API only
- No EA / *Skate or Die* asset references in code, comments, or assets (no Rodney Recloose, no specific track / level names, no logo)
- No combat, no bosses, no urban-skatepark setting
- No FFI, no ML-assisted art, no ROM/source-derived anything
- Do not inline volatile state in this file

## Docs

- [`docs/adr/`](docs/adr/) — ADR 0001 (mechanical homage from observation), ADR 0002 (beach-runner-not-skater scope), ADR 0003 (Flappy-Bird-first v0.2.0 scope)
- [`docs/architecture/`](docs/architecture/) — non-obvious invariants
- [`docs/design/`](docs/design/) — beach / dune / hazard / character direction
- [`docs/development/roadmap.md`](docs/development/roadmap.md), [`state.md`](docs/development/state.md)

## CHANGELOG Format

Keep a Changelog. Arcade-feel tweaks (jump weight, combo window, hazard timing) get a **Feel** subsection.
