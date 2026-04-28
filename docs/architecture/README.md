# Architecture notes

Non-obvious invariants — things future-you (or future-agent) couldn't infer by reading the code. Numbered chronologically — never renumber.

Not decisions (those live in [`../adr/`](../adr/)) and not guides (those live in [`../guides/`](../guides/)). An item here describes *how the world is*, not *what we chose* or *how to do something*.

## Items

_Empty at scaffold time. Populated as architectural invariants earn capture during M1+._

## Planned topics (anticipatory; move to numbered entries when real)

- Frame-loop ownership: `kiran` provides it once integrated; until then, hand-rolled main loop in `src/main.cyr`.
- Sprite composition: mabda's atlas binding is the boundary — game code never touches GPU primitives directly.
- Save format: when it lands (M5), document the version-tag strategy here. sigil-signed; sankoch-compressed if size warrants.
- Input: keymap → action mapping is data, not code. Same discipline as cyim's "no embedded scripting language ever."
- Combo state machine: when M3 lands, the combo timing window and combo-break feedback live here.
