---
name: allianceauth-eve-models
description: How to work with AllianceAuth's core "who is this, in EVE terms" data model - EveCharacter, EveCorporationInfo, EveAllianceInfo, and EveFactionInfo (allianceauth.eveonline.models), UserProfile.main_character and CharacterOwnership (allianceauth.authentication.models), and the evelinks helpers for building character portrait/corp logo/external-site URLs (dotlan, evewho, zkillboard, everef, eveimageserver). Use this whenever an app needs to know "who is this user", get a user's main character, check a corp/alliance affiliation, verify a character is actually owned by a user (not just referenced), render a character portrait or corp/alliance logo, link out to zkillboard/evewho/dotlan, or the user mentions EveCharacter, main_character, CharacterOwnership, character ownership, owner_hash, corp/alliance affiliation, or character portrait - even if they don't name the models explicitly.
---

Almost every AllianceAuth app displays "who is this person" in some form — a
requester's name on a form, a corp tag next to a killmail, a portrait in a
nav dropdown. That data lives in four small models plus two auth-side models,
and the relationships between them are easy to get wrong: `EveCharacter` rows
are reference data that any app can create for any character in the game
(they are **not** proof anyone in your system owns that character), a user's
`main_character` can legitimately be `None`, and hand-building image or
profile-site URLs instead of using the `evelinks` helpers breaks the moment
CCP changes an endpoint shape. This skill covers the real field names,
relationships, and helper functions so you don't have to rediscover them by
reading `models.py` every time.

Related skills:
- `None`-safe lookups (main character, all owned characters, user behind a
  character, the sentinel user): `allianceauth-framework-helpers`
- creating test users with main characters: `allianceauth-testing`

`(AA X.Y+)` marks the first AllianceAuth release with a feature: raise your
app's `allianceauth>=` pin to the highest one you use. Unmarked features work on
every AA 5 release.

## 1. The model chain: character -> corp -> alliance -> faction

All four live in `allianceauth.eveonline.models`. `EveCharacter` does **not**
use real Django `ForeignKey`s to the other three — it stores raw
`*_id` integers (`corporation_id`, `alliance_id`, `faction_id`) plus cached
name/ticker strings, and exposes `.corporation` / `.alliance` / `.faction` as
**properties** that do a live lookup:

```python
character = EveCharacter.objects.get(character_id=12345)

character.corporation_id      # int, always set (see gotcha below)
character.corporation_name    # cached str, e.g. "Test Corp"
character.corporation         # EveCorporationInfo.objects.get(corporation_id=...)
                               # raises EveCorporationInfo.DoesNotExist if that
                               # corp row was never pulled in from ESI

character.alliance_id         # int or None
character.alliance            # EveAllianceInfo or None (returns None up front
                               # if alliance_id is None; still raises
                               # EveAllianceInfo.DoesNotExist if the row is missing)

character.faction_id          # int or None
character.faction             # EveFactionInfo or None, same pattern as alliance
```

`EveCorporationInfo.alliance` and `EveCorporationInfo.faction` **are** real
`ForeignKey`s (`on_delete=models.SET_NULL`), and `EveAllianceInfo.faction` is
too (both `.faction` relations: AA 5.1+). So going *up* the chain from a corp/alliance row is a normal relation;
going *up* from `EveCharacter` is a manual lookup by ID that can raise
`DoesNotExist`. Prefer the cached `character.corporation_name` /
`character.alliance_name` / `character.faction_name` fields when you just
need a display string and want to avoid an extra query or a `DoesNotExist`
you have to handle.

`EveFactionInfo.corporation` / `.militia_corporation` (AA 5.1+) are soft FKs the same
way, resolved from `corporation_id` / `militia_corporation_id` — the
Corp<->Faction relation is circular so it can't be a real reverse FK either.

Every one of the four models refreshes itself from ESI via an instance
method — `character.update_character()` (affiliation only from AA 5.1.4, 1hr
ESI cache; earlier releases refresh the whole character),
`character.update_character_other()` (AA 5.1.4+; bio/name/etc, 24hr cache),
`corp.update_corporation()`, `alliance.update_alliance()` — plus
`EveFactionInfo.objects.update_factions()` (AA 5.1+) at the manager level. Rows are
first created via `EveCharacterManager.create_character(character_id)` /
`EveCorporationManager.create_corporation(...)` /
`get_or_create_esi(...)` (AA 5.1+) on the corp/alliance/faction managers, which call out
to ESI to populate the row. Don't hand-roll ESI calls to populate these
models yourself — use the existing manager/instance methods, which also keep
the timestamps and the cached name/ticker fields in sync. The timestamp is
`last_updated`, except on `EveCharacter`, which has `last_updated_affiliations`
and `last_updated_other` instead (AA 5.1.4+).

## 2. `UserProfile.main_character` — and why it can be `None`

`allianceauth.authentication.models.UserProfile.main_character` is a
`OneToOneField(EveCharacter, blank=True, null=True, on_delete=models.SET_NULL)`.
It is genuinely nullable in the schema, not just in theory:

- A user who registered but hasn't finished picking a main.
- `CharacterOwnership`'s `pre_delete` signal
  (`allianceauth.authentication.signals.validate_main_character`) clears
  `main_character` back to `None` whenever the `CharacterOwnership` row for
  the current main is deleted (e.g. an admin removes ownership, or the SSO
  owner hash changes and the old ownership record is purged).

For plain lookups, use the `allianceauth.framework.api.user` helpers
(`get_main_character_from_user`, `get_main_character_name_from_user`,
`get_all_characters_from_user`): they accept `None` users and return `None`
instead of raising, so you don't need the guards below (see
`allianceauth-framework-helpers`). The raw attribute is
`request.user.profile.main_character` (the `profile` `related_name` comes from
`UserProfile.user`). Real core-AA code guards it both ways depending on
context:

```python
# allianceauth/timerboard/views.py — public/anonymous-reachable path, guards explicitly
def dashboard_timers(request):
    if request.user.has_perm(TIMER_VIEW_PERMISSION):
        try:
            corp = request.user.profile.main_character.corporation
        except (EveCorporationInfo.DoesNotExist, AttributeError):
            return ""
```

```python
# allianceauth/srp/views.py — inside a hooked-in, auth-required view, used unguarded
srp_fleet_main.fleet_commander = request.user.profile.main_character
```

The `srp` view can skip the `None` check because AllianceAuth's `UrlHook`
wraps every non-excluded view in `main_character_required`
(`allianceauth.authentication.decorators`) automatically, which redirects to
the dashboard with an error message if `main_character` is falsy before the
view body ever runs. If your view is reachable through the normal
`UrlHook`/`auth_hooks.py` path, you can usually assume `main_character` is
set inside it. If you're writing a template tag, model method, admin action,
Celery task, or anything else that runs outside that decorator (dashboards,
management commands, signal handlers), guard it explicitly — `None` is a
real, reachable state there.

## 3. `CharacterOwnership` — actual proof vs. reference data

This is the distinction that trips people up most: **an `EveCharacter` row
existing tells you nothing about who owns it.** Any app can call
`EveCharacter.objects.create_character(some_id)` for any character in EVE to
pull in reference data (e.g. a killmail victim, a contact list entry) — that
row has no relationship to any AllianceAuth user.

`allianceauth.authentication.models.CharacterOwnership` is the model that
proves ownership, established through EVE SSO:

```python
class CharacterOwnership(models.Model):
    character = models.OneToOneField(EveCharacter, on_delete=models.CASCADE,
                                      related_name='character_ownership')
    owner_hash = models.CharField(max_length=28, unique=True)
    user = models.ForeignKey(User, on_delete=models.CASCADE,
                              related_name="character_ownerships")
```

- `character` is `OneToOne` — a given `EveCharacter` can be owned by at most
  one `CharacterOwnership`/user at a time.
- `owner_hash` is ESI's SSO owner hash, which changes if the character is
  sold/transferred — that's how `StateBackend.authenticate()`
  (`allianceauth/authentication/backends.py`) detects a transferred character
  and re-homes ownership rather than trusting the character ID alone.
- Reverse accessors: `user.character_ownerships` (all characters this user
  owns) and `character.character_ownership` (the single ownership row for a
  character, or raises `CharacterOwnership.DoesNotExist` / `ObjectDoesNotExist`
  if it's unowned reference data).

```python
# Does this user actually own this character?
is_owned_by_user = user.character_ownerships.filter(character=some_character).exists()

# All of a user's verified alts:
owned_characters = EveCharacter.objects.filter(character_ownership__user=user)

# Given an arbitrary EveCharacter, who (if anyone) owns it?
from django.core.exceptions import ObjectDoesNotExist
try:
    owner = character.character_ownership.user
except ObjectDoesNotExist:
    owner = None   # this EveCharacter is just reference data, not a real user's alt
```

Never treat "an `EveCharacter` row exists with this ID" as "this belongs to
our user" — check `character_ownership`/`character_ownerships` explicitly.
Ownership rows are normally created for you by
`CharacterOwnershipManager.create_by_token(token)` during SSO login (see
`StateBackend` in `backends.py`), not something you create by hand in app
code.

There's also `OwnershipRecord` (`allianceauth.authentication.models`) — a
non-unique, append-only history of every owner_hash/user/character
combination ever seen, kept even after a `CharacterOwnership` is deleted, so
returning characters can be reattached to their original account. It's
historical bookkeeping, not something app code queries for "is this owned
now" — use `CharacterOwnership` for that.

## 4. `evelinks` — portraits, logos, and external profile links

`allianceauth.eveonline.evelinks` builds URLs for the EVE image server and
third-party sites (dotlan, evewho, zKillboard, everef) so you never
hand-construct these strings. Two layers exist: plain functions for Python
code, and template filters that also accept model instances directly.

**Portraits/logos** — usually easiest as model methods (they exist on
`EveCharacter`, `EveCorporationInfo`, `EveAllianceInfo`, `EveFactionInfo`),
which wrap `eveimageserver` under the hood:

```python
character.portrait_url(128)          # or the shortcuts: .portrait_url_32/_64/_128/_256
character.corporation_logo_url(64)   # logo of this character's corp
character.alliance_logo_url(64)      # '' if the character has no alliance
corp.logo_url(256)
alliance.logo_url(256)

# Raw functions, when you only have an ID (no model instance):
from allianceauth.eveonline.evelinks import eveimageserver
eveimageserver.character_portrait_url(character_id, size=128)
eveimageserver.corporation_logo_url(corporation_id, size=64)
eveimageserver.alliance_logo_url(alliance_id, size=64)
eveimageserver.type_icon_url(type_id, size=32)     # ship/item icon
eveimageserver.type_render_url(type_id, size=512)  # ship/item render
```

`size` must be a power of two between 32 and 1024 (`eveimageserver` raises
`ValueError` otherwise — the template filters below catch that and return
`''` instead).

**External profile links** — `dotlan`, `evewho` and `zkillboard`
modules, each with `character_url`/`corporation_url`/`alliance_url` (dotlan
takes names, the others take IDs; dotlan also has `region_url`/
`solar_system_url`, zkillboard has those too). `everef` (AA 5.1+) covers item
types only, with `type_url(type_id)`:

```python
from allianceauth.eveonline.evelinks import dotlan, evewho, zkillboard

dotlan.corporation_url(corp.corporation_name)   # dotlan keys off names
evewho.character_url(character.character_id)    # evewho/zkillboard key off IDs
zkillboard.character_url(character.character_id)
```

**Template tags** (`{% load evelinks %}`, in `allianceauth.eveonline.templatetags.evelinks`)
are filters that accept either a model instance *or* a raw ID/name — pick
whichever you have on hand in the template, both work:

```django
{% load evelinks %}

<img src="{{ character|character_portrait_url:64 }}">
<img src="{{ character|corporation_logo_url:32 }}">
<img src="{{ character|alliance_logo_url:32 }}">
<img src="{{ some_type_id|type_icon_url:32 }}">

<a href="{{ character|zkillboard_character_url }}">zKillboard</a>
<a href="{{ character|evewho_character_url }}">EveWho</a>
<a href="{{ corp|dotlan_corporation_url }}">Dotlan</a>
<a href="{{ some_type_id|everef_type_url }}">EveRef</a>  {# AA 5.1+ #}
```

Every filter returns `''` (not an error, not `None`) when given `None` or an
invalid ID/size — safe to drop straight into a template without a guard, e.g.
`{{ character|alliance_logo_url }}` renders an empty `src` for a character
in no alliance rather than raising.

## Gotchas worth knowing

- **`EveCharacter` existing is not ownership.** See section 3 — any app can
  create `EveCharacter` rows for characters no local user controls (killmail
  victims, corp members pulled via a director's ESI token, etc). Check
  `character.character_ownership` / `user.character_ownerships` before
  treating a character as "belongs to this user."
- **`main_character` can be `None`.** It's `null=True` in the schema, not
  just theoretically empty — new registrations and ownership-revocation both
  produce it. Inside a normal hooked-in AA view it's usually safe (the
  `main_character_required` decorator applied by `UrlHook` already filtered
  those users out), but anywhere else — dashboards, signal handlers, admin
  code, management commands, template tags — go through
  `get_main_character_from_user()` and handle its `None` return.
- **`EveCharacter.corporation` / `.alliance` / `.faction` are live lookups
  by ID, not cached relations**, and can raise `DoesNotExist` if that corp/
  alliance/faction was never pulled in from ESI (this can genuinely happen —
  nothing guarantees every corp a character has ever been in got created
  locally). Prefer the cached `*_name`/`*_ticker` fields on `EveCharacter`
  itself when you only need a display string.
- **New characters default to Doomheim (`corporation_id=1000001`)** (AA 5.1+), AA's
  placeholder for "biomassed"/deleted characters — `EveCharacter.corporation_id`
  is `blank=False, null=False` with that as the default, and
  `EveCharacter.is_biomassed` checks against it. `update_character()` and
  `update_character_other()` both call `_remove_tokens_of_biomassed_character()`
  when a character is detected biomassed, which deletes that character's ESI
  tokens and notifies the owning user (if any) — don't assume a character's
  tokens are still valid just because the row exists.
- **`alliance_id`/`faction_id` are `None`, not omitted, for characters
  without one** — `alliance_logo_url()`/`faction_logo_url()` on `EveCharacter`
  return `''` (not a broken URL) in that case; replicate that check
  (`if character.alliance_id: ...`) if you're not going through the provided
  helpers.
- **Data goes stale unless something refreshes it.** These models are
  ESI-cache-backed (1hr for affiliations, 24hr for character/faction detail,
  1hr for corp/alliance) but nothing refreshes them automatically just by
  existing — refreshing is driven by AA's periodic tasks (or whatever your
  app's own scheduling does) calling `update_character()` /
  `update_corporation()` / etc. Don't assume `corporation_name` or
  `last_updated*` reflect the current moment.
- **Don't hand-build EVE image server or zkillboard/dotlan/evewho URLs.**
  `eveimageserver` validates size (power of two, 32-1024) and category, and
  the site modules centralize each provider's URL scheme — if CCP or a
  third-party site changes its scheme, fixing it in one place (this package)
  fixes every app that used it instead of every app needing its own patch.
