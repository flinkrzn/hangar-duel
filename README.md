# Hangar Duel

A Windows x64 multiplayer shooter prototype by **DmiTRICH**, built with Unity Netcode for GameObjects and Unity Relay.

**[Download the latest playable release](https://github.com/flinkrzn/hangar-duel/releases/latest)**

## Install with the launcher

[Download HangarDuelLauncherSetup.exe — Windows x64, version 0.2.0](https://github.com/flinkrzn/hangar-duel/releases/download/v0.2.0-server-browser/HangarDuelLauncherSetup.exe).

Run the installer, open Hangar Duel Launcher, and use it to install or update the game. Existing users of launcher 1.0.2 do not need to reinstall it.

## Install the game manually

1. Open the latest release and download **HangarDuel-win-x64.zip** under **Assets**.
2. Extract the entire archive to a separate folder.
3. Run **HangarDuel.exe**. Unity Editor is not required.

If you already use the Hangar Duel launcher, check for updates there. The launcher can install the new release without being reinstalled. Both players must use the same game version; the current 0.2.0 build is incompatible with the old 0.1.x builds.

## Current release

Version **0.2.0 — Server Browser & Alteruna Update** includes:

- A live room browser with search, filters, sorting, pagination, and automatic refresh.
- Public, password-protected, and private rooms. Private rooms are joined by invitation code.
- Host-selected Hangar and Pustoshi maps, offline exploration, and internet duels for two players.
- The Soldier_ru_03 character with Alteruna-based movement, animations, hand IK, and a Compact East pistol.
- First- and third-person perspectives, aiming, reloading, hit regions, death, and respawning.
- The updated menu and HUD, minimap, crosshair, combat awards, flashlight, impacts, and footsteps.

The game interface currently uses Russian labels. This is a development prototype.

## Play with a friend

1. Both players install the same release.
2. The host opens multiplayer (**СЕТЕВАЯ ИГРА**), creates a room (**СОЗДАТЬ КОМНАТУ**), and selects the map and room access settings.
3. The other player finds the public room in the browser, or chooses **ПОДКЛЮЧИТЬСЯ ПО КОДУ** and enters the host's invitation code.
4. Enter the room password if one is required.
5. The host must remain in the game. Leaving ends the hosted session; host migration is not supported.

An internet connection is required for Unity Services and Relay. Offline exploration does not require hosting a multiplayer room. Online duels contain no bots.

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Look |
| Left Shift | Sprint |
| Space | Jump |
| Left mouse button | Fire |
| Right mouse button | Aim |
| R | Reload |
| V | Switch first-/third-person perspective |
| L | Flashlight |
| Escape | Menu |
| Tab | Scoreboard |

Crouch and slide are not enabled in the current character prototype. Display, graphics, and audio settings are available from the menu.

## Combat rules

The pistol has a 19-round magazine, a 0.2-second firing interval, and a 2.35-second reload. Players have 100 HP. Head hits deal 100 damage, torso hits 40, and limb hits 20. Respawning takes three seconds. The server resolves ammunition, hits, damage, death, and respawning.

## Verification

The current Hangar internet flow was tested on December 11, 2026 using two real Multiplayer Play Mode processes connected through Unity Relay. Joining, movement in both directions, firing, ammunition, reloading, server-resolved damage, death, respawning, disconnecting, reconnecting by invitation code, and host shutdown passed.

Both processes ran on one PC. A second physical computer and a different household network have not yet been verified. See the release notes for build-specific checks and limitations.

## Launcher news

The launcher's project news tab reads [news.json](https://github.com/flinkrzn/hangar-duel/blob/main/news.json). News appears after refreshing the news tab or restarting the launcher; a launcher reinstall is not required.

## Credits and distribution

Created by **DmiTRICH**. The original menu ambient score **Night Signal** is available under CC0 1.0. Third-party assets retain their respective licenses.

This public repository distributes compiled game releases and player instructions. The Unity project and raw third-party assets are not included. Anyone with the release link can download the public build.

