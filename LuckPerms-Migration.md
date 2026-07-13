# LuckPerms Migration

Paradigm integrates with the LuckPerms API and provides explicit migrations in both directions. Migration is not automatic and unsupported context data is never silently flattened to global.

## Commands

```text
/paradigm permission migrate luckperms import dry-run
/paradigm permission migrate luckperms import merge
/paradigm permission migrate luckperms import replace confirm
/paradigm permission migrate luckperms export dry-run
/paradigm permission migrate luckperms export merge
/paradigm permission migrate luckperms export replace confirm
```

The dashboard Permission Editor exposes the same workflow with a dry-run report and an explicit confirmation dialog for replace.

## Mapping

When representable, migration includes:

- groups;
- global parent/inheritance relationships;
- weight, prefix, and suffix;
- allowed and denied permission nodes;
- expiry times;
- user group memberships;
- direct user permissions.

Paradigm supports only `server`, `network`, `world`, and `dimension` context keys. Other keys, multiple values that cannot be represented by the Paradigm context model, and conflicting assignments are listed as skipped/conflicting in the report. They are not converted into a global assignment without an explicit representable mapping.

## Modes

- `dry-run` reads and reports without mutation.
- `merge` adds representable data and preserves existing entries.
- `replace confirm` explicitly replaces the selected direction's data after confirmation.

Keep a JSON/SQL backup before a replace operation and review skipped entries before applying the report.
