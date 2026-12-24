---
name: allianceauth-app-dev
description: How to scaffold a new AllianceAuth plugin app (or service module) and wire it into the framework's hook-based discovery system - AppConfig setup, the auth_hooks.py convention, registering url_hook via services.hooks.UrlHook, registering menu_item_hook via menu.hooks.MenuItemHook (permission-gated visibility, badge counts), registering dashboard_hook via hooks.DashboardItemHook to add a widget to the admin dashboard, app_announcement_hook for surfacing GitHub/GitLab issues, defining your own custom hook name so other third-party apps can extend your app the same way yours extends AA, centralizing every site-overridable setting in app_settings.py with getattr(settings, ...) defaults plus an apps.is_installed()-based helper for optional cross-app integration, wiring signals.py receivers from AppConfig.ready() (kept separate from auth_hooks.py, every handler defensively wrapped in try/except since it runs synchronously inside the core save() call that triggered it), and building templates that extend allianceauth/base-bs5.html using its extra_css/extra_javascript blocks and bundle includes instead of loading duplicate CDN copies of jQuery/Bootstrap/DataTables/Font Awesome. Use this whenever creating a new AllianceAuth app from scratch, adding it to INSTALLED_APPS, making an app's nav menu item or URLs actually show up, adding a dashboard widget, wiring up settings or optional integration with another installed app, connecting a signal receiver, defining a custom hook for other apps to extend, or writing/debugging an app's HTML templates, CSS, or JS, or the user mentions "AllianceAuth app", "AA plugin", "auth_hooks", "url hook", "menu hook", "dashboard hook", "UrlHook", "MenuItemHook", "DashboardItemHook", "hooks.register", "get_hooks", "AppConfig", "app_settings", "is_installed", "signals.py", "base-bs5.html", "extra_css", "extra_javascript", "SITE_URL", or "DataTables" for AllianceAuth, or a new app installs but doesn't appear anywhere, its templates come out unstyled/broken/double-loading libraries, or a signal handler is crashing an unrelated core page - even if they don't name the hook framework explicitly.
---

AllianceAuth apps are ordinary Django apps, but AllianceAuth never imports them
directly to find their URLs or menu items — at startup it scans every installed
app for an `auth_hooks` submodule and calls whatever was registered with
`hooks.register(...)` there (`allianceauth/hooks.py`, `register_all_hooks()` /
`get_hooks()`). This is a deliberate decoupling: core AllianceAuth code never
needs to know a third-party app exists, and a broken/absent plugin can't crash
the framework's URLconf. The cost is that this indirection is *the* place a new
app silently fails: the app can be perfectly valid Django, pass migrations, and
still never show up in the nav or answer any URL, because nothing told the hook
registry about it. Everything below exists to avoid that failure mode.

Related skills:
- `pyproject.toml`, the `testauth/` test project, lint and CI: `allianceauth-packaging`
- user/character lookups, `notify`, Redis, django-solo config, `DataTablesView`:
  `allianceauth-framework-helpers`
- a React + TypeScript app for pages templates can't handle: `allianceauth-react`

## 1. The mental model

- `allianceauth.hooks.register(name, fn=None)` — decorator (or plain call) that
  appends a callback to a global `_hooks[name]` list.
- `allianceauth.hooks.get_hooks(name)` — called by core AA code (menu builder,
  URLconf, dashboard) to fetch every registered callback for a hook name and
  invoke it.
- Discovery: `register_all_hooks()` walks every app in `INSTALLED_APPS` and, for
  each one that has an `auth_hooks` submodule, imports it
  (`get_app_submodules('auth_hooks')`). That import is what actually runs your
  `@hooks.register(...)` decorators — nothing else triggers it. This runs lazily
  on first `get_hooks()` call, not at Django's `AppConfig.ready()` time.

Two hard requirements fall out of this directly: the app must be in
`INSTALLED_APPS`, and the registration code must live in a module literally
named `auth_hooks.py` at the top of the app package. Put your hooks anywhere
else and they are never imported, so they never register, no error is raised.

## 2. Minimal app skeleton

```text
yourapp/
    __init__.py
    apps.py          # AppConfig
    auth_hooks.py     # hooks.register(...) calls — the file AA actually scans for
    models.py
    urls.py
    views.py
    migrations/
    templates/yourapp/
    static/yourapp/
```

`apps.py`:

```python
from django.apps import AppConfig
from django.utils.translation import gettext_lazy as _


class YourAppConfig(AppConfig):
    name = 'yourapp'          # dotted Python path to the app package
    label = 'yourapp'         # short label, used e.g. in permission lookups (yourapp.access_yourapp)
    verbose_name = _('Your App')

    def ready(self) -> None:
        pass                  # ordinary Django signal-wiring goes here if needed;
                               # auth_hooks registration does NOT happen here
```

Register it in the project's `settings/local.py`:

```python
INSTALLED_APPS += [
    'yourapp',
]
```

(`INSTALLED_APPS` takes either the dotted app path or `yourapp.apps.YourAppConfig`
— either resolves the same `AppConfig`. Existing AA core apps use the bare
dotted path, e.g. `'allianceauth.srp'`.) Run `python manage.py migrate` after
adding it if the app has models — nothing about the hook system substitutes for
normal Django app setup.

If the app needs its own permission (very common — gating both a view and a
menu item on it), define it in `Meta.permissions` on a model and set
`default_permissions = ()` to suppress Django's automatic add/change/delete/view
perms you don't need:

```python
class Meta:
    permissions = (
        ("access_yourapp", "Can access Your App"),
    )
    default_permissions = ()
```

## 3. `app_settings.py` and optional cross-app integration

Real AA apps centralize every site-overridable setting in one `app_settings.py`
module: each setting is declared once as a module-level constant via
`getattr(settings, "APPNAME_SETTING", default)`, then imported from that single
file everywhere else in the app — views, models, tasks, `auth_hooks.py` —
rather than scattering `getattr(settings, ...)` calls at each point of use.
This makes an app's entire configuration surface discoverable, and
documentable, by reading one file. It's close to universal across
third-party AA apps. Configuration that admins change at runtime in the Django
admin (especially anything referencing other models) belongs in a django-solo
singleton instead; see `allianceauth-framework-helpers`.

The same file is also the conventional home for a small helper wrapping
Django's own `django.apps.apps.is_installed(app_name)` — `apps.is_installed()`
checks the app registry for an installed app with that dotted name, no import
and no exception if it's absent:

```python
# yourapp/app_settings.py
from django.apps import apps
from django.conf import settings

# Every site-overridable setting lives here, once.
YOURAPP_MAX_ITEMS = getattr(settings, "YOURAPP_MAX_ITEMS", 10)
YOURAPP_NOTIFY_ADMINS = getattr(settings, "YOURAPP_NOTIFY_ADMINS", False)


def otherapp_active() -> bool:
    """Whether the optional integration with 'otherapp' is available."""
    return apps.is_installed("otherapp")
```

Call sites use the helper to light up optional integration — an extra menu
entry, an extra field, a richer view — without a hard import dependency that
would crash the app on install if the other one isn't present:

```python
# yourapp/views.py
from .app_settings import otherapp_active

def view_item(request, item_id):
    ...
    ctx["extra_panel"] = (
        render_to_string("yourapp/otherapp/panel.html", request=request)
        if otherapp_active() else ""
    )
```

`otherapp` itself is never imported at module load time, only
`apps.is_installed` is called, so an install without it never sees an
`ImportError`. When the integration needs more than a boolean — a model class
or helper from the other app — guard that import inside the
`if otherapp_active():` branch (or inside the function that needs it) rather
than at the top of the file.

## 4. URL hooks

`allianceauth.services.hooks.UrlHook(urls, namespace, base_url, excluded_views=None)`:

- `urls` — the app's `urls.py` module (or its `urlpatterns`), included as-is.
- `namespace` — URL namespace, conventionally the app name.
- `base_url` — regex prefix applied in front of every pattern in `urls`, e.g.
  `r'^yourapp/'`. Hook URLs are appended after AA's own URLconf, so standard
  Django resolution order applies if prefixes collide.
- `excluded_views` — iterable of fully-qualified view names
  (`["yourapp.views.my_public_view"]`) to exempt from the automatic
  `main_character_required` decorator AA applies to every hooked-in view. This
  only takes effect if the app's label is also listed in the *site's*
  `APPS_WITH_PUBLIC_VIEWS` setting — an app cannot unilaterally make a view
  public, an administrator has to opt in too. Without either half, every view
  in `urls` requires a logged-in user with a main character.

```python
# yourapp/urls.py
from django.urls import path
from . import views

app_name = 'yourapp'

urlpatterns = [
    path('', views.index, name='index'),
]
```

```python
# yourapp/auth_hooks.py
from allianceauth import hooks
from allianceauth.services.hooks import UrlHook

from . import urls


@hooks.register('url_hook')
def register_url() -> UrlHook:
    return UrlHook(urls, 'yourapp', r'^yourapp/')
```

With this in `INSTALLED_APPS`, `views.index` becomes reachable at `/yourapp/`.

## 5. Menu hooks

`allianceauth.menu.hooks.MenuItemHook` (also importable, as a compatible shim,
from `allianceauth.services.hooks`) builds one nav sidebar entry:

```python
MenuItemHook(text, classes, url_name, order=None, navactive=None)
```

- `text` — label shown in the nav (usually the app's display name).
- `classes` — Font Awesome classes for the icon, e.g. `'fa-solid fa-money-bill'`.
- `url_name` — the Django URL name to link to (namespaced, e.g. `'yourapp:index'`).
- `order` — sort position, lowest first. Numbers below 1000 are reserved for AA
  core; community apps should use `1000+`.
- `navactive` — list of view/namespace names that should highlight this item as
  active (via django-navhelper); defaults to just `[url_name]`. Pass the
  namespace with a trailing colon (`'yourapp:'`) to match every view in the app,
  not only the one the link points at.

The base class always renders the item — it has no opinion about permissions or
badges. Real apps subclass it and override `render()` to add both, because
`__init__` only runs once at hook-registration time (before any request
exists), while `render(request)` runs per-request and has access to
`request.user`. This is the pattern the built-in `srp` app uses
(`allianceauth/srp/auth_hooks.py`):

```python
from django.utils.translation import gettext_lazy as _

from allianceauth import hooks
from allianceauth.menu.hooks import MenuItemHook

from .managers import YourAppManager


class YourAppMenu(MenuItemHook):
    def __init__(self) -> None:
        MenuItemHook.__init__(
            self, _('Your App'),
            'fa-solid fa-money-bill',
            'yourapp:index',
            navactive=['yourapp:'],
        )

    def render(self, request) -> str:
        if request.user.has_perm('yourapp.access_yourapp'):
            pending = YourAppManager.pending_count_for_user(request.user)
            self.count = pending if pending else None   # badge hidden when None or 0
            return MenuItemHook.render(self, request)
        return ''   # returning '' hides the item entirely for users without the perm


@hooks.register('menu_item_hook')
def register_menu() -> YourAppMenu:
    return YourAppMenu()
```

AA's own convention for `count`: only use it for items the current user can
personally clear (their own pending requests, not a global queue they don't
control), and show no badge at all when the count is zero — set `self.count =
None`, not `0`.

## 6. Dashboard hooks

`allianceauth.hooks.DashboardItemHook` — note this one lives directly on the
`hooks` module itself, not `services.hooks` or `menu.hooks` like the other two
— adds a widget (a card) to the user dashboard at `/`:

```python
DashboardItemHook(view_function, order=10)
```

- `view_function` — an ordinary view-shaped callable, `fn(request) -> str`. It
  is *not* wired into `urls.py`; `DashboardItemHook.render(request)` calls it
  directly and expects back a rendered HTML fragment (or `""`).
- `order` — sort position among dashboard widgets, lowest first; default `10`.

The dashboard view (`allianceauth/authentication/views.py: dashboard()`) calls
`get_hooks('dashboard_hook')`, instantiates each, sorts the list by `.order`,
and calls `.render(request)` on every item, collecting the returned strings
into `authentication/dashboard.html`'s `views` context. `DashboardItemHook.render()`
itself is deliberately defensive — it wraps the call to `view_function` in a
`try/except`, logs and swallows any exception, and returns `""` on failure, so
one broken widget can't take down the whole dashboard. That safety net is a
last resort, not a substitute for your view function returning `""` itself for
the expected "nothing to show" and "no permission" cases.

Unlike `MenuItemHook`, there's no separate hook subclass responsible for
permission checks — `render()` has no opinion on permissions at all. The check
has to happen *inside* `view_function`, same as the count/visibility logic
lived in `MenuItemHook.render()`. This is the real pattern from the built-in
`optimer` app (`allianceauth/optimer/auth_hooks.py` and `views.py`):

```python
# yourapp/views.py
from django.template.loader import render_to_string


def dashboard_yourapp(request):
    if not request.user.has_perm('yourapp.access_yourapp'):
        return ""

    items = YourModel.objects.filter(...)[:5]
    if not items:
        return ""

    return render_to_string(
        'yourapp/dashboard.widget.html',
        {'items': items},
        request=request,
    )
```

```python
# yourapp/auth_hooks.py
from allianceauth import hooks

from .views import dashboard_yourapp


@hooks.register('dashboard_hook')
def register_dashboard() -> hooks.DashboardItemHook:
    return hooks.DashboardItemHook(dashboard_yourapp, order=10)
```

Widget templates follow a shared card shape and use the `framework/dashboard/widget-title.html`
partial for a consistently-styled heading, so your widget doesn't invent its
own title styling (this is the real markup used by both `optimer/dashboard.ops.html`
and `timerboard/dashboard.timers.html`):

```django
{% load i18n %}

<div class="col-12 mb-3">
    <div class="card h-100">
        <div class="card-body">
            {% translate "Your Widget Title" as widget_title %}
            {% include "framework/dashboard/widget-title.html" with title=widget_title %}

            <div>
                {# widget content #}
            </div>
        </div>
    </div>
</div>
```

Subclassing `DashboardItemHook` (as `optimer` and `timerboard` both do) isn't
required — the base class already does everything needed if you just pass it
your view function and an order. Subclass only if you need extra state beyond
those two constructor args.

## 7. App-announcement hooks (optional, cosmetic)

Surfaces open issues from your app's GitHub/GitLab repo, tagged with a label
(default `"announcement"`), on the AA admin dashboard:

```python
from allianceauth import hooks
from allianceauth.services.hooks import AppAnnouncementHook


@hooks.register('app_announcement_hook')
def announcement_hook() -> AppAnnouncementHook:
    return AppAnnouncementHook(
        "Your App Name",
        "yourusername/yourapp",              # repo namespace, same shape for both services
        AppAnnouncementHook.Service.GITHUB,   # or .GITLAB
    )
```

Purely informational — skip it unless you want upstream issues labeled
`announcement` to appear to administrators automatically.

## 8. Apps can define their own hook types

`hooks.register(name, fn=None)` / `hooks.get_hooks(name)` (§1) aren't
special-cased to AA's four built-in hook names — `name` is an arbitrary string
key into the same `_hooks` dict (`allianceauth/hooks.py`). Any app can invent
its own hook name to let *other*, independently-authored apps extend it,
without ever importing them or knowing they exist:

```python
# yourapp/auth_hooks.py — the app DEFINING the extension point
from allianceauth import hooks


def get_yourapp_extensions() -> list:
    """Collect whatever every other installed app has registered."""
    extensions = []
    for hook in hooks.get_hooks('yourapp_extension_hook'):
        extensions.extend(hook())
    return extensions
```

```python
# someotherapp/auth_hooks.py — a completely separate app EXTENDING it
from allianceauth import hooks

from .filters import MyCustomFilter


@hooks.register('yourapp_extension_hook')
def register_yourapp_filters() -> list:
    return [MyCustomFilter]
```

`yourapp` never imports `someotherapp`, and `someotherapp` only needs to know
the string `'yourapp_extension_hook'` and the shape of value `yourapp`
expects back — the same contract AA core uses for `url_hook`/`menu_item_hook`/
etc. This is a real, established pattern in the AA ecosystem: an app that
wants to be extensible by other, independently-authored apps defines its own
hook name and calls `get_hooks()` on it itself, and any number of unrelated
third-party apps can each register into it with their own
`@hooks.register(...)` callback without importing or depending on each other
or on the defining app knowing they exist in advance. If your app wants to be
extensible by third-party apps the same way AA itself is extensible by yours,
this is the mechanism: pick a hook name, document the expected return shape,
and call `get_hooks()` yourself instead of waiting for core to do it.

## 9. Signals as an extension point

`auth_hooks.py` is AA's own plugin-discovery registry (§1, §8). Django's
ordinary signal framework is a *separate* mechanism that reacts to model and
lifecycle events (`post_save`, `pre_delete`, `m2m_changed`, ...) rather than
being scanned by AA at startup — don't conflate the two. Real apps keep them
apart: hook registration lives in `auth_hooks.py`, signal handlers live in
their own `signals.py`, and that module is imported — once, for its
`@receiver` side effects — from `AppConfig.ready()`. `ready()` is a real
Django hook (`django.apps.AppConfig.ready()`), called once the app registry is
fully populated, and is the standard place to wire up signal imports. Every
plugin surveyed uses the same three-line shape:

```python
# yourapp/apps.py
from django.apps import AppConfig


class YourAppConfig(AppConfig):
    name = 'yourapp'
    label = 'yourapp'

    def ready(self) -> None:
        import yourapp.signals  # noqa: F401 — imported for its @receiver side effects
```

Mixing the two — connecting signal receivers inside `auth_hooks.py`, or
putting `@hooks.register(...)` calls inside `signals.py` — is a common source
of confusion; keep `auth_hooks.py` scoped to what AA's registry scans for, and
`signals.py` scoped to what Django's dispatcher calls.

The important caveat: a signal handler runs *synchronously, inside* the
`save()`/`delete()` call that triggered it. If your app connects a receiver to
one of AA's own core models — `CharacterOwnership`, `GroupRequest`,
`UserProfile` — and your handler raises, the exception propagates straight out
of that `save()` call and can break the *unrelated core view or feature* that
triggered it (a character transfer, a group request, an admin edit), not just
your app. Every well-behaved handler wraps its body in `try/except` and logs
rather than letting exceptions escape — the real pattern used throughout
production signal handlers:

```python
# yourapp/signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver

from allianceauth.groupmanagement.models import GroupRequest
from allianceauth.services.hooks import get_extension_logger

logger = get_extension_logger(__name__)


@receiver(post_save, sender=GroupRequest)
def notify_new_group_request(sender, instance, created, **kwargs) -> None:
    if not created:
        return
    try:
        send_notification(instance)
    except Exception:
        logger.exception("Failed to send group request notification")
```

## 10. Template and frontend framework conventions

App templates aren't standalone HTML documents — they extend AllianceAuth's
base template and get the nav, theme, and a set of always-loaded libraries for
free. Every full-page template in the built-in apps starts the same way (this
is the literal first line of `srp/request.html`, `timerboard/view.html`,
`optimer/management.html`, and every other top-level app template in core):

```django
{% extends "allianceauth/base-bs5.html" %}
```

`allianceauth/base-bs5.html` (`allianceauth/templates/allianceauth/base-bs5.html`)
defines the blocks you hook into:

- `page_title` — feeds the `<title>` tag (`{{ page_title }} - {{ SITE_NAME }}`).
- `content` — the main body, rendered inside the page's messages/container markup.
- `extra_css` — rendered in `<head>`, after AA's own CSS/theme/Font Awesome —
  this is where you pull in anything your page needs beyond what's already loaded.
- `extra_javascript` — rendered near the end of `<body>`, after jQuery, AA's
  framework JS, and (if authenticated) the notification-refresh script.
- `extra_script` — a bare `<script>` block for a few inline lines; prefer
  `extra_javascript` for anything substantial.
- `header_nav_brand`, `header_nav_collapse_left`, `header_nav_collapse_right`,
  `header_nav_user_character_control` — optional top-nav customization slots.

The base template already unconditionally includes `bundles/auth-framework-css.html`,
`bundles/fontawesome.html`, `bundles/jquery-js.html`, and `bundles/auth-framework-js.html`,
plus the active theme's CSS/JS (which supplies Bootstrap 5's styling). That
means Font Awesome icon classes (the same `fa-solid fa-...` strings used in
`MenuItemHook`), jQuery's `$`, and Bootstrap's CSS are available on every page
with no action from your app. What is *not* loaded by default — DataTables,
Bootstrap's JS bundle (needed for modals/tooltips/dropdown JS behavior), jQuery
UI, moment.js, Chart.js, x-editable, and more — lives as reusable partials
under `allianceauth/templates/bundles/` and gets pulled in from your own
`extra_css`/`extra_javascript` blocks, e.g. how `srp/data.html` loads DataTables
for its fleet-data table:

```django
{% block extra_css %}
    {% include "bundles/datatables-2-css-bs5.html" %}
    {% include "bundles/datatables-2-responsive-css.html" %}
{% endblock extra_css %}

{% block extra_javascript %}
    {% include "bundles/datatables-2-js-bs5.html" %}
    <script>
        $(document).ready(() => {
            new DataTable('#table', { /* ... */ });
        });
    </script>
{% endblock extra_javascript %}
```

Pointing a `<script src="https://cdn...">` at a fresh copy of jQuery or
DataTables instead of including the matching bundle partial works, but doubles
the download and risks a version mismatch with the copy AA already loaded —
use the bundle. The full bundle list is browsable under
`allianceauth/templates/bundles/` in AA core.

For server-side tables, point the table's `ajax.url` at a
`DataTablesView` rather than hand-rolling pagination; see
`allianceauth-framework-helpers`.

Two other shared partials are worth reusing rather than re-inventing: the
dashboard-widget title convention already covered in §6
(`framework/dashboard/widget-title.html`), and `framework/header/page-header.html`
for a consistently-styled page heading inside your `content` block:

```django
{% block content %}
    {% translate "My Page Header" as page_header %}
    {% include "framework/header/page-header.html" with title=page_header %}

    {# page content #}
{% endblock content %}
```

## Gotchas worth knowing

- **Hooks must live in `auth_hooks.py` at the app's top level.** `register_all_hooks()`
  only imports a submodule literally named `auth_hooks` off each installed
  app. Put the `@hooks.register(...)` call in `apps.py`, `models.py`, or a
  nested package, and it is never imported — no error, no traceback, the hook
  simply never fires and the app is invisible.
- **Forgetting `INSTALLED_APPS`.** Hook discovery iterates `apps.get_app_configs()`,
  so an app that isn't installed is never scanned regardless of how correct its
  `auth_hooks.py` is.
- **`INSTALLED_APPS` ordering matters for `allianceauth` itself.** It needs to
  be the first entry — AA's own project template pins it there with
  `'allianceauth',  # needs to be on top of this list to support favicons in
  Django admin` (gitlab.com/allianceauth/allianceauth/-/issues/1301). Add your
  own app anywhere after it; don't move `allianceauth` itself out of first
  position.
- **Don't hand-derive the site's base URL.** AA ships `settings.SITE_URL`
  specifically for building absolute links back to the site (it feeds
  `context_processors.py`, and a system check in `allianceauth/checks.py`
  warns if it has a trailing slash or isn't listed in `CSRF_TRUSTED_ORIGINS`).
  Use `settings.SITE_URL` directly rather than regex-parsing
  `ESI_SSO_CALLBACK_URL` or another unrelated setting to reconstruct the domain.
- **Permission checks belong in `render()`, not just the view.** Gating the view
  with `@permission_required` stops unauthorized access, but if the menu item's
  `render()` doesn't also check the permission, users who can't access the app
  still see it in the nav (and, without a guard, `render()` may crash computing
  a count for a user with no access). Follow the srp pattern: check the
  permission first, return `''` if it fails, only then compute `self.count`.
- **`order` collisions aren't an error** — Django just sorts stably, so two apps
  at the same `order` interleave in registration order. Pick a number, don't
  copy `150` from an example verbatim if another installed app already uses it.
- **`excluded_views` needs two opt-ins.** Listing a view there does nothing by
  itself; the app's label also has to appear in the site's
  `APPS_WITH_PUBLIC_VIEWS` setting. This is intentional defense in depth — a
  plugin can't make itself public without an administrator's consent.
- **`UrlHook`'s `base_url` is a regex, not a plain prefix string** — `r'^yourapp/'`,
  anchored with `^`. A bare `'yourapp/'` will still often work by luck but won't
  behave the same on partial-match edge cases.
- **`MenuItemHook.__init__` runs once at process start** (when hooks are first
  collected), well before any request exists — never compute per-user state
  there. Only `render(request)` sees `request.user`, which is why count/visibility
  logic has to live there.
- **A `Meta.permissions` entry needs `default_permissions = ()`** if you don't
  want Django's automatic `add_/change_/delete_/view_<model>` permissions
  cluttering the admin permission list alongside your custom one.
- **`DashboardItemHook` lives on `allianceauth.hooks` itself**, not
  `services.hooks` or `menu.hooks` like `UrlHook`/`MenuItemHook` — importing it
  from the wrong place is the easy mistake here.
- **`DashboardItemHook.render()` has no permission logic of its own** — it only
  wraps your `view_function` call in a `try/except` so a broken widget can't
  crash the whole dashboard. The permission check (and returning `""` when
  there's nothing to show) has to happen *inside* the view function, same as
  `optimer.views.dashboard_ops` and `timerboard.views.dashboard_timers` both do.
  Don't rely on the `try/except` as your access control — it only guards
  against exceptions, not against rendering to users who shouldn't see it.
- **A dashboard widget must return a string, not `None`**, for the "nothing to
  render" case — every registered `dashboard_hook` gets called on every
  dashboard load and its return value is concatenated straight into the page,
  so return `""`, not `None`, when there's no permission or no data.
- **Skipping `{% extends "allianceauth/base-bs5.html" %}`** loses the nav,
  theme, messages, and notification chrome, and tempts you into hand-loading
  jQuery/Bootstrap/Font Awesome from a CDN — which are already loaded once by
  the base template and will now be double-loaded (and possibly a different,
  conflicting version).
- **Reaching for a `<script src="https://cdn...">` for DataTables, jQuery UI,
  Chart.js, etc.** instead of `{% include "bundles/<name>.html" %}` in your own
  `extra_css`/`extra_javascript` block — the bundle partials under
  `allianceauth/templates/bundles/` already ship the version AA's own admin
  pages use; a second CDN copy risks a version clash with the one already on
  the page.
