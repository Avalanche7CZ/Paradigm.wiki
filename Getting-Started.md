# Getting Started

Paradigm runs on the Minecraft server. It supports dedicated Fabric, Forge, and NeoForge servers; clients do not need the mod.

## 1. Select the correct jar

Match all three values:

1. Minecraft version, for example `1.20.1`.
2. Loader family: Fabric, Forge, or NeoForge.
3. Paradigm version.

Put the jar in the server's `mods/` directory. Install the loader dependencies required by the selected Paradigm artifact, then start the server normally.

Do not use a Forge jar on NeoForge or a jar for a nearby Minecraft version. A successful Java launch does not make mismatched mapped game code compatible.

## 2. First startup

On first startup Paradigm creates its files below:

```text
config/paradigm/
```

The important starting points are:

```text
main.json                 module and command-family switches
commands.json             individual built-in command toggles
cooldowns.json            cooldown and teleport warmup values
chat.json                 chat and join/leave formats
announcements.json        scheduled messages
motd.json                 join and server-list MOTD
restarts.json             restart scheduler
moderation-settings.json  ban screen and moderation cache refresh
tablist.json              native tablist (disabled by default)
storage.json              JSON/SQLite/MySQL data provider
dashboard.json            Local Dashboard (disabled by default)
```

Custom commands are individual JSON files in `config/paradigm/commands/`.

## 3. Confirm the server loaded Paradigm

Run from the console or as an operator:

```text
/paradigm help
```

If a command conflicts with vanilla or another mod, check [[Commands and Permissions]]. Enabled Paradigm commands may own conflicting roots; disabled commands deliberately release them.

## 4. Choose how to configure it

### Local Dashboard

For normal administration, enable the dashboard and use:

```text
/paradigm dashboard open
```

This creates a short-lived one-time login link. Hosting panels and remote servers usually need a non-loopback bind address plus a firewall/proxy rule. Follow [[Local Dashboard]] before exposing a port.

### JSON files

Stop the server for large manual edits. JSON must remain syntactically valid: quoted keys/strings, commas between entries, and matching braces/brackets.

After a small edit, use the relevant reload action when available. Some settings are live, some reload a module, and dashboard/storage listener changes require a server restart. [[Configuration]] lists the boundaries.

## 5. Permissions

Paradigm works with operators and external providers. Its internal groups are optional:

```json
"internalPermissionsEnable": true
```

When enabled, internal permission checks are cached and support contexts and expiry. When disabled, Paradigm does not make internal groups a hidden dependency; defined LuckPerms results and the platform/vanilla operator fallback continue to work.

Do not edit internal permission data while the server is running. Use `/paradigm perms`, permission commands, or the dashboard Permission Editor.

## 6. Backups

Before a Paradigm update or storage migration, back up:

- `config/paradigm/`;
- the configured SQLite database, if used;
- the MySQL/MariaDB database, if used.

Provider switching does not automatically migrate live data. Run a migration dry-run first.

## Next steps

- [[Configuration]] for a map of settings.
- [[Local Dashboard]] for browser setup.
- [[Commands and Permissions]] for command access.
- [[Homes Warps and Teleports]] for player utility setup.
- [[Moderation]] for bans and history.
