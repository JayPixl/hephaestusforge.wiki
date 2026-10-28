# Casting Table

The Casting Table turns fluid into **one item at a time**, using a cast as the mould. It has no GUI: you seat the cast and collect the result by right-clicking the block. Its internal tank holds 10,000 mB, but the fill logic only ever accepts the exact amount the matching recipe asks for.

<!-- IMAGE: table-gui.png — a Casting Table mid-cool with a cast seated and fluid visible. There is no GUI screen; show the block and its contents. -->

## Setting up a pour

1. Place the table under a faucet, or connect a fluid pipe to it.
2. **Right-click the table with the cast** you want to use. One item is consumed from the stack and seated as the mould.
3. Start the faucet. It pours 10 mB per tick and stops when the table reaches the recipe amount.
4. Wait for the cooling time. The result appears above the table after a further 20-tick render delay.
5. **Right-click the table with an empty hand** to collect the result.

A cast is not a container and has no durability. Most casts are reusable; a recipe can mark its cast as consumed.

## Reading the table

There is no interface to open. The block renders the seated cast and the fluid inside. The result appears on top when cooling finishes. Right-click behaviour is context-sensitive:

| Table state | Right-click with empty hand |
|---|---|
| Result present | Collect the result; the table's fluid is cleared. |
| No result, tank empty, cast present | Return the cast. |
| No result, tank empty, no cast | Seat one item from your main hand as the cast. |
| No result, tank has fluid | Nothing. Finish the pour first. |
| Still rendering the result | Nothing. Wait for the 20-tick delay. |

You cannot fill the table with a bucket. Use a faucet or a fluid pipe.

## Exact amounts, not "at least"

The table is stricter than the basin:

- It searches for a recipe matching both the **cast** and the **fluid**.
- It caps every fill at that recipe's amount. A faucet cannot overfill it.
- Cooling starts only when the tank holds **exactly** the recipe amount.
- On completion it drains that amount, optionally consumes the cast, and starts the 20-tick result delay.

If the table holds 80 mB of a 90 mB recipe, it waits. If it holds 90 mB, it cools. If a second fluid type arrives, it is rejected.

The table picks the first matching recipe in recipe iteration order. If a data pack adds two recipes with the same cast and fluid but different amounts, only the first is reachable. Keep cast-and-fluid pairs unique.

## Casts

A cast is itself made on a Casting Table by pouring **90 mB of molten copper** over an existing item. The item is consumed.

| Cast | Made from | Used for |
|---|---|---|
| Ingot Cast | Any `c:ingots` item | Ingots. |
| Nugget Cast | Any `c:nuggets` item | Nuggets. |
| Gem Cast | Any `c:gems` item | Gems and some misc items. |
| Rod Cast | A stick or blaze rod | Rods, when a pack adds a rod recipe. |
| Gear Cast | Any `c:gears` item | Gears, when a pack adds a gear recipe. |
| Plate Cast | Any `c:plates` item | Plates, when a pack adds a plate recipe. |
| Coin Cast | **Nothing** | Unobtainable. |
| Blank Cast | **Nothing** | Unobtainable. |

In a base 1.21.1 install you can make the **Ingot, Nugget, Gem and Rod** casts. Gear and Plate casts need a gear or plate from another mod to fill `c:gears` or `c:plates`. Coin and Blank are leftovers with no recipe.

## Castless recipes

Only two Casting Table recipes work with an empty mould on 1.21.1:

| Result | Fluid | Amount | Cooling |
|---|---|---:|---:|
| Heavy Core | Molten Heavy Core | 810 mB | 180 ticks |
| Shulker Shell | Molten Shulker Shell | 90 mB | 120 ticks |

Everything else needs a cast. A Casting **Basin** is the block for castless block recipes.

## Representative recipes

| Result | Cast | Fluid | Amount | Cooling |
|---|---|---|---:|---:|
| Iron Ingot | Ingot Cast | Molten Iron | 90 mB | 100 ticks |
| Gold Ingot | Ingot Cast | Molten Gold | 90 mB | 100 ticks |
| Copper Ingot | Ingot Cast | Molten Copper | 90 mB | 100 ticks |
| Netherite Ingot | Ingot Cast | Molten Netherite | 90 mB | 100 ticks |
| Iron Nugget | Nugget Cast | Molten Iron | 10 mB | 33 ticks |
| Gold Nugget | Nugget Cast | Molten Gold | 10 mB | 33 ticks |
| Diamond | Gem Cast | Molten Diamond | 90 mB | 120 ticks |
| Emerald | Gem Cast | Molten Emerald | 90 mB | 120 ticks |
| Quartz | Gem Cast | Molten Quartz | 90 mB | 120 ticks |
| Amethyst Shard | Gem Cast | Molten Amethyst | 90 mB | 120 ticks |
| Ender Pearl | Gem Cast | Molten Ender | 90 mB | 60 ticks |
| Magma Cream | Gem Cast | Molten Magma Cream | 90 mB | 30 ticks |
| Heavy Core | none | Molten Heavy Core | 810 mB | 180 ticks |
| Shulker Shell | none | Molten Shulker Shell | 90 mB | 120 ticks |

The shipped data has **181** Casting Table recipes, counting the six cast-creation recipes. The rest are metal, gem and compatibility recipes; JEI shows the full set with the correct cast for each.

> **26.1** changes only the result shape in JSON: a string plus `count` becomes an object. The in-game table behaviour is unchanged as far as this wiki audited it. See [Version Differences](Version-Differences).

---

*Verified against 1.21.1 @ `1d882bf` · sources: `TableBlockEntity.java`, `SearedTableBlock.java`, `ModRecipes.java` (`CastingTableRecipe`), `src/generated/.../recipe/smeltery/casting/table/`, `src/generated/.../recipe/smeltery/casting/casts/`*
