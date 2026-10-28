# Smeltery

The Smeltery is the mod's multiblock. It melts many items at once, alloys fluids, melts entities, and scales both its item capacity and its fluid tank with the size of the interior. It is also the only machine that needs to be built correctly before it will do anything.

<!-- IMAGE: smeltery-minimal.png — the smallest valid Smeltery, formed, with a controller in one wall. -->

## Build the smallest one

The minimum is a **3×3 outer footprint with a 1×1 interior**. That sounds bigger than it is: the corners are ignored, so the smallest working Smeltery is one floor block, four wall blocks around it, and one air block in the middle.

Top-down view, at the wall level:

```
? W ?
W . W
? W ?
```

- `W` — a valid wall block. One of the four must be the **Smeltery Controller**.
- `.` — the interior. One air block (or fluid).
- `?` — a corner. Corners are ignored; they can be air, dirt, or anything else.

Under the interior, place one **Seared Bricks** block as the floor. The floor must be exactly the size of the interior — here, one block. The wall blocks ring the floor at the first interior layer; the floor does not extend underneath them.

The controller can be any non-corner wall block. It must be in a wall, not inside the interior and not in a corner. Right-click it to open the interface.

A larger Smeltery is the same pattern repeated: a solid rectangular floor, a wall ring on every layer, and a hollow interior. The top is open; you do not need a roof.

For a 3×3 interior (5×5 outer footprint), the floor is 3×3 and each wall layer is a ring:

```
W W W W W
W . . . W
W . . . W
W . . . W
W W W W W
```

### What counts as a wall

Any of these:

- Any of the twelve **seared building blocks** (the same list as the floor).
- **Seared Drain** or **Seared Chute**.
- **Seared Ingot Tank** or **Seared Fuel Tank**.
- **Clear Glass**, **Clear Stained Glass**, **Tinted Clear Glass**, **Seared Glass**, **Tinted Seared Glass**.

Seared stairs, slabs, walls, ladders and lamps are **not** valid wall blocks. They are decorative only.

### What counts as a floor

Only the twelve seared building blocks, through the `c:smeltery_floor` tag. Drains, chutes, glass and tanks are not floor blocks.

The floor must be complete. A hole in the middle is not a Smeltery.

## Rules the scan enforces

- **Minimum interior:** 1×1, one block tall.
- **Maximum interior:** 15×15, 63 blocks tall.
- **Corners are ignored** on every wall layer.
- **The interior must be empty** — air or fluid. A tank, torch, chest or item frame inside breaks the structure.
- **The controller must be in a wall**, not a corner.
- **The floor must be complete** and made of floor-tag blocks.
- **Every wall layer must be a complete ring** except for the ignored corners.

The structure is re-scanned every **20 ticks**. If it is invalid, the controller shows *The Smeltery is incomplete!* and highlights the first rejected block in red.

Two quirks matter when debugging:

- If the block beneath the controller's interior column is not valid floor, the scan gives up **silently**. There is no red highlight at all.
- A highlight lasts about **200 ticks (10 seconds)** and is only re-sent when the offending position changes. Fix the highlighted block and the next scan can point at the next problem.

<!-- IMAGE: smeltery-incomplete.png — controller with the red structure-error highlight and the incomplete message. -->

## Size, slots and fluid

Each interior block gives:

- **1 item slot**
- **8,000 mB** of fluid capacity

A 1×1×1 interior has 1 slot and 8,000 mB. A 3×3×3 interior has 27 slots and 216,000 mB. The fluid tank is shared by every fluid in the Smeltery and is not divided per fluid; it is one capacity with several fluid layers inside.

The interface shows:

| Part | What it does |
|---|---|
| Large tank, left | All fluids currently inside, layered. Hover a layer for its name and amount; hold Shift for the nugget/ingot/block breakdown. |
| Item grid | One item per slot. Up to four columns and eight visible rows, with a scrollbar. |
| Bucket slots | Left slot accepts a bucket or other container; the result appears in the right slot. |
| Fuel gauge, right | Fuel stored in wall tanks. Hover for the fluid and `amount / capacity`, or *No fuel in tank*. |
| Small bar above the fuel gauge | The current 50 mB draw burning down. |

<!-- IMAGE: smeltery-gui.png — the Smeltery interface with items, several fluid layers and melting progress. This is one of the two images that will get callouts. -->

The item grid has one slot per interior block. Large Smelteries scroll; the visible grid does not grow past eight rows.

## Melting

Put one item in a slot. The Smeltery looks up a [melting recipe](Melting), checks the heat, checks that the output fits, and starts progressing. Every slot with a valid recipe progresses in parallel.

A slot has one of four states:

- **Progress bar** — a valid recipe is running.
- **No-recipe marker** — nothing melts that item.
- **Too-cold marker** — the available heat is below the recipe's melting point.
- **Tank-full marker** — the output cannot fit.

### Fuel

Fuel is **only** taken from tank blocks that are part of the wall. Fluid in the Smeltery's own internal tank is never fuel, even if it is lava.

- The Smeltery draws **50 mB** from a wall tank when it needs to ignite.
- That draw becomes **100 ticks (5 seconds)** of burn.
- It burns only while at least one slot has a runnable recipe — state 0, hot enough, with room for the output. An empty Smeltery, a too-cold recipe, a missing recipe or a full tank does **not** keep it burning.
- The fuel gauge reports one fuel fluid at a time. It sums wall tanks holding that same fluid; tanks holding a different fuel are not added to the displayed total.

Fuel heat is derived from melting recipes: lava is 1000, molten blaze is 2000 in a base install. [Heat and Fuel](Heat-and-Fuel) has the full model.

## Alloying

Alloying combines fluids already in the internal tank. It checks every **20 ticks**, makes **at most one alloy per cycle**, and requires:

- every input fluid in the exact amount,
- enough temperature — the heat of the fuel currently available,
- enough free tank capacity for the output.

Inputs are drained and the output is added in one step. There is no GUI for alloying; put the input fluids in the tank and keep the fuel hot. The six base recipes are on [Alloying](Recipe-Alloying).

<!-- IMAGE: smeltery-alloying.png — two input fluids layered in the tank while an alloying result is produced. -->

## Entity melting

Living entities inside the interior are damaged every **20 ticks** and produce fluid. The Smeltery needs fuel available; fire resistance prevents the damage entirely.

- A specific [entity melting recipe](Recipe-Entity-Melting) decides the fluid and damage.
- Any living entity without a recipe produces **50 mB of liquid meat** and takes 2 damage.
- Fire-immune entities take magic damage instead of fire damage.
- Invulnerable players are skipped. Other players are not.
- The fluid goes into the internal tank if there is room. A full tank does not stop the damage.

Items dropped inside the interior are pulled into the first free item slots, one item per slot, every 20 ticks. That is a convenient way to feed a large Smeltery, but it also means a dropped stack can fill many slots.

## Drains, chutes and automation

- **Seared Drain** exposes the internal fluid as a fluid handler. A faucet behind a drain can pour it out; pipes can connect to it.
- **Seared Chute** exposes the item slots. Hoppers and item pipes can insert and extract.
- **Tanks in the wall** are fuel storage, not part of the internal tank.
- The controller itself is the interface; there is no separate GUI block.

The controller links drains and chutes only while the structure is valid. Breaking the structure unlinks them.

## Breaking and resizing

If the structure becomes invalid, the controller loses its fluid capacity and its fuel state; the interface reports the Smeltery as incomplete. The blocks and item inventory are not deleted by the scan, but a smaller rebuild can drop excess items out of the controller when the slot count shrinks.

Plan a resize with an empty or drainable tank. It is much easier than recovering fluid from a broken shape.

## Quick reference

| Property | Value |
|---|---|
| Minimum interior | 1×1×1 |
| Maximum interior | 15×15×63 |
| Item slots | 1 per interior block |
| Fluid capacity | 8,000 mB per interior block |
| Fuel draw | 50 mB |
| Burn per draw | 100 ticks |
| Structure scan | Every 20 ticks |
| Alloying check | Every 20 ticks, one alloy per cycle |
| Entity damage | Every 20 ticks |
| Error highlight | 200 ticks, re-sent only when the position changes |

> **26.1** still registers both tank blocks for walls. The structure and machine behaviour have not been re-audited on 26.1. See [Version Differences](Version-Differences).

---

*Verified against 1.21.1 @ `1d882bf` · sources: `SmelteryMultiblock.java`, `SmelteryControllerBlockEntity.java`, `SmelteryFluidHandler.java`, `SmelteryMenu.java`, `SmelteryScreen.java`, `EntityMeltingModule.java`, `SearedDrainBlockEntity.java`, `SearedChuteBlockEntity.java`*
