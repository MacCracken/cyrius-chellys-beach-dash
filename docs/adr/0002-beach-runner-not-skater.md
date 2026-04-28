# ADR 0002 — Beach-runner, not skater; the dunes ARE the half-pipe

**Status**: Accepted
**Date**: 2026-04-28

## Context

The mechanical homage to *Skate or Die* (see ADR 0001) carries an implicit pull toward the original setting: skate park, urban concrete, half-pipe-as-bowl, neon-80s-suburb mood. That's the obvious direction. It is also the wrong direction for this title.

Chelly's Beach Dash sits in the "Chelly's Beach Adventure" brand alongside `cyrius-chellys-beach-adventure` (the slots-variant B2B demo). The slots variant established the beach setting, the warm golden-hour palette, and Chelly + Mykala as the cast. The arcade-runner cousin shares that surface — different game, same world.

## Decision

The setting is **the beach**. Period. The skate-park / urban / concrete / half-pipe-bowl register is **out of scope at every milestone**.

The half-pipe's mechanical role is taken by **dunes**:

- Dunes provide vertical-axis input opportunity (climb / drop / hangtime).
- Dunes enable the "air time enables higher-tier combos" loop that the half-pipe served in the original.
- Dunes belong to the beach naturally — no setting friction, no "why is there concrete on the beach" reader question.

The hazards' mechanical role (urban hazards: cars, dogs, brick walls) is taken by **boardwalk-and-shore hazards**:

- Boardwalk crabs (ground-level hazard, scuttle pattern)
- Seagulls (dive-bomb hazard, requires duck or sprint timing)
- Driftwood (static obstacle, requires jump)

These are mechanically sufficient and setting-coherent.

## What this ADR refuses

- "Add a skate park level" — refused
- "Add an urban / concrete level for variety" — refused
- "Add a literal half-pipe as a special beach prop" — refused
- "Add a skater rival to race" — refused (no human characters in the foreground; the cast is Chelly + Mykala + ambient beach-goers as scenery, not racers)
- "Add boss fights" — refused (this is an arcade-runner, not a beat-'em-up)

## Why this matters

The discipline is the same one `cyrius-grapevine`'s ADR 0002 applies to its vineyard-focus rule: when the genre's center-of-gravity pulls toward a feature catalog the design has explicitly refused, refusal must be load-bearing in the ADR layer or it leaks into v0.5 / v0.6 feature creep. This ADR exists so future-self / future-agent has a clear refusal to point to.

## Consequences

- Visual identity locks to the beach palette (warm golden-hour, sand, surf, pier silhouette). Consistent with the slots-variant brand surface.
- Level variety is achieved through **time-of-day variants** (sun-up / golden-hour / dusk) and **beach-segment variants** (open beach / boardwalk approach / pier sprint), not setting variants.
- The game stays one coherent thing. v1.0 ships as a beach-runner. v1.x can deepen the beach; it does not break out of it.

## See also

- ADR 0001 — Mechanical homage from observation
- `cyrius-grapevine` ADR 0002 — vineyard-focus scope-discipline (parallel pattern)
- Sister: `cyrius-chellys-beach-adventure` — same brand surface
