# BA_Conquest

Made by J_LFox.

Builds of **Conquest**, a campaign mod for Broken Arrow. Offline / singleplayer only. The source code is not public; this repository only hosts the builds.

## Download

1. Open [Releases](../../releases) and download `ConquestLauncher.exe` from the newest release.
2. Put it in any folder and run it. Windows may show "Windows protected your PC" because the program is not code-signed: "More info", then "Run anyway".
3. The Launcher finds your game folder (Broken Arrow must be installed through Steam), downloads Conquest and installs it. Your game folder is not changed.

## Channels

- **Stable**: tested builds. The Launcher uses this channel by default.
- **Experimental**: daily builds, marked as pre-releases here. Less tested; choose this channel in the Launcher if you want the newest features.

The Launcher checks for new versions when it starts, can install any older version from its "Versions..." list, and updates itself when a newer Launcher is out. Every download is checked against the release's `SHA256SUMS.txt`, and your saves are backed up before each update.

## Playing

- **Play with mod** starts Broken Arrow with Conquest. MelonLoader is only placed in the game folder for that session and removed when the game exits.
- **Play without mod** starts the normal game through Steam, with the anti-cheat. Use it for any online play.
