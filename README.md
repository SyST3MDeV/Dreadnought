# Dreadnought Revival Patch: Singleplayer Offline Fork

Fork of [SyST3MDeV/Dreadnought](https://github.com/SyST3MDeV/Dreadnought).

## What is this?
This is a C++ project that lets you play Dreadnought without a connection to the (now deactivated) official servers. You must already own the game on Steam to use this patch.

This fork focuses on **singleplayer offline play**. It restores the offline hangar and lets you start offline bot matches from the Play menu in Team Deathmatch, Territory and Onslaught, with fixes to bot spawning, respawning, the ship selector and missiles. The upstream client/server features are kept.

The upstream README describes the project as heavily work in progress, and this fork is too.

## Currently supported (this fork)
- Offline hangar
- Play-menu offline bot matches: **Team Deathmatch (TDM)**, **Territory** and **Onslaught**
- Tutorial (upstream)
- Client/server play over IP (upstream)

## Changelog (singleplayer offline fork)

### Offline hangar and Play-menu matches
- The offline hangar loads, and the Play menu starts offline matches against bots.
- Play-menu matches work for **TDM**, **Territory** and **Onslaught** on 10 active maps: Amirani, DansMap, Derelict, Glacier, Gorge, Highlands, Paradise, Skybridge, Space01 and Space02.
- The unfinished maps Space03 and Space04 are removed from the map list.
- The unsupported modes Turbo Team Deathmatch, Team Elimination and Pod Team Deathmatch are disabled.

In order to play Game Modes and Maps, you must press F7 to open the menu and select what you want. After you've checked off what you want, press F7 to hide the menu and press PLAY. ONLY USE THIS MENU FOR GAME MODE AND MAP SELECTION AT THE HANGAR.

### Game Modes
TDM, Territory, and Onslaught are now available to play on most maps. Check the F7 menu for compatibility.

### Ship selection
- Added an ImGui fleet/ship selector overlay.
- Fixed the blank "Choose your ship" card on the Play-menu / orbit screen, which is now filled from your fleet.

### F7 menu
- F7 opens the mod menu, which has a **Play maps / modes** tab for choosing the map and mode.
- Sequential map rotation with wrap-around: after the last ticked map it loops back to the first.
- **Skip To Next Map** button: moves straight to the next ticked map in the same mode.
- Ring respawn fallback, with the respawn ring centred correctly on maps other than Amirani.

### Bots and respawning
- Territory: scoring and bot fixes.
- Onslaught: the full bot ecosystem now spawns and works:
  - small ships (fighters/creeps)
  - Assault Ships, which stay untargetable by design
  - Command Ships, which move and fire, and respawn **120 seconds** after they are destroyed
- Paradise: battle-start fallback, so Onslaught bots spawn even when the normal battle-start detection misses.
- Amirani: an `FX_` volcanic-lightning effects actor was counted as an Onslaught target, which stopped the bots from spawning. It is now ignored.
- A custom invisible ring has been added to each map for respawning. I couldn't get the original game respawn logic to work, so I made my own. Once a bot, or you, die they respawn on a staggered ring around the center of each map.

### Missile tuning
- Nuclear Missile: **3x damage**, **2x blast radius**.
- Starling Missile Salvo: **4x damage**, **3x blast radius**.

### Known issues
- Quitting to desktop usually triggers a crash on shutdown. It comes from the game's own exit code and is harmless.
- Upstream: if you respawn while the death recap is still on screen, the recap can get stuck on screen.

## How to install (singleplayer offline client)
1. Install Dreadnought on Steam.
2. Download `Client-Fixed.zip` from the Releases page of this repository and extract it. It contains a `Client` folder with `DreadnoughtLauncher.exe`, `Dreadnought.dll`, `wer.dll` and `HangarDebug.ini`.
3. In Steam, right-click Dreadnought and choose **Manage > Browse Local Files**.
4. In the root game folder, replace `DreadnoughtLauncher.exe` with the one from the `Client` folder.
5. Go to `DreadGame\DreadGame\Binaries\Win64` and put `Dreadnought.dll`, `wer.dll` and `HangarDebug.ini` from the `Client` folder there (replace existing files; keep a copy of the originals if you want to undo this).
6. Start Dreadnought from Steam and click **OK** on the EasyAntiCheat popup.

## How to use (singleplayer offline)
- Press **F7** to show or hide the mod menu.
- Open the **Play maps / modes** tab in the F7 menu, tick the maps you want, choose TDM, Territory or Onslaught, and launch.
- In a match, use **Skip To Next Map** to go to the next ticked map in the same mode. After the last ticked map it wraps around to the first.
- Pick your ship from the fleet selector / "Choose your ship" card before the match.

## How to install (upstream client / server)
The upstream client and server instructions are unchanged from the original project; see the upstream repository [SyST3MDeV/Dreadnought](https://github.com/SyST3MDeV/Dreadnought).

## Building
- Open `Dreadnought\Dreadnought.sln` in Visual Studio 2022.
- The solution configuration **Release | x64** builds the Client `Dreadnought.dll` together with `DreadnoughtLauncher.exe` and `wer.dll`.
- For the Server build, build `Dreadnought\Dreadnought.vcxproj` with configuration **Server | x64**.

## Credits
- Original project: **SyST3MDeV** ([https://github.com/SyST3MDeV/Dreadnought](https://github.com/SyST3MDeV/Dreadnought)). Upstream credits: gwog :3 (main dev), CorrM (Cheat Gear SDK Generator), nohbdy (DLL shim generation script).
- Singleplayer offline fixes and improvements: **Nathaniel Croce (Guidedfirestorm)** and **Captain**.

## License
This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [`LICENSE.txt`](LICENSE.txt). As a fork, it keeps the same license.
