# Casting Basin

**Type:** `hephaestus:casting_basin`  
**Machine:** Casting Basin

Pours fluid from a faucet into the basin to produce a block or item. On 1.21.1 the basin takes **no cast** — it solidifies on its own.

This page documents **1.21.1**. 26.1 renamed the fields and added an optional cast; see [Version Differences](Version-Differences).

---

## Canonical example

Shipped file: `data/hephaestus/recipe/smeltery/casting/basin/alltheores_compat/metal/aluminum/block.json`

```json
{
  "type": "hephaestus:casting_basin",
  "input": { "amount": 810, "id": "hephaestus:molten_aluminum" },
  "result": "alltheores:aluminum_block",
  "time": 200
}
```

---

## Fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `input` | fluid object | yes | — | `{ "id": "...", "amount": <mB> }` — **not** `fluid` on 1.21.1 |
| `input.id` | `string` | yes | — | Fluid identifier (`namespace:path`) |
| `input.amount` | `integer` | yes | — | Fluid consumed in mB |
| `result` | `string` | yes | — | Item or block id produced — **not** an object on 1.21.1 |
| `count` | `integer` | no | `1` | Number of results; a separate top-level field |
| `time` | `integer` | yes | — | Cooling time in ticks — **not** `cooling_time` on 1.21.1 |

There is **no `cast` field** on 1.21.1. A cast in a basin is a 26.1 feature.

---

## How it works

1. The faucet pours fluid into the basin.
2. Once the basin holds enough fluid for a recipe, solidification starts.
3. After `time` ticks the result appears.
4. A player collects the result.

---

## Examples

### Iron block

```json
{
  "type": "hephaestus:casting_basin",
  "input": { "id": "hephaestus:molten_iron", "amount": 810 },
  "result": "minecraft:iron_block",
  "time": 240
}
```

### Alloy block from another mod

```json
{
  "type": "hephaestus:casting_basin",
  "input": { "id": "hephaestus:molten_bronze", "amount": 810 },
  "result": "yourmod:bronze_block",
  "time": 240
}
```

---

## Casting Table vs Casting Basin

| | Casting Table | Casting Basin |
|---|---|---|
| Cast | Optional | None on 1.21.1 (optional on 26.1) |
| Typical output | Ingots, nuggets, gears, casts | Blocks |
| Typical amount | 10–360 mB | 810 mB (1 block) |
| Time field | `cooling_time` | `time` |

---

## Notes

- `810 mB` is one block: 9 ingots × 90 mB.
- Multiple basin recipes can coexist for different fluids.
- `time` is in **ticks** (20 = 1 second).
- The result is a plain string; add a sibling `"count": 2` if you need a stack.

---

← [Casting Table](Recipe-Casting-Table) | [Alloying →](Recipe-Alloying)

*Verified against 1.21.1 @ `1d882bf` · sources: `ModRecipes.java` (`CastingBasinRecipe.CODEC`), `data/hephaestus/recipe/smeltery/casting/basin/alltheores_compat/metal/aluminum/block.json`*
