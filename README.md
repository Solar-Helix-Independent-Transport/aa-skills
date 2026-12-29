# aa-skills

A Claude Code plugin marketplace of skills for developing on the [AllianceAuth](https://gitlab.com/allianceauth/allianceauth)
ecosystem: the core AllianceAuth framework, [django-esi](https://gitlab.com/allianceauth/django-esi) (EVE Online ESI
API client), and [django-eve-sde](https://github.com/Solar-Helix-Independent-Transport/django-eveonline-sde) (Django models generated from EVE
Online's Static Data Export).

Each skill teaches Claude the conventions, gotchas, and real APIs of one part of the ecosystem, sourced directly
from the libraries' own code and docs rather than general training knowledge — so Claude reaches for the right
helper (an `ESIClientProvider`, a `UrlHook`, `@shared_task`, a `Meta.permissions` entry) instead of reinventing it badly.

## Install

Claude Code doesn't have a single command that installs every plugin from a
marketplace at once — `/plugin install` only takes one `<plugin>@<marketplace>`
at a time, and there's no `settings.json` option that auto-installs a
marketplace's plugins either. To get every skill, add the marketplace
once, then run each install line below (paste them one at a time — they're
listed together here just so you have the full set to copy from):

```
/plugin marketplace add Solar-Helix-Independent-Transport/aa-skills
/plugin install django-esi@aa-skills
/plugin install django-sde@aa-skills
/plugin install allianceauth-app-dev@aa-skills
/plugin install allianceauth-eve-models@aa-skills
/plugin install allianceauth-permissions@aa-skills
/plugin install allianceauth-tasks@aa-skills
/plugin install allianceauth-testing@aa-skills
/plugin install allianceauth-discordbot@aa-skills
/plugin install allianceauth-packaging@aa-skills
/plugin install allianceauth-react@aa-skills
/plugin install allianceauth-framework-helpers@aa-skills
/plugin install allianceauth-smart-filters@aa-skills
/plugin install allianceauth-code-quality@aa-skills
```

If you'd rather not run one command per plugin, run `/plugin marketplace add
Solar-Helix-Independent-Transport/aa-skills` and then just `/plugin` — that opens an
interactive picker with a **Discover** tab listing every plugin in every
added marketplace, where you can select and install each one from a menu
instead of typing each command by hand. It's still one install per plugin
under the hood, just without you having to type or paste each line.

Only want a subset? Skip the lines (or menu entries) for plugins you don't
need — see the [Contents](#contents) table below for what each one covers.

### Manual install from a local git clone

If you'd rather not point `/plugin marketplace add` at a hosted URL — no
network access to the remote, a private fork, or you just want to track a
local checkout — clone the repo and add it by path instead. `/plugin
marketplace add` accepts a local directory (containing `.claude-plugin/marketplace.json`)
exactly the same way it accepts a git URL or `owner/repo` shorthand:

```
git clone git@github.com:Solar-Helix-Independent-Transport/aa-skills.git
/plugin marketplace add ./aa-skills
/plugin install django-esi@aa-skills
# ...and any other plugins from the list above
```

To pick up new commits later, `git pull` inside the clone, then re-run
`/plugin marketplace add ./aa-skills` (or use `/plugin marketplace update
aa-skills` if your Claude Code version supports it) to refresh the installed
plugins from the updated local files.

## Contents

| Plugin | Covers |
| --- | --- |
| [`django-esi`](plugins/django-esi/SKILL.md) | Calling EVE Online's ESI API, acquiring EVE SSO tokens, bulk token queries, and IDE stub generation. |
| [`django-sde`](plugins/django-sde/SKILL.md) | Querying EVE Online static data (systems, types, blueprints, dogma, ...) via django-eve-sde's Django models, plus generating test fixtures. |
| [`allianceauth-app-dev`](plugins/allianceauth-app-dev/SKILL.md) | Scaffolding a new AllianceAuth plugin app and wiring it in via url/menu/dashboard/announcement hooks and base template conventions. |
| [`allianceauth-eve-models`](plugins/allianceauth-eve-models/SKILL.md) | EveCharacter/EveCorporationInfo/EveAllianceInfo, main character, character ownership, and the evelinks URL helpers. |
| [`allianceauth-permissions`](plugins/allianceauth-permissions/SKILL.md) | Gating AllianceAuth app access and features with Django permissions, states, and groups. |
| [`allianceauth-tasks`](plugins/allianceauth-tasks/SKILL.md) | Writing Celery background and periodic tasks the AllianceAuth way. |
| [`allianceauth-testing`](plugins/allianceauth-testing/SKILL.md) | Writing AllianceAuth app tests with `AuthUtils` and `NoSocketsTestCase`. |
| [`allianceauth-discordbot`](plugins/allianceauth-discordbot/SKILL.md) | Extending allianceauth-discordbot: cogs via `discord_cogs_hook`, slash commands, auth/permission checks, and sending Discord messages from tasks. |
| [`allianceauth-packaging`](plugins/allianceauth-packaging/SKILL.md) | The infrastructure around an AA plugin's code: flit `pyproject.toml`, testauth/tox test harness, pre-commit/lint config, releases, and CI/PyPI publishing on GitHub Actions or GitLab CI. |
| [`allianceauth-react`](plugins/allianceauth-react/SKILL.md) | React + TypeScript apps inside AA plugins for rich client-side pages (Django templates stay the default): committed Vite builds, manifest loading, typed ninja API client, lint/test, CI checks. |
| [`allianceauth-framework-helpers`](plugins/allianceauth-framework-helpers/SKILL.md) | AA's ready-made helpers: `framework.api` user/character lookups, `notify`, `get_redis_client`/`ItemCounter`, django-solo configuration, `DataTablesView`, and `StartupCommand`. |
| [`allianceauth-smart-filters`](plugins/allianceauth-smart-filters/SKILL.md) | Writing smart filters that work in both Secure Groups and Auth Reports: bulk checks, no-data handling, character scoping, registration, and testing. |
| [`allianceauth-code-quality`](plugins/allianceauth-code-quality/SKILL.md) | The polish/review pass: backwards-compatible lazy imports (`__lazy_modules__`), type hints everywhere including Celery tasks, IDE support, memory/performance habits, and Django ORM optimizations. |

Features that arrived after AllianceAuth 5.0.0 are marked with their first release, e.g. `(AA 5.1.4+)`, so agents can
pin `allianceauth` correctly. Unmarked features work on every AA 5 release. Features newer than
django-esi 9.0 are marked with both versions, e.g. `(django-esi 9.6+, AA 5.5+)`, where the AA version is the first to
require that django-esi. Add the marker when documenting a newer feature.

Each plugin is a single `SKILL.md` — no bundled scripts or assets, just a focused reference document.
