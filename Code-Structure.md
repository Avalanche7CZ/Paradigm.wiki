# Code Structure

This page is for contributors and pack maintainers who need to locate current implementation boundaries.

```text
common/src/main/java/eu/avalanche7/paradigm/
  configs/       JSON handlers and configs/schema dashboard patches
  core/          CommonRuntime, Services, ParadigmModule lifecycle
  data/          released-compatible data models/stores
  modules/       feature code: commands, dashboard, audit, chat,
                 moderation, permissions, tab, webeditor, etc.
  platform/      common interfaces plus mapped loader implementations
  storage/       providers, repositories, identities, migrations
  utils/         genuinely reusable formatting/language/scheduling helpers
```

High-level logic belongs in `common`. Version-sensitive Minecraft operations belong behind `platform.Interfaces` and are implemented natively in each Fabric, Forge, or NeoForge target. Normal gameplay code must not use reflection to guess mapped method names or dispatch a command internally to emulate a native operation.

`StorageService` owns provider selection and repository access. Commands and the dashboard use the same shared services; dashboard handlers must not duplicate permission, moderation, or storage rules.

Internal permissions are optional. When disabled, normal commands and dashboard authorization use the intended external/platform/vanilla fallback and do not require internal group storage. Disabled commands release their roots to vanilla or another mod through the shared command catalog.

JSON remains the configuration/data compatibility format. SQL is an optional shared provider; public website integrations should use documented `paradigm_v_*` views rather than internal tables.
