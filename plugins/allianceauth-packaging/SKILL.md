---
name: allianceauth-packaging
description: The infrastructure and support files around an AllianceAuth plugin's code - pyproject.toml with flit (version/description sourced from the package __init__, allianceauth>=5,<6 pin, dev/test extras, optional-integration extras, Python/Django classifiers), the test harness (runtests.py, testauth/settingsAA5.py, testauth/urls.py, eager Celery, .coveragerc), the tox matrix, pre-commit hooks (django-upgrade, djade, pyupgrade, pre-commit-hooks, editorconfig-checker, markdownlint, flake8 + Flake8-pyproject, yesqa, isort, pygrep-hooks, pyproject-fmt, validate-pyproject, tox-ini-fmt), isort/flake8/djlint config, .editorconfig, choosing the supported Python/Django matrix by following the targeted AllianceAuth release's own metadata and confirming it with the user, the versioning and release checklist, and CI on exactly one host - GitHub Actions (.github/workflows) or GitLab CI (.gitlab-ci.yml) - with tox test jobs, Redis, a MySQL/MariaDB job, tag-gated builds, and PyPI publishing. Use this whenever editing pyproject.toml/tox.ini/.pre-commit-config.yaml/.editorconfig/runtests.py/testauth settings, setting up or fixing CI or a release pipeline, cutting a release, bumping supported Python/Django versions, adding a dependency or extra, or the user mentions flit, packaging, pyproject, tox, pre-commit, flake8, isort, linting, GitHub Actions, GitLab CI, pipeline, workflow, publish to PyPI, trusted publishing, or release - even if they don't name the tool explicitly. For the app's own code structure (apps.py, auth_hooks.py, models, templates), see allianceauth-app-dev; for a React/TypeScript app inside the plugin, see allianceauth-react.
---

This skill covers everything **around** a plugin's code: packaging, the test harness, linting, CI and releases. AllianceAuth plugin repos share one tooling shape, taken from AllianceAuth itself, so that any contributor can clone a repo and run the same commands. Sources for each part:
- **Python packaging and lint:** [AllianceAuth](https://gitlab.com/allianceauth/allianceauth) itself, as adopted by community plugins such as [aa-incursions](https://gitlab.com/tactical-supremacy/aa-incursions).
- **GitHub Actions:** [allianceauth-corp-tools](https://github.com/Solar-Helix-Independent-Transport/allianceauth-corp-tools).
- **GitLab CI:** the shared pipeline used by the [tactical-supremacy](https://gitlab.com/tactical-supremacy) AA plugins.

The app's own code (`apps.py`, `auth_hooks.py`, models, views, templates) is covered by `allianceauth-app-dev`, and a React + TypeScript app inside the plugin by `allianceauth-react`.

## 0. Choose the support matrix first: follow AllianceAuth, then ask

A plugin's supported Python and Django versions should **match the AllianceAuth major it targets**. AA has already decided what it runs on, and a plugin can't run anywhere AA doesn't. Before writing any version-specific config:

1. **Read the target AA release's own metadata**: its `pyproject.toml` on GitLab or PyPI, or the installed copy:

   ```python
   from importlib.metadata import metadata
   m = metadata("allianceauth")
   m["Version"], m["Requires-Python"]                       # e.g. 5.7.0, >=3.12,<3.15
   [r for r in m.get_all("Requires-Dist") if r.startswith("django>")]   # e.g. django>=5.2,<6
   [c for c in m.get_all("Classifier") if "Python :: 3." in c or "Django ::" in c]
   ```

2. **Propose that matrix and ask the user to confirm** before you write it. Ask which AA major to target (the current one, or both during a transition), and whether to add an allowed-to-fail job for a pre-release Python. Never pick versions silently, and never copy them from another plugin.

3. **Apply the agreed matrix everywhere it appears.** The values below are a set, and they change together:

| Value | Where it goes |
| --- | --- |
| AA major `N` | `allianceauth>=N,<N+1` in `dependencies` (raise the lower bound for newer features, §2); `testauth/settingsAA<N>.py`; the tox `DJANGO_SETTINGS_MODULE` |
| Python range | `requires-python` (the same bounds as AA); one `Programming Language :: Python :: 3.x` classifier per version; tox `env_list`; the CI test jobs; `default_language_version` in pre-commit (the minimum) |
| Minimum Python | `pyupgrade --py3XY-plus` |
| Django version | the `Framework :: Django :: X.Y` classifier; the tox factor (`djangoXY`); `django-upgrade` / `djade` `--target-version=X.Y` |

The examples below use **AllianceAuth 5** (Python 3.12–3.14, Django 5.2). Substitute the matrix you agreed with the user.

## 1. Support files at the repo root

```text
aa-yourapp/
├── yourapp/                 # the app itself (see allianceauth-app-dev)
├── testauth/                # minimal AA project for tests (§4)
│   ├── __init__.py  celery.py  settingsAA<N>.py  urls.py  wsgi.py
├── .github/workflows/  OR  .gitlab-ci.yml   # exactly one CI host (§7)
├── .coveragerc  .editorconfig  .git-blame-ignore-revs  .gitignore
├── .pre-commit-config.yaml  pyproject.toml  tox.ini
├── runtests.py  manage.py
└── CHANGELOG.md  LICENSE  README.md
```

## 2. `pyproject.toml`

```toml
[build-system]
build-backend = "flit_core.buildapi"
requires = [ "flit-core>=3.2,<4" ]

[project]
name = "aa-yourapp"
readme = "README.md"
keywords = [ "allianceauth", "eveonline" ]
license = { file = "LICENSE" }
authors = [ { name = "Your Name", email = "you@example.com" } ]
requires-python = ">=3.12,<3.15"          # same bounds as the targeted AA (§0)
classifiers = [
    "Environment :: Web Environment",
    "Framework :: Celery",
    "Framework :: Django",
    "Framework :: Django :: 5.2",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: GNU General Public License v3 (GPLv3)",
    "Operating System :: OS Independent",
    "Programming Language :: Python",
    "Programming Language :: Python :: 3 :: Only",
    "Programming Language :: Python :: 3.12",
    "Programming Language :: Python :: 3.13",
    "Programming Language :: Python :: 3.14",
    "Programming Language :: Python :: Implementation :: CPython",
    "Topic :: Internet :: WWW/HTTP",
    "Topic :: Internet :: WWW/HTTP :: Dynamic Content",
]
dynamic = [ "description", "version" ]
dependencies = [
    "allianceauth>=5,<6",
    "django-esi>=9",
]
optional-dependencies.dev = [ "celery-types", "djlint", "flake8", "isort", "pre-commit", "tox" ]
optional-dependencies.test = [ "coverage" ]
urls.Homepage = "https://github.com/you/aa-yourapp"
urls.Source = "https://github.com/you/aa-yourapp"
urls.Tracker = "https://github.com/you/aa-yourapp/issues"

[tool.flit]
module.name = "yourapp"

[tool.djlint]
max_attribute_length = 119
max_blank_lines = 1
max_line_length = 119

[tool.isort]
profile = "django"
line_length = 119
sections = [ "FUTURE", "STDLIB", "THIRDPARTY", "DJANGO", "ALLIANCEAUTH", "ALLIANCEAUTHEXTERNALS", "FIRSTPARTY", "LOCALFOLDER" ]
skip_gitignore = true
import_heading_stdlib = "Standard Library"
import_heading_thirdparty = "Third Party"
import_heading_django = "Django"
import_heading_allianceauth = "Alliance Auth (Core)"
import_heading_allianceauthexternals = "Alliance Auth (External Libs)"
known_django = [ "django" ]
known_allianceauth = [ "allianceauth", "esi" ]
known_allianceauthexternals = [ "app_utils", "eve_sde", "eveuniverse" ]

[tool.flake8]
exclude = [ ".git", "*migrations*", ".tox", "dist", "htmlcov" ]
max-line-length = 119
select = [ "C", "E", "F", "W", "B" ]
ignore = [ "E203", "E231", "E501", "W503" ]
```

- **Build backend:** flit. `dynamic = ["description", "version"]` reads both from `yourapp/__init__.py`: the module docstring becomes the description, and `__version__` becomes the version. `flit build` ships everything inside the module directory (templates, static, migrations, locale) with no `MANIFEST.in`.
- **Pins:**
  - `allianceauth>=N,<N+1` for the targeted major (§0)
  - Raise that lower bound to the newest AA feature the plugin uses. The AllianceAuth skills mark a feature's first release as `(AA X.Y+)`, so using one marked `(AA 5.1.4+)` means `allianceauth>=5.1.4,<6`. Unmarked features work on every AA 5 release.
  - Do the same for `django-esi`: a feature marked `(django-esi 9.6+, AA 5.5+)` needs either `django-esi>=9.6` or `allianceauth>=5.5,<6`.
  - Pin another library's major only where you import it directly.
  - Add optional integrations as named extras (`optional-dependencies.discordbot = [...]`), not as hard dependencies.
- **Python and Django:** use the same `requires-python` bounds and classifiers as the targeted AA (§0). Don't claim a version AA itself doesn't support.
- **isort sections:** a plugin gets the `ALLIANCEAUTH` / `ALLIANCEAUTHEXTERNALS` sections and their headings, so core and ecosystem imports sit in their own labelled blocks.

## 3. Version and description source

flit reads the package's docstring and dunder metadata from `yourapp/__init__.py`:

```python
# yourapp/__init__.py
"""
AllianceAuth Your App
"""

__version__ = "1.0.0"
__title__ = "Your App"
__url__ = "https://github.com/you/aa-yourapp"
__esi_compatibility_date__ = "2026-06-09"   # only if the app calls ESI
```

`providers.py` reads `__title__`, `__version__` and `__url__` for the ESI user agent, and `__esi_compatibility_date__` for `compatibility_date` (see the `django-esi` skill). Bump `__version__` and add a `CHANGELOG.md` entry together.

## 4. Test harness

### `runtests.py`

```python
#!/usr/bin/env python
"""Run the test suite: `python runtests.py yourapp -v 2`."""
import sys


def main() -> None:
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    sys.argv.insert(1, "test")
    execute_from_command_line(sys.argv)


if __name__ == "__main__":
    main()
```

### `testauth/`

The test project is a regular AA project generated for the targeted AA major `N`:
- **`settingsAA<N>.py`** is AA's project `base.py` plus the `local.py` block, concatenated. Leave the base part untouched and add app settings at the bottom:

  ```python
  # testauth/settingsAA<N>.py (bottom)
  INSTALLED_APPS += [
      "yourapp",
      "eve_sde",            # plus any other app your models or tests need
  ]

  ESI_SSO_CLIENT_ID = "dummy"
  ESI_SSO_CLIENT_SECRET = "dummy"
  ESI_SSO_CALLBACK_URL = "http://localhost:8000"
  ESI_USER_CONTACT_EMAIL = "email@example.net"
  ```

  It keeps SQLite for the database and Redis (`django_redis`) for the cache, so tests need a local Redis.
- **`urls.py`** includes `allianceauth.urls` plus the generic error handlers.
- **`celery.py`** is AA's standard one with `app.conf.task_always_eager = True` appended.
- When AA ships a new major, add `settingsAA<N+1>.py` beside the existing one and a matching tox factor; don't edit the old one in place. Drop the old file when you drop support for that major.

### `.coveragerc`

```ini
[run]
branch = True
source = yourapp
omit =
    */tests/*
    */migrations/*

[report]
exclude_lines =
    pragma: no cover
    raise NotImplementedError
    if __name__ == .__main__.:
    if TYPE_CHECKING:
ignore_errors = True
```

### `tox.ini`

```ini
[tox]
requires =
    tox>=4.2
env_list =
    {py314, py313, py312}-django52
no_package = true
usedevelop = true

[testenv]
deps =
    coverage
set_env =
    django52: DJANGO_SETTINGS_MODULE = testauth.settingsAA5
commands =
    coverage run runtests.py yourapp -v 2 --debug-mode
    coverage xml
    coverage report -m
install_command =
    pip install -e ".[test]" -U {opts} {packages}
```

If the user wants early warning on a pre-release Python, add it to `env_list` and give that factor its own install command with `pip install --ignore-requires-python ...`, since AA won't declare support for it yet. Its CI job is allowed to fail. For day-to-day work, run a targeted `runtests.py` path, and use tox before you push.

## 5. Lint and format

### `.pre-commit-config.yaml`

Use AllianceAuth's global `exclude` block (licences, minified assets, `.po`/`.mo`, vendored `static/*/libs/`). Pin `default_language_version` to the minimum supported Python (`python: python3.12`) and a current Node LTS (for markdownlint). The full hook set:

| Hook repo | Hooks / args |
| --- | --- |
| `adamchainz/django-upgrade` | `django-upgrade --target-version=<Django X.Y>` |
| `adamchainz/djade-pre-commit` | `djade --target-version=<Django X.Y>` |
| `asottile/pyupgrade` | `pyupgrade --py<min Python, e.g. 312>-plus` |
| `pre-commit/pre-commit-hooks` | check-ast/yaml/json/toml/xml, check-merge-conflict, check-added-large-files `--maxkb=1000`, detect-private-key, check-case-conflict, debug-statements, requirements-txt-fixer, fix-byte-order-marker, check-builtin-literals, mixed-line-ending `--fix=lf`, trailing-whitespace `--markdown-linebreak-ext=md`, check-executables-have-shebangs, end-of-file-fixer |
| `editorconfig-checker/editorconfig-checker.python` | `editorconfig-checker` |
| `igorshubovych/markdownlint-cli` | `markdownlint --disable=MD013` |
| `pycqa/flake8` | `flake8` with `additional_dependencies: [Flake8-pyproject]` (reads `[tool.flake8]`) |
| `asottile/yesqa` | `yesqa` |
| `PyCQA/isort` | `isort` |
| `pre-commit/pygrep-hooks` | python-check-blanket-noqa, python-check-blanket-type-ignore, python-check-mock-methods, python-no-eval, python-no-log-warn, python-use-type-annotations, text-unicode-replacement-char |
| `tox-dev/pyproject-fmt` | `pyproject-fmt --indent=4` (with `tox` as an additional dependency) |
| `abravalheri/validate-pyproject` | `validate-pyproject` |
| `tox-dev/tox-ini-fmt` | `tox-ini-fmt` |

- Run `pre-commit run --all-files` before pushing, and `pre-commit autoupdate` periodically.
- When you raise the minimum Django or Python, update the `--target-version` and `--py3xx-plus` args with it.
- `# noqa` always carries codes (`# noqa: F401`), and blanket-noqa enforces that.

### `.editorconfig`

Copy AllianceAuth's file:
- 4-space indent, LF line endings, UTF-8, trailing whitespace trimmed and a final newline
- 2 spaces for `*.{yaml,yml,less}` and `*.md`
- tabs for `Makefile` and `*.bat`

## 6. Versioning and release checklist

1. Bump `__version__` in `yourapp/__init__.py`.
2. Add the `CHANGELOG.md` entry.
3. Run `pre-commit run --all-files` and `tox`.
4. Tag `vX.Y.Z` (pre-releases: `vX.Y.ZaN` / `bN` / `rcN`), matching `__version__`. The CI host builds and publishes to PyPI (§7).

## 7. CI: GitHub Actions *or* GitLab CI

Use **one** host per repo, wherever the canonical repo lives: either `.github/workflows/` or `.gitlab-ci.yml`, never both. Mirrors don't run their own pipelines. Both hosts run the same jobs:

| Job | Runs | Key points |
| --- | --- | --- |
| pre-commit | every push / MR / PR | `pip install pre-commit && pre-commit run --all-files`; cache the pre-commit home |
| tests | every push / MR / PR | one job per supported Python (§0), each running `tox -e py3XY-djangoXY` with a **Redis** server running; plus an allowed-to-fail pre-release job if the user wants one |
| MySQL/MariaDB tests | every push / MR / PR | one Python, `mysql:8.4` and `mariadb:11.4` services, `YOURAPP_TEST_DB=mysql` |
| build | after the test jobs pass | build sdist + wheel |
| publish | tags / releases only | upload `dist/*` to PyPI |

The MySQL job flips testauth's database with this block at the bottom of `testauth/settingsAA<N>.py`:

```python
# MySQL and MariaDB share Django's mysql backend, so one switch covers both.
if os.environ.get("YOURAPP_TEST_DB") == "mysql":
    DATABASES["default"] = {
        "ENGINE": "django.db.backends.mysql",
        "NAME": os.environ.get("DB_NAME", "yourapp"),
        "USER": os.environ.get("DB_USER", "root"),
        "PASSWORD": os.environ.get("DB_PASSWORD", "root"),
        "HOST": os.environ.get("DB_HOST", "127.0.0.1"),
        "PORT": os.environ.get("DB_PORT", "3306"),
        "OPTIONS": {"charset": "utf8mb4", "init_command": "SET sql_mode='STRICT_TRANS_TABLES'"},
        "TEST": {"CHARSET": "utf8mb4", "COLLATION": "utf8mb4_unicode_ci"},
    }
```

Strict mode and an explicit test collation catch the truncation and collation bugs that SQLite hides. The DB jobs need a MySQL driver: add `mysqlclient` to the `test` extra (or to tox `deps`), and install `libmysqlclient-dev`/`pkg-config` on images that lack them.

### GitHub Actions (`.github/workflows/main.yml`, `publish.yml`)

```yaml
on:
  push: { branches: ["**"], tags-ignore: ["**"] }
  pull_request: { branches: ["**"] }
  workflow_dispatch:

jobs:
  pre-commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with: { python-version: "3.12" }
      - run: pip install pre-commit && pre-commit run --all-files

  python-test:
    runs-on: ubuntu-latest
    strategy: { matrix: { python-version: ["3.12", "3.13", "3.14"] } }
    steps:
      - uses: actions/checkout@v7
      - uses: shogo82148/actions-setup-redis@v1     # testauth's cache is Redis
      - uses: actions/setup-python@v7
        with: { python-version: "${{ matrix.python-version }}" }
      - run: pip install tox && tox -e py$(echo ${{ matrix.python-version }} | tr -d .)-django52

  python-test-db:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        include:
          - { image: "mysql:8.4", health: "mysqladmin ping -proot" }
          - { image: "mariadb:11.4", health: "healthcheck.sh --connect --innodb_initialized" }
    services:
      db:
        image: ${{ matrix.image }}
        env: { MYSQL_ROOT_PASSWORD: root, MARIADB_ROOT_PASSWORD: root, MYSQL_DATABASE: yourapp }
        ports: ["3306:3306"]
        options: --health-cmd="${{ matrix.health }}" --health-interval=5s --health-retries=20
    env: { YOURAPP_TEST_DB: mysql, DB_HOST: 127.0.0.1, DB_USER: root, DB_PASSWORD: root }
    steps:
      - uses: actions/checkout@v7
      - uses: shogo82148/actions-setup-redis@v1
      - uses: actions/setup-python@v7
        with: { python-version: "3.14" }
      - run: pip install tox && tox -e py314-django52

  build:
    runs-on: ubuntu-latest
    needs: [pre-commit, python-test, python-test-db]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with: { python-version: "3.14" }
      - run: pip install flit && flit build
```

- `publish.yml` runs `on: release: types: [published]`, then `flit publish` with `FLIT_USERNAME: __token__` and `FLIT_PASSWORD: ${{ secrets.PYPI_TOKEN }}`.
- Guard upload and artifact steps with `if: ${{ !env.ACT }}`, so local `act` runs never publish.

### GitLab CI (`.gitlab-ci.yml`)

```yaml
stages: [pre-commit, gitlab, test, build, deploy]

include:
  - template: Security/Dependency-Scanning.gitlab-ci.yml
  - template: Security/SAST.gitlab-ci.yml
  - template: Security/Secret-Detection.gitlab-ci.yml

.test-base:
  stage: test
  before_script:
    - apt-get update && apt-get install redis-server -y
    - redis-server --daemonize yes
    - pip install wheel tox
  artifacts:
    when: always
    reports: { coverage_report: { coverage_format: cobertura, path: coverage.xml } }

test-py314-django52:
  extends: .test-base
  image: python:3.14-trixie
  script: [tox -e py314-django52]
  coverage: '/(?i)total.*? (100(?:\.0+)?\%|[1-9]?\d(?:\.\d+)?\%)$/'

test-pyrc-django52:                          # optional: pre-release Python
  extends: .test-base
  image: python:3.X-rc-trixie
  script: [tox -e py3X-django52]
  allow_failure: true

.release-rules:
  rules:
    - if: $CI_COMMIT_TAG =~ /^v?\d+\.\d+\.\d+((a|b|rc)\d+)?$/

build_dist:
  extends: .release-rules
  stage: build
  script:
    - python -m pip install build twine
    - python -m build
    - python -m twine check --strict dist/*
    - ls dist/*-"${CI_COMMIT_TAG#v}"-*.whl      # tag must match __version__
  artifacts: { paths: [dist/] }

publish_pypi:
  extends: .release-rules
  stage: deploy
  dependencies: [build_dist]
  environment: { name: pypi, url: "https://pypi.org/project/$CI_PROJECT_NAME/" }
  id_tokens:
    PYPI_ID_TOKEN: { aud: pypi }               # PyPI trusted publishing, no stored token
  script:
    - python -m pip install twine
    - python -m twine upload dist/*
```

- Add one test job per supported Python version (`python:3.XY-trixie`), each extending `.test-base`. Only one job sets `coverage:`, so the badge reports a single number.
- The MySQL/MariaDB job uses `services: [mysql:8.4]` (or `mariadb:11.4`) with `MYSQL_ROOT_PASSWORD`, plus the `YOURAPP_TEST_DB` env above.
- Register the project as a **trusted publisher** on PyPI (GitLab, environment `pypi`) once. After that, publishing needs no secrets.

## Gotchas worth knowing

- **Testing needs Redis.** testauth's cache is `django_redis`, both locally and in CI.
- **The matrix moves as a set.** When the targeted AA changes its Python or Django support, re-read its metadata, confirm the new matrix with the user, and update every location in the §0 table in one change.
- **flit ships only the module directory.** Templates, static files, migrations and locale must live inside `yourapp/`.
- **Migrations are excluded from flake8 and coverage**, and are never edited after release. Resolve conflicts with `makemigrations --merge`.
