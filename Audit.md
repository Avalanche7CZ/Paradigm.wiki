# Audit

Paradigm records administrative activity through one shared audit service. Commands and Local Dashboard mutations use the same path, so the log can show who changed a permission, punishment, configuration, storage setting, or other supported administrative state.

## Commands

The `/paradigm audit` branch provides focused queries such as:

```text
/paradigm audit recent
/paradigm audit player <name>
/paradigm audit type <type>
```

Use command suggestions for the exact current branch. Audit access is administrative: records may contain staff names, target identities, actions, and operational context.

## Dashboard

The Audit page provides pagination and filters for actor, action, result, source, target, and date. Details expand on demand instead of rendering every record as a large JSON block.

## Security and privacy

Audit is append-oriented operational history. Normal workflows do not use it as their primary state and should not mutate past records.

Paradigm avoids putting secrets and raw IP addresses into ordinary audit details. Still treat the log as private administration data:

- review screenshots before sharing;
- do not expose audit/database files from a public web root;
- keep dashboard login and CSRF protection enabled;
- use documented read-only SQL views for public reporting.

## Punishment history

Punishments contain their own durable creation, expiry, and revocation lifecycle. Audit records the administrative operations around that lifecycle; it does not replace the punishment ledger. See [[Moderation]] and [[SQL Integration]].
