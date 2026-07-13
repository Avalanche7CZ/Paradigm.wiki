# Tablist

Paradigm includes an optional native tablist module. It changes the header, footer, player-list display names, and deterministic ordering of normal online players. It is not a fake-slot/layout system.

The module is disabled by default. Its configuration is:

```text
config/paradigm/tablist.json
```

## Configuration

```json
{
  "enabled": false,
  "header": [
    "<gradient:aqua:light_purple><bold>Paradigm</bold></gradient>",
    "<color:gray>{server_name} · {online_players}/{max_players}</color>"
  ],
  "footer": [
    "<color:gray>Server: {server_id} · Network: {network_id}</color>"
  ],
  "playerFormat": "{prefix}<color:white>{player_name}</color>{suffix}",
  "sorting": ["GROUP_WEIGHT_DESC", "PLAYER_NAME_ASC"],
  "showPing": false,
  "refreshInterval": 5,
  "perWorldOverrides": {}
}
```

`header` and `footer` are line lists. `refreshInterval` is in seconds and is clamped to a safe range by the runtime. Changes are saved through the dashboard Tablist page or normal JSON reload flow.

## Placeholders

The player format and header/footer can use values available to the tablist context:

```text
{player_name} {player_uuid}
{prefix} {suffix} {group}
{world} {ping}
{online_players} {max_players}
{server_name} {server_id} {network_id}
```

When `showPing` is enabled, ping is appended if the format does not already contain `{ping}`.

## Metadata provider

When Paradigm internal permissions are enabled, prefix, suffix, primary group, and group weight come from Paradigm's permission metadata.

When internal permissions are disabled, the module tries LuckPerms metadata. If no provider or user metadata is available, it uses an empty prefix/suffix, zero group weight, and the configured player format.

The tablist module does not directly manage permission groups and does not require the internal permission repository to be enabled.

## Sorting

Rules are evaluated in order. Supported values are:

```text
GROUP_WEIGHT_DESC
GROUP_WEIGHT_ASC
PLAYER_NAME_ASC
PLAYER_NAME_DESC
PING_ASC
PING_DESC
```

The default is group weight descending, then player name ascending. Name and UUID are deterministic final tie-breakers, so join order does not decide the result.

## Updates

The module refreshes on join/leave, configuration reload, and a configurable interval for dynamic values such as ping and online count. It does not rebuild the full tablist every tick. Disabling the module resets the player-list state as far as the platform API allows.

## Dashboard

The dashboard **Tablist** page provides header/footer/player-format editors, formatting toolbar and preview, placeholder insertion, sorting reorder controls, ping/refresh settings, and per-world overrides. The preview uses the same safe formatting renderer as chat and MOTD.
