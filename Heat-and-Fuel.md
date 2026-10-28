# Heat and Fuel

Hephaestus uses two different numbers that are easy to confuse:

- **Melting point** — the heat a recipe needs before an item melts.
- **Fuel heat** — the heat a burning fluid supplies.

A recipe runs when **fuel heat ≥ melting point**. Nothing stores a temperature on the item, and nothing reads the temperature metadata on a fluid.

## What counts as fuel

A fluid is a fuel only if a [melting recipe](Melting) names it in that recipe's `fuel` field. This is not a tag and not a property of the fluid. Water is not a fuel because no melting recipe burns water; lava is a fuel because melting recipes burn lava.

A fuel's heat is the **highest melting point among all recipes that name it as fuel**. That is why the numbers below are global. Lava is 1000 because the hottest recipe that burns lava needs 1000, not because lava has a temperature of 1000.

## Base fuels

| Fuel | Heat | How to get it | What it unlocks |
|---|---:|---|---|
| **Lava** | 1000 | Bucket from a lava source. | Iron, gold, copper, glass, ender, amethyst and everything at or below 1000. |
| **Molten Blaze** | 2000 | Melt blaze rods (250 mB each) or melt blazes (45 mB each). | Diamond, emerald, obsidian, ancient debris, netherite and the 2000 alloy. |

Both numbers are for a **base 1.21.1 install**. With **FTB Materials** installed, an iridium melting recipe at 2440 uses molten blaze as fuel, so molten blaze becomes **2440** everywhere. With **AllTheOres**, iridium is 1440 and does not raise molten blaze above 2000. See [Fuel and Temperature](Fuel-and-Temperature).

Molten blaze is not a better fuel in a vague sense; it is simply the only base fuel whose derived heat reaches 2000. You need it for netherite and for the netherite alloy.

## How much a machine drinks

Every refill is **50 mB**, regardless of the `amount` written in the recipe's `fuel` object. That field is decorative in 1.21.1. The machines hard-code 50 mB.

| Machine | Burn from 50 mB | Draws fuel when… |
|---|---:|---|
| Melter | 200 ticks (10 s) | It has a valid slot to melt. Once lit, it burns out even if you remove the items. |
| Smeltery | 100 ticks (5 s) | At least one slot has a runnable recipe. It does not burn while idle, too cold or full. |

A partial refill scales. If a tank has 25 mB left, the Melter gets 100 ticks and the Smeltery gets 50.

One lava bucket (1,000 mB) is 20 refills: **200 seconds** of Melter burn or **100 seconds** of Smeltery burn. That is burn time, not a promise about how many items you can process; parallel slots and recipe times decide that.

## Where fuel must be

- **Melter** — the fluid handler **directly beneath** the Melter. A tank is the normal choice. The Melter's own tank is output only.
- **Smeltery** — only tanks that are **part of the wall**. Fluid in the internal tank is never fuel, even if it is lava.

This is the single most common fuel mistake. Pouring lava into a Smeltery's internal tank does not heat it. Place a tank block in the wall and fill that.

## Heat and alloys

Alloying uses the same available heat. The six base alloys range from 650 to 2000:

| Alloy | Heat needed | Base fuel that reaches it |
|---|---:|---|
| Brass | 650 | Lava |
| Bronze | 700 | Lava |
| Electrum | 760 | Lava |
| Invar | 810 | Lava |
| Constantan | 920 | Lava |
| Netherite | 2000 | Molten Blaze |

Alloying does not consume extra fuel beyond what the Smeltery is already burning to stay hot.

## Why a hotter recipe changes everything

Because fuel heat is a **maximum over every recipe that uses it**, adding one hot recipe raises that fuel globally. If a data pack adds a 1400 recipe that burns lava, lava becomes 1400 for every machine, not just that recipe. Existing lava recipes do not get harder; the fuel simply becomes hotter.

The reverse is also true. If a pack removes every recipe that burns lava, lava stops being fuel. There is no separate fuel list to fall back on.

## What is not heat

- **Fluid temperature metadata** — iron's `1538` in the fluid definition is never read by melting. Do not use it as a melting point. See [Fluids](Fluids).
- **A fluid being molten** — molten iron is not a fuel just because it is hot. It is fuel only if a melting recipe says so.
- **The `fuel.amount` field** — ignored. Both machines use 50 mB.
- **The fuel gauge** — it shows stored fuel, not the heat value. A full tank of a cold fluid is not heat.

## If it will not melt

1. Is the fluid actually a fuel? Check that some melting recipe names it.
2. Is the heat high enough? Compare the recipe's melting point with the table above.
3. Is the fuel in the right place? Under the Melter, or in a Smeltery **wall** tank.
4. Is the machine actually drawing? The Melter only ignites for a valid slot; the Smeltery only burns for a runnable recipe.
5. Is the output blocked? A full tank shows the full marker even if the fuel is fine.

[Troubleshooting](Troubleshooting) covers the markers and messages.

---

*Verified against 1.21.1 @ `1d882bf` · sources: `MelterBlockEntity.java`, `SmelteryControllerBlockEntity.java`, `ModRecipes.java`, `src/generated/.../recipe/smeltery/melting/`, `src/main/resources/data/hephaestus/recipe/molten_blaze.json`*
