# SQL Integration

The `paradigm_v_*` SQL views are the supported read-only contract for external reporting and websites. Internal tables and migrations may change between releases.

Timestamps are Unix epoch milliseconds. A null expiry is permanent. Status values are `ACTIVE`, `EXPIRED`, `REVOKED`, and `PENDING`. Punishment types include `BAN`, `IP_BAN`, `MUTE`, `WARN`, and `JAIL`; `GLOBAL` scope is network-wide within `network_id`, while `SERVER` is limited to `server_id`.

## Views

- `paradigm_v_punishments_public` - public lifecycle fields for all punishments.
- `paradigm_v_active_bans` - active UUID-based bans.
- `paradigm_v_active_ip_bans` - active IP bans without raw addresses.
- `paradigm_v_player_punishment_history` - player UUID history ordered by creation time.
- `paradigm_v_active_punishments` - all active public punishments.
- `paradigm_v_punishment_summary` - aggregate counts by type/status/scope/network/server.

Public views expose punishment ID, type, status, scope, network/server identity, player UUID/name where applicable, reason, actor identity, lifecycle timestamps, and revoke data. They do not expose raw IP addresses, lookup hashes, SQL credentials, or internal metadata.

## Example queries

```sql
SELECT punishment_id, punishment_type, status, reason,
       actor_name, created_at_ms, expires_at_ms
FROM paradigm_v_player_punishment_history
WHERE player_uuid = ?
ORDER BY created_at_ms DESC;
```

```sql
SELECT *
FROM paradigm_v_active_bans
ORDER BY created_at_ms DESC;
```

```sql
SELECT *
FROM paradigm_v_punishments_public
ORDER BY created_at_ms DESC
LIMIT 50;
```

Use SQLite or MySQL/MariaDB-compatible SQL supported by the installed release. Create a dedicated read-only database account and grant it `SELECT` only on the documented views. Never give a public website Paradigm's writer credentials or query internal raw-IP columns.
