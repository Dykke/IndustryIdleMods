# Industry Idle mods

A small mod loader for [Industry Idle](https://store.steampowered.com/app/1574000/Industry_Idle/) (Steam, Windows) and two mods, by zicarius.

Not made by or connected with Fish Pond Studio. No file of the game is in this repository or in the downloads.

Built with the help of AI. Fully tested manually.

## Mods

- **Insight**: a window of factory stats the game does not show. Product flows (made, used, net, time to empty) with a trend line, building stats with value per second, why buildings stopped and what to do about it, Why short (the chain from a short product to its first cause), a search box on every tab, alerts while you play, Build and Research buttons, and a camera that moves to the buildings you click. Read only: it never changes the game.
- **Hello**: a test mod. It shows how many mods loaded when the map opens.

Settings > Mods (at the bottom of the game's settings list) shows every installed mod with a switch to turn it off, its settings, and what it says it does ("Read only, no network").

## Download

Get the zips from the [Releases](../../releases) page:

- `IndustryIdleMods-<release>.zip`: everything (the loader and every mod). Most players want this one.
- `IndustryIdleModLoader-<version>.zip`: the loader alone. Every mod needs it.
- `IndustryIdleInsight-<version>.zip`, `IndustryIdleHello-<version>.zip`: one mod each, used with the loader zip.

Each zip has a `.sha256` file next to it. To check a download, open PowerShell in the download folder and run `Get-FileHash .\IndustryIdleMods-1.0.0.zip`; the hash must match the first word of the `.sha256` file.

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

Insight and Hello only read the game. Still, do not use player trading, chat or leaderboards with a modded game: those have server checks, and the developer has not said mods are welcome there.

## Safety

A mod runs inside the game with the same reach as the game's own code. The loader blocks the worst of it (it lets only plain file names in the game's data folder and web links through), but it is not a sandbox. Install only mods whose code you or someone you trust has read. Every file here is plain, readable JavaScript.

## Source and licence

GPL-3.0, the same licence as the game's published source ([fishpondstudio/IndustryIdle](https://github.com/fishpondstudio/IndustryIdle)). Copyright (C) 2026 zicarius. The source of each release is in the zip itself (plain JavaScript and PowerShell, nothing built or minified).
