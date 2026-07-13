# Troubleshooting

## A Paradigm command runs vanilla or another mod

1. Check the feature-family switch in `main.json`.
2. Check the individual command in `commands.json` or `/paradigm command status <id>`.
3. Check `forceCommandPriorityEnable`.
4. Reload command registration and reconnect/refresh the player's command tree.

Enabled Paradigm commands may own conflicting roots. Disabled commands intentionally release them. Do not solve a conflict by enabling two implementations and assuming registration order will remain stable across modpacks.

## A disabled command still appears

The visible command may belong to vanilla or another mod, which is correct. Verify its suggestions/help and server log rather than assuming every matching root is Paradigm.

## “You do not have permission”

For online players the intended path is:

1. a defined cached LuckPerms result;
2. internal Paradigm permission cache when enabled;
3. platform/vanilla operator fallback where the command defines one.

Internal checks do not query SQL per command. After changing group/user data through an external database, use the supported refresh/reload path instead of expecting an immediate uncached query.

Use:

```text
/paradigm permission check <player> <node>
/paradigm permission explain <player> <node>
```

## Dashboard link does not open

- `127.0.0.1` means the machine running the browser, not a remote hosted Minecraft server.
- Set a suitable bind host and hosting-panel/firewall port.
- Configure `publicBaseUrl` when the bind address is not the URL players should open.
- Use a reverse proxy for HTTPS.
- Never expose the dashboard without login.

See [[Local Dashboard]] for exact examples and security rules.

## Dashboard login is denied

The one-time token stores the Minecraft actor UUID/name. Token exchange must not turn the session into an anonymous user. Confirm the actor has `paradigm.dashboard.manage` through the same permission path used by commands. Tokens expire and are consumed once; run `/paradigm dashboard open` again for a fresh link.

## A JSON file will not load

Look immediately above/below the error in the console for the filename and parser message. Frequent causes:

- missing comma;
- trailing comma;
- unescaped double quote;
- string used where a number/boolean/list is expected;
- malformed custom-command action or condition.

Stop the server, move only the broken file aside, generate current defaults, and merge wanted values back carefully.

## SQL provider falls back

Run the storage status/test workflow. Verify driver download access, file permissions for SQLite, database host/port/name/user, TLS policy, and environment variable used by `passwordEnv`.

`fallbackToJsonOnSqlFailure` can keep the server usable, but active/configured providers will then differ. Fix the provider before assuming new writes went to SQL.

## Formatting tags appear as text

- Check tag/action spelling against [[Message Parser]].
- Close nested tags.
- Remember that placeholders are module-specific.
- Literal or malformed tags may intentionally remain readable text.
- The dashboard preview approximates Minecraft; verify the final component in game.

## A ban disconnect is generic

Check `moderation-settings.json`, `banScreenEnabled`, and the configured lines. Online punishment and login rejection should use the same BanScreenFormatter path. Verify that the active record is a Paradigm punishment and not an independent vanilla ban.

## Before reporting a bug

Include:

- exact Paradigm jar filename/version;
- Minecraft version and loader;
- relevant command with arguments (redact tokens/IPs/passwords);
- relevant log exception;
- whether the same behavior occurs without the conflicting integration mod;
- the smallest relevant config section.

Never publish `storage.json`, dashboard login URLs/tokens, cookies, raw IPs, or database credentials.
