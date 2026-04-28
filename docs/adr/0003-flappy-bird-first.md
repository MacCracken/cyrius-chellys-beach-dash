# ADR 0003 — Flappy-Bird-first: v0.2.0 is the smallest real game

**Status**: Accepted
**Date**: 2026-04-28

## Context

The "magnum opus first" failure mode is the canonical way solo / small-team games die: the dream-game scope is loaded into v0.1, no shippable v0.2.0 ever lands, and the developer burns out before any real iteration learning happens. This is documented user-side as the **#1 lesson from game dev**: ship Flappy Bird first.

The Cyrius game library is not exempt. Every catalog game inherits this discipline.

## Decision

**v0.2.0 is the smallest beach-runner loop that's actually a game.** The full trick-combo / dune-system / multi-hazard / sister-character / leaderboard catalog is the **destination** v1.x accretes toward — never the **starting point** v0.2.0 attempts.

### v0.2.0 scope (locked)

- One scrolling beach lane (single direction)
- Chelly autoruns; player presses one button (jump)
- One hazard family (driftwood logs)
- Pier at the end of the lane = win
- Hitting a hazard = run ends, retry from start
- Two-layer parallax background
- One ambient audio bed + one jump SFX
- Local high-score (run distance / time)

That is the whole game at v0.2.0. Anything else listed in the README, articles, or roadmap belongs to v0.3+.

### Magnum-opus scope (deferred to v1.x)

- Trick-combo grammar → v0.3.0
- Mykala as sidekick → v0.3.0
- Multi-hazard catalog (crabs, gulls, more) → v0.3.0+
- Dune jumps (vertical-axis input) → v0.4.0
- Time-of-day variants → v0.5.0
- Soundtrack, sigil-signed leaderboard, settings → v0.5.0 → v1.0
- Online leaderboard / co-op / seasonal variants → v1.x+

## Why this matters

The catalog entry (in `agnosticos/docs/development/applications/shared-crates.md`) describes the **destination** of Chelly's Beach Dash — the trick-combos / dune system / multi-hazard cast / pier reunion. That description is correct as the destination. It is **not** a v0.2.0 scope checklist. Press / articles / marketing for v0.2.0 must describe the v0.2.0 loop, not the catalog destination.

This ADR is the place to point at when feature creep tries to land in v0.2.0. The answer is "destination, not starting point — see ADR 0003."

## Consequences

- The first shippable release is small enough to actually ship.
- Iteration learning starts at v0.2.0, not at v1.0 attempt #1.
- Each v0.x release earns its scope by what was learned in the previous one.
- Catalog framing and v0.x framing must be distinguished in any public artifact.

## See also

- Genesis private memory: `feedback_ship_flappy_bird_first.md` (the rule itself)
- Sibling: `cyrius-grapevine` summer-arc demo (Act-1-World-1 gray-box, not three acts)
- Sibling: `cyrius-mine-cart` (rails-constrained as the Flappy Bird of 3D)
