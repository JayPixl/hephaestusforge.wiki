# Troubleshooting

The mod rarely fails loudly. This page maps symptoms to causes.

## The Melter does nothing

In rough order of likelihood:

1. **There is no tank under it.** The Melter reads the block *directly beneath* it for heat. No tank there, no heat, no melting. Its interface says so.
2. **The tank is empty.** The interface shows *No fuel in tank* in red.
3. **The fluid in the tank is not a fuel.** Only fluids named by some melting recipe count — lava and molten blaze by default. Water, molten iron and everything else do nothing.
4. **The item needs more heat than the fuel provides.** The slot's progress stops advancing and shows a *too cold* marker, and progress slowly decays. Iron needs 900; lava supplies 1000, so it works. Iridium needs 2440, so lava cannot melt it.
5. **There is no recipe for that item.** A different marker appears, and progress stays at zero.
6. **The Melter's own tank is full** — 2,700 mB. It cannot complete the melt, and the item stays in the slot.

Also worth knowing: **the Melter burns fuel even when nothing is melting.** It consumes one tick of fuel per tick whenever it has fuel, item or not. If your fuel vanished overnight, that is why.

## The Smeltery says it is incomplete

You get *The Smeltery is incomplete!* and a red highlight on the first block the scan rejected. It fades after about ten seconds and is only re-sent when the offending block *changes* — so it will not reappear while the same block stays wrong. Fix that block and the scan points at the next problem.

Rules the scan enforces:

- **The outer footprint is at least 3×3**, enclosing an interior of at least 1×1. The floor is exactly the size of the interior; the walls ring it.
- **The floor must be seared building blocks.** If the block beneath the controller is not valid floor material, the scan gives up *silently*, with no highlight at all.
- **The walls** must be seared building blocks, glass, drains, chutes or tanks. Ladders and lamps are not wall material.
- **Corners are ignored.** A pillar of dirt in each corner will not break the structure.
- **The interior must be empty** — air, or a fluid. A tank placed inside breaks the structure.
- **The controller must sit in a wall**, not a corner, and not inside.
- **Maximum interior is 15×15 and 63 blocks tall.** Bigger than that and the scan gives up.
- **The floor must be complete**; a hole in the middle is not a smeltery.

## The Smeltery runs but will not alloy

- **Alloying checks every 20 ticks**, so give it a second.
- **Only one alloy is made per cycle.** Two valid alloy recipes do not run in parallel.
- **The exact input amounts must be present.** Partial inputs do nothing.
- **The output must fit** in the tank alongside everything already there.
- **The temperature must be high enough.** Alloying uses the heat of the fuel currently burning.

## The Smeltery has fuel in it but no heat

Fuel is only taken from **tank blocks that are part of the wall**. Fluid sitting in the Smeltery's own internal tank is never burned. If you poured lava straight into the smeltery, it is molten, not fuel.

## The Casting Table does nothing

- **It needs a cast.** In 1.21.1 only two table recipes work without one — Heavy Core and Shulker Shell. Everything else requires a cast in the mould slot.
- **The cast must match the recipe.** An ingot cast will not accept molten glass for a gem recipe.
- **It needs exactly the recipe amount.** Unlike the basin, the table only starts cooling when the tank holds precisely the amount the recipe asks for. It caps fills at that amount, so a faucet will not overfill it.
- **The output slot must be empty.**

## The Casting Basin does nothing

- **It needs at least the recipe amount**, not exactly. A basin will hold a partial pour and wait.
- **It accepts no cast** on 1.21.1 — that is a 26.1 feature.
- **Only one fluid at a time.** A second fluid type is rejected while the first is in the tank.
- **The output slot must be empty.**

## The Faucet will not pour

- **It pulls from the block behind it and pours into the block below it.** A faucet with nothing behind, or nothing below, does nothing.
- **Only fluid handlers work as a source** — a tank, a drain, a Melter. Not a bucket in your hand.
- **Right-click toggles it.** Redstone also starts it, but *removing the redstone does not stop it* — you need to right-click.

## Critical Mod Conflict

If both **AllTheOres** and **FTB Materials** are installed, the game refuses to load:

> *The Hephaestus mod detected that both 'alltheores' and 'ftbmaterials' are installed. These two mods cause duplication and cannot be used together.*

Remove one. The mod does not register anything at all while both are present, so this is not a warning you can ignore.

## JEI is missing buckets and molten blocks

When AllTheOres is installed, the mod hides AllTheOres' own buckets and molten blocks so you do not see duplicates. Nothing is wrong; use Hephaestus' versions.

## Where to look next

- [Melter](Melter) — slots, tank, heat
- [Smeltery](Smeltery) — building and running
- [Heat and Fuel](Heat-and-Fuel) — why a fuel is hot enough, or is not

---

*Verified against 1.21.1 @ `1d882bf` · sources: `MelterBlockEntity.java`, `SmelteryMultiblock.java`, `SmelteryControllerBlockEntity.java`, `TableBlockEntity.java`, `BasinBlockEntity.java`, `FaucetBlockEntity.java`, `TitamMods.java`*
