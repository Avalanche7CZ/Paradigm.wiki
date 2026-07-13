# Storage

Paradigm keeps JSON as the portable configuration/data format and supports JSON, SQLite, and MySQL/MariaDB storage providers for shared server state.

## Configuration

```text
config/paradigm/storage.json
```

The important fields are:

```json
{
  "provider": "sqlite",
  "fallbackToJsonOnSqlFailure": true,
  "networkId": "default",
  "serverId": "default",
  "serverName": "Default Server",
  "sqlite": {
    "path": "config/paradigm/data/paradigm.db"
  },
  "sql": {
    "dialect": "mysql",
    "host": "127.0.0.1",
    "port": 3306,
    "database": "paradigm",
    "username": "paradigm",
    "password": "",
    "passwordEnv": "",
    "poolSize": 5,
    "ssl": false
  }
}
```

The current default provider is `sqlite` in the code configuration. Existing installations are merged without dropping unknown/new fields. Runtime JDBC drivers are resolved and verified only when SQL storage is used or tested.

## Providers

- `json` stores compatible data under the Paradigm config directory and requires no database driver.
- `sqlite` stores server-scoped data in the configured SQLite path.
- `mysql` uses the MySQL/MariaDB SQL dialect and connection settings.

`networkId`, `serverId`, and `serverName` identify a server in multi-server storage. A provider switch does not automatically migrate data.

## Dashboard workflow

The **Storage** page shows active/configured provider status, health, migration version, server identity, fallback state, and masked targets. **Storage Configuration** tests candidate settings and saves them as restart-required changes. The existing password is never returned to the browser; leave the replacement field empty to keep it.

Storage migration uses an explicit source, target, dry-run, and conflict policy. Always run a dry-run first and keep a backup. Do not expose SQL credentials in screenshots, logs, tickets, or web pages.

## SQL integration

External websites should use the documented read-only `paradigm_v_*` views rather than internal tables. See [[SQL Integration]] for stable view names and example queries. Grant a website account `SELECT` on those views only.
