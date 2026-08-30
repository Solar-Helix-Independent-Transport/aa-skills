---
name: allianceauth-permissions
description: How AllianceAuth apps gate access using Django Permissions, AA's State model, and Django Groups - the three-layer access-control system AA is built on. Covers declaring a custom permission on your app's model (class Meta permissions), checking permissions in views (permission_required, has_perm, PermissionRequiredMixin), in templates ({% if perms.app.codename %}), and in menu hook render() methods; what a State is and how priority/member_characters/member_corporations/member_alliances/member_factions/public determine which state a user gets and how a State's permissions m2m grants permissions to a whole cohort at once; and how Django Group membership plus AA's groupmanagement app (group requests, group leaders, Internal/Hidden/Open/Public/Restricted groups) fits in. Use this whenever building or modifying an AllianceAuth app that needs to gate a view, hide/show a nav item, or decide who can see or do something - or the user mentions permissions, has_perm, permission_required, states, member state, groups, group management, access control, "who can see this", "gate access", or asks how to restrict a feature to certain users - even if they don't name Django's permission system explicitly.
---

AllianceAuth apps almost never invent their own access-control system - they lean
on plain Django `Permission`s for fine-grained checks, and AA layers two things on
top: a `State` (a coarse "what kind of user is this" bucket derived from which
corp/alliance a user's main character belongs to) and Django `Group`s (arbitrary
sets of users, joined by request or by settings). All three ultimately resolve to
the same thing - entries in `user.get_all_permissions()` - so every check in your
app boils down to `request.user.has_perm('app_label.codename')` regardless of
whether the permission arrived via a state, a group, or a direct grant on the
user. Understanding how permissions *get onto* a user is what lets you design
sane gates instead of reinventing role checks by hand.

## 1. The three layers

- **State** - assigned automatically, one per user, based on their main
  character's corp/alliance/faction (or `public` for anyone). Its job is to be
  "one place where you can assign all permissions that should apply to all users
  with that particular state" - e.g. give every `Member` access to SRP.
- **Permission** - the actual fine-grained gate (`myapp.access_myapp`,
  `myapp.manage_fleets`). Declared per-model, checked per-view/template/hook.
- **Group** - a named set of users a permission can be attached to, either
  managed by AA (join/leave requests, group leaders) or synced to an external
  service (Discord roles, etc).

A user ends up with a permission if it's granted **directly on their account**,
**via any group they're in**, or **via their current state** - Django's
`has_perm()` checks all three transparently, so your app code never needs to care
which source it came from.

## 2. Declaring a custom permission

Add permissions to your model's `Meta` - either on a real model whose CRUD you're
already gating, or on a small "dummy" model that exists only to hold permissions
when nothing natural fits (this is exactly what AA's own `permissions_tool` app
does):

```python
# yourapp/models.py
from django.db import models

class YourAppPermissions(models.Model):
    """Meta-permissions container - not a real table."""

    class Meta:
        managed = False
        default_permissions = ()  # suppress Django's default add/change/delete/view
        permissions = (
            ("access_yourapp", "Can access Your App"),
            ("manage_yourapp", "Can manage Your App"),
        )
```

Or on a model you already have, alongside its normal CRUD permissions:

```python
class Fleet(models.Model):
    fleet_name = models.CharField(max_length=254)
    ...

    class Meta:
        permissions = (
            ("access_fleets", "Can access the Fleets module"),
        )
        # default_permissions stays at its default ("add", "change", "delete", "view")
        # if you still want Django's standard fleet.add_fleet / fleet.view_fleet etc.
```

The full codename Django checks with is `<app_label>.<codename>` - `app_label`
comes from the app the model lives in (its `AppConfig.label`), not from the
string you type in `permissions =`. Run `makemigrations`/`migrate` after adding
or renaming an entry - permissions are database rows (`auth.Permission`), created
by a migration, not computed on the fly. Until that migration runs, the
permission doesn't exist and every check against it silently fails.

## 3. Checking permissions in a view

Function-based view - stack `@login_required` under `@permission_required`
(check the real AA source, e.g. `allianceauth/srp/views.py`, for this exact
pattern):

```python
from django.contrib.auth.decorators import login_required, permission_required

@login_required
@permission_required('yourapp.access_yourapp')
def dashboard(request):
    ...
```

By default a failed `permission_required` redirects to the login page rather than
403ing; pass `raise_exception=True` if you'd rather it 403 for a logged-in user
who's simply missing the permission.

Class-based view - `PermissionRequiredMixin` (see
`allianceauth/timerboard/views.py`):

```python
from django.contrib.auth.mixins import LoginRequiredMixin, PermissionRequiredMixin
from django.views import View

class BaseFleetView(LoginRequiredMixin, PermissionRequiredMixin, View):
    permission_required = "yourapp.access_yourapp"
```

Ad hoc check inside a view body - `request.user.has_perm(...)`:

```python
def dashboard(request):
    can_manage = request.user.has_perm("yourapp.manage_yourapp")
    ...
```

## 4. Checking permissions in a template

Django exposes the logged-in user's permissions as the `perms` context variable
automatically (via `django.contrib.auth.context_processors.auth`) - no need to
pass anything extra in:

```django
{% if perms.yourapp.manage_yourapp %}
  <a href="{% url 'yourapp:manage' %}">Manage</a>
{% endif %}
```

This is the real pattern used throughout AA - see
`allianceauth/timerboard/templates/timerboard/timertable.html` (`{% if
perms.auth.timer_management %}`) or `allianceauth/srp/templates/srp/data.html`.
`perms.<app_label>.<codename>` silently evaluates to `False` (never an error) if
you typo the app label or codename, so a menu item or button that never appears
is often just a wrong string here, not a real permission problem - `python
manage.py shell` and `Permission.objects.filter(codename="...")` is the fastest
way to confirm the exact `app_label`/`codename` pair Django actually has on file.

## 5. Checking permissions in a menu hook

A nav item's visibility is just another permission check, done inside the hook's
`render()` before delegating to the base implementation - this is the standard
pattern AA itself uses (`allianceauth/permissions_tool/auth_hooks.py`):

```python
from allianceauth import hooks
from allianceauth.menu.hooks import MenuItemHook
from . import urls

class YourAppMenu(MenuItemHook):
    def __init__(self):
        MenuItemHook.__init__(
            self, "Your App", "fa-solid fa-rocket", "yourapp:dashboard",
            navactive=["yourapp:"],
        )

    def render(self, request):
        if request.user.has_perm("yourapp.access_yourapp"):
            return MenuItemHook.render(self, request)
        return ""

@hooks.register("menu_item_hook")
def register_menu():
    return YourAppMenu()
```

Registering the hook itself is covered by the `allianceauth-app-dev` skill - the
point here is just that hiding a nav item and gating the view it points to
should use the *same* permission string, or you'll end up with a link that's
visible but 403s, or a feature that's reachable by URL with no menu entry.

## 6. States

A `State` (`allianceauth.authentication.models.State`) is how AA decides which
broad cohort a user belongs to, and it's the mechanism for granting a permission
to an entire cohort at once rather than to a group you have to maintain
manually. Relevant fields:

- `permissions` - an m2m to `Permission`; every permission here is granted to
  every user currently in this state, exactly like a group.
- `priority` - states are tried in descending priority order against a user's
  *main character*; the first one the character qualifies for wins. States are
  mutually exclusive - a user has exactly one at a time.
- `public` - if set, the state is available to any character regardless of the
  other membership fields.
- `member_characters` / `member_corporations` / `member_alliances` /
  `member_factions` - explicit allow-lists; a character qualifies for the state
  if it (or its corp/alliance/faction) appears in any of these.

If no non-public state matches a user's main character (or their account is
inactive), they fall back to the built-in `Guest` state, which always exists,
can't be renamed or deleted, and is where you'd grant permissions meant for
"logged in but not otherwise affiliated" users (e.g. public service access).

The link from a `User` to their current `State` is
`UserProfile.state` (a `ForeignKey`, default `Guest`, on
`user.profile`). State assignment is automatic and event-driven, not something
your app code should set directly - AA recalculates it on registration, main
character change, activation/deactivation, and whenever a `State`'s own
membership fields are edited (`UserProfile.assign_state()` /
`State.objects.get_for_user(user)` do the actual resolution, firing a
`state_changed` signal other apps can hook into). Your app should only ever
*read* `request.user.profile.state`, or attach its permission to a `State`
in the admin - not try to assign states itself.

Because `permissions` on `State` is just an m2m to `Permission`, checking is
identical to any other source: `request.user.has_perm(...)` already accounts for
it. You never write `if user.profile.state.name == "Member"` in application code
to gate a feature - you grant the feature's permission to that `State` in the
admin instead, so the check stays a single `has_perm` regardless of how states
get reshuffled later.

## 7. Groups

Groups are plain Django `Group`s with AA's `groupmanagement` app layered on top
for self-service join/leave requests, audit logging, and per-group leaders.
Attaching a permission to a group works exactly like the Django admin normally
does - add the `Permission` to the `Group.permissions` m2m - and every member
picks it up via `has_perm()`.

Group-level settings that matter when you're deciding whether a feature should
be gated by a group vs. a permission directly:

- **Internal** - not joinable/visible by users at all; used for groups AA
  manages itself, or ones you want to keep purely admin-managed.
- **Hidden** - invisible in the UI but joinable via a direct
  `/en/group/request_add/<group_id>/` link.
- **Open** - join requests are auto-accepted instead of needing approval.
- **Public** - any registered user can join, unmanaged (AA never auto-removes
  them); useful for gating a service to "anyone logged in who opts in" without
  wiring up a state.
- **Restricted** - only superusers can add/remove membership directly, even for
  staff with group-management permission - use this for security-sensitive
  groups.

Two permissions govern the group-management workflow itself:
`auth.group_management` (approve/deny requests, manage all group memberships -
also grantable per-group via **group leaders**, who get the same powers scoped
to groups they lead) and `groupmanagement.request_groups` (required to request
joining any non-public group at all; by default this is granted to the `Member`
state/group, since without it a user can't request group membership even if the
group itself would approve them).

AA core does **not** ship an automatic "audit external corp/alliance roles and
sync group membership from them" system beyond the state/group mechanics above -
that's what third-party packages like `aa-secure-groups` (SeAT/AA ecosystem, not
part of `allianceauth` itself) are for. Don't assume core AA reconciles group
membership against in-game roles on its own.

## Gotchas worth knowing

- **App label in a permission string isn't always your app's name.** Several of
  AA's own legacy permissions (`auth.timer_view`, `auth.timer_management`,
  `auth.srp_management`, `auth.optimer_management`) live under the `auth` app
  label because they were created by an old data migration against
  `auth.Permission` directly, not via `Meta.permissions` on a model in that app.
  Don't pattern-match the app label from an existing example without checking
  where it's actually declared - use `Permission.objects.filter(codename=...)`
  if in doubt.
- **A template permission check that "does nothing" is usually a typo, not a
  real deny.** `{% if perms.wrongapp.typo %}` evaluates to `False` silently -
  there's no error to notice. If a button/menu item never shows even for a
  superuser, check the exact `app_label.codename` string before assuming a
  permissions bug elsewhere.
- **Adding/renaming a `Meta.permissions` entry needs a migration.** The
  permission literally doesn't exist as a row until `migrate` runs a generated
  migration that creates it - granting it to a user/group/state before that
  migration is applied is a no-op (nothing to grant).
- **A `public` `State` is available to everyone, full stop** - there's rarely a
  reason for more than one (`Guest` already fills this role). Making a second
  state `public` just makes state assignment ambiguous at that priority tier.
- **"Has a state" is not "has a permission."** A state is a classification, not
  a capability - it only grants access because you explicitly added permissions
  to its `permissions` m2m. Don't gate a view on `user.profile.state.name ==
  "Member"`; gate it on the permission you attached to that state, so the check
  keeps working if the org later reshuffles who counts as `Member`.
- **Don't hand-roll a `pre_save`/`post_save` diff of `UserProfile.state` to
  detect a state change.** AA already fires a signal for exactly this -
  `allianceauth.authentication.signals.state_changed`, a plain
  `django.dispatch.Signal()` - sent from inside `UserProfile.assign_state()`
  only when the state actually changed (`self.state != state`), with `user` and
  `state` in the signal kwargs:

  ```python
  from django.dispatch import receiver
  from allianceauth.authentication.signals import state_changed

  @receiver(state_changed)
  def handle_state_change(sender, user, state, **kwargs):
      ...
  ```

  Querying the previous `state` value yourself on every profile save just to
  compare it against the new one is an extra DB query AA has already paid for
  you - connect a receiver instead of re-detecting what AA already detected.
- **Removing a permission from a large group or state is immediate and
  synchronous-feeling** - AA fires a signal-driven access recheck the moment you
  save the change, and it will disable service access for every affected user
  right away. Don't do this experimentally against `Member` in a live install.
- **A disabled (`is_active=False`) user has zero permissions**, regardless of
  what's granted to their groups/state/account - this is core Django behavior,
  not an AA-specific check, and it's why deactivating a user immediately kills
  all of their service access.
- **`default_permissions = ()`** isn't only for a dummy permissions-holder model
  alongside a custom permission - set it on *any* model nobody is meant to
  manage through Django's own add/change/delete/view UI, including plain
  internal config/cache/state-tracking models that declare no custom
  permissions at all and were never meant to be permission-gated in the first
  place. Forgetting it just litters the admin's permission list with dead,
  meaningless `add_x`/`change_x`/`delete_x`/`view_x` entries - it's not a
  correctness bug, but real AA apps consistently set it for exactly this
  reason.
