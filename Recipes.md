# Recipes

Hephaestus registers five recipe types. All of them are ordinary data-driven recipes: add JSON under `data/<namespace>/recipe/` in a data pack and they load on world load.

This page is the index. The five type pages document every field and show a shipped example.

| Type | Machine | Page |
|---|---|---|
| `hephaestus:melting` | Melter, Smeltery | [Melting](Melting) |
| `hephaestus:casting_table` | Casting Table | [Casting Table](Recipe-Casting-Table) |
| `hephaestus:casting_basin` | Casting Basin | [Casting Basin](Recipe-Casting-Basin) |
| `hephaestus:alloying` | Smeltery | [Alloying](Recipe-Alloying) |
| `hephaestus:entity_melting` | Smeltery | [Entity Melting](Recipe-Entity-Melting) |

---

## Where recipes live

1.21.1 uses a **singular** `recipe` folder:

```
data/<namespace>/recipe/<any/path>.json
```

The mod's own recipes follow a `smeltery/<type>/<material>/<form>.json` layout, for example:

```
data/hephaestus/recipe/smeltery/melting/metal/iron/ingot.json
data/hephaestus/recipe/smeltery/casting/table/metal/iron/ingot_cast.json
data/hephaestus/recipe/smeltery/casting/basin/metal/iron/block.json
data/hephaestus/recipe/smeltery/alloying/brass.json
data/hephaestus/recipe/smeltery/entity_melting/blaze.json
```

The sub-folders are convention, not a requirement — only the `type` field selects the recipe serializer.

---

## Conditional recipes

Compatibility recipes are gated with NeoForge conditions so they only load when the other mod is present:

```json
{
  "neoforge:conditions": [
    { "type": "neoforge:mod_loaded", "modid": "alltheores" }
  ],
  "type": "hephaestus:casting_basin",
  "input": { "amount": 810, "id": "hephaestus:molten_aluminum" },
  "result": "alltheores:aluminum_block",
  "time": 200
}
```

`neoforge:conditions` is a top-level array alongside `type`; it is not part of the Hephaestus codec. Without it, a recipe referencing items from an absent mod fails to parse.

---

## How many recipes ship

Counts are for 1.21.1. "All files" includes every conditional compat recipe; "base install" counts only unconditional recipes, from both `src/main/resources` and `src/generated/resources`.

| Type | Base install | All files |
|---|---:|---:|
| Melting | 110 | 367 |
| Casting Table | 24 | 181 |
| Casting Basin | 17 | 50 |
| Alloying | 6 | 6 |
| Entity Melting | 3 | 3 |

Compat recipes account for the gap — 447 files across the whole set are conditional. A base install with neither AllTheOres nor FTB Materials sees the base-install numbers.

---

## 1.21.1 vs 26.1

This wiki documents 1.21.1. If you are writing recipes for the 26.1 branch, four of the five formats differ:

| Type | 1.21.1 | 26.1 |
|---|---|---|
| Melting | `hephaestus:melting` | identical |
| Alloying | `hephaestus:alloying` | `hephaestus:alloy` |
| Casting Table | `result` string + top-level `count` | `result` object |
| Casting Basin | `input` + `time` | `fluid` + `cooling_time`, optional `cast` |
| Entity Melting | `result` fluid object | `result_id` + `result_amount` |

Full field-by-field detail: [Version Differences](Version-Differences).

---

← [Troubleshooting](Troubleshooting) | [Melting →](Melting)

*Verified against 1.21.1 @ `1d882bf` · sources: `ModRecipes.java`, `data/hephaestus/recipe/**`, `src/generated/resources/data/hephaestus/recipe/**`*
