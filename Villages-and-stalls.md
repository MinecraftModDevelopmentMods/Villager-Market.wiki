## Choose a supplier

> **Coming in 2.0.2 (unreleased)** — Forge 1.12.2 gets an optional villager lock. On 1.20.1 and later, machines can find job sites up to three blocks above them. Earlier modern builds check only the block immediately above.

The regular market always lists village trades. The automaton can also trade with one villager. The way you select that villager depends on your Minecraft version.

| Minecraft | Village trading | One supplier |
| --- | --- | --- |
| 1.20.1, 1.21.1 and 26.3 | Villagers linked to the village through a claimed bed, bell or job site | Put a claimed job site 1–3 blocks straight above the machine. |
| Forge 1.12.2 | Nearest village, with a local search if no village is found | Open the **Market Automaton** and click **Village** in the top-right corner. [See screenshot below](#switch-to-stall-mode-on-forge-1122). |

Only loaded villagers can supply trades. A wandering trader won’t appear in the market.

## Switch to Stall mode on Forge 1.12.2

Right-click the **Market Automaton** to open it. Look across from the **Market Automaton** title, just above the trade list. The gray **Village** button in the **top-right corner** switches modes.

![Forge 1.12.2 Market Automaton with the Village button at the top right, directly above the first trade](https://raw.githubusercontent.com/wiki/MinecraftModDevelopmentMods/Villager-Market/images/forge-1.12.2-village-button.png)

Click **Village** once. The button now reads **Stall**, the profession list disappears, and the offers fill the width of the window. If you see **No villager above**, Stall mode is already active. Position a villager one to three blocks directly above the machine.

Click **Stall** to switch back. Each automaton remembers its own setting.

The regular **Villager Market** has no mode button. On **1.20.1 and later**, the automaton switches automatically when you place a job site above it.

### Lock a villager in place

After you switch to **Stall**, look for the **padlock immediately left of Stall**. Hover over it to see **Lock** or **Unlock**. In this example, the name **Bea** at the top left tells you which villager the machine has found.

![Forge 1.12.2 stall with Bea selected and an open padlock immediately left of Stall](https://raw.githubusercontent.com/wiki/MinecraftModDevelopmentMods/Villager-Market/images/forge-1.12.2-stall-lock.png?padlock=1)

1. Give the villager a safe place to stand in the column above the machine, with solid footing and room for their head. Take them out of any boat or minecart.
2. Click the **open padlock** to enable the lock. The padlock closes. The machine centers the current stall villager on their block. If the stall is empty, the first eligible villager to enter takes the spot.
3. Select a trade and supply payment when you’re ready. The lock works without payment, even when redstone pauses the machine. Within eight blocks, each player sees the villager turn toward them on their own screen.

Click the **closed padlock** to let the villager move while keeping Stall mode. Switching to **Village** or breaking the machine releases them too. Lock stays on across restarts and waits for a replacement if the villager dies. Existing stalls start unlocked.

The **[locked]** text beside a trade means the villager has run out of stock. Opening the padlock won’t restock a trade.

## Job sites on 1.20.1 and later

The automaton checks **one, two, then three blocks straight up** for a job site. The nearest job site controls the machine. The top-right label changes to **Job site** automatically. Only the villager who claimed that block can supply trades, even if they’re standing elsewhere. There’s no Lock button on these versions.

### Hide a machine under the floor

For a librarian, line up these blocks vertically. Keep the lectern accessible to its owner. Feed payment into the side of the buried machine.

| Height | Block |
| --- | --- |
| +2 | Lectern claimed by the librarian |
| +1 | Solid floor |
| 0 | Market Automaton |
| −1 | Hopper pointing into storage |

A job site at **+1** still works. For a thicker floor, put a second floor block at **+2** and the lectern at **+3**. A job site at **+4** or in the next column is out of range.

**Check existing setups after upgrading.** A workstation on the floor above may now take over a village-wide machine. An unclaimed nearer site leaves the list empty, even if a farther one has an owner. To restore village trading, move the machine sideways or clear all job sites from the three blocks above it.

## Two side-by-side stalls on Forge 1.12.2

Place two automatons next to each other and switch each to **Stall**. Give each villager a separate standing space and keep them from walking into the other column. A solid counter works.

| Height | Left stall | Right stall |
| --- | --- | --- |
| +3 | Headroom | Headroom |
| +2 | Librarian’s feet | Butcher’s feet |
| +1 | Solid counter | Solid counter |
| 0 | Automaton in Stall mode | Automaton in Stall mode |
| −1 | Output hopper | Output hopper |

Each machine checks only its own column. A villager’s feet must be **one to three blocks above** the machine. The lowest eligible villager wins. At equal height, the one nearest the column center wins, with a stable tie-breaker.

A villager with a locked or different offer keeps the stall. The machine won’t borrow the neighbor’s trader. **No villager above** means it’s waiting with the payment and trade selection intact. A replacement can resume the same trade if they offer it.

Switching back to **Village** restores the profession list and your saved Similar preference. Village mode uses the nearest village’s center and radius. If no village is found, it searches up to 16 blocks from the machine along each axis.
