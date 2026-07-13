# Paradigm Local Dashboard

The Local Dashboard is Paradigm's embedded administration interface. It runs inside the Minecraft server process and serves the browser UI from the server. It is not the separate WebEditor feature and it does not require a hosted Paradigm account.

This page describes the current dashboard workflow and configuration.

## Requirements

- Paradigm must be installed and the server must start normally.
- The account opening the dashboard needs `paradigm.dashboard.manage` (or the configured platform/OP permission fallback).
- For a remote browser, the dashboard port must be exposed by the hosting panel or firewall.
- The dashboard HTTP server does not provide TLS by itself. Use HTTPS through a reverse proxy when exposing it to the Internet.

## Quick Start

1. Start the Minecraft server.
2. Run:

   ```text
   /paradigm dashboard open
   ```

3. Click **Open Dashboard** in chat.
4. The **Copy Link** button can be used when the browser is on another device or the chat click action is unavailable.

`dashboard open` starts the dashboard when it is stopped, reuses it when it is already running, and creates a fresh one-time login token every time. The token is short-lived and can only be consumed once.

The token is tied to the Minecraft actor who ran the command. After the browser exchanges it for a session, the token is removed from the address bar and browser history. The session uses an HttpOnly cookie and CSRF protection.

Advanced commands are also available:

```text
/paradigm dashboard status
/paradigm dashboard start
/paradigm dashboard stop
/paradigm dashboard reload
/paradigm dashboard token
```

`dashboard token` creates a login link but does not start a stopped dashboard. Prefer `dashboard open` for normal administration.

## Permission

The dashboard command and dashboard API use the permission node:

```text
paradigm.dashboard.manage
```

The console is always allowed. For players, Paradigm uses the same permission path as other administrative commands: LuckPerms metadata when available, Paradigm internal permissions when enabled, and the platform/vanilla permission fallback. An operator with the required fallback level can use the dashboard.

When Paradigm internal permissions are disabled, the dashboard does not require Paradigm groups to exist. The platform/vanilla permission path remains authoritative.

To grant access through Paradigm's internal permission editor, add `paradigm.dashboard.manage` to the appropriate group or user. Do not grant this node to ordinary players; it gives access to configuration and administration workflows.

## Configuration File

The dashboard configuration is stored at:

```text
config/paradigm/dashboard.json
```

The file is created with these defaults:

```json
{
  "enabled": false,
  "host": "127.0.0.1",
  "port": 8765,
  "publicBaseUrl": "",
  "requireLogin": true,
  "loginTokenMinutes": 10,
  "sessionMinutes": 120,
  "allowRemoteAccess": false,
  "allowedOrigins": [],
  "rateLimitPerMinute": 120,
  "staticCacheSeconds": 300
}
```

### Field reference

| Field | Meaning |
|---|---|
| `enabled` | Starts the dashboard automatically during server startup. The default is `false`. `dashboard open` can still start it on demand. |
| `host` | Network interface to bind. `127.0.0.1` is local-only; `0.0.0.0` listens on all IPv4 interfaces. This is a bind address, not the URL players should open. |
| `port` | TCP port used by the embedded HTTP server. It must be available and exposed by the host. |
| `publicBaseUrl` | Optional browser-facing base URL used in generated login links, for example `https://dashboard.example.com`. Leave empty to derive a URL from `host` and `port`. |
| `requireLogin` | Requires a one-time token/session. Keep this `true`. |
| `loginTokenMinutes` | Lifetime of a login token. The minimum is one minute. |
| `sessionMinutes` | Lifetime of an authenticated browser session. The minimum is five minutes. |
| `allowRemoteAccess` | Explicitly permits a non-local bind/use. Enable this when the browser is outside the server machine. |
| `allowedOrigins` | Additional browser origins allowed for API requests, such as `https://dashboard.example.com`. Use origins, not credentials or paths. |
| `rateLimitPerMinute` | Per-client API request limit. |
| `staticCacheSeconds` | Browser cache duration for static dashboard assets. |

After editing the file, run:

```text
/paradigm dashboard reload
```

If the bind address or port changes, existing browser tabs may need to be opened at the new URL. A full Minecraft server restart is the safest option for a bind change.

## Local-Only Setup

The default is intended for an administrator using a browser on the same machine as the server:

```json
{
  "enabled": false,
  "host": "127.0.0.1",
  "port": 8765,
  "requireLogin": true
}
```

Open `http://127.0.0.1:8765` or use `dashboard open`. Do not forward this port to the public Internet when the server is bound to localhost only.

## Hosting Panel / Remote Browser Setup

Most hosted servers run Minecraft in a container or panel, while the administrator opens the dashboard from a personal computer. In that case, `127.0.0.1` points to the Minecraft container, not to your computer, so the generated link will not be reachable remotely.

Use the TCP port allocated by the hosting provider and configure the dashboard to listen on the container interface:

```json
{
  "enabled": true,
  "host": "0.0.0.0",
  "port": 28065,
  "publicBaseUrl": "http://203.0.113.25:28065",
  "requireLogin": true,
  "allowRemoteAccess": true,
  "allowedOrigins": [
    "http://203.0.113.25:28065"
  ]
}
```

Replace all example values:

- `port` must be the port actually allocated and exposed by the hosting panel.
- `publicBaseUrl` must be the URL your browser can actually reach.
- `203.0.113.25` is only an example address; do not copy it as a real server address.
- Open/forward the port in the hosting panel and firewall as required by the provider.

Do not set `host` to your public domain name. Bind to `0.0.0.0` (or a specific local interface), then put the browser-facing domain in `publicBaseUrl`.

### Recommended HTTPS reverse proxy

The embedded server is plain HTTP. For a public deployment, terminate TLS in a reverse proxy and proxy the dashboard to its local port:

```text
Browser https://dashboard.example.com
        |
        v
HTTPS reverse proxy
        |
        v
Paradigm http://127.0.0.1:8765
```

Example Paradigm configuration behind that proxy:

```json
{
  "enabled": true,
  "host": "127.0.0.1",
  "port": 8765,
  "publicBaseUrl": "https://dashboard.example.com",
  "requireLogin": true,
  "allowRemoteAccess": true,
  "allowedOrigins": [
    "https://dashboard.example.com"
  ]
}
```

The proxy must forward normal HTTP requests and the `Host`/forwarded headers it uses. Do not put the Minecraft server database password, dashboard token, or session cookie into proxy logs.

If the provider only offers a raw public port and no TLS proxy, use the public URL only on a trusted network. A raw HTTP dashboard is not appropriate for an open Internet deployment.

## How The URL Is Chosen

When `publicBaseUrl` is non-empty, it is used for status output and login links. Otherwise Paradigm builds a URL from `host` and `port`:

- `127.0.0.1` becomes `http://127.0.0.1:<port>`.
- `localhost` remains a local browser URL.
- `0.0.0.0` and `::` are replaced with `localhost` in the generated browser URL because those wildcard addresses are bind targets, not useful destination addresses.

Therefore a remote hosting setup should set `publicBaseUrl`; changing only `host` to `0.0.0.0` makes the server listen remotely but does not tell Paradigm which public address the administrator should open.

## Dashboard Sections

The current browser navigation contains:

- **Overview**: server identity, Minecraft/loader/version metadata, online count, uptime, storage provider, active modules, warnings, and recent activity.
- **Servers**: local identity and observed multi-server heartbeats.
- **Storage**: active/configured provider status, health, counts, and migration dry-run information.
- **Audit**: searchable administrative activity.
- **General** and **Teleports**: common module and teleport settings.
- **Chat Editor**: chat formats, join/leave messages, mentions, and previews.
- **Announcements**: global, actionbar, title, and bossbar message workflows.
- **Restart**: fixed/realtime scheduling, warnings, and restart presentation.
- **MOTD Editor**: join MOTD and server-list text/icon/player-count settings.
- **Tablist**: optional header, footer, player format, sorting, ping, refresh interval, and per-world overrides.
- **Custom Commands**: structured command create/edit/duplicate/delete/reload workflows.
- **Command Settings**: built-in command enable/disable state.
- **Cooldowns**: command cooldown and warmup values.
- **Dashboard**: dashboard bind, login, session, origin, and rate-limit settings.
- **Permission Editor**: groups, users, assignments, contexts, expiry, effective permissions, and node search.
- **Moderation**: player punishment state, history, creation, and exact revoke actions.
- **Storage Configuration**: provider selection and masked database settings.

The UI edits validated typed configuration fields. It is not an unrestricted file browser. JSON remains the persisted configuration format.

## Saving And Applying Changes

Configuration pages use the schema/patch service and keep the JSON files as the source of truth. The browser shows unsaved changes and validation failures before saving.

Depending on the page, a save is either live-applied or requires a module reload. The dashboard reports the required apply state; it does not silently restart Minecraft. Use the page's reload/apply action or the corresponding Paradigm reload command when shown.

Storage provider changes are intentionally restart-required and do not automatically migrate data. Use the storage page for status/testing and an explicit storage migration workflow for data movement.

The dashboard never returns the configured SQL password to the browser. To replace a password, enter a new one; leave the password field empty to keep the existing value. An environment variable is preferred for hosted servers.

## Storage And Hosting Notes

The Local Dashboard can report JSON, SQLite, or MySQL/MariaDB provider status. The selected provider is configured in `config/paradigm/storage.json`, while dashboard storage pages show the active and configured state.

For MySQL/MariaDB hosting:

- use a dedicated database account;
- grant only the required database permissions;
- prefer the configured password environment variable;
- enable SQL TLS when the provider supports it;
- do not paste `storage.json` into tickets or public logs.

The dashboard's storage migration page provides a dry-run and conflict information. Do not switch providers expecting an automatic migration; provider changes and migrations are separate operations.

## Permissions, Moderation, And Audit

Dashboard mutations use the same shared services as in-game administration:

- permissions use `PermissionAdminService`;
- moderation uses the moderation services and punishment ledger;
- storage uses `StorageService` and its repositories;
- changes are recorded by the shared audit service.

Permission assignments can be global or contextual (`server`, `network`, `world`, or `dimension`) and can have an expiry. Assignment IDs are shown in advanced details and exact removal actions target those IDs. Group parent relationships remain global and permanent.

Moderation history retains expired and revoked punishments. IP information is sensitive and is not shown in ordinary dashboard history or public reporting views.

## Troubleshooting

### The browser cannot connect

Check `/paradigm dashboard status` and verify:

1. the dashboard is running;
2. `host` and `port` match the intended bind;
3. the port is allocated/exposed by the hosting provider;
4. the firewall allows the port;
5. `publicBaseUrl` is a browser-reachable URL.

If the server is hosted remotely and the URL says `localhost`, configure `publicBaseUrl`. A wildcard bind alone cannot produce a usable remote address.

### Login says the token is invalid

Run `dashboard open` again and use the newest link. Tokens expire after `loginTokenMinutes` and are single-use. Do not reuse a link after a successful login or after copying it into a browser that already consumed it.

### Login says permission is denied

Grant `paradigm.dashboard.manage` to the intended administrator or use an operator account with the required fallback level. Check that the player UUID/name in the session is the expected Minecraft actor; dashboard login tokens are intentionally tied to the actor that created them.

### The dashboard starts but the link uses the wrong address

Set `publicBaseUrl` to the exact external browser URL, remove any trailing slash, and reload the dashboard. For a proxy, make sure the proxy route and `allowedOrigins` use the same origin.

### Port already in use

Choose an unused port that the hosting panel exposes, update `port`, then run `dashboard reload` or restart the server. Do not expose a random unallocated container port.

### The UI looks stale after an update

Reload the browser without using a cached page, or wait for `staticCacheSeconds` to expire. The dashboard assets are served by the running Paradigm build.

## Security Checklist

- Keep `requireLogin=true`.
- Prefer localhost plus an HTTPS reverse proxy over direct public HTTP.
- Use a dedicated exposed port and firewall rule.
- Set `allowedOrigins` to the exact browser origin when using a remote domain.
- Do not share one-time dashboard links publicly.
- Rotate/restrict database credentials and prefer an environment variable for SQL passwords.
- Do not paste `dashboard.json`, `storage.json`, session cookies, or login tokens into public issue reports.
- Use the dashboard only for trusted administrators; it controls configuration, permissions, moderation, and storage settings.

## File Locations

| Purpose | Location |
|---|---|
| Dashboard settings | `config/paradigm/dashboard.json` |
| Storage settings | `config/paradigm/storage.json` |
| Other JSON configs | `config/paradigm/*.json` |
| Local dashboard browser assets | `common/src/main/resources/dashboard/` in the source repository |
| Dashboard implementation | `common/src/main/java/eu/avalanche7/paradigm/modules/dashboard/` |

The dashboard is part of the Paradigm server installation. You do not need to download a separate web application.
