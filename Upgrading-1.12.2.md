## Keep your original world safe

This guide covers **Villager Market 1.0.2 → 2.0.2 on Forge 1.12.2**. The upgrade was tested on copies of both single-player and dedicated server worlds with Forge 14.23.5.2864. Keep the same Minecraft version throughout.

1. Close Minecraft or stop the server. Back up the **entire world folder** and keep your original modpack.
2. Make a test copy. Keep Minecraft at 1.12.2 and replace only the old Villager Market jar. The upgrade from 1.0.2 was tested with Forge 14.23.5.2864.
3. Open the copy. If Forge reports missing Villager Market blocks or items, stop without accepting removal. Check the jar and restore the backup before trying again.
4. Visit a market, check market items in chests and inventories, make a trade, then save and reopen the copy. Your old markets should still be manual blocks.

Keep the backup even after a successful upgrade. The old 1.0.2 jar cannot load new automatons. To roll back, restore the original world and modpack together.

## What changes in the world?

The original block and its item keep the ID `villagermarket:villager_market`. You don’t need to break or replace existing markets. To automate one, craft a separate [Market Automaton](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Market-Automaton) with a market and a hopper. The new machine starts in **Village** mode. [Stall mode](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Villages-and-stalls) is optional.

Once the copy passes your checks, repeat the jar change on the stopped original installation. Update clients too. Keep the untouched backup separate from the upgraded save.
