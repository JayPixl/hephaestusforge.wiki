# Melting

**Type:** `hephaestus:melting`  
**Machines:** Melter, Smeltery

Melts one item — or one item from a tag — into a fluid. The recipe needs a fuel fluid in the Melter's fuel tank, or in the Smeltery's tank.

This page documents **1.21.1**. The format is identical on 26.1; see [Version Differences](Version-Differences).

---

## Canonical example

Shipped file: `data/hephaestus/recipe/smeltery/melting/metal/iron/ingot.json`

```json
{
  "type": "hephaestus:melting",
  "ingredient": { "tag": "c:ingots/iron" },
  "result": { "id": "hephaestus:molten_iron", "amount": 90 },
  "fuel": { "id": "minecraft:lava", "amount": 50 },
  "temperature": 900,
  "time": 100
}
```

---

## Fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `ingredient` | [Ingredient](https://minecraft.wiki/w/Recipe#Ingredient) | yes | — | Item to melt. Supports `item` and `tag` |
| `result` | fluid object | yes | — | `{ "id": "...", "amount": <mB> }` |
| `result.id` | `string` | yes | — | Fluid identifier (`namespace:path`) |
| `result.amount` | `integer` | yes | — | Fluid produced in mB |
| `fuel` | fluid object | yes | — | Fuel fluid declaration |
| `fuel.id` | `string` | yes | — | Fuel fluid identifier |
| `fuel.amount` | `integer` | yes | — | Parsed but **never read** (see note) |
| `temperature` | `integer` | yes | — | Minimum fuel temperature required |
| `time` | `integer` | yes | — | Melting time in ticks |
| `damageable` | `boolean` | no | `false` | Accept damageable items and consume durability instead of the item |

`fuel.amount` is part of the codec for compatibility, but the machines ignore it. Both the Melter and the Smeltery draw **50 mB** of fuel per ignition, regardless of what the recipe declares.

---

## Notes

- `time` is in **ticks** (20 ticks = 1 second). Iron ingot is 100 ticks; a block recipe is 240 ticks.
- `temperature` is the fuel's temperature, not the item's melting point. Iron and copper both need **900** on 1.21.1 — not 600.
- Ingots are **90 mB**, nuggets **10 mB**, plates **90 mB**, gears **360 mB**, rods **45 mB**, blocks **810 mB**.
- The Melter requires its Seared Fuel Tank directly below it.
- Both the Melter and the Smeltery resolve this recipe type.

---

← [Recipes](Recipes) | [Casting Table →](Recipe-Casting-Table)

*Verified against 1.21.1 @ `1d882bf` · sources: `ModRecipes.java` (`MeltingRecipe.CODEC`), `data/hephaestus/recipe/smeltery/melting/metal/iron/ingot.json`*
