## Choose a supplier

The regular market always lists village trades. The automaton can also trade with one villager. The way you select that villager depends on your Minecraft version.

| Minecraft | Village trading | One supplier |
| --- | --- | --- |
| 1.20.1, 1.21.1 and 26.3 | Villagers linked to the village through a claimed bed, bell or job site | Put a claimed job site directly above the machine. |
| Forge 1.12.2 | Nearest village, with a local search if no village is found | Open the **Market Automaton** and click **Village** in the top-right corner. [See screenshot below](#switch-to-stall-mode-on-forge-1122). |

Only loaded villagers can supply trades. A wandering trader won’t appear in the market.

## Switch to Stall mode on Forge 1.12.2

Right-click the **Market Automaton** to open it. Look across from the **Market Automaton** title, just above the trade list. The gray **Village** button in the **top-right corner** switches modes.

![Forge 1.12.2 Market Automaton with the Village button at the top right, directly above the first trade](https://raw.githubusercontent.com/wiki/MinecraftModDevelopmentMods/Villager-Market/images/forge-1.12.2-village-button.png)

Click **Village** once. The button now reads **Stall**, the profession list disappears, and the offers fill the width of the window. If you see **No villager above**, Stall mode is already active. Position a villager one to three blocks directly above the machine.

Click **Stall** to switch back. Each automaton remembers its own setting.

The regular **Villager Market** has no mode button. On **1.20.1 and later**, the automaton switches automatically when you place a job site above it.

## Job sites on 1.20.1 and later

Place the automaton directly **under** the intended villager’s job site. For example, use a librarian’s claimed lectern. The top-right label changes to **Job site** automatically. It shows the current mode.

The owner can stand elsewhere. If nobody claims the job site, the list stays empty. If the wrong villager appears, check who claimed the block. Remove the job site to return to village trading. Feed payment from the side so the job site can stay in place.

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
