# Notes for the 3D game (3dlumi)

Things found while working on the 2D game. Nothing here has been changed in 3dlumi.

## To do: Thornwood's trade cart is stuck in solid trees
- Found 2026-12-22, in V419 (commit 78dcb27).
- What a player sees: Thornwood's hired manager never takes a job and never earns, and Thornwood's own cart cannot reach any town.
- Cause: `PASTIME_DATA.trade.towns[3].spot` is `[139,313]`. Every tile round it is tile 1 (tree), so `reachFrom()` finds no way out and `mgrJob()` returns nothing.
- Thornwood itself is at about `[281,497]`. The spot looks like the old position from before the shop moved to the lumber yard. The 2D game had moved its own to `[96,167]`.
- Fix: put the spot on open ground beside the Woodcutter's Trade door, and move carts already saved in the trees (`S.empire.carts['3']`) to the new spot when a save loads.
- The other eight managers all took jobs in the same test.
