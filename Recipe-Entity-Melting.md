# Entity Melting

**Type:** `hephaestus:entity_melting`  
**Machine:** Smeltery only

Damages living entities inside a formed, fuelled smeltery and turns them into fluid. The entity dies normally.

This page documents **1.21.1**. 26.1 replaces the fluid object with `result_id` + `result_amount` — see [Version Differences](Version-Differences).

---

## Canonical example

Shipped file: `data/hephaestus/recipe/smeltery/entity_melting/blaze.json`

```json
{
  "type": "hephaestus:entity_melting",
  "entity": "minecraft:blaze",
  "result": { "amount": 45, "id": "hephaestus:molten_blaze" }
}
```

---

## Fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `entity` | `string` | yes | — | Entity type id (`namespace:path`) |
| `result` | fluid object | yes | — | `{ "id": "...", "amount": <mB> }` produced per hit |
| `result.id` | `string` | yes | — | Fluid id |
| `result.amount` | `integer` | yes | — | mB produced per hit |
| `damage` | `integer` | no | `2` | Damage per hit; 2 = 1 heart |

---

## How it works

Every **20 ticks**, while the smeltery is formed and has fuel:

1. Every living entity inside the smeltery is checked.
2. If it has a recipe, it takes `damage` and the recipe fluid is added to the tank.
3. If it has no recipe, it takes **2** damage and the smeltery produces **50 mB** `hephaestus:molten_meat` (Liquid Meat).
4. Fluid is only added if the damage actually lands — a hit absorbed by invulnerability frames or immunity produces nothing.

Item entities inside the smeltery are inserted into its item handler instead of being melted.

> **Skipped entirely:** players with the invulnerable ability (creative/spectator) and any entity with the Fire Resistance effect. Fire-immune entities take **magic** damage instead of fire damage.

---

## Shipped recipes (1.21.1)

| Entity | Result | Damage |
|---|---|---|
| Blaze | 45 mB molten blaze | 2 |
| Iron Golem | 36 mB molten iron | 4 |
| Skeleton | 25 mB milk | 2 |

Three recipes ship in the base install. The fallback for anything else is 50 mB liquid meat, not lava.

---

## Notes

- Fluid is produced **per hit**, not per kill — a high-health mob yields multiple batches.
- `damage: 20` kills most mobs in one hit.
- The smeltery must be formed and fuelled; an unfuelled smeltery melts nothing.
- 26.1 uses `"result_id": "hephaestus:molten_blaze", "result_amount": 90` instead of `result`.

---

← [Alloying](Recipe-Alloying) | [Recipes →](Recipes)

*Verified against 1.21.1 @ `1d882bf` · sources: `EntityMeltingModule.java`, `ModRecipes.java` (`EntityMeltingRecipe.CODEC`), `data/hephaestus/recipe/smeltery/entity_melting/`*
