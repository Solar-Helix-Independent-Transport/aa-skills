---
name: allianceauth-smart-filters
description: How to write smart filters - the pass/fail checks an AllianceAuth app provides to Secure Groups (securegroups) and Auth Reports (authstats) through the secure_group_filters hook. Covers the filter model contract (name, description, process_filter, audit_filter, process_field), a reusable base modelled on corptools' UserFilterBase/ScopedFilterBase/FilterResult, bulk evaluation with no per-user queries, reversed_logic and why missing data must always fail, scoping to main/alts/corps/alliances, message formatting and escaping, admin and hook registration, report-only fields, running filters from code, migrating legacy filters, and testing. Use this whenever adding, changing, reviewing or debugging a filter or report field, or the user mentions secure groups, securegroups, smart filter, smart group, auto group, auth reports, authstats, secure_group_filters, audit_filter, process_filter, process_field, or asks to put users in a group or show a report column based on their app's data.
---

A **smart filter** is a Django model whose rows are admin-configured checks: "has at least 100 points", "main has been in corp 30 days". Your app defines the model and registers it with one hook. Two apps consume it:

| Consumer | Package / app label | Uses a filter to |
| --- | --- | --- |
| **Secure Groups** | `allianceauth-securegroups` / `securegroups` | Decide who may join, stay in, or be auto-added to a group |
| **Auth Reports** | `allianceauth-auth-stats` / `authstats` | Fill one report column with a pass/fail and a message per user |

Write one filter and both can use it. Neither needs to be a dependency: filters are duck-typed, and if neither app is installed the hook is simply never called.

The stakes differ from an ordinary view. A filter that wrongly returns `False` **removes people from groups**, and one that wrongly returns `True` **gives them access**. Most of this skill is about getting "we don't know" right.

## 1. The contract

| Member | Called by | Must |
| --- | --- | --- |
| `name`, `description` fields | Both | Exist. `description` is what users see as the requirement; `name` is for admins |
| `audit_filter(users)` | Secure Groups; Auth Reports as a fallback | Return `{user_id: {"check": bool, "message": str or int}}` for **every** user passed in |
| `process_filter(user)` | Secure Groups, when `audit_filter` raises or misses a user; expression filters | Return a bool and never raise |
| `process_field(users)` | Auth Reports, in preference to `audit_filter` | Same shape as `audit_filter`. Override it to word the message for a report (§3) |

- `users` may be a queryset **or a list**. Don't call queryset methods on it without converting.
- Secure Groups passes chunks of 150 users. Auth Reports passes the whole corp, alliance or group at once.
- **Filters never make network calls.** They run for thousands of users, inside tasks and page loads. Fetch ESI data in your own Celery tasks and have the filter read your tables.

### Simple filter, or the base classes?

**For one simple check, you don't need the rest of this machinery.** A plain model with `name`, `description`, `process_filter` and `audit_filter` is enough. Secure Groups' [THRID_PARTY.md](https://github.com/Solar-Helix-Independent-Transport/allianceauth-secure-groups/blob/main/THRID_PARTY.md) (that is how the filename is spelled) walks through a complete one, "has an alt in this corp", with its admin and hook.

Use the base classes below when you want any of: reversed logic, main/alt/corp/alliance scoping, "no data" kept apart from "failed", or several filters in one app. The sections on messages, registering and gotchas apply either way.

## 2. The base classes

Copy this into your app. It is the shape corptools moved all of its filters to. Copy it rather than importing it from corptools or securegroups, which would make them hard dependencies.

Subclasses only answer "what is true for these users?". The base handles inversion, missing data, disabled modules and the three entry points, so they can't disagree with each other.

```python
# yourapp/smart_filters.py
from collections import defaultdict
from dataclasses import dataclass

from django.contrib.auth.models import User
from django.db import models
from django.db.models import F

from allianceauth.authentication.models import CharacterOwnership
from allianceauth.eveonline.models import EveAllianceInfo, EveCorporationInfo
from allianceauth.services.hooks import get_extension_logger

from . import app_settings

logger = get_extension_logger(__name__)


@dataclass(frozen=True)
class FilterResult:
    """One user's outcome. passed=None means there was no data to judge."""
    passed: bool | None
    message: str | int = ""


class CharacterScope(models.TextChoices):
    ALL = "all", "All characters"
    MAIN = "main", "Main character only"
    ALTS = "alts", "Alts only (exclude main)"


class UserFilterBase(models.Model):
    """
    Subclasses implement evaluate(users) -> {user_id: FilterResult} in bulk.
    Anyone left out, or with passed=None, is "no data" and always fails,
    whatever reversed_logic says.
    """
    no_data_message = "No Data"
    # app_settings flags this filter's data depends on
    required_modules: tuple[str, ...] = ()

    name = models.CharField(max_length=500)
    description = models.CharField(max_length=500)
    reversed_logic = models.BooleanField(
        default=False,
        help_text="Invert the result. Users with no data always fail.")

    class Meta:
        abstract = True

    def __str__(self):
        return f"{self.name}: {self.description}"

    @classmethod
    def is_available(cls) -> bool:
        return all(getattr(app_settings, flag, False)
                   for flag in cls.required_modules)

    def evaluate(self, users) -> dict[int, FilterResult]:
        raise NotImplementedError("Subclasses must implement evaluate()")

    def audit_filter(self, users):
        users = list(users)
        if self.is_available():
            results, no_data = self.evaluate(users), self.no_data_message
        else:
            results, no_data = {}, "Module Disabled"

        output = defaultdict(lambda: {"message": no_data, "check": False})
        for u in users:
            result = results.get(u.id)
            if result is None or result.passed is None:
                output[u.id] = {
                    "message": (result and result.message) or no_data,
                    "check": False}
            else:
                output[u.id] = {
                    "message": result.message,
                    "check": result.passed != self.reversed_logic}
        return output

    def process_field(self, users):
        return self.audit_filter(users)

    def process_filter(self, user: User) -> bool:
        try:
            return self.audit_filter([user])[user.id]["check"]
        except Exception:
            logger.exception("%s failed for %s", self, user)
            return False


class ScopedFilterBase(UserFilterBase):
    """
    Adds admin options for which of a user's characters count. Subclasses
    implement evaluate_ownerships(users, ownerships) instead of evaluate().
    """
    character_scope = models.CharField(
        max_length=4, choices=CharacterScope.choices,
        default=CharacterScope.ALL,
        help_text="Which of the user's characters are checked.")
    corps_filter = models.ManyToManyField(
        EveCorporationInfo, blank=True,
        related_name="%(app_label)s_%(class)s_scope",
        help_text="Only check characters in these corporations. Blank for all.")
    alliances_filter = models.ManyToManyField(
        EveAllianceInfo, blank=True,
        related_name="%(app_label)s_%(class)s_scope",
        help_text="Only check characters in these alliances. Blank for all.")

    class Meta:
        abstract = True

    def scoped_ownerships(self, users):
        co = CharacterOwnership.objects.filter(user__in=users)
        main_id = F("user__profile__main_character__character_id")
        if self.character_scope == CharacterScope.MAIN:
            co = co.filter(character__character_id=main_id)
        elif self.character_scope == CharacterScope.ALTS:
            # Without the isnull guard a user with no main loses every
            # character, as SQL comparisons with NULL are never true.
            co = co.exclude(
                user__profile__main_character__isnull=False,
                character__character_id=main_id)
        if self.pk is None:
            return co  # Unsaved instances can't read their M2Ms.
        corp_ids = list(
            self.corps_filter.values_list("corporation_id", flat=True))
        if corp_ids:
            co = co.filter(character__corporation_id__in=corp_ids)
        alliance_ids = list(
            self.alliances_filter.values_list("alliance_id", flat=True))
        if alliance_ids:
            co = co.filter(character__alliance_id__in=alliance_ids)
        return co

    def evaluate(self, users):
        return self.evaluate_ownerships(users, self.scoped_ownerships(users))

    def evaluate_ownerships(self, users, ownerships) -> dict[int, FilterResult]:
        raise NotImplementedError(
            "Subclasses must implement evaluate_ownerships()")
```

Pick the base by what the check is about:

- **`ScopedFilterBase`**: looks across a user's characters (assets, skills, points, roles).
- **`UserFilterBase`**: judges the account or only the main (time in corp, has a linked service, no overdue invoices).

## 3. Writing a filter

```python
# yourapp/models.py
from collections import defaultdict

from django.db import models
from django.db.models import Sum
from django.utils.html import format_html_join
from django.utils.safestring import mark_safe

from allianceauth.eveonline.models import EveCharacter

from .smart_filters import FilterResult, ScopedFilterBase


class Contribution(models.Model):
    character = models.ForeignKey(
        EveCharacter, on_delete=models.CASCADE, related_name="+")
    points = models.IntegerField()


class ContributionFilter(ScopedFilterBase):
    """In-scope characters have at least min_points between them."""
    no_data_message = "No Contribution Data"
    required_modules = ("YOURAPP_CONTRIBUTIONS_MODULE",)

    min_points = models.PositiveIntegerField(default=100)

    class Meta:
        verbose_name = "Smart Filter: Contribution Points"
        verbose_name_plural = verbose_name

    def evaluate_ownerships(self, users, ownerships):
        rows = Contribution.objects.filter(
            character__in=ownerships.values("character")
        ).values_list(
            "character__character_ownership__user_id",
            "character__character_name",
        ).annotate(total=Sum("points")).order_by("character__character_name")

        users_chars = defaultdict(list)  # user_id -> [(name, points)]
        for user_id, name, points in rows:
            users_chars[user_id].append((name, points))

        return {
            user_id: FilterResult(
                sum(points for _, points in chars) >= self.min_points,
                format_html_join(mark_safe("<br>"), "{}: {}", chars))
            for user_id, chars in users_chars.items()
        }
```

**One query for all users, then group in Python.** Never loop over `users` running queries. Pass `ownerships.values("character")` as a subquery, and get back to the user through `character__character_ownership__user_id`.

### No data, fail, or pass?

This is the decision that matters most in every filter. Return:

- **Nothing for that user** (or `FilterResult(None, "Token Expired")` for a specific message) when you **can't judge** them: data never pulled, no characters in scope, or the filter has nothing configured. They fail even when reversed. Otherwise a "has NOT got X" filter passes everyone who never registered.
- **`FilterResult(False, ...)`** when the data exists and they don't meet the check. Reversing makes this a pass.
- **`FilterResult(True, ...)`** when they meet it, including "nothing to check" cases that should pass, such as a user with no Directors in an "all my Directors' corps are audited" filter.

An empty table usually can't tell "pulled, found nothing" from "never pulled". If your app records when a character's data was last updated, use that to decide who has data, and return a real `False` for users with data but no matching rows. corptools checks its `update_timestamps` for exactly this.

If an admin genuinely needs no data to pass, add an explicit `no_data_pass` option for that one filter instead of changing the base.

### Messages

Both apps render messages as **HTML**, and Secure Groups' audit page also puts them inside a `title="..."` attribute.

- **Escape names and any other text you didn't write**: `format_html`, `format_html_join`, `escape`. The separator needs `mark_safe("<br>")`, or `format_html_join` escapes it too.
- Use plain text and `<br>` only. Tags with quoted attributes break the audit page. Messages also go to Discord and Auth notifications, where markup shows as text.
- Put the useful number or name in it: "42 Days Ago" or the list of failing characters. It is the only explanation a user gets for losing a group.
- For a count, return an `int`. Auth Reports formats numbers for the viewer's locale and sorts them as numbers.

### A different message for reports

`audit_filter` messages are mostly read by **the user**, who wants to know why they failed. `process_field` messages are read by **leadership**, scanning a column of many users, who want something short and sortable. The base returns the same message for both. Override `process_field` when they should differ:

```python
    # in ContributionFilter
    def process_field(self, users):
        """Users see points per character, reports show one sortable total."""
        output = self.audit_filter(users)
        if self.is_available():
            totals = Contribution.objects.filter(
                character__in=self.scoped_ownerships(users).values("character")
            ).values_list(
                "character__character_ownership__user_id"
            ).annotate(total=Sum("points"))
            for user_id, total in totals:
                output[user_id]["message"] = total
        return output
```

Start from `audit_filter` and change only `message`, never `check`, so a report can't show a pass for someone the group would remove. Don't use `process_filter` for this: it returns only a bool, so it has no message.

## 4. Registering

```python
# yourapp/auth_hooks.py
from allianceauth import hooks

from . import models


@hooks.register("secure_group_filters")
def filters():
    return [f for f in [models.ContributionFilter] if f.is_available()]
```

```python
# yourapp/admin.py
from django.apps import apps
from django.contrib import admin

from . import models


class ScopedFilterAdmin(admin.ModelAdmin):
    autocomplete_fields = ["corps_filter"]
    # AA's EveAllianceInfoAdmin searches a field that doesn't exist, which
    # breaks autocomplete for alliances, so use the plain picker.
    filter_horizontal = ["alliances_filter"]


class ContributionFilterAdmin(ScopedFilterAdmin):
    list_display = ["__str__", "min_points", "character_scope", "reversed_logic"]


# No use to an admin without something to consume them.
if apps.is_installed("securegroups") or apps.is_installed("authstats"):
    if models.ContributionFilter.is_available():
        admin.site.register(models.ContributionFilter, ContributionFilterAdmin)
```

```python
# yourapp/app_settings.py
from django.conf import settings

YOURAPP_CONTRIBUTIONS_MODULE = getattr(
    settings, "YOURAPP_CONTRIBUTIONS_MODULE", True)
```

Then `makemigrations`, `migrate`, and restart Auth. Both consumers read the hook once per process, at startup.

When an admin saves a new filter, each app adds it to its own catalog through a `post_save` signal: `SmartFilter` in Secure Groups and `ReportDataSource` in Auth Reports. Admins then pick it for a Smart Group (with a per-filter grace period, 5 days by default) or a Report field.

**The signal only fires on creation.** Filters created before the hook was registered, before the consumer was installed, or in a data migration are not catalogued, and re-saving them doesn't help:

- Auth Reports: run `python manage.py reports_sync_filters`.
- Secure Groups has no sync command. Recreate the filter in the admin, or add the row in a shell:

```python
from django.contrib.contenttypes.models import ContentType
from securegroups.models import SmartFilter

for f in ContributionFilter.objects.all():
    SmartFilter.objects.get_or_create(
        content_type=ContentType.objects.get_for_model(f), object_id=f.pk)
```

## 5. Report-only fields

For a column that isn't a pass/fail check, such as a table of alts, define **only** `process_field(users)` along with `name` and `description`, and register it on the same hook. Auth Reports will use it.

It still appears in the Secure Groups catalog, where it **fails everyone** because it has no `audit_filter`. Name it "Report Field: ..." so admins can tell, or add the other two methods if it makes sense as a check.

## 6. Running filters from your own code

Any filter can be run directly, including other apps' and unsaved ones built in code:

```python
_filter = ContributionFilter(name="x", description="y", min_points=50)
results = _filter.audit_filter(users)
passed = [u for u in users if results[u.id]["check"]]
```

Use `audit_filter` for more than one user. For another app's filter, guard the import with `apps.is_installed(...)`. Secure Groups' own "Smart Filter: Expression" already combines two filters with and/or/xor, so don't build that yourself.

## 7. Moving a legacy filter to the base

1. Turn the body of `audit_filter` into `evaluate`/`evaluate_ownerships`, delete `process_filter`, and drop any hand-written inversion.
2. Check what users with no data used to get. Old filters often passed them when reversed. They will now fail, and can lose groups, so say so in the changelog.
3. Replace old options like `main_only` with `character_scope` in **one migration**: `AddField`, `RunPython` to copy the setting, then `RemoveField`. Without the `RunPython`, every configured filter silently widens to all characters:

```python
def main_only_to_scope(apps, schema_editor):
    Filter = apps.get_model("yourapp", "ContributionFilter")
    Filter.objects.filter(main_only=True).update(character_scope="main")
```

4. Keep the model's name. Both catalogs point at it by content type, so a new model means every group and report has to be set up again.

## 8. Testing

Both entry points must agree, no data must fail both ways round, and queries must not grow with users:

```python
# yourapp/tests/test_filters.py
from django.contrib.auth.models import User

from allianceauth.authentication.models import CharacterOwnership
from allianceauth.eveonline.models import EveCharacter
from allianceauth.tests.auth_utils import AuthUtils
from allianceauth.utils.testing import NoSocketsTestCase

from yourapp.models import Contribution, ContributionFilter


class TestContributionFilter(NoSocketsTestCase):
    @classmethod
    def setUpTestData(cls):
        cls.next_id = 1000
        cls.high = cls.make_user("high", [80, 40])  # main, then alts
        cls.low = cls.make_user("low", [10])
        cls.nodata = cls.make_user("nodata", [None])
        cls.nochars = cls.make_user("nochars", [])

    @classmethod
    def make_user(cls, name, points):
        user = AuthUtils.create_user(name)
        for i, p in enumerate(points):
            cls.next_id += 1
            char = EveCharacter.objects.create(
                character_id=cls.next_id, character_name=f"{name} {i}",
                corporation_id=2001, corporation_name="Corp",
                corporation_ticker="CORP")
            CharacterOwnership.objects.create(
                user=user, character=char, owner_hash=f"hash{cls.next_id}")
            if i == 0:
                user.profile.main_character = char
                user.profile.save()
            if p is not None:
                Contribution.objects.create(character=char, points=p)
        return user

    def make_filter(self, **kwargs):
        return ContributionFilter.objects.create(
            name="Points", description="Has points", **kwargs)

    def passing(self, _filter):
        """Usernames that pass, checking both entry points agree."""
        users = User.objects.all()
        bulk = _filter.audit_filter(users)
        for user in users:
            self.assertEqual(
                _filter.process_filter(user), bulk[user.id]["check"], user)
        return {u.username for u in users if bulk[u.id]["check"]}

    def test_threshold(self):
        self.assertEqual(self.passing(self.make_filter()), {"high"})

    def test_reversed_never_passes_no_data(self):
        self.assertEqual(
            self.passing(self.make_filter(reversed_logic=True)), {"low"})

    def test_scope(self):
        self.assertEqual(self.passing(
            self.make_filter(min_points=50, character_scope="main")), {"high"})
        self.assertEqual(self.passing(
            self.make_filter(min_points=50, character_scope="alts")), set())

    def test_message_is_escaped(self):
        EveCharacter.objects.filter(character_name="low 0").update(
            character_name="<b>low</b>")
        result = self.make_filter().audit_filter([self.low, self.high])
        self.assertEqual(
            result[self.low.id]["message"], "&lt;b&gt;low&lt;/b&gt;: 10")
        self.assertEqual(
            result[self.high.id]["message"], "high 0: 80<br>high 1: 40")

    def test_queries_do_not_grow_with_users(self):
        _filter = self.make_filter()
        for users in ([self.high], [self.high, self.low, self.nodata]):
            with self.assertNumQueries(3):  # corp scope, alliance scope, data
                _filter.audit_filter(users)
```

## Gotchas worth knowing

- **Leaving a user out of a plain dict is worse in Auth Reports than in Secure Groups.** Secure Groups falls back to `process_filter` for that user. Auth Reports hits a `KeyError` and abandons the rest of the column, for every user after them. Return a `defaultdict` whose default is a fail, as the base does: `defaultdict(lambda: {"message": "No Data", "check": False})`. Anyone you miss then gets a safe answer in both apps.
- **A filter with only `process_filter` shows nothing in Auth Reports**, and makes Secure Groups check users one at a time.
- **Turning a module off fails everyone**, with "Module Disabled". Removing the filter from the hook only stops new ones being catalogued; groups already using it start removing members, after any grace period. Tell admins to take it out of their Smart Groups first.
- **An expression filter's `negate_result` passes users with no data**, because it only sees `False`. To invert safely, tick `reversed_logic` on the filter itself.
- **Deleting a filter that a Smart Group still uses can break that group's updates.** If the `SmartFilter` row outlives the filter (Secure Groups' cleanup can miss it, and uninstalling your app skips it), the update task crashes. Remove it from Smart Groups and delete the leftover "Error: ..." row from the Smart Filter Catalog.
- **Give filter models names unique to your app.** Secure Groups' cleanup looks filters up by model name without the app, so two apps' `ActivityFilter` can collide.
- **In tests, that `defaultdict` can hide mistakes.** Looking up a user you never passed in returns a normal "No Data" fail. Check the message, not just `check`.
- **To see which filters are slow**, run `python manage.py securegroups_filter_timing` after a group update.
