# Conquest for Broken Arrow

<p align="center"><img src="docs/banner.jpg" alt="Conquest - a campaign mod for Broken Arrow" width="100%"></p>

<p align="center"><a href="https://github.com/JLFoxCode/BA_Conquest/releases/latest"><img src="docs/download.png" alt="Download here: the newest Stable release" width="100%"></a></p>

<p align="center">
  <a href="https://github.com/JLFoxCode/BA_Conquest/releases?q=prerelease%3Afalse&expanded=true"><img alt="Stable" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FJLFoxCode%2FBA_Conquest%2Fmain%2Fbadges%2Fstable.json"></a>
  <a href="https://github.com/JLFoxCode/BA_Conquest/releases?q=prerelease%3Atrue+Experimental&expanded=true"><img alt="Experimental" src="https://img.shields.io/github/v/release/JLFoxCode/BA_Conquest?include_prereleases&filter=v*&label=experimental&color=d9a53f"></a>
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/JLFoxCode/BA_Conquest/total?color=3fb37f"></a>
  <img alt="Windows" src="https://img.shields.io/badge/platform-Windows-555">
  <img alt="Singleplayer" src="https://img.shields.io/badge/mode-singleplayer%20%2F%20offline-555">
</p>

**Conquest** turns Broken Arrow into a real-time campaign: move armies across a map of Eastern Europe, take and build up cities, recruit and resupply your forces, and fight every clash as a regular Broken Arrow battle against the game's own AI.

Made by J_LFox.

<p align="center"><img src="docs/theatre.jpg" alt="The campaign map" width="100%"></p>

## Features

- **Campaign map** in real time, with pause and three speeds, fog of war and front lines; several theatres from the Baltic States to the Black Sea, up to 12 factions, and your own starting area and battle points.
- **Nodes and buildings**: nodes level up, buildings bring income, supply, defence, recruiting and intel, and add to their node's garrison.
- **Armies** recruited in the game's own army builder. Every unit has one life: losses stay lost, damage is repaired and ammunition refilled with supply. Equipment unlocks with building levels, and veterans may survive being destroyed.
- **Officers** from your Command Center, with random ranks, experience and promotions, leading an army or governing a node.
- **Special forces** sneak into enemy nodes to take out officers or sabotage buildings; an **Intel Center** and **spy drones** show what the enemy is doing.
- **Battles** are real Broken Arrow battles on the game's own maps against the game's own AI, with the armies and garrisons that meet on the campaign map, each node with its own capture points. Or auto-resolve them.
- **Map editor** to build your own campaigns; community maps are shared as one file through the Launcher.
- **13 languages**, following the game's language.
- **DLC aware**: you only get units, specializations and maps of the DLCs you own.

<p align="center"><img src="docs/node.jpg" alt="A node with its buildings and garrison" width="100%"></p>

## Download (Windows)

1. Download [ConquestLauncher.exe](https://github.com/JLFoxCode/BA_Conquest/releases/latest/download/ConquestLauncher.exe).
2. Put it in any folder and run it. Windows may show "Windows protected your PC" because the program is not code-signed: "More info", then "Run anyway".
3. The Launcher finds your game folder (Broken Arrow must be installed through Steam), downloads Conquest and installs it.

### Releases

The release list holds three kinds of releases. Each title starts with its kind:

| Kind | What it is | Where |
|---|---|---|
| **Stable** | The version to play (default). It only gets fixes. | [Stable releases](https://github.com/JLFoxCode/BA_Conquest/releases?q=prerelease%3Afalse&expanded=true) |
| **Experimental** | New features before they come to Stable; may have bugs. Stable and Experimental count their versions apart. | [Experimental releases](https://github.com/JLFoxCode/BA_Conquest/releases?q=prerelease%3Atrue+Experimental&expanded=true) |
| **Assets** | Extra downloads the Launcher fetches when you need them, like the world map for the map editor. | [Assets](https://github.com/JLFoxCode/BA_Conquest/releases?q=Assets&expanded=true) |

You never need to download anything from these lists yourself: the Launcher does it. To switch between Stable and Experimental, open **Versions** in the Launcher.

The Launcher has four pages. **Play** starts the game, shows the installed version, the Broken Arrow version it is made for and what is new, and offers an update when there is one. **Versions** lists every Conquest version per channel and the Launcher's own versions; it also installs from a zip. **Maps** imports, exports and deletes community maps. **Settings** holds the folders, the backups, the channel and repair and remove.

The Launcher checks for new versions when it starts and every 5 minutes. Each release names the Launcher it needs. Every download is checked against the release's `SHA256SUMS.txt`, a download can be cancelled, and your saves are backed up before each update (the newest three update backups are kept).

## Playing

- **Play Conquest** starts Broken Arrow with Conquest. MelonLoader is only placed in the game folder for that session and removed when the game exits.
- **Play without mod** starts the normal game through Steam, with the anti-cheat. Use it for any online play. Until that game has closed again, the Launcher does not start Conquest.

## Manual install (without the Launcher)

### Windows

1. From the newest release, download `Conquest-<version>-payload.zip` and `Play-Conquest.bat`.
2. Create a folder outside the game folder, for example `C:\Conquest`, and extract the **whole** zip into it (`MelonLoader`, `Mods`, `UserLibs`, `UserData`, `version.dll`, ...).
3. Put `Play-Conquest.bat` into the same folder. Open it in a text editor and set the `GAME=` line to your Broken Arrow folder (Steam: right-click Broken Arrow > Manage > Browse local files).
4. Start Steam, then double-click `Play-Conquest.bat`. Keep its window open while you play.

The script copies `version.dll` into the game folder, starts `BrokenArrow.exe` with `--melonloader.basedir="<your Conquest folder>"` and deletes `version.dll` again when the game exits. The first start takes several minutes.

**Important:** never start the normal game through Steam while `version.dll` is in the game folder. If the game crashed or the PC turned off while Conquest was running, delete `version.dll` from the game folder by hand.

- **Saves:** `<your Conquest folder>\UserData\Conquest\saves`
- **Update:** copy the `saves` folder somewhere safe, empty your Conquest folder, extract the new payload zip into it, and put `saves` back.
- **Uninstall:** delete your Conquest folder. Make sure no `version.dll` is left in the game folder.

### Linux (Steam with Proton) — not tested

1. Extract the payload zip into a folder, for example `~/Conquest`.
2. Copy `~/Conquest/version.dll` into the game folder (Steam: Manage > Browse local files).
3. In Steam, Broken Arrow > Properties > Launch options:
   `WINEDLLOVERRIDES="version=n,b" %command% --melonloader.basedir="Z:\home\<your user name>\Conquest"`
   (`Z:` is how Proton sees your Linux file system.)
4. Press Play. If Steam asks which version to start, choose the one without anti-cheat.

To play the normal game again, delete `version.dll` from the game folder and clear the launch options.

### macOS — not supported

Broken Arrow has no macOS version. Through a compatibility layer such as CrossOver, the Windows steps may work (not tested).

## Credits and licences

- [MelonLoader](https://github.com/LavaGang/MelonLoader) by Lava Gang (Apache 2.0), shipped unmodified, with the libraries it bundles.
- Map pictures rendered from [Natural Earth](https://www.naturalearthdata.com) (public domain) and Sentinel-2 cloudless - https://s2maps.eu by EOX IT Services GmbH (Contains modified Copernicus Sentinel data 2016 & 2017), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- .NET libraries by Microsoft (MIT).

Full texts: `THIRD-PARTY-NOTICES.txt` in each release.

## Disclaimer

Conquest is a free, unofficial fan mod. It is not made, endorsed or supported by Steel Balalaika or Slitherine. Broken Arrow and all its content belong to their owners; you need your own copy of the game, and Conquest ships none of its files. Conquest is for singleplayer and offline play only. It is provided as is, without warranty; use it at your own risk.
