# Version Differences

This wiki documents **1.21.1**. The mod also ships a **26.1** branch, which is where active development happens. Everything on this page is a difference between those two branches — nothing here is version history within a branch.

| | 1.21.1 | 26.1 |
|---|---|---|
| Mod version | 1.0.12 | 1.0.19 |
| Minecraft | 1.21.1 | 26.1.2 |
| NeoForge | 21.1.220 | 26.1.2.41-beta |
| Verified commit | `1d882bf` | `99e3741` |

## Recipe format differences

Melting recipes are **identical** on both branches. The other four differ.

### Alloying

| 1.21.1 | 26.1 |
|---|---|
| `"type": "hephaestus:alloying"` | `"type": "hephaestus:alloy"` |

The only rename. Fields (`inputs`, `output`, `temperature`) are unchanged.

### Casting Basin

1.21.1 uses `input` and `time`, and a flat `result` string:

```json
{
  "type": "hephaestus:casting_basin",
  "input": { "amount": 810, "id": "hephaestus:molten_iron" },
  "result": "minecraft:iron_block",
  "time": 200
}
```

26.1 uses `fluid` and `cooling_time`, an object `result`, **and gains an optional `cast`**:

```json
{
  "type": "hephaestus:casting_basin",
  "cast": "hephaestus:seared_bricks",
  "cooling_time": 200,
  "fluid": { "amount": 810, "id": "hephaestus:molten_copper" },
  "result": { "id": "hephaestus:smeltery_controller" }
}
```

The 26.1 basin accepting a cast is a genuine feature difference, not a rename: on 1.21.1 a basin never takes a cast.

### Casting Table

The cast fields are the same. Only `result` changes shape:

| | 1.21.1 | 26.1 |
|---|---|---|
| `result` | `"minecraft:iron_ingot"` + separate `count` | `{ "id": "minecraft:iron_ingot", "count": 1 }` |

### Entity Melting

| 1.21.1 | 26.1 |
|---|---|
| `"result": { "amount": 45, "id": "hephaestus:molten_blaze" }` | `"result_amount": 90, "result_id": "hephaestus:molten_blaze"` |

## Block differences

1.21.1 has two tank blocks — **Seared Ingot Tank** and **Seared Fuel Tank** — which are mechanically identical. 26.1 replaces both with a single **Seared Tank**.

## Data differences

These are shipped recipes, not format changes — expect the counts and values to drift as the maintainer edits datagen.

| | 1.21.1 | 26.1 |
|---|---|---|
| Melting recipes | 367 | 566 |
| Casting Table recipes | 181 | 304 |
| Casting Basin recipes | 50 | 81 |
| Alloying recipes | 6 | 7 |
| Entity Melting recipes | 3 | 2 |
| Fluids (material + legacy) | 41 + 6 | 54 + 6 |

Two examples worth knowing: a blaze yields **45 mB** of molten blaze on 1.21.1 and **90 mB** on 26.1, and the **magma cube → lava** entity recipe exists only on 26.1. 26.1 also adds 13 fluids: chromium, dimensional shard, garnet, moonstone, olivine, onyx, peridot, prismarine, ruby, sapphire, titanium, topaz and wrought iron.

## What is not covered here

Machine behaviour — heat derivation, fuel consumption, alloying cadence, casting rules — is documented from 1.21.1 source and has **not** been re-audited on 26.1. Treat those pages as 1.21.1 facts.

---

*Verified against 1.21.1 @ `1d882bf` and 26.1 @ `99e3741` · sources: `ModRecipes.java`, `ModFluids.java`, `HephaestusFluids.java`, `src/generated/.../recipe/`*
