## The market is empty

1. Choose **[ ALL ]** and **Show All** to clear filters.
2. Check that the villagers are loaded and have offers. Open a villager’s trade screen to confirm.
3. Check the [supplier rules for your version](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Villages-and-stalls). On 1.20.1 and later, standing close to the market alone doesn’t link a villager to the village. On 1.12.2 the search can be centered on the village instead of your block.

## The automaton stopped

| What you see | What to try |
| --- | --- |
| **Job site** with no offers | Check that a loaded villager has claimed the block directly above. Remove that block if you want village trades. |
| **No villager above** | Check the villager’s feet are in the same column, one to three blocks above the 1.12.2 automaton. |
| Missing profession list and Similar button | Single-supplier mode hides both. Return to Village mode to restore them. |
| Red cross or **[locked]** | The offer is out of stock. Check the villager’s own trades. The machine remembers its selection while it waits. |
| Payment visible but no result | Compare both machine slots with the current price. Empty the output and temporarily choose **Ignores redstone**. Check that the selected supplier still offers that trade. |
| Hopper won’t move items | Select the trade first. Feed matching costs from a side or the top and extract from below. Check whether a redstone signal is locking the hopper. |
| **Collect 0 XP orbs** | Only completed machine trades that award XP fill this balance. A different player may already have collected it. Manual trades pay XP at the player. |

## Forge reports missing blocks on upgrade

Stop before accepting removal. Follow the [1.12.2 recovery steps](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Upgrading-1.12.2) using an untouched backup.

## Still stuck?

[Open an issue](https://github.com/MinecraftModDevelopmentMods/Villager-Market/issues/new) with your Minecraft version, loader version, exact mod filename and whether you play solo or on a server. Include steps to reproduce the problem and a screenshot of the machine, its connections and the block above it. Remove personal details from any logs you share.
