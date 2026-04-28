# cyrius-chelly-beach-dash — Roadmap

Milestones from scaffold to v1.0. Each milestone shipped as a tagged release. Volatile per-version detail lives in [`state.md`](state.md).

## Guiding rule — Flappy-Bird-first

v0.2.0 is the smallest beach-runner loop that's actually a game. The magnum-opus catalog is what later versions accrete *toward*, never what v0.2.0 attempts. See [ADR 0003](../adr/0003-flappy-bird-first.md).

---

## M0 — Scaffold (v0.1.0) — DONE 2026-04-28

- `cyrius init` project layout
- README, CLAUDE.md, ADRs 0001–0003
- Roadmap + state snapshot
- Cyrius toolchain pin 5.7.24
- `hello from cyrius-chelly-beach-dash` builds and runs

---

## M1 — Engine spike (v0.1.x)

Smallest possible engine integration. No game yet — just confirm the runtime can draw a sprite, scroll a background, and read input.

- mabda: open a window, clear to a beach palette
- kiran (or interim hand-rolled loop): main-loop scaffolding, frame timing
- One placeholder Chelly sprite drawn on screen
- One input axis (jump button) reads cleanly
- Sand-color palette locked (matches slots-variant warm golden-hour theme)

Exit criteria: input + render + main-loop verified end-to-end with a placeholder sprite.

---

## M2 — Flappy Bird of beach-runners (v0.2.0)

**The smallest real game.** First shippable release.

- One scrolling beach lane (left → right, or right → left — pick one)
- Chelly autoruns; player presses jump
- One hazard family (start: driftwood logs)
- Pier at the end — reaching it = win
- Hitting a hazard = run ends, retry from start
- Background + foreground parallax (two layers)
- One looping audio bed (surf ambient) + one jump SFX
- High-score persistence (run distance / time)

Exit criteria: a stranger can pick it up, understand the goal in <5 seconds, and complete or fail a run without explanation.

**This is the magnum-opus's foundation, not its compromise.** Everything below accretes onto this.

---

## M3 — Combo grammar (v0.3.0)

The depth axis. New players still finish on jumps alone; combo-aware players unlock the score ceiling.

- Tail-wag / leap combos (Skate-or-Die trick-combo grammar re-encoded)
- Combo meter, combo timing window, combo-break feedback
- Score = distance + combo bonus
- Mykala enters as occasional sidekick / bonus character
- Two more hazard families (boardwalk crabs, seagulls)

---

## M4 — Dunes (v0.4.0)

The half-pipe re-encoded. Verticality without leaving the beach.

- Dune jumps (mechanical analog of the half-pipe)
- Air-time enables higher-tier combos
- Vertical-axis input (down for crouch / drop, up for stretch / hangtime)
- Two distinct dune sections per run

---

## M5 — Polish + content (v0.5.0 → v1.0)

- Multiple beach segments (sun-up / golden-hour / dusk variants)
- Soundtrack (chiptune-adjacent, shravan-driven)
- Save format with sigil signing
- Leaderboard (local), high-score signing
- Settings: input remap, audio levels, accessibility (combo-window widening)
- Performance pass (`CYRIUS_DCE=1` release size in `state.md`)
- v1.0: stable feature set, full closeout-pass discipline (tests / lint / playtest / size).

## v1.0 criteria

- [ ] All M1–M5 milestones shipped
- [ ] Test coverage adequate for the runtime surface area
- [ ] Benchmark captured (frame time, jump-arc consistency, hazard-spawn determinism)
- [ ] CHANGELOG complete from v0.1.0 onward
- [ ] Closeout-pass clean (tests / lint / playtest / size)
- [ ] Save format versioned + sigil-signed; v0.5 → v1.0 migration verified

## Out of scope (for v1.0)

- Skate park / urban setting — refused by [ADR 0002](../adr/0002-beach-runner-not-skater.md)
- Combat, bosses, beat-'em-up loops
- Online leaderboard, online co-op (post-1.0)
- Co-op (Mykala as P2) — post-1.0
- Seasonal / event content beyond time-of-day variants
- Cosmetic skins (memorial-respectful framing required; not pre-1.0 scope)
