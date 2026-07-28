# RuinedCollections

[![Release](https://img.shields.io/github/v/release/Riqqqque/RuinedCollections?label=release)](https://github.com/Riqqqque/RuinedCollections/releases/latest)
[![Download](https://img.shields.io/badge/download-jar-2ea44f)](https://github.com/Riqqqque/RuinedCollections/releases/latest/download/RuinedCollections.jar)
[![Modrinth](https://img.shields.io/modrinth/dt/ruinedcollections?logo=modrinth&label=Modrinth)](https://modrinth.com/plugin/ruinedcollections)
[![Paper/Folia](https://img.shields.io/badge/Paper%2FFolia-1.21%20to%2026.2-2f3136)](https://papermc.io/)
[![Java](https://img.shields.io/badge/Java-21%20bytecode-b07219)](https://adoptium.net/)
[![License](https://img.shields.io/badge/license-free%20use%2C%20no%20resale-blue)](https://github.com/Riqqqque/RuinedCollections/blob/main/LICENSE)

RuinedCollections is a configurable Paper and Folia collections plugin for Minecraft servers that want SkyBlock-style progression without getting trapped in one fixed setup.

## Start Here

| Goal | Page |
| --- | --- |
| Install the plugin | [Installation](Installation) |
| Check supported versions | [Compatibility](Compatibility) |
| Make a collection | [Collections](Collections) |
| Copy working examples | [Collection Examples](Collection-Examples) |
| Learn admin commands | [Commands](Commands) |
| Add rewards | [Rewards](Rewards) |
| Diagnose plugin issues | [Diagnostics](Diagnostics) |
| Customize the menu | [Menus](Menus) |
| Use PlaceholderAPI and leaderboard placeholders | [Placeholders](Placeholders) |
| Move or back up data | [Storage and Migrations](Storage-and-Migrations) |
| Use custom items or blocks | [Custom Items and Blocks](Custom-Items-and-Blocks) |
| Run this on a bigger server | [Performance and Safety](Performance-and-Safety) |
| Fix an issue | [Troubleshooting](Troubleshooting) |
| See what changed | [Release Notes](Release-Notes) |

## Current Release

**1.0.19** focuses on correctness under real server pressure:

- Ordered player and export reads no longer race already-queued writes.
- Import completion cannot deadlock the storage writer.
- Reward failures and disconnect recovery produce clearer diagnostics.
- Player-placed protection follows pistons, falling gravity blocks, explosions, fire, fading, leaf decay, and multi-block placement.
- Storage and custom-item configuration errors fail clearly instead of silently changing behavior.

The exact release jar was started and exercised on Paper `1.21.build.130`, Paper `26.2.build.84-stable`, and Folia `26.2.build.1-beta`.

## What It Can Do

| System | Support |
| --- | --- |
| Collection goals | From tiny starter goals to billion-scale grinds |
| Progress sources | Block break, entity kill, item pickup, craft, fish, manual |
| Rewards | Messages, broadcasts, commands, Vault economy |
| Diagnostics | Rotating file logs, in-game tail command, debug categories |
| Custom items | Material, custom model data, display name, persistent data |
| Custom blocks | Manual progress and external command workflows |
| Storage | SQLite for small servers, MySQL/MariaDB for large servers |
| Admin tools | Validate, reload, create, delete, edit progress, export, import |
| Integrations | PlaceholderAPI leaderboards, Vault, command-based LuckPerms support |

## Fastest Working Setup

```text
/rc create oak_log OAK_LOG &6Oak Log
/rc tier add oak_log IV 1000
/rc reward add-command oak_log IV console give %player% oak_log 64
/rc validate
/rc reload
/collections
```

## Recommended Admin Flow

1. Create or edit collection files.
2. Run `/rc validate`.
3. Test rewards with `/rc set` on an admin account.
4. Export before big changes.
5. Use MySQL for large public servers.
6. Keep custom block progress command-driven unless the custom block plugin exposes reliable item/block metadata.

## Important Links

- [Repository](https://github.com/Riqqqque/RuinedCollections)
- [Latest Release](https://github.com/Riqqqque/RuinedCollections/releases/latest)
- [Modrinth](https://modrinth.com/plugin/ruinedcollections)
- [License](https://github.com/Riqqqque/RuinedCollections/blob/main/LICENSE)
- [Architecture](Architecture)
