# Design notes

Per-area direction. Not specs — direction. Specs land in code.

## Setting

Warm golden-hour beach. Sand, surf, pier silhouette in the distance. Same palette family as the slots-variant B2B demo (`cyrius-chellys-beach-adventure`). Visual continuity across the brand is intentional — the two games are cousins, not strangers.

Time-of-day variants (sun-up, golden-hour, dusk) are level-progression flavor at M5, not a v0.2.0 concern.

## Cast

- **Chelly** — Black Bichpoo. Player character. Animation slots that matter most: *running*, *looking*, *jumping*, *tail-wag*, *leap*. Her silhouette and her motion are the brand — they aren't generic-dog placeholders.
- **Mykala** — GSD/Chow mix. Chelly's sister. Joins as sidekick at M3. Mykala's character treatment is *different* from Chelly's — Mykala's design can evolve from observation of the real dog; Chelly's design preserves the remembered self. Both are real animals; the discipline differs by life-status.
- **The owner** — at the end of the pier. Silhouette only. Not characterized further. The pier reunion is the goal frame, not a person to design.
- **Beachgoers** — ambient scenery, never gameplay-relevant in v0.x. They exist to make the beach feel populated.

(Private-layer character detail lives in genesis private memory — not in this repo.)

## Mechanical mapping (from ADR 0001)

| Skate or Die | Chelly's Beach Dash |
| --- | --- |
| Skater | Chelly |
| Trick combos | Tail-wag / leap combos |
| Half-pipe | Dune jumps |
| Urban hazards | Boardwalk crabs, seagulls, driftwood |
| Finish line | Owner reunion at the pier |
| Skate park | (refused — see ADR 0002) |

## Hazard families

- **Driftwood** (M2) — static, ground-level, jump-over.
- **Boardwalk crabs** (M3) — moving, ground-level, jump or sprint-past.
- **Seagulls** (M3) — dive-bomb pattern, duck or sprint-time.
- (more accrete with later milestones; never in v0.2.0)

## Audio direction

Chiptune-adjacent (NES-era register tip toward *Skate or Die*'s vintage) with ambient surf bed underneath. Surf bed is constant; chiptune layer rises with combo state. shravan-driven from M5 onward; before that, a single looping bed and a single jump SFX is sufficient.

## What we are NOT

- Not a skate park game (ADR 0002)
- Not an open-world beach exploration game (it's a runner)
- Not a beat-'em-up (no combat)
- Not a slot machine (the cousin project handles that)
- Not a port of *Skate or Die* (ADR 0001)
