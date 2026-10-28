# Melter

The Melter is the single-block way into the mod: three item slots, one 2,700 mB tank, and a heat source underneath. It does not alloy, it does not melt entities, and it has no cast of its own. It melts items and holds the fluid until you pipe or pour it out.

<!-- IMAGE: melter-gui.png — clean Melter interface, no annotations yet. This is one of the two images that will get callouts. -->

## Setup

Place a **Seared Ingot Tank** or **Seared Fuel Tank directly beneath the Melter**. The Melter reads the fluid handler at `pos.below()` — not a tank two blocks down, not a tank beside it, and not the fluid inside the Melter itself.

Fill that tank with a fuel fluid. Right-click the tank with a lava bucket. The Melter's interface shows the tank's contents on the right-hand gauge; if the block below is missing or has no fluid handler, the gauge says *no tank installed*.

The Melter's own tank holds one fluid type and 2,700 mB. It has no bucket slots. To get fluid out, use a faucet or a fluid pipe against the Melter; to get items in, use the interface or an item pipe.

## The interface

| Part | What it does |
|---|---|
| Three slots, left side | One item each. All three melt in parallel. |
| 52×52 tank, centre | The Melter's output fluid. Hover for amount; hold Shift for the nugget/ingot/block breakdown. |
| Gauge, right side | The fuel tank underneath. Hover to see the fluid and amount, or *No fuel in tank*. |
| Bar on each slot | Progress, or a state marker. |

<!-- IMAGE: melter-gui.png — same clean interface, with callouts on the three slots, output tank, fuel gauge and state markers. -->

### Slot markers

| Marker | State | What it means |
|---|---|---|
| Moving bar | 1 — melting | A valid recipe is running and fuel is burning. |
| Full marker | 2 — output blocked | The melt finished, but the fluid cannot fit. Usually the tank is full, or it already holds a different fluid. |
| No-recipe marker | 3 — no recipe | Nothing in the mod melts that item. |
| Cold marker | 4 — too cold | The recipe's melting point is above the current fuel heat. Progress decays. |

The *output blocked* marker is not only "2,700 mB exactly". A full tank is the usual cause, but a different fluid already in the tank produces the same result because the Melter's tank cannot hold two fluids.

## Melting

Each occupied slot looks up a [melting recipe](Melting). If the recipe's melting point is at or below the available heat, the slot progresses. When progress reaches the recipe time, one item is consumed and its fluid goes into the tank.

All three slots run at once. A 90 mB recipe in slot one and a 250 mB recipe in slot two both finish on their own timers; the tank fills in whatever order they complete.

### Fuel behaviour

The Melter draws **50 mB** from the tank below whenever it needs to ignite. That 50 mB becomes **200 ticks (10 seconds)** of burn time. A partial draw scales: 25 mB gives 100 ticks.

- It only ignites when at least one slot has a valid recipe that is hot enough and has room for its output.
- Once ignited, it burns one tick per tick **even if you remove every item**. This is the most common "my fuel disappeared" cause.
- It does not continuously refill from the tank while burning. It burns the current draw out, then ignites again if a valid slot still needs heat.
- While burning, the stored heat stays at the value derived when the fuel was drawn. It does not re-derive mid-burn.

A fuel is any fluid named in the `fuel` field of a melting recipe. Its heat is the highest melting point among the recipes that name it. In a base 1.21.1 install that means **lava = 1000** and **molten blaze = 2000**. See [Heat and Fuel](Heat-and-Fuel).

## Limits

- **No alloying.** The Melter has one tank; it cannot combine two fluids.
- **No entity melting.** That is Smeltery-only.
- **No cast UI.** Casting happens in a [Casting Table](Casting-Table) or [Casting Basin](Casting-Basin).
- **No automatic item extraction.** The external item handler accepts inserts but refuses extracts; use the interface to take items back.
- **Fluid output only through a handler.** There is no bucket slot and no right-click bucket interaction on the Melter block.

> **26.1** has the same Melter behaviour and still registers both tank blocks. Machine behaviour on 26.1 has not been re-audited. See [Version Differences](Version-Differences).

---

*Verified against 1.21.1 @ `1d882bf` · sources: `MelterBlockEntity.java`, `MelterBlock.java`, `MelterMenu.java`, `MelterScreen.java`, `SmelteryTankBlockEntity.java`*
