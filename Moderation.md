# Moderation

Paradigm moderation uses an append-oriented punishment ledger. Bans, IP bans, mutes, warnings, and jail actions remain in history after expiry or revocation.

## Commands

```text
/ban <player> [reason] [--scope network|server]
/tempban <player> <duration> [reason] [--scope network|server]
/ipban <player|literal-ip> [reason] [--scope network|server]
/tempipban <player|literal-ip> <duration> [reason] [--scope network|server]
/unban <player|punishment-id> [reason]
/unipban <literal-ip|punishment-id> [reason]
/mute <player> [reason]
/tempmute <player> <duration> [reason]
/unmute <player|punishment-id> [reason]
/warn <player> [reason]
/jail <player> [reason]
/unjail <player|punishment-id> [reason]
/history <player>
/paradigm punishment info <id>
/paradigm punishment revoke <id> [reason]
/paradigm punishment history <player>
```

Temporary commands create the normal punishment type with `expiresAtMs`; they do not create a separate temporary history type.

## Lifecycle and scope

A record is active after its start time when it has not expired and has no revoke timestamp. `expiresAtMs: null` means permanent. Expired and revoked records remain queryable.

The default ban scope is network-wide (`GLOBAL`) for compatibility. `--scope server` limits a record to the current `serverId`; `--scope network` explicitly selects the network-wide behavior. Jail remains server-scoped.

Unban, unmute, unjail, and un-IP-ban revoke an exact active punishment. If multiple records match, the command refuses an ambiguous bulk action and shows stable punishment IDs.

## Login enforcement

Active UUID and IP punishments are loaded into an in-memory cache. Fabric, Forge, and NeoForge check the cache at the earliest available player connection boundary before normal join initialization. JSON/SQL is not queried synchronously for every login.

Local mutations update the cache before an online player is disconnected. SQL-backed multi-server instances refresh asynchronously according to the moderation cache refresh setting, so remote changes converge without blocking the server thread.

If multiple records match, selection is deterministic: network IP, network UUID, server IP, server UUID; newest record and then stable punishment ID break ties.

## IP handling

Only literal IPv4 and IPv6 addresses are accepted. Ports, IPv6 zone suffixes, and equivalent IPv4-mapped forms are normalized before lookup. Equality matching uses a SHA-256 lookup hash.

Raw addresses are sensitive internal data. They are not shown in ordinary command output, dashboard history, audit messages, or public SQL views.

## Ban screen

`config/paradigm/moderation-settings.json` contains the formatted ban-screen settings. The same formatted component path is used when an online player is punished and when a banned UUID/IP reconnects. Templates support punishment ID/type, player identity, reason, actor, timestamps, expiry/remaining time, scope, server/network identity, and appeal URL where configured.

Current configuration shape:

```json
{
  "banScreenEnabled": true,
  "banScreenLines": [
    "<bold><color:red>You are banned</color></bold>",
    "",
    "<color:gray>Reason</color>",
    "{reason}",
    "",
    "<color:gray>Ban ID</color>",
    "{punishment_id}",
    "",
    "<color:aqua>{appeal_url}</color>"
  ],
  "appealUrl": "https://example.invalid/appeal/{punishment_id}",
  "cacheRefreshSeconds": 30
}
```

Available ban-screen placeholders are:

```text
{punishment_id} {punishment_type}
{player_name} {player_uuid}
{reason} {actor} {actor_uuid}
{created_at} {expires_at} {expiry} {remaining}
{scope} {server_name} {server_id} {network_id}
{appeal_url}
```

Replace the example appeal domain before using it. A null expiry is rendered as the localized permanent label.

Malformed formatting falls back to readable text. Raw IP addresses are never inserted into the screen.

## Dashboard workflow

The Moderation page starts with player selection, then shows active punishments and paginated history. Creation uses a structured type/reason/duration/scope form. Revoke buttons always target the stable punishment ID, not a broad player/type delete.

IP-ban creation from a selected player requires an online address or an explicitly validated literal IP. Ordinary pages show a masked subject and never expose the raw address.

## Vanilla ownership

Paradigm punishments and Minecraft's vanilla ban list are separate. Paradigm commands create/revoke Paradigm records only; they do not silently import, delete, or pardon vanilla bans. Minecraft continues to enforce its own list.
