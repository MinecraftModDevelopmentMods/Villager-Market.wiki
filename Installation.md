## Pick the file for your game

Find your Minecraft version and loader in your launcher or modpack first. These filenames describe **2.0.2**. Check [the 2.0.2 release](https://github.com/MinecraftModDevelopmentMods/Villager-Market/releases/tag/2.0.2) or [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/villager-market/files/all) for availability.

| Minecraft | Loader | Java | File for 2.0.2 |
| --- | --- | --- | --- |
| 1.12.2 | Forge 14.23.5.2864 | 8 | `villagermarket-forge-1.12.2-2.0.2.jar` |
| 1.20.1 | Forge 47.1.3 | 17 | `villagermarket-forge-1.20.1-2.0.2.jar` |
| 1.21.1 | NeoForge | 21 | `villagermarket-neoforge-1.21.1-2.0.2.jar` |
| 26.3 | NeoForge | 25 | `villagermarket-neoforge-26.3-2.0.2.jar` |
| 26.3 | Fabric and [Fabric API](https://modrinth.com/mod/fabric-api) | 25 | `villagermarket-fabric-26.3-2.0.2.jar` |

## Install on a client or server

1. Close Minecraft and stop the server if you run one. [Upgrading an old 1.12.2 save? Start with a backup](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Upgrading-1.12.2).
2. Put one matching Villager Market jar in the instance’s `mods` folder. Remove older copies. Fabric players also need Fabric API.
3. On multiplayer, install the same build on the server and every client. Start the game and look for **Villager Market** in the creative inventory or [craft it in survival](https://github.com/MinecraftModDevelopmentMods/Villager-Market/wiki/Your-first-trade).

## Build from source

Use JDK 25 for the root Gradle project. The builds use Java 8, 17, 21 and 25 toolchains. Run `./gradlew collectJars` on Linux or macOS, or `gradlew.bat collectJars` on Windows. The five installable jars go to `build/libs/<version>/`. For 1.12.2 alone, run `bash gradlew build` or `gradlew.bat build` under JDK 8 in `legacy/forge-1.12.2/` and take the jar from that project's `build/libs/`.

In IntelliJ IDEA, import the root Gradle project and choose a shared configuration from **Villager Market**. Client and Server are available for all five targets. Use the GameTest configurations for automated runs and the NeoForge Data configurations for data generation. The 1.12.2 configurations invoke the separate Java 8 wrapper.
