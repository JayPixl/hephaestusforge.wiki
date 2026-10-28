# Casting Basin

The Casting Basin turns fluid into **blocks and larger results**. On 1.21.1 it takes **no cast**; the fluid itself decides the output. It accepts at least the recipe amount, holds a partial pour, and casts when the fluid reaches the required total.

<!-- IMAGE: basin-gui.png — a Casting Basin mid-cool with fluid visible. There is no GUI screen; show the block and its contents. -->

## Using it

1. Place the basin under a faucet or connect a fluid pipe.
2. Pour the fluid. The basin holds a partial amount and waits.
3. When the tank contains **at least** the recipe amount, cooling starts.
4. Wait for the cooling time plus the 20-tick render delay.
5. **Right-click the basin with an empty hand** to collect the result.

There is no interface and no cast slot. The basin holds one fluid type at a time, and it will not accept a second type while the first is inside.

## At least, not exactly

The basin is more forgiving than the table:

- It searches for a recipe matching the **fluid**.
- It caps fills at that recipe's amount, so a faucet cannot overfill it.
- Cooling starts when the tank holds **at least** the amount.
- On completion it drains exactly the recipe amount and leaves the rest.

In practice the fill cap means "at least" and "exactly" coincide for a normal pour: the basin fills to the recipe amount and stops. The distinction matters when the fluid arrives by pipe in smaller packets, or when a data pack has several basin recipes for the same fluid. The first matching recipe in iteration order sets the cap, so keep fluid-only basin recipes unique.

## No cast on 1.21.1

A 1.21.1 basin recipe has no cast field and the block has no cast slot. If a guide shows a cast in a basin, it is describing **26.1**, where the recipe gains an optional `cast` and the block accepts one. See [Version Differences](Version-Differences).

## Output

The result is a normal item stack. The recipe can specify a `count`; it defaults to 1, and the shipped base recipes all use 1. The basin stores one output stack and refuses new fluid until you take it.

## Representative recipes

| Result | Fluid | Amount | Cooling |
|---|---|---|---:|---:|
| Iron Block | Molten Iron | 810 mB | 200 ticks |
| Gold Block | Molten Gold | 810 mB | 200 ticks |
| Copper Block | Molten Copper | 810 mB | 200 ticks |
| Netherite Block | Molten Netherite | 810 mB | 200 ticks |
| Diamond Block | Molten Diamond | 810 mB | 240 ticks |
| Emerald Block | Molten Emerald | 810 mB | 240 ticks |
| Amethyst Block | Molten Amethyst | 360 mB | 240 ticks |
| Quartz Block | Molten Quartz | 360 mB | 240 ticks |
| Coal Block | Molten Carbon | 810 mB | 200 ticks |
| Glowstone | Molten Glowstone | 200 mB | 120 ticks |
| Lapis Block | Molten Lapis | 90 mB | 120 ticks |
| Redstone Block | Molten Redstone | 90 mB | 120 ticks |
| Slime Block | Molten Slime | 450 mB | 120 ticks |
| Clear Glass | Molten Glass | 250 mB | 100 ticks |
| Obsidian | Molten Obsidian | 288 mB | 200 ticks |

The shipped data has **50** Casting Basin recipes. JEI shows the full list.

## Table or basin?

| | Casting Table | Casting Basin |
|---|---|---|
| Cast | Yes, except two recipes | No on 1.21.1 |
| Fill rule | Exactly the recipe amount | At least the recipe amount |
| Typical output | Ingots, nuggets, gems, casts | Blocks, glass, obsidian, large items |
| Interface | None; right-click | None; right-click |

Use the table when the result is a single shaped item. Use the basin when the result is a block or a bulk conversion.

---

*Verified against 1.21.1 @ `1d882bf` · sources: `BasinBlockEntity.java`, `SearedBasinBlock.java`, `ModRecipes.java` (`CastingBasinRecipe`), `src/generated/.../recipe/smeltery/casting/basin/`*
