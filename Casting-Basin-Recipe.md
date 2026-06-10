# 🪣 Casting Basin Recipe

**Type:** `hephaestus:casting_basin`  
**Machine:** Casting Basin

Pours a fluid from a faucet directly into the casting basin to produce a block or item. Unlike the Casting Table, the basin does **not** use a cast — it works by itself.

---

## JSON Structure

```json
{
  "type": "hephaestus:casting_basin",
  "fluid": {
    "id": "hephaestus:molten_iron",
    "amount": 1296
  },
  "result": {
    "id": "minecraft:iron_block",
    "count": 1
  },
  "cooling_time": 120
}
```

---

## Fields

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `fluid.id` | `string` | ✅ | — | Fluid poured from faucet (`namespace:path`) |
| `fluid.amount` | `integer` | ✅ | — | Amount consumed in mB |
| `result.id` | `string` | ✅ | — | Item or block produced |
| `result.count` | `integer` | ❌ | `1` | Number of items produced |
| `cooling_time` | `integer` | ✅ | — | Ticks to solidify |

---

## How it Works

```
1. Faucet pours fluid into the basin
2. When the basin has enough fluid for the recipe → solidification begins
3. After cooling_time ticks → result item appears on top of basin
4. Player collects the result
```

---

## Examples

### Iron Block
```json
{
  "type": "hephaestus:casting_basin",
  "fluid": { "id": "hephaestus:molten_iron", "amount": 1296 },
  "result": { "id": "minecraft:iron_block" },
  "cooling_time": 120
}
```

### Gold Block
```json
{
  "type": "hephaestus:casting_basin",
  "fluid": { "id": "hephaestus:molten_gold", "amount": 1296 },
  "result": { "id": "minecraft:gold_block" },
  "cooling_time": 100
}
```

### Copper Block
```json
{
  "type": "hephaestus:casting_basin",
  "fluid": { "id": "hephaestus:molten_copper", "amount": 1296 },
  "result": { "id": "minecraft:copper_block" },
  "cooling_time": 90
}
```

### Custom alloy block
```json
{
  "type": "hephaestus:casting_basin",
  "fluid": { "id": "hephaestus:molten_bronze", "amount": 1296 },
  "result": { "id": "yourmod:bronze_block" },
  "cooling_time": 130
}
```

---

## Differences from Casting Table

| | Casting Table | Casting Basin |
|-|--------------|---------------|
| **Cast required** | Optional | No |
| **Typical output** | Ingots, nuggets, gems | Blocks |
| **Typical amount** | 16–288 mB | 1296 mB (1 block) |
| **Cast consumed** | Configurable | N/A |

---

## Notes

- The basin does **not** accept casts — use the Casting Table for cast-based recipes
- `1296 mB` = 1 block equivalent (9 ingots × 144 mB)
- Multiple basin recipes can exist for different fluids
- `cooling_time` is in **ticks** (20 = 1 second)

---

← [Casting Table](Casting-Table-Recipe) | [Home →](Home)
