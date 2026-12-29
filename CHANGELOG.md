# Changelog

All notable changes to this marketplace and its plugins are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- **`allianceauth-code-quality`** — The polish and review pass for AA app
  code: backwards-compatible lazy imports with `__lazy_modules__` (PEP 810),
  type hints everywhere with `TYPE_CHECKING` imports and quoted annotations,
  the celery-types snippet for typing bound tasks, modern typing syntax, typed
  managers and stub packages for IDE support, memory/performance habits,
  Django optimizations (query count, row volume, writes, indexes, caching),
  and a review checklist.

### Changed

- **`allianceauth-tasks`** (1.1.1) — Task examples are fully type-hinted
  (`self: "Task"` with the celery-types snippet) and cross-reference
  `allianceauth-code-quality`.
- **`allianceauth-tasks`** (1.1.2) — Running long-lived processes as
  management commands, with the ORM in asyncio and recycled connections.
- **`allianceauth-eve-models`** (1.1.1) — Features newer than AA 5.0.0 are marked
  with their first release; `everef` corrected to item type links only.
- **`django-esi`** (1.1.1) — Features newer than django-esi 9.0 are marked with the
  django-esi and AA releases they need, with a table of the django-esi version each
  AA release requires; `bulk_refresh()` behaviour when EVE SSO is down.
- **`allianceauth-packaging`** (1.0.1) — Raising the `allianceauth` and `django-esi`
  lower bounds to match the version markers of the features used.

## [2.0.0] - 2026-12-24

### Added

- **`allianceauth-discordbot`** — Best practice for extending allianceauth-discordbot
  (py-cord) with features, queries, and interactivity, scoped against AA's
  Discord service / discord-multiverse. Covers cog registration via
  `discord_cogs_hook`, slash and context-menu commands, auth-user lookup and
  permission decorators, replies and long output, import-guarded
  `send_message`, views/files and `run_task_function`, the async ORM,
  packaging/site setup, and testing.
- **`allianceauth-packaging`** — The infrastructure around an AA plugin's
  code: choosing the Python/Django support matrix from the targeted
  AllianceAuth release (and confirming it with the user), flit
  `pyproject.toml` and version source, the testauth/runtests/tox
  test harness, pre-commit (with isort)/flake8/editorconfig config, release
  checklist, and CI on GitHub Actions *or* GitLab CI (Redis,
  MySQL/MariaDB, tag-gated build, PyPI publishing).
- **`allianceauth-react`** — Vite + React + TypeScript apps inside AA plugins,
  for pages that need more than Django templates: layout and toolchain,
  manifest build committed into the app's static dir, loading it from a
  Django template, typed openapi-fetch client for the ninja API, Makefile,
  pre-commit/CI checks, and schema-drift and stale-build checks.
- **`allianceauth-framework-helpers`** — AllianceAuth's ready-made helpers
  for apps: `framework.api` user/character lookups and the sentinel user,
  `notify`, `get_redis_client` locks and `ItemCounter`, django-solo
  admin-editable configuration, server-side `DataTablesView`, and
  `StartupCommand`.
- **`allianceauth-smart-filters`** — Writing smart filters for Secure Groups and
  Auth Reports through the `secure_group_filters` hook, based on corptools'
  filter framework. Covers the shared contract (`audit_filter`,
  `process_filter`, `process_field`), copyable base classes, bulk evaluation,
  no-data handling, character scoping, message escaping, admin and catalog
  registration, report-only fields, migrating legacy filters, and testing.

### Changed

- **`django-esi` 1.1.0** — `__init__.py` metadata uses `__title__`/`__url__`
  (matching `allianceauth-packaging`); POST endpoints never return an `etag`,
  whatever the spec says; related-skills links.
- **`allianceauth-eve-models` 1.1.0** — main-character lookups point to the
  `None`-safe `framework.api` helpers; related-skills links.
- **`allianceauth-testing` 1.1.0** — running tests describes a plugin's
  `runtests.py` and defers the harness to `allianceauth-packaging`.
- **`allianceauth-app-dev` 1.1.0** — `DataTablesView` and runtime (django-solo)
  config defer to `allianceauth-framework-helpers`; related-skills links.
- **`allianceauth-tasks` 1.1.0** — when to use `QueueOnce`, a Redis lock, or a
  cache cooldown; related-skills links.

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

[Unreleased]: https://github.com/Solar-Helix-Independent-Transport/aa-skills/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/Solar-Helix-Independent-Transport/aa-skills/releases/tag/v2.0.0
[1.0.0]: https://github.com/Solar-Helix-Independent-Transport/aa-skills/releases/tag/v1.0.0
