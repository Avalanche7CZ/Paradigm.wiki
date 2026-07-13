# Configuration

Paradigm configuration is JSON under `config/paradigm/`. The Local Dashboard edits the same models through validated schema patches; it is not a second configuration store.

## File map

| File/path | Purpose | Typical apply behavior |
|---|---|---|
| `main.json` | module switches, command families, language, permission integration, telemetry | Paradigm/module reload; some startup behavior requires restart |
| `commands.json` | individual built-in command enable/disable state | command reload and command-tree refresh |
| `cooldowns.json` | cooldowns and warmups for home/back/spawn/warp/TPA | reload |
| `chat.json` | public chat, private/staff/group chat, join/leave formats | reload |
| `mentions.json` | mention symbol, messages, notification modes, rate limits | reload |
| `announcements.json` | chat/actionbar/title/bossbar rotations | reload |
| `motd.json` | join MOTD and server-list presentation | reload |
| `restarts.json` | fixed/realtime schedule, warnings, actions | reload/reschedule |
| `moderation-settings.json` | ban screen, appeal URL, SQL cache refresh | reload |
| `tablist.json` | header/footer, player format, sorting, refresh, world overrides | live module reapply |
| `dashboard.json` | bind, public URL, login/session and remote-access policy | dashboard/server restart |
| `storage.json` | provider, identity, SQLite/MySQL and JDBC settings | server restart; migration is separate |
| `commands/*.json` | custom command definitions | custom-command reload |
| `emojis.json` | names used by `<emoji:name>` | reload |

Paradigm also stores operational data below this directory. Do not treat every JSON file as a user-editable config. In particular, session, audit, permission, moderation, storage-state, and discovered-node data should be changed through their service/commands.

## Safe editing workflow

1. Back up the file.
2. Change one logical area at a time.
3. Keep JSON types intact: a boolean is `true`, not `"true"`; a list uses `[]`.
4. Save and use the page/module reload.
5. Read the server console for a validation or parsing error.
6. Confirm behavior in game; compilation or a successful reload alone does not verify the full player workflow.

The dashboard shows unsaved changes, field-level validation, reload-required state, and restart-required state. Its save action does not silently restart the Minecraft server.

## Module switches vs command switches

`main.json` contains broad module/family switches such as `homeCommandsEnable`, `moderationCommandsEnable`, and `commandManagerEnable`. `commands.json` contains per-command state.

A command must pass both applicable layers. When a Paradigm command is disabled, it must not reserve or replace that root. This matters for common roots such as `/home`, `/ban`, `/pardon`, `/msg`, and `/restart`.

`forceCommandPriorityEnable` only affects ownership of enabled commands. It is not a global force-enable switch.

## Formatting values

Chat, MOTD, announcements, restart messages, tablist, and moderation screens reuse Paradigm's parser. See [[Message Parser]]. Keep formatting strings as plain JSON strings; do not insert HTML.

Example:

```json
"value": "<bold><color:aqua>Welcome, {player_name}!</color></bold>"
```

JSON requires escaping a literal double quote as `\"` and a literal backslash as `\\`.

## Storage and secrets

`storage.json` may reference database credentials. Prefer `passwordEnv` to embedding a MySQL password directly. The Local Dashboard masks stored secrets and does not return an existing password to the browser.

Never paste the complete storage configuration into public support channels. The WebEditor upload filter rejects storage/dashboard/private state rather than uploading it externally.

## Resetting a broken generated config

1. Stop the server.
2. Move the broken file out of `config/paradigm/` (keep it as a backup).
3. Start the server to generate current defaults.
4. Reapply only the values you need.

Do not delete the whole Paradigm directory to fix one malformed feature; that can remove player/admin data depending on the configured provider.
