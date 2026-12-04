## Set up your first machine

1. In a crafting grid, put a [Villager Market](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Your-first-trade) directly above a hopper. Leave the other slots empty.
2. Place the automaton near your traders. For a single supplier, [set up a job site or stall](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Villages-and-stalls).
3. Open the machine and click an offer. Check the small trade preview on the left before loading payment.
4. Put the first payment in the first slot before the arrow. Use the second slot only for a two-item price. Take the result from the slot after the arrow.

![Market Automaton on 1.21.1 in Village mode with five porkchops loaded for a fourteen-porkchop trade](https://raw.githubusercontent.com/wiki/MinecraftModDevelopmentMods/Villager-Market/images/automaton.png)

In this example the selected trade costs **14 raw porkchops**. The machine holds **5**, so it needs **9 more**. The stacks in the player inventory below won’t be spent automatically. **[max: 7]** shows the remaining stock.

## Choose a stall layout

In the upcoming 2.0.2 build, Forge 1.12.2 players can [lock a villager behind a counter](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Villages-and-stalls#lock-a-villager-in-place). On 1.20.1 and later, [hide the machine under a floor](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Villages-and-stalls#hide-a-machine-under-the-floor) with a claimed job site up to three blocks above it.

## Connect hoppers

| Position | Connection |
| --- | --- |
| Top or side | Point a hopper **into** the machine to supply matching payment. Use a side when the space above is reserved for a villager or job site. |
| Bottom | Place a hopper **under** the machine pointing into a chest to pull out results. |

Select the trade before feeding items. The machine accepts the selected payment types. You can take unused payment back through the screen. It waits if either cost is short, the offer is locked or the full result won’t fit. It can complete one trade every eight game ticks while loaded.

## Choose how it runs

- **Similar** is the icon immediately left of redstone. Turn it on in Village mode to buy the cheapest matching offer the machine can afford. The payment and result items must match, including enchantments. A different price is allowed. To guarantee a particular supplier, use a [job site or stall](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Villages-and-stalls).
- **Redstone** is the rightmost icon. Click to cycle through **Ignores redstone** (default), **Runs when powered** and **Runs when unpowered**. For a lever that starts the machine, choose **Runs when powered**. Keep the signal away from hoppers you need running.

## Collect XP

The machine saves XP orbs from its own trades across restarts. It leaves unrelated orbs in the world. The **Collect** button counts stored orbs, and each orb can be worth several XP points.

Click **Collect** to release the balance at your feet. Large payouts can combine orbs while preserving their total XP. Anyone with access to the machine can collect the shared balance. Breaking the machine releases unclaimed XP at the block.

[Check a machine that stopped trading](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Troubleshooting)
