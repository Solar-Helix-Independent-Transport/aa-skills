---
name: allianceauth-tasks
description: How to write Celery background tasks the AllianceAuth way - tasks.py conventions, @shared_task, required logging via get_extension_logger, periodic task registration through CELERYBEAT_SCHEDULE or a self-installing management command against django_celery_beat's PeriodicTask/CrontabSchedule models, offset_cron() load-spreading, QueueOnce for preventing duplicate concurrent runs, task priority, cache-backed cooldowns for rate-limiting outbound calls to external APIs, and choosing chain() vs group() when fanning a task out across many entities. Use this whenever building or modifying an AllianceAuth app that needs to do work outside the request/response cycle, or the user mentions "celery task", "shared_task", "background job", "periodic task", "celery beat", "periodic task admin", "run this every hour/day", "rate limit a webhook", "chain vs group", or asks how to make something run asynchronously in AllianceAuth - even if they don't name Celery explicitly.
---

AllianceAuth apps constantly need to do work that's too slow for a
request/response cycle, or that needs to recur on a schedule - fetching
character data, running a bulk import, refreshing something from a
third-party API. Celery is AA's mechanism for all of this, and every app
follows the same conventions so that tasks show up consistently in the
site's Celery monitoring and logs regardless of which app they came from.

Related skills:
- distributed locks and cross-worker counters on Redis: `allianceauth-framework-helpers`
- ESI calls, their error limit and `rate_limited_task`: `django-esi`
- type-hinting tasks (`self: "Task"`, celery-types) and lazy imports: `allianceauth-code-quality`

## 1. Structuring a Celery task

Every AA app follows the same layout, spelled out in AA's own Celery FAQ
(`docs/development/tech_docu/celery.md`):

- Tasks live in the app's `tasks.py`.
- Every task function gets `@shared_task` (not `@app.task` - apps don't own
  their own Celery app instance).
- `tasks.py` stays slim: push real logic into model/manager methods, the same
  way views are kept slim by pushing logic into models. The task function's
  job is orchestration - fetch the object, call the method, handle/log
  failure.
- Every task logs its start and any error, via `get_extension_logger`, not
  bare `logging.getLogger`.

```python
from celery import shared_task
from allianceauth.services.hooks import get_extension_logger

logger = get_extension_logger(__name__)

@shared_task
def example() -> None:
    logger.info('example task started')
```

`get_extension_logger(name)` (`allianceauth/services/hooks.py`) returns a
child of the `extensions` logger - `logging.getLogger('extensions.' + name)`
- inheriting whatever level the site configured for the `extensions` logger
family, so an admin can turn up logging for all third-party apps in one
setting without touching AA's own core loggers. Call it with `__name__` at
module scope, same as a normal logger.

A task is invoked with `.delay()` for fire-and-forget, or `.apply_async()`
when you need `priority=`, `countdown=`, or `eta=`:

```python
from .tasks import example
example.delay()
```

## 2. Worked example: fetch, update, retry

This is the shape most task-writing questions boil down to. Real AA code
(`allianceauth/services/modules/teamspeak3/tasks.py`,
`allianceauth/services/modules/discourse/tasks.py`) keeps the retryable logic
in the task and pushes the actual work onto the model, exactly per the FAQ's
"tasks stay slim" rule:

```python
# yourapp/tasks.py
__lazy_modules__ = ["celery"]

from typing import TYPE_CHECKING

from celery import shared_task

from allianceauth.services.hooks import get_extension_logger

from .models import ImportJob

if TYPE_CHECKING:
    from celery import Task

    # https://github.com/sbdchd/celery-types
    classes = [
        Task,
    ]

    for cls in classes:
        setattr(cls, "__class_getitem__", classmethod(lambda cls, *args, **kwargs: cls))

logger = get_extension_logger(__name__)


@shared_task(bind=True)
def run_import(self: "Task", job_pk: int) -> None:
    """Run an import job, retrying on failure."""
    job = ImportJob.objects.get(pk=job_pk)
    logger.info("Starting import job %s for user %s", job_pk, job.user)
    try:
        result = job.run()  # the actual logic lives on the model
    except Exception as e:
        logger.exception("Import job %s failed", job_pk)
        raise self.retry(exc=e, countdown=60 * 10) from e

    logger.info("Import job %s completed: %s", job_pk, result)
```

### Fanning out over many entities: `chain()` vs `group()`

A common shape is one task per character/corp/entity, fanned out from a
parent task. Celery gives you `group()` and `chain()` for this and they solve
different problems:

- **`group()`** runs the fanned-out tasks in parallel. Reach for it when the
  calls are independent and whatever's on the other end can take concurrent
  load - your own DB, or a generously-rate-limited API.
- **`chain()`** (or any other one-at-a-time/serialized approach) deliberately
  runs the tasks one after another instead of in parallel. Reach for it when
  you specifically want to avoid slamming a rate-limited external API - ESI
  being the obvious example in this ecosystem - with a burst of concurrent
  requests; running sequentially is inherently gentler on a shared rate limit
  than firing everything at once.

Pick based on whether concurrency is safe for the target, not by default -
neither is generally "better" than the other.

## 3. Periodic tasks

AA uses `django_celery_beat`'s scheduler under the hood. There are two ways
for an app to register a recurring task; neither is the default or the more
common choice - pick based on whether the schedule should be fixed and
visible in code, or editable at runtime by whoever administers the site.

### Option A: `CELERYBEAT_SCHEDULE` in settings

A `CELERYBEAT_SCHEDULE` entry in Django settings, not a decorator on the task
itself. Because that setting lives in the *installing site's* `local.py`, not
your app's code, the convention is to document the entry in your app's
README/install docs and let the admin paste it in - the task itself is a
completely ordinary `@shared_task`.

```python
# in the site's local.py, added by the admin per the app's install instructions
from celery.schedules import crontab

CELERYBEAT_SCHEDULE['yourapp_update_all'] = {
    'task': 'yourapp.tasks.update_all',
    'schedule': crontab(minute='0', hour='*/6'),
    'apply_offset': True,
}
```

- The dict key is a free-choice schedule-entry name; convention is
  `<app>_<task>`.
- `'task'` is the fully-qualified dotted path to the task function.
- `'apply_offset': True` runs the task through AA's `allianceauth.crontab`
  offset system, which adds a random-but-install-stable delay so that
  thousands of AA installs on the same crontab (e.g. `0 * * * *`) don't all
  hammer the same external service (typically ESI) in the same second. Use it
  for anything that calls out to a third-party API on a schedule; skip it for
  purely-local periodic housekeeping.

AA's own core schedule (`allianceauth/project_template/project_name/settings/base.py`)
follows exactly this shape - e.g. `run_model_update` (ESI character/corp/
alliance refresh, every 6h, offset) and `check_all_character_ownership`
(every 4h, offset) - good real examples to imitate.

Changing the schedule later means editing `local.py` and restarting the
Celery beat process - simple and declarative, but not something an admin can
tweak on the fly.

### Option B: self-install into the DB from a management command

This is the other legitimate option, not a replacement for Option A: a dev
can choose this way because it's more flexible, since the schedule then lives
as a row in `django_celery_beat`'s `CrontabSchedule`/`PeriodicTask` tables
instead of in a settings file. Once it's there, an admin can edit the
interval, disable the task, or delete it entirely from Django admin's
"Periodic Tasks" screen - no code change, no settings edit, no restart. The
trade-off is visibility: the schedule isn't sitting in `local.py` where
anyone reading site settings would see it at a glance.

Ship a management command that installs (or updates) the task idempotently,
and tell the admin to run it once - typically as part of your app's install
instructions, alongside `migrate`:

```python
# yourapp/management/commands/yourapp_install_periodic_task.py
from celery.schedules import crontab

from django.core.management.base import BaseCommand

from django_celery_beat.models import CrontabSchedule, PeriodicTask

from allianceauth.crontab.utils import offset_cron


class Command(BaseCommand):
    help = "Install or update yourapp's periodic task in django-celery-beat"

    def handle(self, *args, **options) -> None:
        # same offset system Option A uses via 'apply_offset': True
        offset = offset_cron(crontab(minute='0', hour='*/6'))

        schedule, _ = CrontabSchedule.objects.get_or_create(
            minute=offset._orig_minute,
            hour=offset._orig_hour,
            day_of_week=offset._orig_day_of_week,
            day_of_month=offset._orig_day_of_month,
            month_of_year=offset._orig_month_of_year,
        )

        task, created = PeriodicTask.objects.update_or_create(
            name='yourapp: update all',  # PeriodicTask.name is unique - safe idempotency key
            defaults={
                'task': 'yourapp.tasks.update_all',
                'crontab': schedule,
                'enabled': True,
            },
        )

        self.stdout.write(self.style.SUCCESS(
            f"{'Installed' if created else 'Updated'} periodic task "
            f"'{task.name}' (every 6h, offset applied). An admin can adjust, "
            "disable, or delete it under Django admin -> Periodic Tasks "
            "without touching code or local.py."
        ))
```

Some apps pair this with a second, trigger-now command for manual testing -
call the task function directly (`update_all()`), not `.delay()` or
`.apply_async()`, so it runs synchronously in the command's own process and
is easy to debug:

```python
# yourapp/management/commands/yourapp_run_update_now.py
from django.core.management.base import BaseCommand

from yourapp.tasks import update_all


class Command(BaseCommand):
    help = "Run yourapp's update_all task immediately, in-process"

    def handle(self, *args, **options) -> None:
        update_all()
```

## 4. Rate-limiting outbound calls with a cache-backed cooldown

For calls to external, non-ESI APIs - webhooks, third-party services - that
enforce their own rate limits. This is a separate concern from django-esi's
built-in ESI rate-limit handling, which belongs to its own skill; don't
duplicate that logic here.

The pattern: before making the outbound call, check a Django cache key
derived from the destination for an active cooldown. If the service responds
with a rate-limit error, read its retry-after value (a header or a body
field, depending on the service - check whichever the target actually
provides) and write a cooldown into cache for that duration, then self-retry
via `self.retry(countdown=...)`. Because the cooldown lives in shared cache
rather than on the task instance, every worker and every concurrent task
instance hitting that same destination sees it and backs off together - no
global lock needed to coordinate across workers.

```python
import hashlib

import requests

from celery import shared_task

from django.core.cache import cache

from allianceauth.services.hooks import get_extension_logger

logger = get_extension_logger(__name__)


def _cooldown_key(url: str) -> str:
    return f"yourapp-cooldown-{hashlib.sha256(url.encode()).hexdigest()}"


# "Task" comes from the TYPE_CHECKING block shown in section 2
@shared_task(bind=True, max_retries=None)
def send_webhook(self: "Task", url: str, payload: dict) -> None:
    """POST to an external webhook, respecting its own rate limit."""
    cooldown = cache.get(_cooldown_key(url))
    if cooldown:
        logger.info("Cooldown active for %s, retrying in %ss", url, cooldown)
        raise self.retry(countdown=cooldown)

    response = requests.post(url, json=payload, timeout=10)

    if response.status_code == 429:
        retry_after = int(response.headers.get("Retry-After", 60))
        cache.set(_cooldown_key(url), retry_after, timeout=retry_after)
        logger.warning("%s rate-limited us, backing off %ss", url, retry_after)
        raise self.retry(countdown=retry_after)

    response.raise_for_status()
```

- `max_retries=None` because the retry count is bounded by the external
  service's own cooldown, not a fixed number of attempts.
- Hashing the URL into the cache key keeps it short and stable regardless of
  how the destination URL is shaped.
- `Retry-After` is shown here as a header since that's the common case, but
  some services put the wait time in the response body instead - read
  whatever the target actually sends, and fall back to a sane default
  (as above) when it's missing.

## Gotchas worth knowing

- **A task without `@shared_task` is just a function.** Calling `.delay()` on
  a plain function raises `AttributeError` - but the sneakier failure mode is
  forgetting the decorator on a function that's only ever called directly
  (`example()` instead of `example.delay()`), in which case it silently runs
  synchronously and blocks the request instead of backgrounding.
- **`CELERYBEAT_SCHEDULE` entries only take effect on sites that add them.**
  Your app's periodic task will never fire unless the installing admin copies
  the schedule entry into their `local.py` - this is unlike Django's own
  `INSTALLED_APPS` autodiscovery. Document it clearly in your install
  instructions, and don't assume a periodic task "just works" after
  `pip install`.
- **`base=QueueOnce`** (`from allianceauth.services.tasks import QueueOnce`)
  prevents two instances of the same task from running concurrently - useful
  for per-user sync tasks (see `discourse.tasks.update_groups` and
  `teamspeak3.tasks.update_groups`) where a duplicate queued run would just
  race the first one. It's not needed for stateless one-shot tasks.
  Choosing a coordination tool: `QueueOnce` de-duplicates a *task*; a Redis
  lock (`get_redis_client().lock(...)`, see `allianceauth-framework-helpers`)
  guards a *critical section* shared by different tasks or views; a cache
  cooldown (§4) backs off from an *external API*.
- **`priority=` needs `apply_async()`, not `delay()`.** AA reserves priority 0
  for core, uses 5 as the default, and asks apps not to reach for 1-4 without
  good reason - a flood of high-priority app tasks starves everyone else's
  queue, including AA's own.
