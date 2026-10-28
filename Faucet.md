# Faucet

The Seared Faucet moves fluid from the block **behind** it to the block **below** it, up to **10 mB per tick** (200 mB per second). It is the cheap way to empty a Melter into a table, or a Smeltery drain into a basin.

<!-- IMAGE: faucet-pouring.png — a faucet mid-pour with both the source block and the destination block visible. -->

## Placement

The faucet has a horizontal facing. The block it faces **away from** is the source; the block **below** it is the destination.

```
[source] [faucet]
             |
          [destination]
```

- Place it against the side of a Melter, tank, drain or other fluid handler, facing out.
- Put the destination directly underneath: a Casting Table, Casting Basin, tank, or another fluid handler.
- If either side is missing, or has no fluid handler capability, nothing pours.

A faucet does **not** pull from a bucket in your hand. The source must be a block with a fluid handler: a Melter, a tank, a Smeltery drain, a pipe, and so on.

## Starting and stopping

- **Right-click** the faucet to toggle pouring.
- A **redstone signal** starts a pour on the rising edge.
- Removing the redstone signal **does not stop** a pour. Right-click it.
- While the redstone signal is high, right-clicking to stop is overridden: the faucet starts again on the next tick. Turn the signal off first.

The faucet stops by itself when the source runs dry or the destination stops accepting fluid. A table stops accepting at its exact recipe amount; a basin stops at its recipe cap. That is why a faucet can be left running into a table without overfilling it.

## Flow rate

The faucet tries to drain 10 mB, asks the destination how much it can accept, drains that much, and inserts it. If the destination can only take 3 mB, only 3 mB moves that tick. The rate is a ceiling, not a guarantee.

At 10 mB per tick:

| Amount | Time |
|---:|---:|
| 90 mB (one ingot) | 9 ticks |
| 250 mB (glass) | 25 ticks |
| 810 mB (one block) | 81 ticks |
| 1,000 mB (one bucket) | 100 ticks |

Cooling starts after the pour, not during it.

## Common setups

- **Melter → table:** faucet on the Melter's side, table directly under the faucet.
- **Smeltery → basin:** drain in the Smeltery wall, faucet on the drain's outside face, basin underneath.
- **Tank → Melter:** not a faucet job. The Melter reads the tank directly beneath it; a faucet is not needed.
- **Tank → table:** faucet on the tank's side, table beneath. Useful for pre-melted fluid.

## Redstone behaviour

A rising signal starts a pour. The faucet also emits red dust particles while the signal is high and it is not pouring — a visual hint that it is being held on but has nothing to move.

Because a high signal continuously re-asserts pouring, use a pulse or a lever you turn off, not a button that stays pressed. If a faucet will not stay stopped, check for a redstone block or lever next to it.

> **26.1** keeps the same faucet behaviour as far as this wiki audited it. See [Version Differences](Version-Differences).

---

*Verified against 1.21.1 @ `1d882bf` · sources: `FaucetBlockEntity.java`, `SearedFaucetBlock.java`, `TableBlockEntity.java`, `BasinBlockEntity.java`*
