# Casting Table

**Type:** `hephaestus:casting_table`  
**Machine:** Casting Table

Pours fluid from a faucet onto a cast placed on the table, producing an item. The cast can be reusable or consumed.

This page documents **1.21.1**. On 26.1 the fields are the same except `result`, which becomes an object — see [Version Differences](Version-Differences).

---

## Canonical example

Shipped file: `data/hephaestus/recipe/smeltery/casting/casts/gear_cast.json`

```json
{
  "type": "hephaestus:casting_table",
  "cast": { "tag": "c:gears" },
  "cast_consumed": true,
  "fluid": { "id": "hephaestus:molten_copper", "amount": 90 },
  "result": "hephaestus:gear_cast",
  "cooling_time": 60
}
```

---

## Fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `cast` | [Ingredient](https://minecraft.wiki/w/Recipe#Ingredient) | no | none | Item placed on the table as a mold. Omit for cast-less recipes |
| `cast_consumed` | `boolean` | no | `false` | Whether the cast is destroyed when the recipe completes |
| `fluid` | fluid object | yes | — | `{ "id": "...", "amount": <mB> }` poured from the faucet |
| `result` | `string` | yes | — | Item id produced (`namespace:path`) — **not** an object on 1.21.1 |
| `count` | `integer` | no | `1` | Number of result items produced; a separate top-level field |
| `cooling_time` | `integer` | yes | — | Ticks to solidify |

---

## Examples

### Reusable ingot cast

```json
{
  "type": "hephaestus:casting_table",
  "cast": "hephaestus:ingot_cast",
  "cast_consumed": false,
  "fluid": { "id": "hephaestus:molten_iron", "amount": 90 },
  "result": "minecraft:iron_ingot",
  "cooling_time": 60
}
```

### Consumable cast

```json
{
  "type": "hephaestus:casting_table",
  "cast": { "tag": "c:gems/diamond" },
  "cast_consumed": true,
  "fluid": { "id": "hephaestus:molten_gold", "amount": 90 },
  "result": "hephaestus:gem_cast",
  "cooling_time": 80
}
```

### No cast

```json
{
  "type": "hephaestus:casting_table",
  "fluid": { "id": "minecraft:lava", "amount": 50 },
  "result": "minecraft:obsidian",
  "cooling_time": 200
}
```

---

## Notes

- With `cast` omitted, the table must be **empty** for the recipe to match.
- `cast` accepts `item`, `tag`, or any other standard ingredient form.
- `cast_consumed: true` is what the shipped cast recipes use to turn a gear or gem into a cast.
- `cooling_time` is in **ticks** (20 = 1 second).
- The faucet must be attached to a Melter or Smeltery tank.
- On 26.1 `result` is `{ "id": "...", "count": 1 }` and `count` is no longer top-level.

---

← [Melting](Melting) | [Casting Basin →](Recipe-Casting-Basin)

*Verified against 1.21.1 @ `1d882bf` · sources: `ModRecipes.java` (`CastingTableRecipe.CODEC`), `data/hephaestus/recipe/smeltery/casting/casts/gear_cast.json`*
