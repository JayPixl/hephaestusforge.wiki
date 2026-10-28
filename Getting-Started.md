# Getting Started

The fastest useful setup is a Melter on a tank, a faucet on the Melter's side, and a Casting Table under the faucet. It melts one to three items at a time and casts the fluid without a Smeltery.

<!-- IMAGE: gs-setup.png — tank on the ground, Melter on top, faucet on the Melter's side, Casting Table directly below the faucet. -->

## Shopping list

The four blocks above cost **42 Forge Bricks** and **7 Seared Bricks** in total. One Forge Brick recipe yields 16, so craft **three times (48)** and keep the spare 6.

| Ingredient | Amount | Notes |
|---|---:|---|
| Forge Brick | 48 | 3 crafts. Each craft: 5 coal, 2 gravel, 2 sand, 1 clay. |
| Seared Bricks | 7 | Each costs 4 Forge Bricks. Six go into the tank, one into the Melter. |
| Glass blocks | 3 | Any glass in `c:glass_blocks`. |
| Blast Furnace | 1 | For the Melter. |
| Copper Ingot | 1 | For the faucet. |
| Lava bucket | 1 | Fuel. One bucket is enough to get started. |

## Build it

1. **Craft Forge Bricks.** The recipe is shapeless-looking but shaped: coal, gravel, sand and clay in the pattern shown in JEI. It yields 16.
2. **Craft 7 Seared Bricks.** Four Forge Bricks each.
3. **Craft the Seared Ingot Tank.** Six Seared Bricks around three glass blocks.
4. **Craft the Melter.** Five Forge Bricks, the tank, one Seared Bricks block and a Blast Furnace.
5. **Craft the faucet and table.** Faucet: four Forge Bricks and a copper ingot. Table: five Forge Bricks.
6. **Place the tank on the ground.** The Melter must sit directly on top of it.
7. **Place the Melter on the tank.** Its heat comes from the block directly beneath it.
8. **Place the faucet against the Melter's side**, facing out over the block below. The Melter is the source behind the faucet.
9. **Place the Casting Table directly under the faucet.** It should sit on the ground next to the tank.
10. **Fuel the tank.** Right-click the tank with a lava bucket. The bucket empties into the tank and you get the empty bucket back.

The tank holds 4,000 mB. A lava bucket is 1,000 mB, which is enough for 20 Melter refills. Lava supplies heat 1000; copper and iron need 900.

## Melt something

Open the Melter and put up to three items in the three slots — one item per slot, not a stack. The tank in the Melter fills with the result. The gauge on the right shows the fuel tank below.

<!-- IMAGE: gs-melter-gui.png — all three Melter slots occupied, the internal tank partly filled, and progress moving. -->

The Melter starts drawing fuel only when at least one slot has a valid recipe it can actually run. Once lit, it keeps burning until the current 50 mB draw is used up, even if you remove the items. A 50 mB draw lasts **200 ticks (10 seconds)**.

If nothing happens:

- **The tank below is empty**, or it holds a fluid that no melting recipe names as fuel. Lava and molten blaze are the only base-game fuels.
- **The item needs more heat than the fuel provides.** The slot shows a *too cold* marker and progress decays.
- **The Melter's own tank is full**, or already holds a different fluid.

[Heat and Fuel](Heat-and-Fuel) explains the temperature model. [Troubleshooting](Troubleshooting) maps every marker.

## Your first cast

A Casting Table needs a **cast** — a reusable mould — except for two recipes in 1.21.1: Heavy Core and Shulker Shell. You make your first cast from an ordinary ingot.

1. **Melt a copper ingot.** It produces 90 mB of molten copper.
2. **Right-click the Casting Table with any metal ingot** while the table is empty. The ingot is seated as the mould and one item is consumed.
3. **Right-click the faucet.** It pours 10 mB per tick. When the table holds exactly 90 mB, it stops and begins cooling.
4. **Wait for the cast.** The copper and the seated ingot are consumed, leaving an **Ingot Cast**.

<!-- IMAGE: gs-first-cast.png — an ingot seated in the Casting Table with molten copper pouring onto it. -->

The Ingot Cast survives the next pour. Melt iron, put the Ingot Cast in the table, and pour 90 mB into it to get an iron ingot.

Right-click an empty table with an empty hand to take the cast back. If the table already contains fluid, it will not return the cast until the pour is finished.

## Where next

- Build a [Smeltery](Smeltery) when three slots are not enough.
- [Casting Basin](Casting-Basin) turns 810 mB of a metal into a block.
- [Tanks](Tanks) store fluid and feed a Smeltery wall.
- [Blocks and Items](Blocks-and-Items) has every recipe and every block.

> **26.1** still has both tank blocks, so the build shape is unchanged. See [Version Differences](Version-Differences).

---

*Verified against 1.21.1 @ `1d882bf` · sources: `src/main/resources/data/hephaestus/recipe/` (`forge_brick.json`, `seared_bricks.json`, `seared_ingot_tank.json`, `seared_melter.json`, `seared_faucet.json`, `seared_table.json`), `MelterBlockEntity.java`, `TableBlockEntity.java`, `FaucetBlockEntity.java`*
