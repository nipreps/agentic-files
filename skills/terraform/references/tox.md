# tox

Both tracks. On the pixi track tox holds **only** the pre-release envs; on
the uv+tox track it holds all test envs (`uv-tox.md`).

## Where the config goes

`[tool.tox]` in `pyproject.toml` (tox >= 4.21; >= 4.22 with
`dependency_groups`). Delete `tox.ini` and the tox sections of `setup.cfg`
(`[tox:tox]`, `[testenv*]`, `[gh-actions]`). Reason: one file for project
and tool config, and TOML tox config is what the exemplars use.

Carry over what something still uses: `pass_env`, `set_env`, test commands,
and core settings such as `skip_missing_interpreters` and env `labels`.
Drop envs nothing runs (e.g. `build`/`publish` envs when CI builds with
`pipx run build`), after checking CI, docs and the Makefile.

- **Test splits stay as the repo has them** (unit/integration, fast/slow,
  by marker, `-k` or path), on the envs that run them today: nipost's
  integration tests on its newest env and `min` became `py314-integration`
  and `min-integration`.
- **tox-gh-actions goes**, with its `[gh-actions]` mapping. CI names each
  env (`tox run -e`, `ci.md`).

## Pre-release tests

tox + tox-uv `py3XX-pre` envs, one per supported minor plus the next
in-development one, installing from the scientific-python nightly-wheel
index. Add the in-development Python only once it reaches beta, unless every
runtime dependency is pure Python. Reason: numpy builds nightly wheels for a
new Python only from its beta, so an alpha env builds numpy from source, if
it resolves at all. They run in a weekly
`prerelease.yml` (+ `workflow_dispatch`, + push to `ci/prerelease`) that
opens an issue on failure; workflow details in `ci.md`.

The `pre` envs cover the test splits the locked envs run. A split that runs
only on some locked envs gets one `pre` env on the newest test env's
Python (nipost: `py314-pre-integration` beside `py314-integration`).
Reason: an upcoming release can break the slow tests alone.

Reason: these must resolve fresh every run. On the pixi track, pixi cannot
leave an environment out of `pixi.lock`, and `pixi lock --check` fails when
one is missing. On the uv track, `uv.lock` holds released versions from
PyPI, not nightly wheels.

**None for a package with no runtime dependencies:** no `py3XX-pre` envs
and no `prerelease.yml`. Reason: pre-release tests catch upcoming releases
of the package's dependencies breaking it. Without dependencies, only test
tools would move, and that tests nothing about the package.

pixi-track shape (exemplar: sMRIPrep `pyproject.toml`):

```toml
[tool.tox]
requires = ["tox>=4.22", "tox-uv"]
env_list = ["py313-pre", "py314-pre", "py315-pre"]

[tool.tox.env_run_base]
description = "Tests against pre-release dependencies"
pip_pre = true
dependency_groups = ["test"]
pass_env = ["TEMPLATEFLOW_HOME", "TEST_DATA_HOME", "FORCE_COLOR", "NO_COLOR"]
commands_pre = [["python", "scripts/fetch_templates.py"]]
commands = [["pytest", { replace = "posargs", default = ["-n", "auto"], extend = true }]]

[tool.tox.env_run_base.set_env]
UV_INDEX = "https://pypi.anaconda.org/scientific-python-nightly-wheels/simple"
UV_INDEX_STRATEGY = "unsafe-best-match"
```

Carry the repo's existing `pass_env` and test `set_env` (e.g.
`FSLOUTPUTTYPE`) over. `commands_pre` is there only for TemplateFlow users
(`ci.md`).

**Where tox runs on Windows** (a Windows job in the test or pre-release
workflow), `pass_env` adds `getpass.getuser()`'s sources, `LOGNAME`, `USER`,
`LNAME` and `USERNAME`, under a comment saying so (exemplar: nireports
`tox.ini`). Reason: tox passes none of them (4.67.19 passes `USERPROFILE`,
not `USERNAME`), and Windows has no `pwd` fallback, so `getuser()` raises
`OSError`.

**Pitfall: tox `dependency_groups` with `pip_pre`.** Check that the
pre-release flag reaches the group's installs (`tox run --notest -e
py3XX-pre`, then the installed versions), not only the package's own
dependencies. Fix if it doesn't: `UV_PRERELEASE = "allow"` in `set_env`.

**Pitfall: old pytest and coverage crash on nested TOML arrays.** Releases
that parse `pyproject.toml` with the `toml` library fail on nested arrays,
such as `[tool.tox]` `commands`. `min` installs them and breaks once
`[tool.tox]` lands, though it passed before (pytest < 7.1, coverage < 6.0).
Fix: the development-tool floors (`python-and-dependencies.md`) are far
newer; rerun `min` after every `pyproject.toml` change, not only dependency
changes.
