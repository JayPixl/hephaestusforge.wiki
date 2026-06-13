# Hephaestus Forge Wiki

> A smeltery mod for Minecraft 1.21.1/26.1.2

Welcome to the official documentation for **Hephaestus Forge**. Here you'll find everything you need to create custom recipes using our datapacks or mods.

---

## Recipe Types

| Recipe | Machine | Description |
|--------|---------|-------------|
| [Melting](Melting-Recipe) | Melter / Smeltery | Melts items into fluids |
| [Entity Melting](Entity-Melting-Recipe) | Smeltery | Damages entities to produce fluids |
| [Alloy](Alloy-Recipe) | Smeltery | Combines multiple fluids into one |
| [Casting Table](Casting-Table-Recipe) | Casting Table | Pours fluid into a cast to make items |
| [Casting Basin](Casting-Basin-Recipe) | Casting Basin | Pours fluid into the basin to make blocks |

---

## Mechanics

| Topic | Description |
|-------|-------------|
| [Fuel](Fuel) | How fuel fluids work, how to register custom fuels and set temperature |

---

## Quick Start

All recipes are loaded from datapacks. Place your JSON files in:

```
data/<your_namespace>/recipe/<recipe_file>.json
```

The `type` field determines which machine processes the recipe.

---

## Temperature Reference

| Temperature | Description |
|-------------|-------------|
| `300` | Low heat — wood, plants |
| `600` | Medium heat — stone, metals |
| `800` | High heat — nether materials |
| `1000`+ | Extreme heat — end materials, alloys |

---

## Fluid Amount Reference

Hephaestus uses **millibuckets (mB)** for all fluid amounts.

| Unit | Amount |
|------|--------|
| 1 Nugget | `10 mB` |
| 1 Ingot | `90 mB` |
| 1 Block | `810 mB` |
| 1 Bucket | `1000 mB` |

---

*Hephaestus Forge is a reimagining of Tinkers' Construct for Minecraft 1.21 and 26.1.*