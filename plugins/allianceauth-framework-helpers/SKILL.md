---
name: allianceauth-framework-helpers
description: The ready-made helpers AllianceAuth provides for community apps, so apps don't reimplement them - allianceauth.framework.api user and character lookups (get_main_character_from_user, get_main_character_name_from_user, get_all_characters_from_user, get_main_character_from_evecharacter, get_user_from_evecharacter, get_sentinel_user), in-Auth user notifications with allianceauth.notifications.notify (info/success/warning/danger, NOTIFICATIONS_MAX_PER_USER), raw Redis access with allianceauth.utils.cache.get_redis_client (locks, atomic ops) and the process-safe ItemCounter, admin-editable app configuration with django-solo SingletonModel / SingletonModelAdmin / get_solo(), server-side DataTables with allianceauth.framework.datatables.DataTablesView, and StartupCommand for detecting management-command startup. Use this whenever an app needs to find a user's main or all characters, resolve the user behind a character, notify a user inside Auth, use Redis directly or take a distributed lock, keep a counter across workers, store site configuration editable in the Django admin, build a large server-side paginated/searchable table, or the user mentions framework.api, main character, sentinel user, notify, notification, get_redis_client, redis lock, ItemCounter, django-solo, SingletonModel, get_solo, DataTablesView, or server-side DataTables - even if they don't name the helper explicitly.
---

AllianceAuth ships helpers so that community apps don't each reinvent user lookups, notifications, Redis access, singleton configuration or table back ends. They're part of AA's public API for apps: use them in preference to reaching into models directly. Each one handles edge cases (users with no main character, deleted users, cache backends) that hand-written code tends to miss.

Related skills:
- the models behind characters and ownership: `allianceauth-eve-models`
- logging with `get_extension_logger`, `QueueOnce` and cache cooldowns: `allianceauth-tasks`
- `app_settings.py` and templates: `allianceauth-app-dev`
- Discord DMs: `allianceauth-discordbot`

## 1. User and character lookups: `allianceauth.framework.api`

```python
from allianceauth.framework.api.evecharacter import (
    get_main_character_from_evecharacter,  # EveCharacter -> its owner's main EveCharacter | None
    get_user_from_evecharacter,            # EveCharacter -> owning User, or the sentinel user
)
from allianceauth.framework.api.user import (
    get_all_characters_from_user,          # User -> list[EveCharacter]; main_first=True puts the main first
    get_main_character_from_user,          # User -> EveCharacter | None
    get_main_character_name_from_user,     # User -> main's name, else str(user); "deleted" for None
    get_sentinel_user,                     # the shared "deleted" User (get_or_create)
)
```

- **Every function is `None`-safe.** It accepts a `None` user and returns `[]`, `None` or the sentinel rather than raising. That's why they beat `user.profile.main_character` chains in views, templates, tasks and APIs.
- **Display names:** use `get_main_character_name_from_user(user)` wherever you'd print a user. It falls back sensibly when there's no main character.
- **"All my characters":** use `get_all_characters_from_user(user, main_first=True)`. It returns only characters the user verifiably owns, through `CharacterOwnership`.
- **Deleted owners:** use the sentinel user as `on_delete=models.SET(get_sentinel_user)` on foreign keys to `User` when a record must outlive its owner, such as audit logs and history.

```python
class WidgetLog(models.Model):
    actor = models.ForeignKey(User, on_delete=models.SET(get_sentinel_user))
```

## 2. Notifying users inside Auth: `notify`

```python
from allianceauth.notifications import notify

notify.success(user, "Widget approved", f"{widget.name} is now live.")
notify.warning(user, "Token expired", "Re-add your character to keep syncing.")
notify.danger(user, "Sync failed")          # message defaults to the title
notify.info(user, "Weekly report ready")
```

- Notifications appear in the user's notification menu with a badge count, so use them for anything a user should see the next time they visit Auth.
- **Each user keeps at most `NOTIFICATIONS_MAX_PER_USER`** (default 50). The oldest are dropped first, so don't use notifications as a record. Store anything you need to keep in your own model.
- **Send notifications from tasks and signals, not tight loops.** Each call is a DB write plus a cache invalidation. Notify once per outcome, not once per item.
- To also reach users outside Auth, pair a notification with a Discord DM (see `allianceauth-discordbot`). Make the notification the guaranteed channel, since not every user links Discord.

## 3. Redis: `get_redis_client` and `ItemCounter`

The Django cache API (`django.core.cache.cache`) covers get/set/incr with timeouts. Use the raw client only for what the cache API can't do: locks, sets, sorted sets, pipelines, `info()`:

```python
from redis.exceptions import LockError

from allianceauth.utils.cache import get_redis_client

redis = get_redis_client()          # the same connection Django's "default" cache uses

try:
    with redis.lock(f"yourapp-import-{corp_id}", timeout=300, blocking_timeout=0):
        run_import(corp_id)         # only one worker imports this corp at a time
except LockError:
    logger.info("Import for %s already running", corp_id)
```

A lock that isn't acquired within `blocking_timeout` raises `LockError` on entering the `with` block.

- Always fetch the client through `get_redis_client()`. It resolves the client from AA's configured cache, so your app follows whatever Redis the site uses.
- Namespace every key with your app label (`yourapp-...`), because all apps share one Redis database.
- Give every lock a `timeout`, so a crashed worker can't hold it forever.
- Use a lock for a critical section shared by different tasks or views. To stop one task running twice, use `QueueOnce`; to back off from an external API, use a cache cooldown (both in `allianceauth-tasks`).

For a counter shared across processes:

```python
from allianceauth.utils.counters import ItemCounter

pending = ItemCounter("yourapp-pending-imports", minimum=0)
pending.reset()      # initialise before first use; value() is None until then
pending.incr()
pending.decr()       # never goes below minimum
pending.value()
```

## 4. Admin-editable app configuration: django-solo

Use `app_settings.py` (see `allianceauth-app-dev`) for values the site admin sets once in `local.py`. Use a **solo singleton** for configuration that admins change at runtime in the Django admin, especially anything that references other models (corporations, groups, channels):

```python
# yourapp/models.py
from solo.models import SingletonModel

from django.db import models
from django.utils.translation import gettext_lazy as _

from allianceauth.eveonline.models import EveCorporationInfo


class YourAppConfig(SingletonModel):
    enabled_corporations = models.ManyToManyField(
        EveCorporationInfo, blank=True,
        help_text=_("Corporations whose members can use Your App"),
    )
    report_hour = models.PositiveSmallIntegerField(default=12)

    def __str__(self) -> str:
        return str(_("Your App Configuration"))

    class Meta:
        verbose_name = _("Your App Configuration")


# yourapp/admin.py
from solo.admin import SingletonModelAdmin

from django.contrib import admin

from .models import YourAppConfig


@admin.register(YourAppConfig)
class YourAppConfigAdmin(SingletonModelAdmin):
    filter_horizontal = ["enabled_corporations"]


# anywhere
config = YourAppConfig.get_solo()   # creates the row with defaults on first access
```

- `solo` is already in every AA site's `INSTALLED_APPS`, and AA depends on `django-solo`. If you import it directly, pin its major in your own `dependencies` too.
- Call `get_solo()` where you use the config, not at import time, so admin edits take effect without a restart.
- Use one singleton per app for configuration, with a clear `__str__` and `verbose_name` so it reads well in the admin.

## 5. Server-side DataTables: `DataTablesView`

For tables too large to send to the browser in one go, subclass `DataTablesView`. It handles DataTables' server-side paging, ordering, global search and per-column search for a model:

```python
# yourapp/views.py
from django.contrib.auth.mixins import LoginRequiredMixin, PermissionRequiredMixin
from django.http import HttpRequest

from allianceauth.framework.datatables import DataTablesView

from .models import Widget


class WidgetTableData(LoginRequiredMixin, PermissionRequiredMixin, DataTablesView):
    permission_required = "yourapp.basic_access"
    model = Widget
    columns = [
        # (field used for search/order, or "" for none; template file or inline template)
        ("", "yourapp/stubs/widget_icon.html"),
        ("name", "{{ row.name }}"),
        ("owner__profile__main_character__character_name", "yourapp/stubs/owner.html"),
    ]

    def get_model_qs(self, request: HttpRequest, *args, **kwargs):
        return Widget.objects.visible_to(request.user).select_related("owner__profile__main_character")
```

- **Each column is a pair:** a query path that is searchable with `__icontains`, and a template. The template is either a stub file or inline template code, and it renders with `row` in its context.
- **`get_model_qs` is the security boundary.** Filter it to what the user may see, because search runs against this queryset. Gate the view itself with the mixins shown.
- Add `select_related` / `prefetch_related` there for every relation the templates touch.
- The page template includes `bundles/datatables-2-*-bs5.html`, creates the table with `serverSide: true`, and points `ajax.url` at this view. For the template side, see `allianceauth-app-dev`.

## 6. Startup detection: `StartupCommand`

```python
from allianceauth.utils.django import StartupCommand

if not StartupCommand().is_management_command:
    warm_caches()          # skip during migrate, collectstatic, shell, ...
```

Use it in `AppConfig.ready()` for start-up work that must not run during `manage.py` commands.

## Gotchas worth knowing

- **The sentinel user is a real `User` row** (username `deleted`). Exclude it from user listings and statistics.
- **`get_main_character_from_user` returns `None` for users without a main character**, including new or orphaned accounts. Handle that before you dereference.
- **Notifications are capped and pruned.** They're messages, not storage.
- **Redis keys and locks are global to the site.** Prefix them with your app label, and always set a lock timeout.
- **`DataTablesView` returns any row `get_model_qs` yields**, so the permission filter belongs there, not in the template or in JavaScript.
