# WestPocket

**Light tech Minecraft modpack for weak devices and potato PCs.**
Published on [CurseForge](https://www.curseforge.com/minecraft/modpacks/westpocket) — Minecraft 1.21.1, NeoForge, Java 21, 1,304 MB RAM minimum recommended.

Welcome to WestPocket. Time to study!

## The problem

Tech mods like AE2, RFTools and Draconic Evolution are heavy and poorly explained for beginners. The packs that teach them usually demand a strong PC and a wiki open on the side. Players on weak devices — a phone with a launcher, an entry-level PC — are left out, and newcomers stall on the first machine.

## The solution

WestPocket is a light tech pack built by cost-benefit: anything heavy that delivers little was left out.

- **50 mods** (v1.0.1), core mods: **Applied Energistics 2**, **RFTools**, **Draconic Evolution** and **Productive Bees**, plus Easy Villagers.
- Free-form learning with the AE2 guide, JEI and Better Search — no quest book.
- Performance stack tuned for weak hardware: Embeddium, Lithium, FerriteCore, ModernFix, BadOptimizations, Entity Culling and friends. Render distance 2 by default; raise it if your device can.
- Optional MJLauncher button layout (`wpc.json`) included in the pack, with manual import instructions.
- Bilingual CurseForge page (English first, full Portuguese), MIT license for my curation/configs/layout, third-party launcher distribution allowed — because that search is where weak-device players actually are.

## What went wrong: the quests

The first version had 104 hand-holding quests in Portuguese, from day one to endgame Draconic Evolution. Testing on a real device exposed inconsistencies everywhere: quests that would not complete, positioning, naming, rewards — every fix opened another.

The call was to remove all quests (and the four mods that existed only for them) instead of shipping a broken differentiator. The pack repositioned as light tech with free-form learning, got lighter, and the quest history stayed preserved outside the zip. Knowing when to cut your favorite idea is part of the project.

## Design decisions

- **No Mekanism.** Excellent mod, but it eats memory the target audience does not have. RAM was reserved for the core mods.
- **Productive Bees as the renewable-resource system**, instead of heavier or duplicated alternatives. Replacing it with Mystical Agriculture was evaluated and rejected: it would break existing worlds and the pack's identity.
- **Cost-benefit cuts:** heavy or redundant mods out; light useful ones in — OpenBlocks Elevator, Better Search (search items in Portuguese, even with typos), TrashSlot, Mouse Tweaks.
- **Base migration before publishing:** born on Forge 1.20.1, migrated to NeoForge 1.21.1 with the same mods. Less raw FPS, much more stability on device.
- **Advanced XRay included, clearly labeled** for singleplayer learning (X toggles, Shift+X configures).
- **Default keybinds of important mods are never changed.** Players learn them from tutorials; conflicts are resolved on the less important side.

## Tested on real hardware

Tested on a Snapdragon 480+ phone with 4 GB RAM across many versions: clean boot at **1,304 MB RAM allocated**, no crash, no OS kill, around **30 stable FPS** on the NeoForge base. Device logs were read every version to confirm loading, keybinds and clean world saving. Player-facing instructions follow what actually happens on the device — including discovering that the MJLauncher layout file must physically sit in the launcher's `controlmap` folder for loading to work.

## My role

Directed by me, built with AI assistance (Muse). I defined the problem, the audience and what I wanted to learn; decided the cuts, the memory cost-benefit criterion and the tone of the texts; tested on my own device and sent back whatever did not work — including cutting the entire quest system on the eve of publishing. The AI assembled, configured, wrote and ran boot tests under my direction and review.

Knowing how to direct an AI — define the problem, give the right context, notice when an answer looks pretty but is wrong, keep the final decision — is part of what this project demonstrates.

## Controls

Optional MJLauncher button layout (`wpc.json`) is included in the pack. To use it: copy `wpc.json` from the instance `westpocket` folder into the MJLauncher `controlmap` folder first — loading alone does not work if the file is not there — then go to Settings > Control customization > Edit custom controls > gear > Load and select `wpc.json`. On a different screen size, drag buttons in the editor to adjust. On PC, nothing to install: default keybinds of the important mods are kept as-is.

## License

My curation, configs and layout: MIT. Each mod keeps its own license and belongs to its authors. Mod jars are not redistributed here or in the pack zip; launchers download them from CurseForge.
