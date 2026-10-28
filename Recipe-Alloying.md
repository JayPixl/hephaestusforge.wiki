# Alloying

**Type:** `hephaestus:alloying`  
**Machine:** Smeltery only

Combines two or more fluids held in the smeltery into one output fluid. Alloying is automatic once the inputs and temperature are available.

This page documents **1.21.1**. 26.1 renames the type to `hephaestus:alloy` and keeps every field — see [Version Differences](Version-Differences).

---

## Canonical example

Shipped file: `data/hephaestus/recipe/smeltery/alloying/brass.json`

```json
{
  "type": "hephaestus:alloying",
  "inputs": [
    { "amount": 100, "id": "hephaestus:molten_copper" },
    { "amount": 100, "id": "hephaestus:molten_zinc" }
  ],
  "output": { "amount": 200, "id": "hephaestus:molten_brass" },
  "temperature": 650
}
```

---

## Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `inputs` | array | yes | Fluids to combine; shipped recipes use two |
| `inputs[].id` | `string` | yes | Input fluid id (`namespace:path`) |
| `inputs[].amount` | `integer` | yes | mB consumed per craft |
| `output` | fluid object | yes | `{ "id": "...", "amount": <mB> }` |
| `output.id` | `string` | yes | Output fluid id |
| `output.amount` | `integer` | yes | mB produced per craft |
| `temperature` | `integer` | yes | Minimum smeltery temperature |

---

## How it works

Every **20 ticks** the smeltery checks, in order:

1. Is every input fluid present in the exact required amount?
2. Is the smeltery at or above `temperature`?
3. Is there room in the tank for `output.amount`?

If all three pass, the inputs are consumed and the output is added — **at most one alloy per 20-tick cycle**. This is not a per-tick furnace: a large batch takes repeated cycles.

---

## Shipped alloys

| Alloy | Inputs (mB) | Output (mB) | Temperature |
|---|---|---|---|
| Brass | copper 100 + zinc 100 | brass 200 | 650 |
| Bronze | copper 300 + tin 100 | bronze 400 | 700 |
| Electrum | gold 100 + silver 100 | electrum 200 | 760 |
| Invar | iron 200 + nickel 100 | invar 300 | 810 |
| Constantan | copper 100 + nickel 100 | constantan 200 | 920 |
| Netherite | ancient debris 270 + gold 270 | netherite 270 | 2000 |

Six base recipes ship with 1.21.1.

---

## Notes

- Inputs are consumed in the **exact** amounts declared; there is no partial crafting.
- More than two inputs are allowed.
- If the tank cannot fit the output, the cycle is skipped rather than voiding fluid.
- Alloying needs no fuel of its own beyond the smeltery's temperature.

---

← [Casting Basin](Recipe-Casting-Basin) | [Entity Melting →](Recipe-Entity-Melting)

*Verified against 1.21.1 @ `1d882bf` · sources: `AlloyRecipe.java`, `ModRecipes.java`, `data/hephaestus/recipe/smeltery/alloying/brass.json`*
