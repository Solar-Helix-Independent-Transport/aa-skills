# aa-skills

A Claude Code plugin marketplace of skills for developing on the [AllianceAuth](https://gitlab.com/allianceauth/allianceauth)
ecosystem: the core AllianceAuth framework, [django-esi](https://gitlab.com/allianceauth/django-esi) (EVE Online ESI
API client), and [django-eve-sde](https://gitlab.com/allianceauth/django-eve-sde) (Django models generated from EVE
Online's Static Data Export).

Each skill teaches Claude the conventions, gotchas, and real APIs of one part of the ecosystem, sourced directly
from the libraries' own code and docs rather than general training knowledge — so Claude reaches for the right
helper (an `ESIClientProvider`, a `UrlHook`, `@shared_task`, a `Meta.permissions` entry) instead of reinventing it badly.

## Install

```
/plugin marketplace add <this-repo-url-or-owner/repo>
/plugin install django-esi@aa-skills
/plugin install django-sde@aa-skills
/plugin install allianceauth-app-dev@aa-skills
/plugin install allianceauth-eve-models@aa-skills
/plugin install allianceauth-permissions@aa-skills
/plugin install allianceauth-tasks@aa-skills
/plugin install allianceauth-testing@aa-skills
```

### Manual install from a local git clone

If you'd rather not point `/plugin marketplace add` at a hosted URL — no
network access to the remote, a private fork, or you just want to track a
local checkout — clone the repo and add it by path instead. `/plugin
marketplace add` accepts a local directory (containing `.claude-plugin/marketplace.json`)
exactly the same way it accepts a git URL or `owner/repo` shorthand:

```
git clone <this-repo-url> aa-skills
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

Each plugin is a single `SKILL.md` — no bundled scripts or assets, just a focused reference document.
