# uv+tox track

The repo needs no conda packages. A committed `uv.lock` holds the locked
environments; tox with tox-uv runs every test env. The exemplar is acres
(nipreps/acres, `main`) once its migration has landed; check that its
`pyproject.toml` has `[tool.tox]` before using it. Until then, use the fuller
snippets here.

## Lock and envs

- **No tox `dev` env.** The working env is the `.venv` that `uv sync` makes,
  from the `dev` group uv installs by default:
  `dev = [{ include-group = "test" }, "pre-commit", …]` with the repo's
  other development tools, so `uv run pytest` works there. tox envs are
  named by Python or task. Reason: on pixi, `dev` is the working env and the
  test env at once; on uv, `.venv` is the working env, and a tox `dev` would
  duplicate it.
- Commit `uv.lock`. `docs` and every `py3XX` run with tox-uv's
  `uv-venv-lock-runner` (`uv sync --locked`) and `dependency_groups`.
  Reason: `uv.lock` is one universal solve that covers every supported
  Python through markers, so each `py3XX` installs the locked versions for
  its Python. (pixi solves each environment separately, which is why its
  `py3XX` are separate locked environments.)
- Only `min` is unlocked: `uv-venv-runner` with `lowest-direct`
  resolution, on the oldest Python. Reason: it tests the floors, which the
  lock doesn't hold.
- **`min` names the runtime dependencies in `deps`** (refs to
  `project.dependencies` and each extra it installs). Reason: tox-uv
  installs the groups and the package in separate `uv pip install` calls,
  so a group dependency's own dependencies resolve to their newest
  versions, and the package's floors are already met when its call runs.
  Checked 2026-12-04 on nipost: without `deps`, nilearn's floor pulled in
  numpy 2.5.5 and scipy 1.18.1; with it, numpy 2.2.0 and scipy 1.15.0, the
  floors. A package without runtime dependencies needs no `deps`.
- Every env that isn't `py3XX` (`min`, `docs`, `typecheck`, …) sets
  `base_python`. Reason: without it, the env runs on tox's own Python,
  which can be below `requires-python`.
- Free-threaded coverage the repo already has (`py3XXt` envs) becomes one
  `py3NNt` env on the newest `py3XX`'s free-threaded build, with
  `PYTHONGIL=0` in `set_env`. Add none where the repo has none.
- `py3XX`: one per supported minor above `min`'s, up to the newest with
  wheels (`python-and-dependencies.md`). `min` covers the oldest.
- `py3XX-pre` (`tox.md`) use `uv-venv-runner` too: they resolve fresh from
  the nightly index. A package with no runtime dependencies gets none.
- The `py3XX-pre` envs go in the `pre` label, not `env_list`, so a bare
  `tox run` (a per-OS job, `ci.md`) never runs nightly wheels. Run them with
  `tox run -m pre`. tox refuses `-e py313-pre` for an env named only in a
  label ("provided environments not found"); an env with its own table,
  even an empty `[tool.tox.env.py313-pre]`, takes `-e`.
- A lock-runner env fails on a stale lock: tox-uv passes `--locked` unless
  `uv_sync_locked = false`, `--frozen` is in `uv_sync_flags`, or `UV_FROZEN`
  is set; set none of them. Checked 2026-12-03 by raising a `test` group
  floor without `uv lock`, then `tox run -e py313`:

  ```text
  error: The lockfile at `uv.lock` needs to be updated, but `--locked` was provided.
    cause: Dependency group `test` changed in `<package>`
  ```

The snippet's runners were checked with tox 4.67 (`tox c -k runner`, then
`tox run --notest`): the `py3XX` envs run `uv sync --locked`, while `min`
and the `pre` envs run `uv pip install --prerelease allow`; `tox l` lists the
`pre` envs outside `env_list`. Checked 2026-12-04 with tox 4.67.19 and
tox-uv 1.37.10: `min`'s `deps` (above); with `else = ""`, a caller's
`UV_INDEX` was blanked (tox-uv passes `UV_*` through), and
`"{env:UV_INDEX:}"` keeps it.

**Pitfall: `runner` can't come from another env's config.**
`{ replace = "ref", env = "min", key = "runner" }` fails ("failed to load
… runner") because tox reads the runner before env configs exist. Fix: a
literal, or `{ replace = "ref", of = ["tool", "tox", "env", "min", "runner"] }`.

```toml
[tool.tox]
requires = ["tox>=4.42", "tox-uv>=1.37.10"]  # 4.42: factor conditions; tox-uv: the version checked
env_list = ["min", "py312", "py313", "py314"]  # py314: newest minor with wheels
# One per supported minor plus the next (tox.md); run with `tox run -m pre`
labels = { pre = ["py311-pre", "py312-pre", "py313-pre", "py314-pre", "py315-pre"] }

[tool.tox.env_run_base]
runner = { replace = "if", condition = "factor.pre", then = "uv-venv-runner", else = "uv-venv-lock-runner" }
dependency_groups = ["test"]
pass_env = ["FORCE_COLOR", "NO_COLOR"]
commands = [["pytest", { replace = "posargs", extend = true }]]
pip_pre = { replace = "if", condition = "factor.pre", then = true, else = false }

[tool.tox.env_run_base.set_env]
UV_INDEX = { replace = "if", condition = "factor.pre", then = "https://pypi.anaconda.org/scientific-python-nightly-wheels/simple", else = "{env:UV_INDEX:}" }
UV_INDEX_STRATEGY = { replace = "if", condition = "factor.pre", then = "unsafe-best-match", else = "{env:UV_INDEX_STRATEGY:first-index}" }  # uv rejects ""

[tool.tox.env.min]
runner = "uv-venv-runner"
base_python = ["py311"]  # oldest supported minor
uv_resolution = "lowest-direct"
# Floors the runtime dependencies; add a ref per extra the env installs
deps = [{ replace = "ref", of = ["project", "dependencies"], extend = true }]

[tool.tox.env.docs]
base_python = ["py314"]
dependency_groups = ["doc"]
commands = [["sphinx-build", "-W", "docs", "docs/_build/html"]]
```

## Keeping the lock consistent

The `uv-lock` hook runs `uv lock` (never `--upgrade`), so the lock follows
manifest edits without moving other versions:

```yaml
- repo: https://github.com/astral-sh/uv-pre-commit
  rev: <from pre-commit autoupdate --freeze>
  hooks:
    - id: uv-lock
```

Add `skip: [uv-lock]` to the `ci:` block from `style.md`; CI's locked
install catches a stale lock instead. pre-commit.ci allows network only
while installing hooks, not while running them, so `uv-lock` always goes in
`ci: skip`. Source: the maintainer's answer to a `uv-lock` DNS failure,
<https://github.com/pre-commit-ci/issues/issues/256> ("network is not
allowed at runtime ... you can utilize `ci: skip`"); pre-commit.ci does not
document it (pre-commit-ci/issues#249).

uv locks are platform-independent, so no lock action is needed.

The hook updates `uv.lock` in the commit that edits the manifest, so lock
changes from manifest edits go in that commit. `datalad run` records only
lock changes no edit prompts: `datalad run "uv lock --upgrade"`, each its
own commit.

## Upgrades

One Dependabot `uv` entry, quarterly, with one group covering all updates.
Reason: one PR a quarter keeps noise low.

```yaml
- package-ecosystem: uv
  directory: /
  schedule:
    interval: quarterly
  groups:
    uv:
      patterns: ["*"]
  cooldown:
    default-days: 7
```

Checked 2026-12-03 against GitHub's
[options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)
and
[security updates](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependabot-security-updates):

- `quarterly` is a valid `interval` (first day of January, April, July,
  October).
- A `groups` entry covers version updates only, unless it sets
  `applies-to: security-updates`. `cooldown` never applies to security
  updates.
- Security updates ignore the schedule: Dependabot opens one when an alert
  is raised.

Dependabot's `uv` parser types `project.dependencies` and every extra as
production, and every `[dependency-groups]` entry as development
([`uv.rb`](https://github.com/dependabot/dependabot-core/blob/30ff5a1c899074a7a9e139b2df1a9032fbc7bf22/uv/lib/dependabot/uv.rb),
`register_production_check`). The type selects `commit-message`
`prefix-development`, which security-update PRs also use, and `allow`
`dependency-type`. (The docs don't list `uv` for `groups` `dependency-type`.)
So test and doc dependencies are dependency groups (development), not extras
(production).

## CI

`astral-sh/setup-uv`, then tox; tox-uv fetches each Python, so no
`setup-python`. Where the repo has no test workflow, or one per env, use a
per-env matrix. Where it already has one job per OS running the whole
`env_list`, keep that (`ci.md`).

```yaml
permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        env: [min, py312, py313, py314]
    steps:
      - uses: actions/checkout@<sha> # vX
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@<sha> # vX
      - run: uv tool install --with tox-uv tox
      - run: tox run -e ${{ matrix.env }}
```

The `py3XX-pre` envs, where there are any, run in `prerelease.yml`, not in
this matrix, in the same layout as the test jobs (`ci.md`).
