# Paradigm Wiki

Paradigm is a server-side administration and utility mod for Fabric, Forge, and NeoForge. Players do not need to install Paradigm on their clients.

The Wiki describes the current Paradigm code and released configuration formats. Begin with [[Getting Started]] for a new server or [[Local Dashboard]] if Paradigm is already installed.

## Server setup

- [[Getting Started]] - installation, first boot, configuration location, and safe reload workflow.
- [[Configuration]] - which JSON file controls each feature and how changes are applied.
- [[Local Dashboard]] - embedded browser administration, hosting/network setup, login, and security.
- [[Storage]] - JSON, SQLite, MySQL/MariaDB, server identity, fallback, and migrations.
- [[Troubleshooting]] - common command, permission, dashboard, database, and formatting problems.

## Player and server features

- [[Commands and Permissions]] - commands, command toggles, root ownership, permissions, contexts, and expiry.
- [[Homes Warps and Teleports]] - homes, `/back`, spawn, warps, TPA, cooldowns, and warmups.
- [[Chat]] - public formatting, private messages, staff/group chat, join messages, and mentions.
- [[Announcements]] - chat, actionbar, title, and bossbar announcements.
- [[MOTD]] - join MOTD, server-list MOTD, icons, and player-count hover text.
- [[Restart]] - fixed and realtime schedules, warnings, and pre-restart actions.
- [[Tablist]] - optional header/footer, player formatting, sorting, and metadata fallback.
- [[Custom Commands]] - structured JSON commands, arguments, actions, conditions, and reload.
- [[Message Parser]] - colors, formatting tags, gradients, clicks, hovers, emojis, and legacy codes.

## Administration

- [[Moderation]] - bans, IP bans, mutes, warnings, jail, history, scopes, and ban screens.
- [[LuckPerms Migration]] - explicit import/export, dry runs, merge/replace, and context mapping.
- [[SQL Integration]] - supported read-only SQL views for websites and reporting.
- [[Audit]] - dashboard and command audit records.
- [[WebEditor]] - optional external editor sessions and payload security.

## Supported targets

The current source tree builds these target families:

| Loader | Minecraft versions |
|---|---|
| Fabric | 1.19.2, 1.20.1, 1.21.1, 1.21.8, 1.21.11 |
| Forge | 1.18.2, 1.19.2, 1.20.1, 1.21.1, 1.21.11 |
| NeoForge | 1.21.1 |

Always download the jar matching both the Minecraft version and loader shown by the server. The release page is authoritative for artifacts included in a particular release.

## Defaults worth knowing

- Configuration is JSON under `config/paradigm/`.
- SQLite is the default data provider for a new current installation; JSON and MySQL/MariaDB are also supported.
- The Local Dashboard and native Tablist are disabled by default.
- Paradigm's internal permissions are optional.
- A disabled Paradigm command releases its root to vanilla or another mod.
- The Local Dashboard stays on the server. The separate WebEditor uses an external service and applies a strict secret filter.

Paradigm is under active development. Back up `config/paradigm/` before updating or migrating storage.
