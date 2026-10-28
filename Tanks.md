# Tanks

The **Seared Ingot Tank** and **Seared Fuel Tank** are the same block with two names. Both hold **4,000 mB**, both store one fluid, and both can be used in two places: under a Melter as its heat source, or inside a Smeltery wall as fuel storage.

<!-- IMAGE: tank-tooltip.png — a filled Seared Ingot Tank item showing its fluid and 4,000 mB capacity tooltip. -->

## The two names

There is no mechanical difference. The split is cosmetic and historical: the Ingot Tank and Fuel Tank have separate registrations, recipes and names, but the same capacity, the same fluid handler and the same behaviour in a Smeltery wall. Pick whichever looks right.

> **26.1** registers the same two tank blocks; neither was removed. See [Version Differences](Version-Differences).

## Filling and emptying

Right-click a placed tank with a bucket, or any fluid container that NeoForge's fluid handler understands. A bucket fills or drains 1,000 mB; a full tank is four buckets.

A tank holds **one fluid type**. Once it contains lava, it will not accept molten iron; empty it first.

## Picking it up

Breaking a tank with anything other than creative mode drops a tank item that **keeps its fluid**. The item tooltip shows the fluid name and `amount / 4,000 mB`. Place it again and the fluid is still there.

This also means a tank is a portable fuel can. Fill it at a lava source, carry it to the Smeltery, and place it into the wall.

## Under a Melter

Place the tank **directly beneath** the Melter. The Melter drains 50 mB at a time from the fluid handler above the tank. The tank's own screen is not involved; the Melter's right-hand gauge reads the tank below.

A tank under a Melter is a heat source, not an output. The Melter's produced fluid stays in the Melter's 2,700 mB internal tank. Use a faucet or pipe to take it out.

## In a Smeltery wall

A tank is a valid wall block and is recognised as fuel storage. The Smeltery does **not** burn fluid from its internal tank; it only consumes fuel from tank blocks that are part of the wall.

Each wall tank is independent. The interface's fuel gauge reports one fuel fluid at a time: it picks the first non-empty fuel tank it finds and sums only tanks holding that same fluid. Tanks holding a different fuel are not included in that total, even though the Smeltery can still burn them.

Fuel is drawn **50 mB at a time**. In the Smeltery, 50 mB gives **100 ticks (5 seconds)** of burn. See [Smeltery](Smeltery) and [Heat and Fuel](Heat-and-Fuel).

## Capacity at a glance

| Unit | mB | Tanks |
|---|---:|---|
| Nugget | 10 | 400 nuggets |
| Ingot | 90 | 44 ingots + 40 mB |
| Block | 810 | 4 blocks + 760 mB |
| Bucket | 1,000 | 4 buckets |

The awkward remainders are normal. A tank is not sized to hold a whole number of blocks.

---

*Verified against 1.21.1 @ `1d882bf` · sources: `SmelteryTankBlock.java`, `SmelteryTankBlockEntity.java`, `SmelteryTankItem.java`, `SmelteryMultiblock.java`, `MelterBlockEntity.java`*
