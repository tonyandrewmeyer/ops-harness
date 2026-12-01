# Harness Sync State

This file tracks the last-synced commit from
[canonical/operator](https://github.com/canonical/operator) and documents
the adaptations made in this repository to maintain Python 3.8 / ops 2.23+
compatibility.

## Upstream source

| Item | Value |
|------|-------|
| Repository | `canonical/operator` |
| In-scope file | `ops/_private/harness.py` |
| ops-harness file | `src/harness/harness.py` |
| Out of scope | `testing/` (ops-scenario), `ops/tracing/`, `tracing/` |

---

## 2026-12-01 — sync from e5feebf → f65586f

**Upstream SHA:** `f65586f32ef0824d4d0e961c06a8e20a409b7eb7`
**Synced on:** 2026-12-01
**Previous SHA:** `e5feebfc0b45c4aaf27a57ce6fb92e2ca268365d`

### In-scope upstream commits pulled this cycle

| Short SHA | Date | Subject |
|-----------|------|---------|
| `08cf57a` | 2026-11-20 | fix: filter Pebble notices by type in ops.testing (#2917) |
| `5621c3b` | 2026-11-30 | fix: treat a check threshold of 0 as unset in ops.testing, as Pebble does (#2959) |

61 upstream commits landed in `e5feebf..f65586f`; only these two touched
`ops/_private/` or `ops/testing.py`, and in both cases only
`ops/_private/harness.py`. Their `testing/` (scenario consistency checker and
e2e tests) changes are out of scope.

### Adaptations this cycle

No Python 3.8 / ops 2.23 adaptation needed — the upstream diff applied cleanly
(line offset +45) to `src/harness/harness.py`.

- `08cf57a`: `_TestingPebbleClient._notice_matches` now compares
  `notice.type.value` (when it is a `pebble.NoticeType`) against the requested
  type strings. `pebble.NoticeType` exists in ops 2.23, so applied verbatim.
- `5621c3b`: the three places that default a check's threshold now use
  `check.threshold or self._DEFAULT_CHECK_THRESHOLD`, so a threshold of 0 is
  reported as 3, matching Pebble. Plain Python, applied verbatim.

**Tests ported:** the two new upstream tests in `test/test_testing.py`
(`PebbleNoticesMixin.test_get_notices_by_type` and
`TestChecks.test_check_threshold_of_zero_defaults_to_three`) were added, with
`ops.testing.Harness` rewritten to `testing.Harness` (this repo imports
`harness as testing`). Other upstream `test/test_testing.py` changes in the
range (expected `override:` values in `get_plan()` output) reflect behaviour of
the installed `ops.pebble`, not the harness, so they were not ported.

Housekeeping: removed a stray "no in-scope changes" paragraph that had been
left in the 2026-11-01 entry (it contradicted that entry's commit table).

Verified: 291 tests pass on Python 3.8 / ops 2.23.2 and on Python 3.12 /
ops 3.7.1; `ruff check --preview`, `ruff format --check` and pyright are clean.

---

## 2026-11-01 — sync from 8e6c7f8 → e5feebf

**Upstream SHA:** `e5feebfc0b45c4aaf27a57ce6fb92e2ca268365d`
**Synced on:** 2026-11-01
**Previous SHA:** `8e6c7f823c980cdae15ab59d5d3e50bf98bbee40`

### In-scope upstream commits pulled this cycle

| Short SHA | Date | Subject |
|-----------|------|---------|
| `b59f305` | 2026-10-07 | feat: add hook command and event context to ModelError (#2786) |

Other upstream commits touching `ops/testing.py` (`ed42537`, `5335a33`,
`0f91fb9`) only changed the scenario re-exports (`Event`, `ProxyConfig`) and
the `Container` fallback import; ops-harness has no such re-exports, so they
are out of scope.

### Adaptations this cycle

`b59f305` adds one line to `_TestingModelBackend.__init__`:
`self._event_is_deferred = False`. Applied verbatim. Upstream
`ops/framework.py` sets/restores this attribute on the backend while running
events; with ops 2.23 the framework never touches it, so it is an inert
attribute there (harmless). The other files in that commit (`ops/model.py`,
`ops/framework.py`) are supplied by the installed `ops` and not vendored here.

---

## 2026-10-01 — sync from 8e6c7f8 → 1d61496

**Upstream SHA:** `1d61496253e51bebf60c70cce4437153015df1d3`
**Synced on:** 2026-10-01

### Adaptations this cycle

None.

---

## 2026-09-01 — sync from 1fdae24 → 8e6c7f8

**Upstream SHA:** `8e6c7f823c980cdae15ab59d5d3e50bf98bbee40`
**Synced on:** 2026-09-01
**Previous SHA:** `1fdae24075724aa99176bc4b809bdb71b3b107ca`

### In-scope upstream commits pulled this cycle

| Short SHA | Date | Subject |
|-----------|------|---------|
| `d19444b` | 2026-08-26 | chore: adopt ruff 0.16's new lint conventions (#2698) |

### Adaptations this cycle

Only one in-scope line changed: the `noqa` suppression comment on the
`ActionFailed` class was rewritten from the legacy `# noqa: CODE` form to
ruff 0.16's new `# ruff: ignore[rule-name]` directive syntax.

```diff
-class ActionFailed(Exception):  # noqa: N818 (name doesn't end with "Error")
+class ActionFailed(Exception):  # ruff: ignore[error-suffix-on-exception-name]
```

ops-harness already pins `ruff==0.16.0` in its `lint` dependency group (see
`pyproject.toml`), so the new directive syntax is supported as-is — applied
verbatim, no adaptation needed. Verified with the pinned ruff via
`uv run --group lint ruff check --preview .` (all checks pass) and the
`unit` tox environment (289 tests pass).

The rest of the commit (35-file mechanical `noqa` → `ruff: ignore` rewrite
and rule-code → rule-name selector renames) only touched files outside
`ops/_private/harness.py` / `ops/testing.py` (ruff config, other `ops/*`
modules, `testing/`, `tracing/`), which are out of this repo's sync scope.

The corresponding one-line comment change in `ops/testing.py`
(`# ruff: noqa: F401` → `# ruff: file-ignore[unused-import]`) does not apply
here: ops-harness's `src/harness/__init__.py` does not carry a matching
blanket unused-import suppression, so there was nothing to update.

---

## 2026-08-01 — sync from 594d6d93 → 1fdae24

**Upstream SHA:** `1fdae24075724aa99176bc4b809bdb71b3b107ca`
**Synced on:** 2026-08-01
**Previous SHA:** `594d6d93788049349d009bbd08b6e0c4786b6402`

### In-scope upstream commits pulled this cycle

| Short SHA | Date | Subject |
|-----------|------|---------|
| `d96df35` | 2026-07-02 | chore: bump ruff from 0.15.14 to 0.15.19 (#2607) |

### Adaptations this cycle

No new adaptation required. The single in-scope upstream commit (`d96df35`)
only changed docstring wording on three properties (`charm`, `model`,
`framework`) as part of a ruff upgrade. ops-harness PR #29 ("Standardise ruff
configuration and fix all findings") independently applied equivalent ruff
style fixes, so those docstrings are already in the correct form in
`src/harness/harness.py`. No code was modified this cycle.

---

## 2026-07-01 — sync from 6e02f95 → 594d6d93

**Upstream SHA:** `594d6d93788049349d009bbd08b6e0c4786b6402`
**Synced on:** 2026-07-01
**Previous SHA:** `6e02f95ae3467f67ea14819485368d0a2d3f74a0`

### In-scope upstream commits pulled this cycle

| Short SHA | Date | Subject |
|-----------|------|---------|
| `54376c14` | 2026-06-02 | fix: close SQLite storage in Harness.cleanup() (#2507) |
| `98306a99` | 2026-06-04 | refactor: avoid yaml.load() to silence security scanner false positives (#2523) |
| `6f053f68` | 2026-06-23 | docs: move docs to canonical.com/juju/docs/ops (#2545) |

### Adaptations this cycle

All three upstream changes are Python 3.8-compatible with no adaptation required.

#### `54376c14` — close SQLite storage in `Harness.cleanup()`

Added `self._framework.close()` after `self._backend._cleanup()` in the
`cleanup()` method. This eagerly closes the `SQLiteStorage` sqlite3 connection,
preventing `ResourceWarning: unclosed database` errors under pytest `-W error`.
No adaptation needed — the call is plain Python and compatible with ops 2.23+.

#### `98306a99` — avoid secret-scanner false positives

Two harness.py changes landed in this commit:
- In `add_oci_resource`, `'password': 'password'` is replaced with a local
  `default_cred = 'password'` variable to sidestep secret-scanner false
  positives. No adaptation needed.
- The same commit also modified `ops/_private/yaml.py`, which ops-harness does
  **not** vendor — it delegates to `ops._private.yaml` at runtime, so that
  sub-change is out of scope and was not applied here.

#### `6f053f68` — update docs URL to canonical.com/juju/docs/ops

The deprecation-warning URL in `Harness.__init__` was updated from
`https://documentation.ubuntu.com/ops/latest/howto/write-unit-tests-for-a-charm/`
to `https://canonical.com/juju/docs/ops/latest/howto/write-unit-tests-for-a-charm/`.
No adaptation needed.

---

## 2026-06-01 — baseline established

**Upstream SHA:** `6e02f95ae3467f67ea14819485368d0a2d3f74a0`
**Upstream commit subject:** `fix: treat remote unit zero as explicit (#2454)`
**Synced on:** 2026-06-01

### In-scope upstream commits pulled this cycle

_None — this entry establishes the baseline. canonical/operator HEAD at time
of sync equals the baseline SHA; no new in-scope commits exist._

### How the baseline was determined

The initial ops-harness sync commit (`8da3737`, "Sync harness from
canonical/operator 3.7.1") explicitly recorded `canonical/operator@6e02f95a`
as its source. The current canonical/operator `main` HEAD is also `6e02f95`,
confirming this is the correct baseline with no gap.

The last commit that actually touched `ops/_private/harness.py` within the
50-commit shallow history visible at baseline time was `208af9b` ("fix: pass
the endpoint name through to relation-get"), which predates `6e02f95` and is
therefore already included in the synced content.

### Standing adaptations

The following changes are permanently applied to `src/harness/harness.py`
relative to the upstream `ops/_private/harness.py`. Every future sync must
re-apply (or carry forward) these diffs.

#### 1. Absolute imports (always required)

Upstream uses relative imports from inside the `ops` package:

```python
# upstream
from .. import charm, framework, model, pebble, storage
from ..charm import CharmBase, CharmMeta, RelationRole
from ..jujucontext import JujuContext
from ..model import Container, RelationNotFoundError, _StatusName
from ..pebble import ExecProcess
from . import yaml
```

ops-harness rewrites these as absolute imports because it lives outside the
`ops` package:

```python
# ops-harness
from ops import charm, framework, model, pebble, storage
from ops._private import yaml
from ops.charm import CharmBase, CharmMeta, RelationRole
from ops.model import Container, RelationNotFoundError
from ops.pebble import ExecProcess
```

`TYPE_CHECKING`-guarded imports are likewise rewritten to the `ops.*` form.

#### 2. ops 2.x / 3.x symbol shim

ops 3.x renamed several internal symbols relative to ops 2.x.  The harness
targets ops 2.23+, so the following runtime shim is injected after the
absolute-import block:

```python
if typing.TYPE_CHECKING:
    from ops.jujucontext import JujuContext
    from ops.model import _StatusName
else:
    try:
        from ops.jujucontext import JujuContext
    except ImportError:
        from ops.jujucontext import _JujuContext as JujuContext
    try:
        from ops.model import _StatusName
    except ImportError:
        from ops.model import StatusName as _StatusName
```

The JujuContext constructor also changed name (`from_dict` → `_from_dict`);
the call site is guarded with a matching try/except:

```python
try:
    self._juju_context = JujuContext._from_dict(context_environ)
except AttributeError:
    self._juju_context = cast(
        'JujuContext',
        JujuContext.from_dict(context_environ),  # type: ignore[attr-defined]
    )
```

#### 3. Python 3.8/3.9 runtime type-alias compatibility

`from __future__ import annotations` makes *annotations* lazy, but type
aliases, functional `TypedDict`s, base classes, and `default_factory`
arguments are **evaluated at import time**.  Upstream uses PEP 604 (`X | Y`)
and PEP 585 (`dict[...]`, `list[...]`) syntax that only works at runtime on
Python 3.10+/3.9+.  These are replaced with `typing.*` equivalents:

| Upstream (Python 3.10+) | ops-harness (Python 3.8+) |
|-------------------------|---------------------------|
| `bytes \| str \| …` | `typing.Union[bytes, str, …]` |
| `int \| None` | `typing.Optional[int]` |
| `dict[K, V]` (at runtime) | `typing.Dict[K, V]` |
| `list[T]` (at runtime) | `typing.List[T]` |
| `ExecResult \| None` | `typing.Optional[ExecResult]` |
| `collections.abc.Callable[[…], …]` (subscripted at runtime) | `typing.Callable[[…], …]` |
| `dict[str, str \| int \| float \| bool]` as base class | `typing.Dict[str, typing.Union[…]]` |

#### 4. Dataclass `default_factory` with typed constructors

Upstream uses `default_factory=dict[int, set[str]]` and
`default_factory=set[str]`, which call the generic alias as a zero-argument
factory — valid on Python 3.9+ but not 3.8.  Replaced with named helper
functions:

```python
def _new_grants() -> dict[int, set[str]]:
    return {}


def _new_user_secrets_grants() -> set[str]:
    return set()


# in the dataclass:
grants: dict[int, set[str]] = dataclasses.field(default_factory=_new_grants)
user_secrets_grants: set[str] = dataclasses.field(default_factory=_new_user_secrets_grants)
```

#### 5. `State` dummy-class docstring

Upstream has a bare `pass` body for the dummy `State` placeholder class.
ops-harness adds a one-line docstring to satisfy linters:

```python
"""Dummy placeholder for ops.testing.State.

Only used as a type annotation when scenario is not installed,
so the body is intentionally empty.
"""
```

---

## Sync procedure (for future maintainers)

1. Note the `Last-synced SHA` from the most recent entry in this file.
2. In the `canonical/operator` checkout, run:
   ```
   git log --oneline <last-sha>..HEAD -- ops/_private/harness.py
   ```
   to list in-scope upstream commits since the last sync.
3. Compute the diff:
   ```
   git diff <last-sha>..HEAD -- ops/_private/harness.py
   ```
4. Apply the diff to `src/harness/harness.py`, re-applying the standing
   adaptations from §1–5 above to any new code.
5. Update this file: new SHA, date, commit list, and any new adaptation notes.
6. Branch `sync/upstream-YYYY-MM-DD`, commit
   `chore: sync harness from canonical/operator@<short-sha>`, push, open PR.
