# WestPocket

![Minecraft 1.21.1](https://img.shields.io/badge/Minecraft-1.21.1-green) ![NeoForge](https://img.shields.io/badge/Loader-NeoForge-orange) ![59 mods](https://img.shields.io/badge/Mods-59-blue) ![45 quests](https://img.shields.io/badge/Quests-45-purple) [![Download on CurseForge](https://img.shields.io/badge/Download-CurseForge-f16436)](https://www.curseforge.com/minecraft/modpacks/westpocket) [![Ko-fi](https://img.shields.io/badge/Ko--fi-wylins05-ff5e5b)](https://ko-fi.com/wylins05)

**Light tech Minecraft modpack for weak devices and potato PCs.**
Published on [CurseForge](https://www.curseforge.com/minecraft/modpacks/westpocket) — Minecraft 1.21.1, NeoForge, Java 21, 1,248 MB RAM minimum recommended.

Welcome to WestPocket. Time to study!

## The problem

Tech mods like AE2, RFTools and Draconic Evolution are heavy and poorly explained for beginners. The packs that teach them usually demand a strong PC and a wiki open on the side. Players on weak devices — a phone with a launcher, an entry-level PC — are left out, and newcomers stall on the first machine.

## The solution

WestPocket is a light tech pack built by cost-benefit: anything heavy that delivers little was left out.

- **59 mods**, core mods: **Applied Energistics 2**, **RFTools**, **Draconic Evolution**, **Productive Bees** and **PocketAge**, plus Easy Villagers.
- Waystones for travel, plus Explorer's Compass and Nature's Compass to find structures and biomes with a target instead of generating chunks at random.
- Free-form learning with the AE2 guide, JEI and Better Search, plus 45 quests that teach the pack by function.
- Performance stack tuned for weak hardware: Embeddium, Lithium, FerriteCore, ModernFix, AllTheLeaks, BadOptimizations, Entity Culling and friends. Render distance 2 by default; raise it if your device can.
- Optional MJLauncher button layout (`wpc-1.5.json`) included in the pack, with manual import instructions.
- MIT license for my curation/configs/layout, third-party launcher distribution allowed — because that search is where weak-device players actually are.

## Quests

45 free quests in 6 chapters by function — First Steps, Utilities, Resource Generation, Energy, Storage and Automation, Armament and Endgame. Each chapter runs left to right, basic to advanced, and nothing is locked: completing any quest always pays, in any order. It is a pack that teaches — every quest explains what the thing is, what you need and how to use it, in English, Português, Español or 中文, following your game language.

## Design decisions

- **Productive Bees as the renewable-resource system**, instead of heavier or duplicated alternatives. Replacing it with Mystical Agriculture was evaluated and rejected: it would break existing worlds and the pack's identity.
- **Cost-benefit cuts:** heavy or redundant mods out; light useful ones in — OpenBlocks Elevator, Better Search (search items in Portuguese, even with typos), TrashSlot, Mouse Tweaks.
- **Advanced XRay included, clearly labeled** for singleplayer learning (X toggles, Shift+X configures).
- **Chunk loading has a single owner:** FTB Chunks handles map, claims and force-loading inside a visible budget; other chunk loaders are off, so a weak device never drowns in invisible loaded chunks.
- **Default keybinds of important mods are never changed.** Players learn them from tutorials; conflicts are resolved on the less important side.

## Tested on real hardware

Tested on a Snapdragon 480+ phone with 4 GB RAM across many versions: clean boot at **1,248 MB RAM allocated**, no crash, no OS kill, around **30 stable FPS** on the NeoForge base.

## My role

Directed by me, built with AI assistance (Muse). I defined the problem, the audience and what I wanted to learn; decided the cuts, the memory cost-benefit criterion and the tone of the texts; tested on my own device and sent back whatever did not work. The AI assembled, configured, wrote and ran boot tests under my direction and review.

Knowing how to direct an AI — define the problem, give the right context, notice when an answer looks pretty but is wrong, keep the final decision — is part of what this project demonstrates.

## Controls

Optional MJLauncher button layout (`wpc-1.5.json`) is included in the pack. To use it: copy `wpc-1.5.json` from the instance `westpocket` folder into the MJLauncher `controlmap` folder first — loading alone does not work if the file is not there — then go to Settings > Control customization > Edit custom controls > gear > Load and select `wpc-1.5.json`. On a different screen size, drag buttons in the editor to adjust. On PC, nothing to install: default keybinds of the important mods are kept as-is.

## License

My curation, configs and layout: MIT. Each mod keeps its own license and belongs to its authors. Mod jars are not redistributed here or in the pack zip; launchers download them from CurseForge.
