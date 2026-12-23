# Industry Idle mods

A small mod loader for [Industry Idle](https://store.steampowered.com/app/1574000/Industry_Idle/) (Steam, Windows) and three mods, by zicarius.

Not made by or connected with Fish Pond Studio. No file of the game is in this repository or in the downloads.

Built with the help of AI. Fully tested manually.

## Mods

- **Insight**: a window of factory stats the game does not show. Product flows (made, used, net, time to empty) with a trend line, building stats with value per second, why buildings stopped and what to do about it, Why short (the chain from a short product to its first cause), a search box on every tab, alerts while you play, Build and Research buttons, and a camera that moves to the buildings you click. Read only: it never changes the game.
- **Blueprint Generator**: pick a product and a rate, click a tile, and see the buildings that make it and its inputs laid out around it on the best tiles, with each tile's bonus on the map (tile modifier, same-type neighbours, Industry Zone), the mines to build, Resource Booster tiles, power plants, what the plan makes per second and the cost; buildings may use deposit tiles the chain does not mine when you switch it on. Place puts them all down as free blueprints with the game's Blueprint policy, Start construction pays for them as the game's own Start does, and Undo takes the last placing back, asking before it sells what you already built.
- **Hello**: a test mod. It shows how many mods loaded when the map opens.

Settings > Mods (at the bottom of the game's settings list) shows every installed mod with a switch to turn it off, its settings, and what it says it does ("Read only, no network" or "Changes the game, no network").

## Download

Get the zips from the [Releases](../../releases) page:

- `IndustryIdleMods-<release>.zip`: everything (the loader and every mod). Most players want this one.
- `IndustryIdleModLoader-<version>.zip`: the loader alone. Every mod needs it.
- `IndustryIdleInsight-<version>.zip`, `IndustryIdleBlueprintGenerator-<version>.zip`, `IndustryIdleHello-<version>.zip`: one mod each, used with the loader zip.

Each zip has a `.sha256` file next to it. To check a download, open PowerShell in the download folder and run `Get-FileHash .\IndustryIdleMods-1.1.0.zip`; the hash must match the first word of the `.sha256` file.

## Install

Nothing else is needed: the installer uses Windows PowerShell, which every Windows 10 and 11 PC has.

1. Close Industry Idle.
2. Extract the zip (or the loader zip and the mod zips, all into the same place). You get a folder `IndustryIdleMods`.
3. Double-click `install.cmd` in it. It finds the game through Steam and prints the mods it installed.
4. Start the game from Steam and open Settings > Mods.

If the game is not found, run `install.cmd -Game "D:\path\to\IndustryIdle"` from a command prompt in that folder.

To remove everything, close the game and double-click `uninstall.cmd`, or use Steam's "Verify integrity of game files". After a game update the game runs without mods until you run `install.cmd` again.

`README.txt` in the zip says exactly what the installer changes and where each mod keeps its settings.

## Online play

Insight and Hello only read the game. Blueprint Generator places blueprints, as you could by hand, and sends nothing anywhere. The developer does not mind mods in your own game but asked that a modded game stays out of the online part, so since loader 0.7.0 player trades and leaderboards are off while the loader is installed: new trades are refused (the game gives back what it took) and the game reports itself out of the leaderboards. Nothing is saved, so uninstalling puts it back; a trade made before can still be claimed or cancelled.

## Safety

A mod runs inside the game with the same reach as the game's own code. The loader blocks the worst of it (it lets only plain file names in the game's data folder and web links through), but it is not a sandbox. Install only mods whose code you or someone you trust has read. Every file here is plain, readable JavaScript.

## Source and licence

GPL-3.0, the same licence as the game's published source ([fishpondstudio/IndustryIdle](https://github.com/fishpondstudio/IndustryIdle)). Copyright (C) 2026 zicarius. The source of each release is in the zip itself (plain JavaScript and PowerShell, nothing built or minified).
