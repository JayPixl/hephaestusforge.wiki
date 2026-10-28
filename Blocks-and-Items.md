# Blocks and Items

Everything the mod adds that you can hold or place. Capacities and crafting costs are from 1.21.1.

## Machines

| Block | What it does | Made from |
|---|---|---|
| **Seared Melter** | Melts up to three items into fluid. Draws heat from the tank directly beneath it. Holds 2,700 mB. | Forge Brick + Seared Ingot Tank + Seared Bricks + Blast Furnace |
| **Smeltery Controller** | Forms and runs a Smeltery. Nothing happens until a valid structure exists. | Seared Bricks + Seared Chute + Seared Drain + Seared Fuel Tank + Blast Furnace |
| **Seared Drain** | Exposes the Smeltery's fluid so faucets and pipes can take it. | Forge Brick + copper ingot |
| **Seared Chute** | Exposes the Smeltery's item slots for insertion and extraction. | Forge Brick + copper ingot |
| **Seared Casting Table** | Casts fluid into a single item, using a cast. | Forge Brick |
| **Seared Casting Basin** | Casts fluid into blocks and other large results. Takes no cast. | Forge Brick + glass blocks |
| **Seared Faucet** | Moves 10 mB per tick from the block behind it to the block below it. | Forge Brick + copper ingot |
| **Seared Ingot Tank** | Stores 4,000 mB. Can stand in a Smeltery wall, or sit beneath a Melter as its heat source. | Seared Bricks + glass blocks |
| **Seared Fuel Tank** | Identical to the Ingot Tank. The names are cosmetic. | Seared Bricks + glass blocks |
| **Seared Lamp** | Full-strength light source. | Forge Brick + glowstone |
| **Seared Ladder** | A ladder. | Forge Brick + Fancy Seared Bricks |

> **26.1** registers the same two tank blocks — no tank was merged or removed. See [Version Differences](Version-Differences).

## Building blocks

Twelve base blocks make up the seared family. Each also exists as stairs, slab and wall.

| Base block | How it is made |
|---|---|
| Seared Stone | Smelt Seared Cobblestone |
| Seared Cobblestone | Forge Brick + cobblestone |
| Seared Paver | Smelt Seared Stone |
| Seared Bricks | Forge Brick |
| Cracked Seared Bricks | Smelt Seared Bricks |
| Fancy Seared Bricks | 4× Seared Tiles |
| Triangle Seared Bricks | 4× Seared Stone |
| Seared Creeper | Smelt Seared Road |
| Seared Road | Seared Brick Slab |
| Small Seared Bricks | Seared Tiles + Seared Bricks |
| Square Seared Bricks | 9× Seared Paver |
| Seared Tiles | 4× Seared Road |

The twelve base blocks above are Smeltery **floor** material, and therefore wall material too. The wall tag additionally accepts **Seared Drains, Seared Chutes, both tanks and all five glass blocks**, so a working wall can be built from them. Ladders and lamps are valid in neither the floor nor the wall.

## Glass

Five variants, all valid Smeltery walls:

- **Clear Glass** — cast from molten glass in a basin. Needed to craft the decorative glasses.
- **Clear Stained Glass** — Clear Glass + white dye.
- **Tinted Clear Glass** — Clear Glass + amethyst shard.
- **Seared Glass** — Clear Glass + Forge Brick.
- **Tinted Seared Glass** — Seared Glass + amethyst shard.

## Casts

Casts shape what a Casting Table produces. Six have a recipe; each is made by pouring 90 mB of **molten copper** over an existing item, which is consumed.

| Cast | Made by pouring copper over |
|---|---|
| Ingot Cast | any `c:ingots` item |
| Nugget Cast | any `c:nuggets` item |
| Gem Cast | any `c:gems` item |
| Rod Cast | a stick or blaze rod |
| Gear Cast | any `c:gears` item — needs another mod to supply one |
| Plate Cast | any `c:plates` item — needs another mod to supply one |
| Coin Cast | **Unobtainable** — nothing produces it |
| **Blank Cast** | **Unobtainable** — the item exists but nothing produces it |

In a base 1.21.1 install only the Ingot, Nugget, Gem and Rod casts are actually makeable; vanilla has no gear or plate to pour copper over.

Useful to know: a Casting Table with **no cast** can only make two things in 1.21.1 — a Heavy Core (810 mB) and a Shulker Shell (90 mB). Everything else needs a cast.

## Metals

| Item | Status |
|---|---|
| Forge Brick | Craftable from gravel, sand, clay and coal. Yields 16. |
| Cobalt Ingot / Nugget / Powder / Raw Cobalt | Only obtainable through another mod that provides cobalt (for example AllTheOres). The mod adds no cobalt ore. |
| Steel Ingot / Nugget / Powder / Raw Steel | Same — supplied by another mod. |
| Block of Cobalt, Block of Raw Cobalt, Block of Steel | Cast in a basin from the matching molten metal. |

## Not in the game

The language file contains names for **Seared Heater**, **Seared Channel**, **Seared Fuel Gauge**, **Seared Ingot Gauge**, **Seared Casting Tank** and **Seared Duct**. None of these blocks are registered or obtainable — they are leftovers. If a guide or video shows one, it predates or postdates this build.

---

*Verified against 1.21.1 @ `1d882bf` · sources: `ModBlocks.java`, `ModItems.java`, `en_us.json`, `src/generated/.../recipe/`*
