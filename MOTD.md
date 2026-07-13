# MOTD

MOTD configuration is stored in `config/paradigm/motd.json` and is edited in the dashboard's **MOTD Editor** page or by editing the JSON while the server is stopped/reloading.

## Module settings

The top-level module toggle is `motdEnable` in `main.json`. The MOTD config contains:

```json
{
  "motdLines": [],
  "iconEnabled": true,
  "serverlistMotdEnabled": true,
  "motds": []
}
```

`motdLines` is a list of formatted lines sent after a player joins. Blank strings are preserved. `serverlistMotdEnabled` controls multiplayer server-list presentation; `iconEnabled` controls configured server-list icon behavior.

## Server-list entries

Each item in `motds` has this shape:

```json
{
  "icon": "random",
  "line1": "<gradient:aqua:cyan>Paradigm Server</gradient>",
  "line2": "<color:light_purple>Modded Survival</color>",
  "playerCount": {
    "displayText": null,
    "hoverText": "Players online: {online_players}/{max_players}",
    "maxPlayers": 100,
    "showActualCount": true
  }
}
```

`icon` is an icon name from the Paradigm icon configuration area, without `.png`; `random` is supported by the current server-list implementation. `line1` and `line2` are separate formatted strings. `playerCount.maxPlayers` is an optional displayed maximum and is not a permission or server-capacity change.

## Placeholders

Use the placeholders supported by the current player/server context, including:

```text
{player_name} {player_uuid} {player_level}
{player_health} {max_player_health}
{online_players} {max_players}
{server_name} {server_id} {network_id}
```

The exact values available depend on whether the message is rendered for a player join or a server-list ping.

## Formatting

MOTD text uses the same Paradigm Message Parser as chat and announcements. Examples:

```text
<color:aqua>Welcome</color>
<bold><gradient:#22D3EE:#A78BFA>Paradigm</gradient></bold>
<center><color:yellow>Have fun!</color></center>
&aLegacy green &lbold &rreset
<emoji:star> <click:open_url:https://example.com>Website</click>
```

See [[Message Parser]] for the complete tag behavior. Close nested tags explicitly and preview text in the dashboard before applying it.

## Reload

After manual edits, reload the MOTD configuration through `/paradigm reload motd` when available, or use the dashboard apply action. A restart is safest when changing server-list behavior on an older loader target.
