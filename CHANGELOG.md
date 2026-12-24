# Changelog

All notable changes to this marketplace and its plugins are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.0.0] - 2026-12-24

### Added

- **`allianceauth-discordbot`** — Best practice for extending allianceauth-discordbot
  (py-cord) with features, queries, and interactivity, scoped against AA's
  Discord service / discord-multiverse. Covers cog registration via
  `discord_cogs_hook`, slash and context-menu commands, auth-user lookup and
  permission decorators, replies and long output, import-guarded
  `send_message`, views/files and `run_task_function`, the async ORM,
  packaging/site setup, and testing.
- **`allianceauth-smart-filters`** — Writing smart filters for Secure Groups and
  Auth Reports through the `secure_group_filters` hook, based on corptools'
  filter framework. Covers the shared contract (`audit_filter`,
  `process_filter`, `process_field`), copyable base classes, bulk evaluation,
  no-data handling, character scoping, message escaping, admin and catalog
  registration, report-only fields, migrating legacy filters, and testing.

## [1.0.0] - 2026-08-30

### Added

Initial release of the `aa-skills` marketplace with seven skills:

- **`django-esi`** — Setting up an `ESIClientProvider`, calling and paginating
  operations, acquiring EVE SSO tokens (decorators and the `Token` model),
  bulk token queries/refresh/pruning via `TokenQueryset`, generating IDE
  autocomplete stubs, and ESI-specific error handling, rate limits, and spec
  caching.
- **`django-sde`** — Querying django-eve-sde's EVE Online static data models
  (map/universe, item/type tree, dogma, blueprints, freelance job schemas,
  misc reference data), installation and translation settings, how the
  tables get populated and kept in sync, and generating scoped test fixtures.
- **`allianceauth-app-dev`** — Scaffolding a new AllianceAuth plugin app and
  wiring it into the framework: url/menu/dashboard/app-announcement hooks,
  base template and frontend-bundle conventions, the `app_settings.py` +
  optional cross-app integration convention, defining custom hook types for
  other apps to extend, and signals as a separate extension mechanism.
- **`allianceauth-eve-models`** — `EveCharacter`/`EveCorporationInfo`/
  `EveAllianceInfo`/`EveFactionInfo`, `UserProfile.main_character`,
  `CharacterOwnership` (verified ownership vs. reference data), and the
  `evelinks` portrait/logo/external-link helpers.
- **`allianceauth-permissions`** — Gating apps with Django permissions,
  AA's `State` model, and `Group`s: declaring and checking permissions,
  state priority/membership, and the `groupmanagement` app.
- **`allianceauth-tasks`** — Writing Celery tasks the AllianceAuth way:
  `tasks.py` conventions, logging, periodic task registration (both the
  `CELERYBEAT_SCHEDULE` and self-installing DB-registration options),
  rate-limiting outbound calls with a cache-backed cooldown, and choosing
  `chain()` vs `group()` for fan-out work.
- **`allianceauth-testing`** — Writing AA app tests with `AuthUtils`
  (correctly-wired test users/characters/states/permissions) and
  `NoSocketsTestCase` (blocking accidental real network calls).

Every skill is sourced directly from the corresponding library's own code
and docs, plus patterns cross-validated across real, independently-written
production AllianceAuth plugin apps — not from general training knowledge.

[Unreleased]: https://github.com/Solar-Helix-Independent-Transport/aa-skills/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Solar-Helix-Independent-Transport/aa-skills/releases/tag/v1.0.0
