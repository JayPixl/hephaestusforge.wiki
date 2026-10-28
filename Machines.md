# Machines

Six blocks do the work. Four are single blocks; the Smeltery is a structure you build from wall and floor blocks.

| Machine | What it is for | First thing to know |
|---|---|---|
| [Melter](Melter) | Melts up to three items into fluid. | Needs a fluid tank **directly underneath** as its heat source. |
| [Smeltery](Smeltery) | Melts in bulk, alloys fluids and melts entities. | Its interior size sets both item slots and fluid capacity. |
| [Casting Table](Casting-Table) | Casts one item at a time, usually with a cast. | Needs **exactly** the recipe amount; a faucet cannot overfill it. |
| [Casting Basin](Casting-Basin) | Casts blocks and larger results, with no cast on 1.21.1. | Accepts **at least** the recipe amount and holds a partial pour. |
| [Faucet](Faucet) | Moves fluid from the block behind it to the block below it. | 10 mB per tick; right-click toggles it. |
| [Tanks](Tanks) | Stores 4,000 mB; feeds a Melter or stands in a Smeltery wall. | The Ingot Tank and Fuel Tank are mechanically identical. |

## How they fit together

The smallest useful chain is **tank → Melter → faucet → Casting Table**. The tank supplies heat, the Melter melts, the faucet transfers, the table casts.

A Smeltery replaces the Melter and the tank's job: it has its own fluid tank and takes fuel from tank blocks embedded in its walls. Drains expose its fluid; chutes expose its item slots; faucets move fluid out of drains into tables and basins.

## Common rules

- **One item per slot.** Neither the Melter nor the Smeltery stacks items in a processing slot.
- **No config.** Machine behaviour is fixed; recipes, tags and fuel heat come from data packs.
- **Heat is derived from recipes**, not stored on the fluid. [Heat and Fuel](Heat-and-Fuel) explains what that means in play.
- **Casting recipes are fluid-specific.** A table or basin will not accept a fluid it has no recipe for, and it holds one fluid type at a time.

---

*Verified against 1.21.1 @ `1d882bf` · sources: `MelterBlockEntity.java`, `SmelteryControllerBlockEntity.java`, `TableBlockEntity.java`, `BasinBlockEntity.java`, `FaucetBlockEntity.java`, `SmelteryTankBlockEntity.java`*
