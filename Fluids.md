# Fluids

1.21.1 adds **47 fluids**: 41 materials in the main registry plus 6 legacy fluids. Every one has a bucket and a placeable molten block.

Naming is mechanical: a fluid's id is `hephaestus:molten_<name>`, its bucket is `hephaestus:molten_<name>_bucket`, and its block is `hephaestus:molten_<name>_block`. So Molten Iron is `hephaestus:molten_iron` all the way through.

## Units

| Unit | Amount |
|---|---|
| Nugget | 10 mB |
| Ingot | 90 mB |
| Block | 810 mB |
| Bucket | 1,000 mB |

A Smeltery holding 810 mB of molten iron is holding exactly one block's worth, which is what a Casting Basin needs to pour an iron block.

## Getting fluid in and out

- **Items into fluid** — melt them. Nine ingots or one block of a metal give 810 mB; one ingot gives 90.
- **Fluid into items** — cast it in a [Casting Table](Casting-Table) or [Casting Basin](Casting-Basin).
- **Fluid into a bucket** — the Smeltery's interface has two bucket slots. Put an empty bucket in the left-hand slot to fill it, or a full bucket to empty it into the tank. The Melter has no bucket slots.

## The 41 materials

**Metals** — aluminum, copper, gold, iron, iridium, lead, nickel, osmium, platinum, silver, tin, uranium, zinc

**Alloys** — brass, bronze, constantan, electrum, enderium, invar, lumium, netherite, signalum, steel

**Stone, glass and minerals** — ancient debris, carbon, glass, glowstone, heavy core, lapis, obsidian, redstone, refined glowstone, refined obsidian, scorched stone, seared stone, shulker shell

**Organic and misc** — ender, magma cream, meat, slime, wax

## The 6 legacy fluids

Cobalt, quartz, diamond, emerald, amethyst and blaze are registered separately with their own colours and properties. They behave like any other fluid — the split is historical, not mechanical.

Note that **cobalt has no source in this mod**: every cobalt melting recipe keys off a tag such as `c:ingots/cobalt`, which another mod has to fill. See [Blocks and Items](Blocks-and-Items).

## Fluid temperature is not melting point

Every fluid carries a metadata temperature — iron is 1538 there — and **nothing in the mod reads it**. Melting is gated by the melting point on each recipe, not by the fluid. Lava is not "1000 °C" as a property; it supplies 1000 because the hottest recipe that burns lava has a 1000 melting point.

This trips people up constantly. [Heat and Fuel](Heat-and-Fuel) has the full explanation.

> **26.1** ships 54 materials instead of 41, adding chromium, dimensional shard, garnet, moonstone, olivine, onyx, peridot, prismarine, ruby, sapphire, titanium, topaz and wrought iron. See [Version Differences](Version-Differences).

---

*Verified against 1.21.1 @ `1d882bf` · sources: `HephaestusFluids.java`, `ModFluids.java`, `FluidUnits.java`*
