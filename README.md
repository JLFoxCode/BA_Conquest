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

## Manual install (without the Launcher)

The Launcher is the easy way on Windows. You can also install Conquest by hand; the Launcher does nothing more than this.

### Windows

1. From the newest release, download `Conquest-<version>-payload.zip` and `Play-Conquest.bat`.
2. Create a folder outside the game folder, for example `C:\Conquest`, and extract the **whole** zip into it (`MelonLoader`, `Mods`, `UserLibs`, `UserData`, `version.dll`, ...).
3. Put `Play-Conquest.bat` into the same folder. Open it in a text editor and set the `GAME=` line to your Broken Arrow folder (Steam: right-click Broken Arrow > Manage > Browse local files).
4. Start Steam, then double-click `Play-Conquest.bat`. Keep its window open while you play.

What the script does: it copies `version.dll` (MelonLoader's loader) into the game folder, starts `BrokenArrow.exe` directly with `--melonloader.basedir="<your Conquest folder>"`, and deletes `version.dll` from the game folder again when the game exits. The first start takes several minutes, and MelonLoader downloads a few components it needs (only then).

**Important:** never start the normal game through Steam while `version.dll` is in the game folder. If the game crashed or the PC turned off while Conquest was running, delete `version.dll` from the game folder by hand.

- **Saves:** `<your Conquest folder>\UserData\Conquest\saves`
- **Update:** copy the `saves` folder somewhere safe, empty your Conquest folder, extract the new payload zip into it, and put `saves` back.
- **Uninstall:** delete your Conquest folder. Make sure no `version.dll` is left in the game folder.

### Linux (Steam with Proton) — not tested

Broken Arrow runs on Linux through Proton, and MelonLoader works there with a DLL override. We have not tested Conquest on Linux yet; reports are welcome.

1. Extract the payload zip into a folder, for example `~/Conquest`.
2. Copy `~/Conquest/version.dll` into the game folder (Steam: Manage > Browse local files).
3. In Steam, Broken Arrow > Properties > Launch options:
   `WINEDLLOVERRIDES="version=n,b" %command% --melonloader.basedir="Z:\home\<your user name>\Conquest"`
   (`Z:` is how Proton sees your Linux file system.)
4. Press Play. If Steam asks which version to start, choose the one without anti-cheat.

To play the normal game again, delete `version.dll` from the game folder and clear the launch options.

### macOS — not supported

Broken Arrow has no macOS version, so Conquest does not run on a Mac directly. If you play the Windows version through a compatibility layer (for example CrossOver), the Windows steps above may work inside it; we have not tested that.

## Playing

- **Play with mod** starts Broken Arrow with Conquest. MelonLoader is only placed in the game folder for that session and removed when the game exits.
- **Play without mod** starts the normal game through Steam, with the anti-cheat. Use it for any online play.
