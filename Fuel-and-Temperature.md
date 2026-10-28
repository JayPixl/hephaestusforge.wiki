# Fuel and Temperature

This page is the implementation view of heat. For the player-facing consequences, see [Heat and Fuel](Heat-and-Fuel). The rule is short: **fuel heat is derived, not stored**, and it is the maximum melting point among every melting recipe that names that fluid as fuel.

## Derivation

For every loaded `hephaestus:melting` recipe `R`:

1. Read `R.fuel.id` — the fluid that can power the recipe.
2. Read `R.temperature` — the melting point the recipe needs.
3. For that fuel fluid, keep the largest `temperature` seen.

In pseudocode:

```text
heat = {}
for each melting recipe R:
    heat[R.fuel.id] = max(heat[R.fuel.id] or 0, R.temperature)
```

A fluid is a **fuel** if it appears as at least one `R.fuel.id`. There is no fuel registry, no fluid tag, and no config entry. If no melting recipe burns a fluid, it is not fuel, no matter how hot its name sounds.

### Worked example: why lava is 1000

The base data contains several lava-burning recipes at 1000 — glass from sand, glass from a block, glass from a pane, ender pearl, ender eye, amethyst, amethyst block. The maximum is 1000, so **lava heat = 1000**. The individual recipe you are running may only need 600; the fuel still supplies 1000.

Molten blaze's base maximum is 2000 (netherite ingot, ancient debris, netherite scrap, heavy core). With FTB Materials installed, an iridium recipe at 2440 burns molten blaze, raising the maximum to **2440**. AllTheOres' iridium recipe is 1440, which does not beat 2000.

## The fuel stack

Every melting recipe has a `fuel` object shaped like a fluid stack:

```json
"fuel": { "amount": 50, "id": "minecraft:lava" }
```

Only `id` matters. **`amount` is never read.** Both machines drain exactly **50 mB** per refill, hard-coded in their block entities. A data pack can write `1`, `1000` or `999999` there; the drain stays 50.

The fuel is not consumed as part of the recipe output. It is consumed by the machine to produce heat:

| Machine | Code path | Fuel per draw | Burn |
|---|---|---:|---:|
| Melter | `MelterBlockEntity.tick` | 50 mB | `amount * 4` ticks |
| Smeltery | `SmelteryControllerBlockEntity.consumeFuelFromTanks` | 50 mB | `amount * 2` ticks |

A partial draw is allowed: if only 17 mB is available, the Melter gets `17 * 4 = 68` ticks and the Smeltery gets `17 * 2 = 34`. The code uses the amount actually drained, not the nominal 50.

## When fuel is drawn

The two machines differ.

### Melter

- Reads the fluid handler at `pos.below()`.
- While `fuel <= 0`, simulates a 1 mB drain to identify the fluid, derives its heat, and checks it is a fuel.
- If a slot needs melting, drains up to 50 mB, sets `fuel = drained * 4`, and stores the derived `temperature`.
- Once `fuel > 0`, burns one tick per tick **whether or not items remain**.
- Sets `temperature = 0` when the burn reaches zero.
- Never re-derives while burning. A `/reload` during a burn does not change the current batch's heat.

### Smeltery

- Considers only tank blocks in `multiblock.tanks` — wall tanks, not the internal fluid tank.
- Scans wall tanks in order and drains from the first one that contains a fuel fluid.
- If `fuel <= 0` and at least one slot is in state 0 (runnable), draws up to 50 mB, adds `drained * 2` to `fuel`, and stores `temperature`.
- Burns only while a runnable recipe exists. An empty Smeltery, a too-cold recipe, a missing recipe or a full output tank does not keep it lit.
- `updateFuelInfo` runs every 20 ticks and builds the GUI's fuel display. It picks the first non-empty fuel tank as the active fluid and sums only tanks holding that same fluid. Tanks holding a different fuel are not included in the displayed total.

## Melting points are per recipe

`temperature` on a melting recipe is a **melting point**, not a fuel value. It gates that one recipe:

```text
available heat >= recipe.temperature
```

`available heat` is the stored `temperature` while fuel is burning. If fuel is not burning but the machine can see a fuel fluid (the Smeltery's `currentFuel`), it derives the heat again for display and alloy checks.

Alloying uses the same comparison. It checks every 20 ticks and runs at most one recipe per cycle; the temperature check is against the same available heat.

## Adding or changing a fuel

There is no separate fuel file. To make a fluid a fuel, add a melting recipe that names it:

```json
{
  "type": "hephaestus:melting",
  "ingredient": { "item": "minecraft:charcoal" },
  "result": { "id": "hephaestus:molten_carbon", "amount": 90 },
  "fuel": { "id": "minecraft:water", "amount": 50 },
  "temperature": 600,
  "time": 100
}
```

After this recipe loads, **water is a fuel with heat 600** everywhere. The charcoal recipe can now run on water. Any existing water-burning recipe with a higher temperature would raise the heat further; any lower one is ignored for the maximum.

To remove a fuel, remove or condition out every recipe that names it. There is no way to blacklist a fuel independently.

### Reload behaviour

Recipes reload with the server data pack (`/reload`). New heat applies the next time a machine draws fuel. A machine that is already burning keeps the `temperature` value it stored when it lit; it does not recompute mid-burn. Breaking and reforming a Smeltery, or letting the Melter's burn expire, forces a fresh derivation.

## Interaction with compatibility mods

The shipped compatibility recipes can change the global maximum without looking like fuel changes:

- **AllTheOres** adds an iridium melting recipe at 1440 that burns molten blaze. 1440 is below the existing 2000 maximum, so molten blaze stays 2000.
- **FTB Materials** adds an iridium recipe at 2440 that burns molten blaze. This raises molten blaze to 2440 for every recipe, including base recipes.
- AllTheOres and FTB Materials cannot be installed together; the mod refuses to load. See [Troubleshooting](Troubleshooting).

This is the intended consequence of the max rule, not a bug. If you add a very hot compatibility recipe, expect every machine using that fuel to become hotter.

## What never participates

- **`FluidType.temperature`** — the metadata on the fluid definition (iron 1538, for example) is never read by `getTemperatureForFuel`. Do not document it as a melting point.
- **`fuel.amount`** — parsed, never read.
- **Fluid tags** — there is no `c:fuels` tag. Only the `fuel` field on melting recipes matters.
- **The internal Smeltery tank** — fuel must be in a wall tank.
- **Item burn values** — this is a fluid-fuel mod; there are no burnable items in the Melter or Smeltery.

## Edge cases

- **Two recipes, same input.** `getRecipeFor` returns the first match in iteration order. Netherite ingot has both a `c:ingots/netherite` recipe at 1500/100 ticks and a `minecraft:netherite_ingot` recipe at 2000/200 ticks. The winner is not stable across data pack orders. Keep inputs unique if the result matters.
- **Zero or negative temperatures.** There is no validation beyond the codec. A recipe at 0 still needs a fuel with heat ≥ 0; a fuel with no positive-temperature recipe can derive 0 and will not ignite.
- **A fluid that is also an output.** There is no special handling. If a recipe outputs the same fluid it burns, the machine will fill its tank with it; that does not make the internal tank a fuel source.
- **Fractional draws.** The burn formula uses the amount actually drained, so a tank with 1 mB still produces a short burn rather than failing.

---

*Verified against 1.21.1 @ `1d882bf` · sources: `MelterBlockEntity.java`, `SmelteryControllerBlockEntity.java`, `SmelteryFluidHandler.java`, `ModRecipes.java`, `AlloyRecipe.java`, `src/generated/.../recipe/smeltery/melting/`*
