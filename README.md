# LateJoinMax

A mod that allows you to have up to 20 friends in your lobby, with support for late joining.

## Features

- **Up to 20 players** in a single lobby (default: 20, configurable 1–20).
- **Late joining** — friends can join while you are in the truck, shop, or (experimentally) mid-level.
- **Zone-based control** — choose exactly where late joining is allowed.
- **Host-only installation** — clients can join with a vanilla game, though installing on clients improves reliability of late join.
- **Automatic language detection** — Russian or English, based on system/Steam language.
- **Conflict protection** — automatically disables itself if another late-join or max-players mod is detected.

## Installation

1. Install [BepInEx](https://thunderstore.io/c/repo/p/BepInEx/BepInExPack/) for R.E.P.O.
2. Install **LateJoinMax** via r2modman, Gale, or the Thunderstore Mod Manager.
3. Launch the game. A config file will be created at `BepInEx/config/AristocratLab.LateJoinMax.cfg`.

## Configuration

| Key | Default | Description |
|---|---|---|
| `MaxPlayers` | `20` | Maximum lobby size (1–20). |
| `AllowInLobbyMenu` | `true` | Allow late join in the lobby menu. |
| `AllowInTruck` | `true` | Allow late join in the truck (between levels). |
| `AllowInShop` | `true` | Allow late join in the shop. |
| `AllowInLevel` | `false` | Experimental: allow late join mid-level. |
| `AllowInArena` | `false` | Experimental: allow late join on the arena. |
| `ReopenDelaySeconds` | `2` | Delay before reopening the lobby after level change. |
| `ModuleWatchdogGraceSeconds` | `8` | Grace period before force-completing module sync. |
| `Language` | `Auto` | `Auto`, `Russian`, or `English`. |

## Notes

- **20 players is the practical stability limit** of Photon PUN 2. Higher values may cause lag or desync.
- **In-game voice chat does not work for 20 players** due to Photon Voice limits. Use Discord or another external voice solution.
- **Do not install alongside** other late-join or max-players mods (`LateJoinPlus`, `MorePlayers`, `LateJoinSimple`, etc.) — they will conflict.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
