# Hephaestus Forge

<!-- IMAGE: home-hero.png — a formed Smeltery with a faucet pouring into a Casting Basin. -->

Hephaestus Forge melts items into fluids, mixes those fluids into alloys, and casts the result back into items. The small Melter is a single block. The Smeltery is a multiblock you build yourself, and it is where the mod opens up.

This wiki documents **Minecraft 1.21.1**. The mod also ships a **26.1** branch; where behaviour or recipe formats differ, the page says so and [Version Differences](Version-Differences) has the full list.

## Pick a door

| I'm playing | I'm writing recipes |
|---|---|
| [Start with the Melter](Getting-Started) — a tank, a Melter, a faucet and a table, built in about ten minutes. | [Read the recipe reference](Recipes) — data pack paths, JSON schemas, conditions and worked examples. |
| [Machines](Machines) · [Heat and Fuel](Heat-and-Fuel) · [Troubleshooting](Troubleshooting) | [Melting](Melting) · [Casting Table](Recipe-Casting-Table) · [Casting Basin](Recipe-Casting-Basin) · [Alloying](Recipe-Alloying) · [Entity Melting](Recipe-Entity-Melting) |

## What it adds

- **Melter** — three item slots, a 2,700 mB tank, heat supplied by the tank underneath.
- **Smeltery** — a walled structure that melts in bulk, alloys fluids and melts entities. Its size sets both its item slots and its fluid capacity.
- **Casting Table** — pours fluid into a cast to make one item.
- **Casting Basin** — pours fluid into blocks and larger results. No cast in 1.21.1.
- **Faucet** — moves 10 mB per tick from the block behind it to the block below it.
- **Tanks** — 4,000 mB each, usable as Smeltery wall blocks or as the Melter's heat source.

There is **no config system**. Everything that can be changed is changed through data packs: recipes, tags and fuel values. See [Tags](Tags) and [Fuel and Temperature](Fuel-and-Temperature).

---

*Verified against 1.21.1 @ `1d882bf` · sources: `ModBlocks.java`, `MelterBlockEntity.java`, `SmelteryControllerBlockEntity.java`, `TableBlockEntity.java`, `BasinBlockEntity.java`, `FaucetBlockEntity.java`, `SmelteryTankBlockEntity.java`*
