---
name: allianceauth-code-quality
description: The polish-and-review pass for AllianceAuth app code - modern, performant, readable Python 3.12+ with a small memory footprint and full IDE support. Covers backwards-compatible lazy imports with module-level __lazy_modules__ (PEP 810, a no-op before Python 3.15), type hints on every function/method/Celery task with typing-only imports under TYPE_CHECKING and quoted annotations, the celery-types __class_getitem__ snippet for typing bound tasks (self "Task") and AsyncResult, modern typing syntax (X | None, PEP 695 type aliases and generics, typing.override, Self, TypedDict), typed Django managers/QuerySets and stub packages (django-stubs, celery-types, generated ESI stubs) so autocomplete works, memory/performance habits (slots dataclasses, generators, caching), and Django ORM optimizations (select_related/prefetch_related/Prefetch, annotate/Subquery instead of per-row queries, values_list/only, QuerySet.iterator, bulk_create upserts/bulk_update, F() updates, update_fields, transaction.atomic/on_commit, indexes, assertNumQueries). Use this whenever polishing, reviewing, cleaning up, modernising or refactoring AllianceAuth or Django plugin code, adding type hints, making an IDE autocomplete properly, cutting import time or memory use, speeding up a slow page, query or task, fixing N+1 queries, or the user mentions lazy imports, __lazy_modules__, TYPE_CHECKING, type hints, typing, celery-types, stubs, mypy, pyright, "code quality", "polish", "review this code", or "make this more modern/pythonic" - even if they don't name a specific technique.
---

This is the checklist-and-patterns skill for the pass you make over code
once it works: making it start faster, use less memory, read cleanly, and
give the IDE (and type checker) everything it needs to autocomplete and catch
mistakes. Everything here runs unchanged on Python 3.12 through 3.15 - the
newer features are written so older interpreters simply ignore them.

Related skills:
- Celery task structure, `QueueOnce`, periodic tasks: `allianceauth-tasks`
- generated ESI stubs and typed ESI responses: `django-esi`
- typed static-data models: `django-sde`
- dev extras, pre-commit, pyupgrade/django-upgrade, CI: `allianceauth-packaging`
- `app_settings.py` for thresholds and limits: `allianceauth-app-dev`

## 1. Lazy imports, backwards compatible (PEP 810)

Python 3.15 adds explicit lazy imports
([PEP 810](https://peps.python.org/pep-0810/)): a lazily imported module is
bound to its name immediately but only actually loaded the first time the
name is used. That cuts import time and resident memory for every module a
worker or web process imports but rarely touches.

PEP 810 offers two spellings. The `lazy import x` keyword is a syntax error
before 3.15, so for code that still supports 3.12-3.14 use the module-level
`__lazy_modules__` list instead - older interpreters treat it as an ordinary
unused variable and import eagerly, 3.15+ makes the listed imports lazy:

```python
__lazy_modules__ = ["celery", "collections.abc", "django.http"]

import logging
from typing import TYPE_CHECKING

from celery import shared_task

from django.http import HttpRequest, HttpResponse
```

Rules:
- Put `__lazy_modules__` first, above every import (after the module
  docstring or licence header). It only affects import statements that come
  after it.
- List full dotted module names exactly as imported (`"django.http"`, not
  `"django"`). Both `import x` and `from x import y` forms are covered.
- Imports inside functions, inside `try`/`except`, and `from x import *`
  stay eager - that's by design.
- Good candidates: modules used only on some code paths or only for
  annotations (`django.http`, `collections.abc`, `celery`, `ninja`,
  `esi.stubs`, HTTP clients, `django.forms` in `admin.py`).
- Leave out modules you import *for their side effects* - signal receivers,
  hook registration, `auth_hooks`. A lazy import that is never touched
  never runs.
- Leave out `models` modules imported at runtime (yours or another app's).
  `django.setup()` imports every installed app's models while populating the
  app registry, so they are already loaded before your module is - deferring
  the import saves nothing, and model classes are module-level state other
  code expects to exist.
- Every module imported under `if TYPE_CHECKING:` is listed too (section 2),
  so the declaration stays complete if that import ever moves out of the
  block.

To measure the win, compare `python -X importtime -c "import yourapp.tasks"`
on 3.15 with and without the list (or with `-X lazy_imports=none`).

## 2. Type hints everywhere, imported lazily

Hint every function, method and task - parameters *and* return type,
including `-> None`. Hints are what give the IDE autocomplete through your
own code, and what lets a type checker catch a wrong field name before a
user does.

Names needed only for annotations are imported under `TYPE_CHECKING`, so
they cost nothing at runtime, and listed in `__lazy_modules__`:

```python
__lazy_modules__ = ["collections.abc", "esi.stubs", "eve_sde.models"]

from typing import TYPE_CHECKING

from django.db import models

if TYPE_CHECKING:
    from collections.abc import Iterator

    from esi.stubs import CharactersCharacterIdFleetGet
    from eve_sde.models import SolarSystem


def chunks[T](items: list[T], size: int) -> "Iterator[list[T]]":
    for i in range(0, len(items), size):
        yield items[i:i + size]


def fleet_system(fleet: "CharactersCharacterIdFleetGet") -> "SolarSystem | None":
    ...
```

Quote annotations that use `TYPE_CHECKING`-only names. Python 3.14 defers
annotation evaluation ([PEP 649](https://peps.python.org/pep-0649/)), but on
3.12 and 3.13 an unquoted name that isn't imported at runtime raises
`NameError` when the `def` executes. Quoting works on every version. Prefer
quoting over `from __future__ import annotations` in Django code: ninja,
pydantic and DRF read annotations at runtime and need real objects there.

Modern syntax to reach for (all 3.12+):

```python
from typing import Self, TypedDict, override

from django.db import models


type CharacterId = int                       # PEP 695 alias
type Payload = dict[str, str | int | None]


class FleetMember(TypedDict):                # typed dicts for non-ESI JSON
    character_id: CharacterId
    ship_type_id: int
    solar_system_id: int


class Tracker[T]:                            # PEP 695 generic class
    def __init__(self) -> None:
        self.items: list[T] = []

    def add(self, item: T) -> Self:
        self.items.append(item)
        return self


class Thing(models.Model):
    name = models.CharField(max_length=100)

    @override                                # checker errors if save() isn't an override
    def save(self, *args, **kwargs) -> None:
        super().save(*args, **kwargs)
```

- `X | None` over `Optional[X]`; built-in `list[int]` / `dict[str, int]`
  over `typing.List` / `typing.Dict`; `collections.abc` for `Iterable`,
  `Iterator`, `Callable`, `Sequence`.
- ESI responses are typed with the generated `esi.stubs` classes (see
  `django-esi`); other structured dicts get a `TypedDict`.
- Choices are `models.TextChoices` / `IntegerChoices`, so values are typed
  members instead of bare strings.

## 3. Typing Celery tasks

Install [celery-types](https://github.com/sbdchd/celery-types) as a dev
extra. Its stubs make `Task` and `AsyncResult` generic, which is what gives
`self.retry(...)`, `self.request`, `.delay()` and `.apply_async()` their
signatures in the IDE. Celery's runtime classes aren't subscriptable, so the
stub-side patch goes under `TYPE_CHECKING` - it never executes at runtime,
costs nothing on import, and keeps `celery` lazy:

```python
__lazy_modules__ = ["celery"]

from typing import TYPE_CHECKING

from celery import shared_task

from allianceauth.services.hooks import get_extension_logger

if TYPE_CHECKING:
    from celery import Task
    from celery.result import AsyncResult

    # https://github.com/sbdchd/celery-types
    classes = [
        Task,
        AsyncResult,
    ]

    for cls in classes:
        setattr(cls, "__class_getitem__", classmethod(lambda cls, *args, **kwargs: cls))

logger = get_extension_logger(__name__)


@shared_task(bind=True)
def update_thing(self: "Task", thing_id: int) -> None:
    """Refresh one thing, retrying on failure."""
    try:
        ...
    except ConnectionError as e:
        raise self.retry(exc=e, countdown=60) from e


@shared_task
def update_all() -> int:
    ...
```

- Bound tasks annotate `self: "Task"` (quoted, unsubscripted).
- Only list the classes you actually annotate with; add `AsyncResult` when a
  function takes or returns a result handle.
- Unbound tasks need no snippet - normal parameter and return hints are
  enough, and are what callers see through `.delay()`.

## 4. IDE support

What makes autocomplete work end to end:

- Dev extras in `pyproject.toml`: `celery-types`, `django-stubs`; a type
  checker (`mypy` with the django-stubs plugin, or `pyright`) in CI or
  pre-commit if the project wants enforcement.
- Generated ESI stubs (`django-esi`) so `client.Character.GetCharactersCharacterId(...)`
  and its result fields autocomplete.
- Typed managers and QuerySets, so methods chain with types through
  `.objects`. Django's `QuerySet` and `Manager` are subscriptable at runtime,
  so no quoting tricks are needed for the base class:

```python
# managers.py
from django.db import models


class ThingQuerySet(models.QuerySet["Thing"]):
    def active(self) -> "ThingQuerySet":
        return self.filter(active=True)


class ThingManager(models.Manager["Thing"]):
    def get_queryset(self) -> ThingQuerySet:
        return ThingQuerySet(self.model, using=self._db)

    def active(self) -> ThingQuerySet:
        return self.get_queryset().active()
```

- Docstrings on public functions and tasks - they're what the IDE shows on
  hover.

## 5. Memory and performance

Small, local changes that add up across workers:

```python
from dataclasses import dataclass


@dataclass(slots=True, frozen=True)    # no per-instance __dict__, hashable
class Point:
    system_id: int
    jumps: int
```

- **Value objects**: `@dataclass(slots=True)` (add `frozen=True` when
  immutable). Slots and `functools.cached_property` don't mix - pick one per
  class.
- **Generators over lists** when the consumer iterates once: `yield`,
  generator expressions, `sum(x.isk for x in rows)`.
- **Sets and dicts for lookups**: build `set(ids)` or `{obj.pk: obj ...}`
  once instead of `in` checks against a list inside a loop.
- Batch sizes, chunk sizes and thresholds live in `app_settings.py` so sites
  can tune them.

## 6. Django optimizations

Most slow AA pages and tasks are slow because of the number of queries or
the number of rows, not Python. Fix those first.

```python
from django.db.models import Count, OuterRef, Prefetch, Q, Subquery

# one query for pilots + their character, one for their open reports
pilots = (
    Pilot.objects
    .select_related("character")                      # FK: JOIN
    .prefetch_related(
        Prefetch("reports", queryset=Report.objects.filter(closed=False), to_attr="open_reports"),
    )
    .annotate(
        solo_kills=Count("kills", filter=Q(kills__solo=True)),
        last_kill=Subquery(
            Kill.objects.filter(pilot=OuterRef("pk"))
            .order_by("-killed_at").values("killed_at")[:1]
        ),
    )
    .only("pk", "character__character_name")
)
```

**Query count**
- `select_related` for forward FK/one-to-one (one JOINed query),
  `prefetch_related` for reverse FK and M2M (one extra query per relation).
  Use `Prefetch(queryset=..., to_attr=...)` to filter or order the related
  set without losing the prefetch.
- Per-row numbers belong in the query: `annotate()` with `Count`/`Sum` and
  `filter=Q(...)`, or `Subquery`/`OuterRef`/`Exists` for "latest X per row".
  Use `alias()` instead of `annotate()` when the value is only filtered on,
  never read.
- Fetch many objects by key in one query with `in_bulk(ids)` (returns a
  dict) or `filter(pk__in=ids)`.
- Pin query counts in tests with `assertNumQueries`; inspect plans with
  `QuerySet.explain()`.

**Row and column volume**
- `values_list("pk", flat=True)` for IDs, `values(...)` for read-only rows,
  `only(...)` / `defer(...)` for wide models (big JSON or text fields).
- `.iterator(chunk_size=2000)` to stream large result sets instead of
  caching every instance; give `chunk_size` whenever `prefetch_related` is
  also used.
- Ask the database: `.exists()` instead of `if qs:`, `.count()` instead of
  `len(qs)` when you don't need the rows, `.contains(obj)` for membership,
  `aggregate()` instead of summing in Python. If you *will* use the rows
  anyway, evaluate once and reuse the result.
- Paginate list views (`Paginator`, or server-side DataTables - see
  `allianceauth-framework-helpers`) instead of rendering every row.

**Writes**
- `bulk_create(objs, batch_size=..., update_conflicts=True,
  unique_fields=..., update_fields=...)` for upserts;
  `bulk_update(objs, fields, batch_size=...)` for changes.
- `QuerySet.update()` with `F()` expressions for set-based changes and
  atomic counters, instead of load-modify-save loops.
- `save(update_fields=[...])` when only some columns changed.
- Wrap multi-step writes in `transaction.atomic()`; use
  `select_for_update()` inside it when concurrent workers may touch the same
  rows. Send follow-up tasks with `transaction.on_commit(...)` so workers
  never see uncommitted data.

**Schema**
- Index the columns you filter and order by: `db_index=True`, or
  `Meta.indexes` (composite and partial `models.Index(fields=..., condition=Q(...))`).
- Unique constraints in `Meta.constraints` double as indexes and as the
  `unique_fields` target for bulk upserts.

**Tasks and views**
- Pass primary keys to Celery tasks, not model instances, and re-fetch
  inside the task.

## 7. Readability

- Early returns and guard clauses over nested `if`s.
- `match` when branching on the shape or type of a value; `if`/`elif` for
  plain comparisons.
- f-strings for building strings, but `%s` arguments in logger calls
  (`logger.info("Updated %s", pk)`) so formatting only happens when the
  record is emitted.
- Names that say what the value is (`character_ids`, not `ids2`); constants
  in `UPPER_CASE`.
- `noqa` comments always name the code: `# noqa: F401`.
- Keep functions short enough that their hints describe them; push logic
  onto models and managers so tasks and views stay thin.

## 8. Polish / review checklist

Run through this before pushing:

- [ ] Every function, method and task has parameter and return hints.
- [ ] Annotation-only imports are under `TYPE_CHECKING`, quoted where used,
      and listed in `__lazy_modules__`.
- [ ] `__lazy_modules__` sits above the imports and covers rarely used or
      heavy modules, but no side-effect imports and no runtime `models`
      imports.
- [ ] Bound Celery tasks use `self: "Task"` with the celery-types snippet;
      `celery-types` and `django-stubs` are dev extras.
- [ ] ESI payloads use `esi.stubs` types; other dict payloads use `TypedDict`.
- [ ] No N+1 queries (`select_related`/`prefetch_related`/`annotate`),
      pinned with `assertNumQueries`; large loops use `.iterator()`,
      `values_list` or bulk operations.
- [ ] Filtered/ordered columns are indexed; multi-step writes are atomic and
      enqueue tasks with `on_commit`.
- [ ] Limits and batch sizes come from `app_settings.py`.
- [ ] Modern syntax: `X | None`, built-in generics, `type` aliases,
      `@override` on overrides.
- [ ] `pre-commit run --all-files` passes (pyupgrade and django-upgrade will
      catch most leftover legacy syntax - see `allianceauth-packaging`).
