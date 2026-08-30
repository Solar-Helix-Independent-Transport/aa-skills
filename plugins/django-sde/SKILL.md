---
name: django-sde
description: How to use django-eve-sde (PyPI package django-eveonline-sde, Python import path eve_sde) to query EVE Online's Static Data Export (SDE) from Django models - solar systems, regions, item types, blueprints, dogma attributes/effects, corporation roles, skill plans, sovereignty upgrades, and freelance job schemas, all pre-loaded and kept in sync by the app's own management command and periodic task. Use this whenever building or modifying a Django/AllianceAuth app that needs static EVE Online reference data (as opposed to live character/corp data, which is django-esi's job), or the user mentions the SDE, static data export, solar system lookups, item types, blueprint materials, dogma attributes, corp roles, skill plans, eve_sde, or django-eve-sde - even if they just say something like "look up this ship's meta group" or "what does this blueprint need to build" without naming the library. Works standalone without AllianceAuth, and integrates opportunistically when it's present.
---

django-eve-sde turns CCP's Static Data Export - a multi-gigabyte dump of
JSONL files covering every solar system, item type, blueprint, and dogma
attribute in EVE - into ordinary Django models with foreign keys already
resolved and translations already normalized into columns. Parsing SDE JSONL
by hand means re-solving problems this app has already solved: file
dependency ordering (types before blueprints before dogma), multi-language
field handling, build-version tracking, and keeping a local copy in sync as
CCP ships new builds after downtime. Reach for it any time an app needs to
look up "what is this thing" about EVE Online, rather than "what is this
character/corp doing right now" (that's django-esi's territory).

## 1. Installation & required settings

```
pip install django-eveonline-sde
```

`modeltranslation` (a dependency, used to store one DB column per language)
must be the *first* app in `INSTALLED_APPS` - it patches the admin and model
metaclass, and needs to see every translated model before those apps load:

```python
INSTALLED_APPS = [
    "modeltranslation",
] + INSTALLED_APPS

INSTALLED_APPS += [
    # ...the rest of your apps
    "eve_sde",
]
```

If you're running standalone (no AllianceAuth), you must also set
`LANGUAGES` yourself, matching this exact list - the app's migrations were
generated against these columns (`name_de`, `name_fr_fr`, `name_zh_hans`,
...), so a mismatched `LANGUAGES` means missing or unmigrated columns:

```python
LANGUAGES = (
    ("en", "English"), ("de", "German"), ("es", "Spanish"),
    ("it-it", "Italian"), ("ja", "Japanese"), ("ko-kr", "Korean"),
    ("fr-fr", "French"), ("nl-nl", "Dutch"), ("pl-pl", "Polish"),
    ("ru", "Russian"), ("uk", "Ukrainian"), ("zh-hans", "Simplified Chinese"),
)
USE_I18N = True
```

AllianceAuth users can skip that block entirely - AllianceAuth's own
`settings/base.py` already defines this identical `LANGUAGES` tuple.

Redis is required (not optional) because the update task uses
[`celery-once`](https://github.com/cameronmaske/celery-once) to make sure a
second SDE-update task never queues while one is already running - that
locking is backed by Redis.

Then `migrate` as normal.

## 2. How the tables actually get populated

The models start **empty**. Nothing loads until you run the initial import:

```
python manage.py esde_load_sde
```

This downloads CCP's current SDE zip, extracts it, and walks every model in
a fixed dependency order (categories → groups → item types → blueprints →
dogma → map → misc), calling each model's own `load_from_sde()` classmethod.
It's slow the first time - it's importing essentially the entire game's
static data - but only touches rows that changed on subsequent runs.

For ongoing updates, add a periodic task (SDE builds usually bump shortly
after Tranquility downtime):

```python
if "eve_sde" in INSTALLED_APPS:
    CELERYBEAT_SCHEDULE["EVE SDE :: Check for SDE Updates"] = {
        "task": "eve_sde.tasks.check_for_sde_updates",
        "schedule": crontab(minute="0", hour="12"),
    }
```

`check_for_sde_updates` compares the locally-recorded build number against
CCP's `latest.jsonl` and only kicks off `update_models_from_sde` when they
differ. The new build number is only recorded as current once *every*
section has loaded successfully - a partial failure never gets mistaken for
a completed import, and next run starts clean rather than half-updated.

Two optional settings tune the load itself: `ESDE_CHUNK_SIZE` (default
5000, read-ahead batch before a DB write) and `ESDE_BATCH_SIZE` (default
500, per-`bulk_create`/`bulk_update` size) - lower both if memory
constrained. `ESDE_TASK_SPLIT` (default `False`) breaks the update into one
Celery task per model instead of one giant task - turn it on in Docker
setups with non-standard persistent storage, or on bare metal, per
[issue #26](https://github.com/Solar-Helix-Independent-Transport/django-eveonline-sde/issues/26).

Don't invent your own loader or assume the tables are pre-seeded by a
migration or fixture - `esde_load_sde` (or the periodic task) is the only
path data takes into these models.

**Checking import health**: every model is registered read-only in
`/admin/eve_sde/`. Two admin pages aren't SDE data themselves but report on
the import: **Django EvE SDE** shows the current build number and last
check time (its sidebar entry doubles as a live display, e.g. `Django EvE
SDE v0.0.1 (SDE Build 3142455)`), and **Sde sections** shows one row per
model with a row-count health indicator - green when the imported count
matches the source file's line count, red otherwise. `python manage.py
esde_model_stats` prints the same per-model row counts to stdout.

## 3. Generating test data for your own app

Running the full multi-gigabyte `esde_load_sde` import isn't something you
want in CI just to get a couple of real `SolarSystem`/`ItemType` rows into a
test. `esde_generate_test_data` solves this by snapshotting a small, scoped
set of already-imported SDE rows into a standard Django fixture that ships
inside your own app and loads instantly, offline, with no `eve_sde` import
step at all.

Declare what to snapshot in a `<your_app>/fixtures/__init__.py` module - it
must be a real package, not a flat `fixtures.py` file, because the command
writes its output into that module's `__path__`, an attribute only a package
has:

```python
# killmails/fixtures/__init__.py
from eve_sde.test_data import ModelSpec

testdata_spec: list[ModelSpec] = [
    ModelSpec("SolarSystem", ids=[30000142]),            # Jita, by pk
    ModelSpec("ItemType", ids=["Rifter"], field="name"),  # by any field, not just pk
]
```

Then, against a project that already has the *real* SDE imported (your dev
machine, not CI):

```
python manage.py esde_generate_test_data killmails
```

This refuses to run unless two conditions hold, each overridable with a
flag: `killmails` must look like an editable path rather than something
installed into `site-packages` (`--force_editable true` to bypass), and your
locally-imported SDE build must match CCP's currently-published build,
checked live against
`https://developers.eveonline.com/static-data/tranquility/latest.jsonl`
(`--ignore_version true` to bypass and generate from whatever's in your local
DB right now). Both flags are plain argparse `type=bool` - passing any
non-empty string, including `"false"`, evaluates truthy, so to leave a flag
at its default `False` just omit it rather than passing `false`.

For each `ModelSpec`, the command queries the matching rows, walks every FK
relation recursively to also pull in every parent row those rows depend on
(so the fixture is self-contained and never references a dangling FK),
dedupes, and serializes the result with Django's own
`serializers.serialize("json", ...)` - this is a real, `loaddata`-compatible
Django fixture, not a bespoke format. It's written pretty-printed to
`<app_label>/fixtures/<app_label>_sde.json` - literally inside the
`fixtures/` package you just wrote `testdata_spec` into, which is exactly
where Django's fixture loader already looks. Commit the generated JSON file
to your repo; regenerate it locally whenever your tests need different rows,
never from CI.

Since it's a standard fixture, load it the standard Django way in your own
app's tests:

```python
# killmails/tests/test_processing.py
from django.test import TestCase
from eve_sde.models import SolarSystem, ItemType

class KillmailProcessingTests(TestCase):
    fixtures = ["killmails_sde"]

    def test_something_that_needs_real_sde_rows(self):
        jita = SolarSystem.objects.get(id=30000142)
        rifter = ItemType.objects.get(name="Rifter")
        ...
```

No `eve_sde` import, no Redis, no network access needed to run this test -
just the two rows (and whatever they FK to) that were actually snapshotted.

## 4. The model catalog

Everything is importable from `eve_sde.models`. FKs point the direction
you'd expect (child → parent); reverse accessors are noted where a
`related_name` is set.

**Map / universe** (`eve_sde.models.map`) - `Region` → `Constellation`
(`.region`) → `SolarSystem` (`.constellation`). `SolarSystem` also has
`Star` (`OneToOneField`, reverse accessor `solar_system.star`), `Planet`
(reverse `.planets`), `Moon` (reverse `.moons`, also FK to `Planet` reverse
`.moons`), `NPCStation`, `Stargate`, and `Landmark` (reverse `.landmarks`).
`Planet` has a `PlanetResource` (`OneToOneField`, reverse `.resource`) and
`Star` has `StarResource` likewise. `Region` and `Constellation` also expose
convenience properties: `region.constellations`, `region.solar_systems`,
`constellation.solar_systems`.

**Item / type tree** (`eve_sde.models.types`) - `ItemCategory` →
`ItemGroup` (`.category`) → `ItemType` (`.group`, plus `.market_group` FK
to `ItemMarketGroup`, which self-references `.parent_group` with reverse
`.children`). `ItemTypeMaterials` (reprocessing yield, FK `.item_type`
reverse `.materials`, FK `.material_item_type`). `TypeList` /
`TypeListType` / `TypeListGroup` / `TypeListCategory` are named
include/exclude sets used by other SDE data (e.g. "ships this restriction
applies to") - reverse accessors `.types`, `.groups`, `.categories` on
`TypeList`, each row carrying an `excluded` bool.

**Dogma** (also `eve_sde.models.types`) - `DogmaAttributeCategory` →
`DogmaAttribute` (`.attribute_category`, `.unit` FK to `DogmaUnit`).
`DogmaEffect` is separate (not category-linked). Per-type values live in two
join tables off `ItemType`: `TypeDogma` (FK `.item_type` reverse `.dogma`,
FK `.dogma_attribute`, float `.value`) and `TypeEffect` (FK `.item_type`
reverse `.effect`, FK `.dogma_effect`, bool `.is_default`).

**Industry / blueprints** (`eve_sde.models.industry`) - `BlueprintActivity`
(FK `.blueprint_item_type` reverse `.blueprint_activities`; `.activity` is
one of `manufacturing`/`research_time`/`research_material`/`copying`/
`invention`/`reaction`; primary key is a composite string `"{bp_type_id}:{activity}"`
via `BlueprintActivity.build_pk()`) has `BlueprintActivityProduct` (reverse
`.products`) and `BlueprintActivityMaterial` (reverse `.materials`), each FK
to `ItemType` for what's produced/consumed.

**Freelance job schemas** (`eve_sde.models.freelance`) - *definitions* of
job types, not live posted jobs (those come from ESI, not the SDE).
`FreelanceJobSchema` (string PK, e.g. `"BoostShield"`) has
`FreelanceJobSchemaParameter` (reverse `.parameters`). A parameter's
`.matcher_type` / `.accepted_value_types` describe what it can be filled
with; `eve_sde.models.freelance.FREELANCE_VALUE_TYPE_MODELS` maps each
accepted-value-type string (`"solarsystem"`, `"ship_type"`, `"character"`,
...) to the model it resolves to - SDE models directly (`SolarSystem`,
`ItemType`, `ItemGroup`, `Archetype`, ...) or, for `character`/
`corporation`/`alliance`/`faction`, whatever `ESDE_FREELANCE_*_MODEL`
settings point at (AllianceAuth's `EveCharacter`/`EveCorporationInfo`/
`EveAllianceInfo`/`EveFactionInfo` by default; `None` if unset and
AllianceAuth isn't installed).

**Misc reference** (`eve_sde.models.misc`, `.lore`, `.sovereignty`) -
`Archetype`, `AccountingEntryType`, `NotificationType`,
`CorporationRoleGroup` → `CorporationRole` (many-to-many via join table
`CorporationRoleGroupMembership`, reverse `.role_groups` on the role),
`SkillPlan` with `SkillPlanMilestone` (reverse `.milestones`) and
`SkillPlanSkillRequirement` (reverse `.skill_requirements`), each FK to
`ItemType` (the skill) with an integer `.level`. `SovereigntyUpgrade` and
`MetenoxMoonDrill` are both `OneToOneField`s onto `ItemType` (reverse
`.sovereignty_upgrade` / `.metenox_moon_drill`).

**Import bookkeeping** - `EveSDE` (a `solo` singleton: `.build_number`,
`.release_date`, `.last_check_date`) and `EveSDESection` (one row per model:
`.sde_section`, `.build_number`, `.last_update`, `.total_lines`,
`.total_rows`).

## 5. Querying examples

Look up a system and use its built-in security classification properties:

```python
from eve_sde.models import SolarSystem

jita = SolarSystem.objects.get(name="Jita")
jita.is_high_sec        # security_status >= 0.45
jita.is_low_sec          # 0.0 < security_status < 0.45
jita.is_null_sec         # <= 0.0 and not WH/Trig/Abyssal space
jita.is_wh_space          # id in the 31_0xxxxx range
jita.is_triglavian_space  # constellation.region.id == Pochven's region ID
jita.constellation.region.name
```

Walk everything a blueprint needs and produces per activity:

```python
from eve_sde.models import BlueprintActivity, ItemType

bp_type = ItemType.objects.get(name="Rifter Blueprint")
manufacturing = bp_type.blueprint_activities.get(activity="manufacturing")

for material in manufacturing.materials.select_related("item_type"):
    print(material.item_type.name, material.quantity)

for product in manufacturing.products.select_related("item_type"):
    print(product.item_type.name, product.quantity)
```

Pull an item type's dogma attributes with their meaning attached:

```python
from eve_sde.models import ItemType

rifter = ItemType.objects.get(name="Rifter")
for td in rifter.dogma.select_related("dogma_attribute"):
    print(td.dogma_attribute.name, "=", td.value)

# a single named attribute
cpu = rifter.dogma.select_related("dogma_attribute").get(
    dogma_attribute__name="cpuOutput"
)
```

Resolve a translated name in a specific language - `.name` on any model
registered with `modeltranslation` (see `eve_sde/translation.py`) proxies to
the active language via `django.utils.translation`:

```python
from django.utils import translation
from eve_sde.models import SolarSystem

jita = SolarSystem.objects.get(id=30000142)

jita.name          # resolves against the currently active language
jita.name_de        # the German column directly, language-independent

with translation.override("de"):
    jita.name        # now proxies to name_de instead
```

Everything under `eve_sde.models.misc` for corp roles is queryable like any
other reference table - e.g. every role in the "Station Services" group.
Note `CorporationRoleGroupMembership.role_group` uses `related_name="+"`, so
there's no reverse accessor from the group side - query the join table
directly:

```python
from eve_sde.models import CorporationRoleGroup, CorporationRoleGroupMembership

group = CorporationRoleGroup.objects.get(name="Station Services")
roles = [
    m.corporation_role for m in
    CorporationRoleGroupMembership.objects.filter(role_group=group)
    .select_related("corporation_role")
]
```

## Gotchas worth knowing

- Only the `name.en` / `description.en` (etc.) keys are ever written into
  the base (untranslated) column and into `_en`. Every other language
  column is populated straight from whatever that language's key holds in
  the source JSONL row - if CCP hasn't translated a given field into, say,
  Korean yet, `name_ko` is simply `None` on that row. `modeltranslation`'s
  fallback behavior (governed by `MODELTRANSLATION_FALLBACK_LANGUAGES`, not
  set by this app) decides what `.name` returns in that case - don't assume
  every language column is populated just because English is.
- `Star.name` is **not a real field** - it's a `@property` that returns
  `self.solar_system.name` (falling back to `f"Star {self.id}"` if
  unlinked). Don't `.filter(name=...)` or `.values("name")` on `Star` - it
  isn't a queryable column there, unlike every other map model.
- `Stargate`, `ItemTypeMaterials`, `TypeDogma`, `TypeEffect`,
  `BlueprintActivityProduct`, `BlueprintActivityMaterial`,
  `CorporationRoleGroupMembership`, `TypeListType/Group/Category`, and
  `FreelanceJobSchemaParameter` are all fully deleted and reloaded on every
  SDE update rather than diffed row-by-row (their source comment literally
  says "don't F-key to this model"). Don't hold a long-lived FK from your
  own app's models onto their primary keys - the rows those PKs point to
  can vanish and get recreated with the same content but different `pk`
  values (composite-key models like `BlueprintActivity` are safe from this
  specific issue since the PK is derived from stable source IDs, but a
  cross-app FK onto e.g. `TypeDogma` is not).
- `ItemMarketGroup.load_from_sde()` runs the import file *twice* (once
  without `parent_group_id`, once to backfill it) because the model
  self-references its own parent - if you're timing or debugging the
  import, seeing `ItemMarketGroup` show up twice in the logs is expected,
  not a bug.
- `esde_load_sde_section.py` in the codebase is a maintainer debugging
  command with hardcoded indices into `SDE_PARTS_TO_UPDATE`, not a stable
  end-user command - don't build tooling around it. Use `esde_load_sde` for
  a full (re)load, or call `eve_sde.sde_tasks.process_section_of_sde(id)`
  yourself if you need to force-reload one model.
- `ESDE_CELERY_TASK_BASE` and the `ESDE_FREELANCE_*_MODEL` settings both
  default to AllianceAuth import paths but degrade gracefully (to
  `celery_once.QueueOnce` directly, or to `None`) if AllianceAuth isn't
  importable - you don't need to override them just because you're running
  standalone, only if you want different locking behavior or want freelance
  job parameters to resolve against your own character/corp/alliance
  models.
- The read-only-ness mentioned above isn't just a UI convention - almost
  every model in `eve_sde/admin.py` is registered under a shared `NoEdit`
  `ModelAdmin` base class that hardcodes `has_add_permission`,
  `has_change_permission`, and `has_delete_permission` to `False`. Don't go
  looking for a way to hand-patch a bad row through `/admin/eve_sde/` - it's
  enforced code-side. Reload the offending model's section instead (see
  `esde_load_sde_section.py` note above).
- `SDE_PARTS_TO_UPDATE` in `eve_sde/sde_tasks.py` is a strict dependency
  order (types before blueprints before dogma before map before misc) - if
  you ever call a model's `load_from_sde()` directly instead of through
  `esde_load_sde`/`process_from_sde`, loading out of order will leave
  dangling FKs (e.g. loading `SolarSystem` before `Region`/`Constellation`
  exist).
