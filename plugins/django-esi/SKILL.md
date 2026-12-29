---
name: django-esi
description: How to use django-esi to call EVE Online's ESI (Swagger/OpenAPI) API from an AllianceAuth plugin app - setting up an ESIClientProvider, calling and paginating operations, acquiring EVE SSO tokens with required scopes via decorators or the Token model, bulk-querying/refreshing/pruning tokens across every character on file with TokenQueryset, generating real IDE-autocomplete stubs instead of guessing operation names, and handling ESI-specific errors, the global error limit, a stale cached spec, and self-imposed Celery task rate limits. Use this whenever building or modifying an AllianceAuth app that needs EVE Online character/corporation/universe data, or the user mentions ESI, EVE SSO tokens, esi scopes, ESIClientProvider, django-esi, generate_esi_stubs, esi_clear_spec_cache, rate_limited_task, TokenQueryset, or asks how to call the EVE Online API from Django, throttle a Celery task hitting ESI, prune dead/expired tokens, or refresh/act on tokens for every character with a given scope - even if they just say something like "pull this character's assets" or "add a scope for X" without naming the library.
---

django-esi is the standard library AllianceAuth apps use to talk to EVE Online's
ESI API and to acquire EVE SSO OAuth2 tokens on behalf of characters. It already
handles token refresh, response caching (ETags), rate limiting, and pagination —
writing raw `requests` calls against `esi.evetech.net` instead reinvents all of
that badly and is a common source of bugs (error-limit bans, stale caches, silent
scope failures). Reach for it any time an app needs live data from EVE Online.

Related skills:
- the `__init__.py` metadata and pinning `django-esi` in `pyproject.toml`: `allianceauth-packaging`
- Celery tasks, QueueOnce and periodic schedules around ESI calls: `allianceauth-tasks`

`(django-esi X.Y+)` marks the first django-esi release with a feature, followed
by the first AllianceAuth release that guarantees it. Pin either one to at least
that version. Unmarked features work on django-esi 9.0 and later, so on every
AA 5 release.

| AllianceAuth | Requires django-esi |
| --- | --- |
| 5.0.0 | 9.0 |
| 5.1.0 | 9.3 |
| 5.1.2 | 9.4 |
| 5.5.0 | 10.0 |

## 1. Set up a client provider (once per app)

Convention: declare identifying constants in the app's `__init__.py`, then build
one module-level `ESIClientProvider` in a `providers.py`:

```python
# yourapp/__init__.py
__version__ = "1.0.0"
__esi_compatibility_date__ = "2025-11-06"  # see https://esi.evetech.net/meta/compatibility-dates
__title__ = "Your App"
__url__ = "https://github.com/you/aa-yourapp"
```

```python
# yourapp/providers.py
from esi.openapi_clients import ESIClientProvider
from yourapp import (
    __esi_compatibility_date__, __title__, __url__, __version__,
)

esi = ESIClientProvider(
    compatibility_date=__esi_compatibility_date__,
    ua_appname=__title__,
    ua_version=__version__,
    ua_url=__url__,
    operations=[
        "GetCharactersCharacterIdLocation",
        "GetCorporationsCorporationIdAlliancehistory",
        "PostUniverseIds",
    ],
    # or tags=["Assets", "Fleets"] to pull in whole tags instead of listing operations
)
```

Import the provider everywhere else in the app (`from yourapp.providers import esi`)
rather than constructing a second client. Always pass `operations=` or `tags=` —
the full ESI spec is huge, and with `DEBUG=False` an unfiltered client raises an
error instead of silently loading everything.

## 2. Calling an operation

Operations live under `esi.client.<Tag>.<OperationId>`. Both the tag and the
operation name are exactly as ESI's spec names them — PascalCase operation IDs
(`GetCharactersCharacterIdFleet`, `PostUniverseNames`), and tags matching the
spec's grouping (`Character`, `Corporation`, `Fleets`, `Universe`, `Assets`, ...).
Multi-word tags use an underscore in Python (`Freelance_Jobs`) even though the
spec's tag has a space. If you're not sure of the exact name, call it wrong once —
the resulting error lists every valid tag or operation for that client.

Better than trial-and-error: django-esi ships pre-generated type stubs
(`esi/stubs.pyi`) that already give `esi.client.<Tag>.<Operation>(...)` real
autocomplete and typed return values in your IDE, covering the whole ESI spec
regardless of what your provider's `operations=`/`tags=` filter narrows down at
runtime. If you need stubs newer than what your installed django-esi shipped —
CCP added an endpoint, or you're iterating against a local `--spec_file` —
regenerate them with `python manage.py generate_esi_stubs [--compatibility_date
YYYY-MM-DD] [--output path/to/stubs.pyi] [--spec_file path]`. It requires
`DEBUG=True` (it builds an unfiltered client against the entire spec) and with
no `--output` it overwrites the installed package's own `esi/stubs.pyi` — pass
`--output` if you want the generated file somewhere in your own project instead.

Call the operation, then execute it with `.result()` or `.results()`:

```python
data = esi.client.Character.GetCharactersCharacterIdMedals(
    character_id=character_id,
    token=token,          # esi.models.Token instance; omit for public endpoints
).results()
```

Only pass `token=` when the operation's spec actually requires it — passing one
to a public endpoint works fine locally but raises in production (see Gotchas).

- `.result()` — single page/response.
- `.results()` — auto-paginates (page or cursor based) and returns everything concatenated.
- `.results_localized(languages=[...])` — returns a dict keyed by language, for endpoints supporting `accept_language`.
- `force_refresh=True` bypasses the ETag/response cache for one call; `use_cache=False` / `use_etag=False` opt out more surgically (useful for endpoints like fleet membership where a stale cache would be actively wrong).

## 3. Getting a Token

Which path to use depends on whether you're inside a view or a background task.

**In a view** — use `esi.decorators`, which handles the SSO redirect/callback flow:

```python
from esi.decorators import token_required

@token_required(scopes=["esi-fittings.write_fittings.v1"])
def save_fit(request, token, fit_id):
    ...
    esi.client.Fittings.PostCharactersCharacterIdFittings(
        character_id=token.character_id, token=token, body=fit_dict
    ).result()
```

- `token_required` — hands the view a single `Token` (prompts the user to pick one if several match).
- `tokens_required` — hands the view a queryset of every matching `Token`.
- `single_use_token` — always forces a fresh SSO login, ignoring stored tokens.
- `scopes` accepts a space-delimited string or a list of scope strings; pass `new=True` to force a fresh SSO grant instead of reusing a stored token.

**In a task, model method, or management command** — pull a stored token directly:

```python
from esi.models import Token

token = Token.get_token(character_id=character_id, scopes=["esi-fleets.read_fleet.v1"])
if not token:
    ...  # no matching token on file — Token.get_token returns False, not None, on a miss
```

Don't call `token.refresh()` yourself in normal use — `token.valid_access_token()`
and the ESI client both refresh transparently when a stored token has expired.

**Operating on many tokens at once** — `Token.objects` is backed by
`TokenQueryset`, which is the right tool for "run X for every character with
scope Y on file" or "prune dead tokens" instead of hand-rolling a scope-filter
loop:

- `require_scopes(scope_string)` — tokens that have *at least* the given
  scopes (space-delimited string or list).
- `require_scopes_exact(scope_string)` — tokens whose scope set matches
  *exactly*, no extras.
- `get_expired()` — tokens whose access token has passed
  `ESI_TOKEN_VALID_DURATION` (default 1170s).
- `bulk_refresh()` — refreshes every refreshable token in the queryset,
  deleting any that fail to refresh or can't be refreshed at all. If EVE SSO is
  down, it stops early, keeps the remaining tokens for next time and leaves them
  out of the returned queryset (django-esi 10.0+, AA 5.5+).
- `require_valid()` — the composed version: refreshes what's expired, drops
  whatever dies in the process, and returns what's left as still-good tokens.

```python
from esi.models import Token

# every character on file with a given scope, pruned/refreshed first
tokens = Token.objects.all().require_scopes("esi-assets.read_assets.v1").require_valid()
for token in tokens:
    pull_assets.delay(token.character_id)

# maintenance task: refresh (or drop, if the grant was revoked) everything expired
Token.objects.all().get_expired().bulk_refresh()
```

All of these return `TokenQueryset`, so they chain with each other and with
ordinary `QuerySet` methods (`.filter()`, `.exclude()`, ...) in whatever order
reads best.

## 4. Error handling & rate limits

Wrap ESI calls that touch real user data:

```python
from esi.exceptions import (
    HTTPClientError, HTTPServerError, HTTPNotModified, ESIErrorLimitException,
)

try:
    data = esi.client.Fleets.GetFleetsFleetIdMembers(fleet_id=fleet_id, token=token).results()
except HTTPNotModified:
    ...   # 304 - your cached copy is still current, nothing to do
except HTTPClientError as e:
    ...   # 4xx - bad request / missing scope / character not in fleet etc; e.status_code has detail
except HTTPServerError as e:
    ...   # 5xx - ESI itself is unhappy, safe to retry later
except ESIErrorLimitException as e:
    ...   # ESI's global error limit was hit; e.reset is seconds until it clears
```

For Celery tasks, prefer the built-in decorators over hand-rolled retry logic:

- `esi.decorators.rate_limit_retry_task` — catches bucket/error-limit exceptions and retries the Celery task after the reset window.
- `esi.decorators.wait_for_esi_errorlimit_reset()` — blocking poll-and-wait instead of a Celery retry, for synchronous code paths.

Both of those are *reactive* — they respond to ESI telling you that you already
hit a limit. To *proactively* keep a task under a ceiling of your own choosing
before ESI ever complains, use `esi.decorators.rate_limited_task(rate,
keys=None)` (django-esi 9.6+, AA 5.5+) instead — a self-imposed Celery task throttle, unrelated to ESI's
error limit:

```python
from celery import shared_task
from esi.decorators import rate_limit_retry_task, rate_limited_task

@shared_task(bind=True)
@rate_limit_retry_task
@rate_limited_task("100/15m")   # "<count>/<window>", e.g. "10/s", "60/m", "100/15m"
def pull_character_assets(self, character_id, corp_id):
    ...
```

- `rate` is `<count>/<window>` with an `s`/`m`/`h` suffix on the window.
- `keys` scopes the bucket to specific bound-argument names instead of the
  whole task signature — e.g. `rate_limited_task("1/10s", keys=["corp_id"])`
  puts every call sharing a `corp_id` in the same bucket regardless of
  `character_id`, capping "calls per corp" rather than "calls per task".
- The decorated function must be a bound Celery task (`bind=True`, `self` as
  the first argument) — the decorator reads `self.request` and calls
  `task.retry()` when the bucket is exhausted.
- Use it for "our own code shouldn't hammer ESI this hard" — for "ESI told us
  to back off," that's still `rate_limit_retry_task`/`wait_for_esi_errorlimit_reset`.
  Stack both, as above, when a task should throttle itself *and* still
  cooperate if it hits ESI's real limit anyway.

Avoid writing your own sleep-and-retry loop around ESI calls: django-esi already
tracks the global error limit and per-endpoint bucket limits in cache, and a
hand-rolled retry will race with that bookkeeping instead of cooperating with it.

## 5. Required Django settings

```python
ESI_SSO_CLIENT_ID = "..."
ESI_SSO_CLIENT_SECRET = "..."
ESI_SSO_CALLBACK_URL = "https://yourdomain/sso/callback"
```

These three are mandatory for SSO to work (they may be blank only when
`DEBUG=True`). Everything else — token lifetime, connection pool sizes, request
timeouts, whether responses are cached at all — has a sane default in
`esi/app_settings.py`; only override one if you have a concrete reason to.

## Gotchas worth knowing

- If a call raises `AttributeError: Operation 'X' not found`, the operation
  either changed upstream or isn't in your provider's `operations=`/`tags=`
  filter — check https://esi.evetech.net/ui rather than guessing at a new name.
- Another cause of that same error: a stale cached spec document. The fetched
  OpenAPI spec is cached (by URL + compatibility date) until ESI's daily deploy
  window, then held in memory by whatever process built the client until that
  process restarts. If operations go missing or behave oddly right after CCP
  ships a spec change — not just after you bump `compatibility_date` — clear
  the cache with `python manage.py esi_clear_spec_cache` and restart your
  workers/gunicorn so they rebuild the client against the fresh spec.
- `compatibility_date` pins which version of each endpoint's response shape you
  get. Bump it deliberately against
  https://esi.evetech.net/meta/compatibility-dates and re-test the affected
  calls — don't just chase "latest" reflexively.
- Passing a raw access-token string instead of a `Token` object to `token=` is
  deprecated and skips scope validation entirely — always pass the `Token`
  instance.
- Passing `token=` to an operation on a public endpoint (no `security`
  requirement in the spec) raises `ValueError("Token provided on public
  endpoint")` from `_extract_token_param()` — but only when `DEBUG=False`.
  With `DEBUG=True` that check is skipped (django-esi 9.2+, AA 5.1+; "Don't throw in debug for ESI Test
  Purposes") and the token is attached and used normally, so the bug is
  invisible in local dev and only surfaces once you deploy. Check the
  operation's security requirements before assuming a token is needed. If you
  deliberately want a token attached to a call the spec marks public (e.g. an
  endpoint that returns richer data when authenticated), don't pass it as a
  call kwarg — set it on the built operation instead, which skips this check
  entirely because `_extract_token_param()` only inspects the `token=` kwarg,
  not a token already assigned on the operation object:
  `op = esi.client.Tag.OperationId(...); op.token = token; op.result()`.
- ESI never returns an `etag` in its headers for a POST endpoint, regardless
  of what the spec says.
