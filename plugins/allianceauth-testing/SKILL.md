---
name: allianceauth-testing
description: How to write tests for an AllianceAuth app using AA's own test-support tooling - allianceauth.tests.auth_utils.AuthUtils (a factory for creating correctly-wired test users, characters, states, and permissions) and allianceauth.utils.testing.NoSocketsTestCase (a TestCase subclass that blocks real network calls during a test run). Covers creating a user, giving them a main character, assigning a State, granting a Permission, and testing a permission-gated view - the standard shape of nearly every AA app test. Use this whenever writing or reviewing a test for an AllianceAuth app, or the user mentions "write a test", "test case", "unit test", "TestCase", "pytest", "AuthUtils", "NoSocketsTestCase", "factory", "test fixture", "mock ESI", "test a permission", or asks how to set up a test user/character/permission in AllianceAuth - even if they don't name AuthUtils or NoSocketsTestCase explicitly.
---

AllianceAuth's access model is signal-driven: creating a `User`, giving them a
main `EveCharacter`, or editing a `State`'s membership fields all trigger
signal handlers that recompute state assignment, sync group/service access,
and bust permission caches. Hand-rolling `User.objects.create()` +
`EveCharacter.objects.create()` + `user.user_permissions.add(...)` directly in
a test skips or half-runs that cascade, so it's easy to build a fixture that
*looks* like an authorized member but isn't wired the way a real registered
user is - a test that passes for the wrong reason. `AuthUtils` exists to build
these fixtures correctly and cheaply (without needing real ESI data), and
`NoSocketsTestCase` exists to catch the other common failure mode: a test that
accidentally performs a real network call instead of hitting a mock.

Related skills:
- the test harness (`runtests.py`, `testauth/`, tox, CI): `allianceauth-packaging`
- the models `AuthUtils` builds: `allianceauth-eve-models`, `allianceauth-permissions`

## 1. `NoSocketsTestCase` - blocking real network calls

`allianceauth.utils.testing.NoSocketsTestCase` (`allianceauth/utils/testing.py`)
is a drop-in subclass of `django.test.TestCase` that patches `socket.socket` to
raise for the whole test class:

```python
class NoSocketsTestCase(TestCase):
    @classmethod
    def setUpClass(cls):
        cls.socket_original = socket.socket
        socket.socket = cls.guard
        return super().setUpClass()

    @classmethod
    def tearDownClass(cls):
        socket.socket = cls.socket_original
        return super().tearDownClass()

    @staticmethod
    def guard(*args, **kwargs):
        raise SocketAccessError("Attempted to access network")
```

Any code path that opens a real socket - `requests`, `urllib`, an
unmocked ESI client call - raises `SocketAccessError` immediately instead of
actually hitting the network. That turns "test hangs for 30s then fails on a
timeout, maybe, depending on CI network access" into an instant, obvious
failure at the exact call site. Use it in place of `TestCase` for any app that
touches ESI, webhooks, or any other outbound HTTP:

```python
from allianceauth.utils.testing import NoSocketsTestCase

class TestMyStuff(NoSocketsTestCase):
    def test_should_do_what_i_need(self):
        ...
```

It guards the socket layer, not the request layer - it doesn't supply mock
responses itself. `requests_mock`/`unittest.mock` intercept *before* a
request reaches a real socket, so a properly mocked call still works fine
under `NoSocketsTestCase`; only an unmocked one trips the guard. That's the
point: it's a tripwire for "you forgot to mock this," not a mocking library.
Real AA usage combines the two (`allianceauth/analytics/tests/test_tasks.py`):

```python
import requests_mock
from allianceauth.utils.testing import NoSocketsTestCase

@requests_mock.Mocker()
class TestAnalyticsTasks(NoSocketsTestCase):
    def test_analytics_event(self, requests_mocker):
        requests_mocker.register_uri('POST', GOOGLE_ANALYTICS_DEBUG_URL)
        analytics_event(...)  # would raise SocketAccessError if left unmocked
```

## 2. `AuthUtils` - building correctly-wired test users

`allianceauth.tests.auth_utils.AuthUtils` (`allianceauth/tests/auth_utils.py`)
is a set of `classmethod`/`staticmethod` factories, not a test base class -
call them directly from `setUp()`. Every user created through
`User.objects.create()` (even the plain kind) always gets a `UserProfile` via
AA's own `create_required_models` signal (`allianceauth/authentication/signals.py`),
which `AuthUtils` never disconnects - so `user.profile` is always safe to
touch straight after `create_user()`.

### Creating a user

```python
AuthUtils.create_user(username, disconnect_signals=False)  # -> User
```

By default this leaves AA's state/permission signals connected, so it runs
through the same signal cascade a real registration would (the user lands in
the `Guest` state, same as production). Pass `disconnect_signals=True` when
you're about to explicitly set state/permissions yourself right after and
don't want the (irrelevant, and slower) recalculation cascade to run in
between.

The most common fixture - a normal logged-in member - is a single call:

```python
AuthUtils.create_member(username)  # -> User
```

`create_member` creates the user (signals disconnected), gets-or-creates a
`State` named `'Member'` at priority 100 (`get_member_state()`), assigns it to
the user (`assign_state`, signals disconnected), and adds the user to a
Django `Group` named `'Member'`. It's the fixture used throughout AA's own
tests (`allianceauth/tests/auth_utils.py`'s `BaseViewTestCase`,
`permissions_tool/tests.py`, `timerboard/tests.py` via the plain `create_user`
+ explicit permission variant).

### Giving a user a main character

```python
AuthUtils.add_main_character(
    user, name, character_id,
    corp_id=2345, corp_name='', corp_ticker='',
    alliance_id=None, alliance_name='',
    faction_id=None, faction_name='',
)  # -> None
```

Creates an `EveCharacter` and sets it as `user.profile.main_character` via
`UserProfile.objects.update_or_create`. Unlike most of `AuthUtils`, this one
has **no `disconnect_signals` option** - AA's real main-character-change and
state-recheck signals always fire. That's a feature: if you've already
created a `State` whose `member_corporations`/`member_alliances` matches the
`corp_id`/`alliance_id` you pass in, the user's state will actually flip to
that `State` here, the same way it would from a real character link - no ESI
mocking needed to test that path. It also means a character added purely for
display purposes can unexpectedly reassign the user's state if the IDs happen
to collide with a `State`'s membership.

There's a second, newer version:

```python
AuthUtils.add_main_character_2(
    user, name, character_id,
    corp_id=2345, corp_name='', corp_ticker='',
    alliance_id=None, alliance_name='',
    disconnect_signals=False,
)  # -> EveCharacter
```

Its docstring calls it "new version that works in all cases." Differences
from `add_main_character`: it takes and honors `disconnect_signals`, it
**returns the created `EveCharacter`** (the original returns `None`), and it
has no `faction_id`/`faction_name` params. Prefer `add_main_character_2` when
you need the character object back or need to suppress the signal cascade;
both are still in active use across the codebase, so either is fine to reach
for depending on which behavior you need.

Real usage, positional and keyword style both appear in AA's own tests:

```python
# allianceauth/timerboard/tests.py
self.user = AuthUtils.create_user('test_user')
AuthUtils.add_main_character(self.user, 'test character', '1234', '2345', 'test corp', 'testc')
self.user = User.objects.get_by_natural_key('test_user')  # picks up the profile change
```

### Granting permissions

```python
AuthUtils.get_permission_by_name(perm: str) -> Permission
```

Looks up a `Permission` by its qualified `'app_label.codename'` string -
raises `ValueError` if you didn't pass exactly one dot, and
`Permission.DoesNotExist` if no such row exists (e.g. you forgot to run the
migration that creates it). Use this instead of a bare
`Permission.objects.get(codename=...)` - `codename` alone isn't guaranteed
unique across apps, so filtering only by codename can silently return a
permission from the wrong app.

```python
AuthUtils.add_permission_to_user_by_name(perm: str, user, disconnect_signals=True) -> User
AuthUtils.add_permissions_to_user_by_name(perms: list[str], user, disconnect_signals=True) -> User
AuthUtils.add_permissions_to_user(perms: list[Permission], user, disconnect_signals=True) -> User
```

All three add to `user.user_permissions`, then **reload and return the user
object** (`User.objects.get(pk=user.pk)`) before handing it back. That reload
matters: Django caches permission lookups on a `User` instance the first time
`has_perm()`/`get_all_permissions()` runs on it, so granting a permission and
then checking it on your *original* Python object can read a stale cache and
report `False`. Always keep using the object these methods return, not the
one you passed in.

```python
AuthUtils.add_permissions_to_groups(perms, groups, disconnect_signals=True)
AuthUtils.add_permissions_to_state(perms, states, disconnect_signals=True)  # alias of the above
```

Same idea for `Group.permissions`/`State.permissions` - `add_permissions_to_state`
is literally `add_permissions_to_groups` under a different name, since a
`State`'s `permissions` m2m has the same shape as a `Group`'s.

```python
# allianceauth/tests/test_auth_utils.py
group = Group.objects.create(name='Dummy Group')
p = AuthUtils.get_permission_by_name('auth.group_management')
AuthUtils.add_permissions_to_groups([p], [group])
```

### States

```python
AuthUtils.create_state(
    name, priority,
    member_characters=None, member_corporations=None, member_alliances=None,
    public=False, disconnect_signals=False,
)  # -> State
```

`member_characters`/`member_corporations`/`member_alliances` each take a
**single** instance, not a list or queryset - internally it's
`state.member_corporations.add(member_corporations)`, so passing more than
one means calling `state.member_corporations.add(...)` yourself afterward.
There is also no `member_factions` parameter at all, even though `State` has
that field - build a faction-gated `State` with `State.objects.create()` plus
a direct `.add()` on `member_factions` if you need one.

```python
AuthUtils.get_member_state()   # get-or-create 'Member', priority 100
AuthUtils.get_blue_state()     # get-or-create 'Blue', priority 50
AuthUtils.get_guest_state()    # the built-in Guest state
AuthUtils.assign_state(user, state, disconnect_signals=False)  # sets user.profile.state directly
```

`assign_state` is the direct way to put a user into a specific `State` in a
test without relying on corp/alliance matching through `add_main_character` -
it just sets `user.profile.state` and saves.

### The signal toggle itself

```python
AuthUtils.disconnect_signals()
AuthUtils.connect_signals()
```

These are what every `disconnect_signals=True` kwarg above calls internally;
reach for them directly only when you need to do something `AuthUtils` has no
wrapper for (`permissions_tool/tests.py` does this around raw `Group`
creation). What they toggle: user/group/state permission m2m-changed
recalculation, `disable_services_on_inactive`, state (re)assignment on
active-change/profile-save/state-save, main-character change/update, and
character-ownership-triggered state checks. `create_required_models` (the
`UserProfile` auto-creation on `User` save) is **not** in this list and always
fires, disconnected or not.

## 3. End-to-end example: a permission-gated view

```python
from allianceauth.tests.auth_utils import AuthUtils
from allianceauth.utils.testing import NoSocketsTestCase


class TestDashboardView(NoSocketsTestCase):
    def setUp(self):
        self.user = AuthUtils.create_user('Bruce Wayne')
        self.user = AuthUtils.add_permission_to_user_by_name(
            'yourapp.access_yourapp', self.user
        )

    def test_user_with_permission_can_view_dashboard(self):
        self.client.force_login(self.user)
        response = self.client.get('/yourapp/dashboard/')
        self.assertEqual(response.status_code, 200)

    def test_user_without_permission_is_denied(self):
        other_user = AuthUtils.create_user('Alfred Pennyworth')
        self.client.force_login(other_user)
        response = self.client.get('/yourapp/dashboard/')
        self.assertNotEqual(response.status_code, 200)
```

This is the shape most AA app tests boil down to: `AuthUtils` builds the
fixture (a user, with or without the permission/state/character under test),
`NoSocketsTestCase` guarantees nothing in the view under test quietly reaches
the real network, and the assertion is a plain Django response check. For
tests that need to render templates and click through forms rather than just
hit a URL, several AA apps (`permissions_tool/tests.py`, `timerboard/tests.py`)
use `django_webtest.WebTest` instead of plain `TestCase` and log in via
`self.app.set_user(self.user)` - same `AuthUtils` fixtures underneath either
way.

## 4. Where tests live and how to run them

Both conventions appear across AA itself: a single `tests.py` for a small app
(`corputils`, `hrapplications`, `timerboard`, `permissions_tool`), or a
`tests/` package with `__init__.py` and one `test_*.py` module per concern
(`test_models.py`, `test_views.py`, `test_managers.py`, `test_signals.py`) for
a larger one (`authentication`, `groupmanagement`, `eveonline`, `srp`,
`services`). Switch to the package form once a single `tests.py` starts
covering several unrelated things. Tests run on Django's own test runner
(no pytest), through a root `runtests.py` wrapper:
`python runtests.py yourapp -v 2` for the app, or a dotted path for one
module or class. The `testauth/` settings, `runtests.py` and the tox matrix
that drive this are covered by `allianceauth-packaging`.

## Gotchas worth knowing

- **`Permission.objects.get(codename=...)` without filtering on
  `content_type__app_label` can match the wrong app.** Codenames aren't
  globally unique - always go through `AuthUtils.get_permission_by_name('app_label.codename')`
  (or filter explicitly) so you know you're granting/checking the permission
  you think you are.
- **Check permissions on the object `AuthUtils` returns, not the one you
  passed in.** `add_permissions_to_user*` reloads the user from the DB before
  returning specifically to bust Django's per-instance permission cache -
  calling `has_perm()` on your original reference right after granting a
  permission can read a stale cached result.
- **Forgetting `NoSocketsTestCase` doesn't fail loudly, it fails slowly.** A
  plain `TestCase` lets an unmocked `requests`/ESI call actually go out over
  the network - slow, flaky, and it may succeed against a real endpoint in a
  way that masks a missing mock. Default to `NoSocketsTestCase` for any app
  that could plausibly make an HTTP call, even indirectly through a library.
- **`NoSocketsTestCase` doesn't mock responses, only blocks unmocked ones.**
  You still need `requests_mock`/`unittest.mock` to give a call a response;
  the socket guard's job is to turn "I forgot to register a mock" into an
  immediate `SocketAccessError` instead of a hang.
- **`create_state`'s member_* params take one object, not a list**, and it
  has no `member_factions` param at all - don't assume it covers every way a
  `State` can be populated; fall back to `State.objects.create()` plus direct
  `.add()` calls for anything beyond a single corp/alliance/character.
- **`add_main_character` (not `_2`) always runs the real state-recheck
  signals** - useful for testing "state auto-assigns from corp membership"
  without ESI, but it means a character added just for display purposes can
  silently flip the user's state if its corp/alliance IDs happen to match an
  existing `State`'s membership fields.
- **`disconnect_signals=True` genuinely skips AA's recalculation signals for
  that call** - most `AuthUtils` permission/group methods default to it. If
  the thing you're testing depends on a signal-driven side effect (e.g. a
  service account being disabled when a permission is removed), pass
  `disconnect_signals=False` or trigger the real path directly instead of
  relying on an `AuthUtils` shortcut that was designed to bypass it.
