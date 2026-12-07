# pixi track

The repo needs conda packages. One `pixi.lock` drives tests, CI, docs and
Docker; tox stays only for pre-release tests (`tox.md`).

## Manifest

Requires pixi >= 0.59 (`solve-strategy`). Shape, in `pyproject.toml`:

```toml
[tool.pixi.workspace]
channels = ["https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/public", "conda-forge"]
platforms = ["linux-64"]

[tool.pixi.environments]
default = ["production", "conda"]  # bare-metal install
dev = ["test", "conda"]            # newest Python, newest dependencies
min = ["test", "conda", "min"]     # oldest Python, lowest dependencies
py312 = ["test", "py312"]          # one per minor strictly between min and dev
docs = ["doc"]

[tool.pixi.pypi-dependencies]
mypkg = { path = ".", editable = true }
[tool.pixi.feature.production.pypi-dependencies]
mypkg = { path = ".", editable = false }

[tool.pixi.feature.min]
solve-strategy = "lowest-direct"
[tool.pixi.feature.min.dependencies]
python = "3.11.*"                  # oldest supported minor

[tool.pixi.feature.py312.dependencies]
python = "3.12.*"

[tool.pixi.feature.conda.dependencies]
fsl-flirt = ">=2111.4"             # conda-only tools, floors only
# 1. From conda in the lock (pulled in by the tools); keep in sync with project.dependencies
numpy = ">=2.0"
nibabel = ">=5.3"
# 2. Other project.dependencies built against numpy
scipy = ">=1.13"
# 3. Indirect dependencies built against numpy
scikit-learn = ">=1.5"
```

- Floors only; pins only on each environment's Python (see
  `python-and-dependencies.md`). Remove `solve-group`s, an `editable`
  feature, and `pypi-options.dependency-overrides`; build selectors on tools
  (e.g. `build = "*qt6*"`) stay.
- **A pin kept for a known bug is still a pin** (e.g. `libitk = "5.4.0.*"`
  with an issue link). Drop it only where the design names a test that
  exercises the bug; the tool-gated test gate (`ci.md`) then shows whether
  the bug returns. Otherwise, or if it returns, make it an exclusion or
  upper bound with the link, not `==`, and list it under "Left to the
  builder". Reason: a numerical regression no test covers would reach
  production images silently.
- **BLAS picks nothing imports** (`mkl`, `mkl-service`): drop them unless the
  lock shows a package needs them; conda-forge numpy uses OpenBLAS unless a
  `libblas=*=*mkl` selector is set.
- **The `conda` feature's Python packages**, three groups: (1) packages the
  lock shows coming from conda, (2) other `project.dependencies` built
  against numpy, (3) indirect dependencies built against numpy. Copy each
  floor exactly from `project.dependencies` (or SPEC 0 for indirect ones);
  `"*"` lets conda go below it. Pure-Python PyPI dependencies stay out.
- A container environment (`production` + a container feature + `conda`)
  exists only where the repo already splits a production image (`docker.md`).
- `dev` is also the working env (`pixi shell -e dev`); add no separate
  development env. Reason: the working and test envs aren't distinct, and a
  duplicate env costs disk.
- `dev` may need its own feature with `python = ">=3.NN"` (newest minor):
  unconstrained, pixi can pick an older Python (niworkflows got 3.13).
- Test tasks in the `test` feature; a docs task in `doc` taking the output
  directory or Makefile variables as arguments. The `test` task keeps the
  old test command's options (durations, coverage, `-n auto`). Carry the
  test environment variables the old config set (tox `set_env`, e.g.
  `FSLOUTPUTTYPE`) into the task's `env` or the feature's `activation.env`.
- `.pixi/` in `.gitignore` and `.dockerignore`; in `.gitattributes`:
  `pixi.lock merge=binary linguist-language=YAML linguist-generated=true`.
- Delete `env.yml`, `requirements*.txt` and the old manifest pieces they
  replace.

**Pitfall: a PyPI requirement conda already satisfies cannot be lowered.**
Pixi solves conda first, then PyPI; a package a conda tool pulls in is fixed
before uv runs, so `lowest-direct` cannot lower it. Fix: make it a direct
conda dependency in the `conda` feature, with its floor.

## Tools in `min`

Yes: `min` carries the `conda` feature, so tool-gated tests run at the
floors too.

**Pitfall: lowest-direct takes the lowest version but the newest build.**
numpy 2.0.0's newest build is py312, which drags Python to 3.12.0. Fix: pin
`min`'s Python minor. A tool's newest build can also hold a floor up
(nitransforms: ants' newest build pinned an hdf5 that held h5py at 3.13
over its 3.11 floor). **Changes when** that happens: move the tools to a
`tools` feature in `default`/`dev` only.

## `py3XX` environments

One per minor strictly between `min` and `dev` (none if they are adjacent).
Omit `conda` when the tests pass or skip without the tools. Reason: `dev`
and `min` already test with tools; these check the Python version only, and
solve faster without them.

## One pixi version

Use the default `pixi-version` of `nipreps/pixi-lock-action`'s
`check/action.yml` at its latest tag (lookup in SKILL.md) for every
`setup-pixi`, the `ghcr.io/prefix-dev/pixi:<v>` Docker stage and RTD.
Reason: the same lockfile can read clean under one pixi version and stale
under another. List every mismatch the survey found.

## Lock freshness

Use the two caller workflows from the `nipreps/pixi-lock-action` README at
the latest tag (`pixi-lock.yml` checks, `pixi-lock-push.yml` pushes), with
`bot-name: nipreps[bot]`, `bot-email: bot@nipreps.org` in NiPreps repos, and
the README's Dependabot group so both pins move together. Replace any copied
lock workflow. Reason: pixi locks differ by platform, so locks from Mac
contributors needed maintainer fixes; the action regenerates them on Linux.
The push caller carries the README's `# zizmor: ignore[dangerous-triggers]`.

**Pitfall: bot lock commits pushed with `GITHUB_TOKEN` don't trigger CI on
same-repo PRs.** Fix: none in the action; the contributor pushes again or
reopens the PR. Say so in contributor docs.

Every `pixi.lock` change is its own commit, recorded with
`datalad run "pixi lock"` (or `pixi update`), after the manifest commit that
prompts it. The action follows the same convention.

## Verify

The method behind the standard verification:

1. `pixi lock`, then `pixi list -e min`.
2. Compare Python and every direct dependency with its stated floor.
3. Each package built against numpy that `min` shows from `pypi` (pandas,
   scikit-learn, …), direct or not, moves to the `conda` feature with its
   floor (from `project.dependencies` if direct, SPEC 0 if indirect).
4. After changing floors, `pixi update -e min`: `pixi lock` keeps a locked
   solve that still satisfies the manifest.
5. Raise floors that cannot resolve (`python-and-dependencies.md`).
6. Run the tests in `min` and at least one other environment.

## Exemplars

- sMRIPrep (`master`): `pyproject.toml` `[tool.pixi.*]`;
  `.github/workflows/{build_test_deploy,prerelease,pixi-lock,pixi-lock-push,docs}.yml`;
  `zizmor.yml`; `.github/workflow_failure.md`.
- nitransforms (`master`): `Dockerfile`, `.readthedocs.yaml`,
  `.github/workflows/test.yml`; the `tools` feature.
- fMRIPrep (`master`): anything neither covers.
- `nipreps/pixi-lock-action` README: the caller files and the Dependabot
  group.
