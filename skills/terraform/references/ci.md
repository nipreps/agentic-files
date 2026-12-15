# CI

GitHub Actions on both tracks; CircleCI where the repo has it. The uv+tox
test matrix is in `uv-tox.md`.

## Test workflow (pixi)

- Matrix `environment: [dev, min, <py3XX…>]`; `prefix-dev/setup-pixi` with
  `pixi-version` (the one version, `pixi.md`),
  `environments: ${{ matrix.environment }}`, `locked: true`; then
  `pixi run -e ${{ matrix.environment }} test`.
- Remove `setup-python`, tox, tox-gh-actions and apt-installed tools the
  environment now provides. Keep test-data and TemplateFlow caches and the
  Codecov upload.
- A workflow named after tox (`tox.yml`) becomes `test.yml`, `name: Test`;
  update the badges.
- Triggers name the default branch the survey found.

## Test workflow (uv+tox)

The matrix is in `uv-tox.md`. **An existing layout of one job per OS
running the whole `env_list` is kept**, not migrated to a per-env matrix.
Reason: it already runs every env on every OS the repo tests, and a per-env
matrix would multiply jobs (OS × env) without adding coverage. These jobs
run a bare `tox run`, so the `py3XX-pre` envs stay out of `env_list`, in the
`pre` label (`uv-tox.md`); otherwise every PR would test nightly wheels on
every OS. Drop tox-gh-actions (`tox.md`): a matrix names each env with
`tox run -e`.

## Scheduled test runs

Drop a scheduled (cron) run of the test envs, on both tracks:

- pixi: every env, `min` included, is in `pixi.lock`, so a scheduled rerun
  tests the same versions.
- uv+tox: only `min` resolves fresh, and only its indirect dependencies
  move; its direct ones sit at their floors.
- Both: new releases reach the lock through updates (Dependabot `uv` on
  uv+tox, `pixi update` on pixi); the weekly pre-release run, where there is
  one, covers upcoming ones.

## Pre-release workflow

Only where the package has runtime dependencies (`tox.md`).
`prerelease.yml` (the decision is in `tox.md`): `schedule` weekly,
`workflow_dispatch`, push to `ci/prerelease`; `setup-uv`,
`uv tool install --with tox-uv tox`. Its layout follows the test
workflow's:

- **Per-env matrix** (the pixi track; uv+tox where tests run one job per
  env): a matrix of the `py3XX-pre` envs, `tox run -e <env>`. On uv+tox the
  envs are only in the `pre` label, so each needs its own
  `[tool.tox.env.<env>]` table (empty is enough); tox refuses `-e` for an
  env named only in a label.
- **One job per OS running the whole `env_list`** (uv+tox): one job runs
  `tox run -m pre`. Reason: a suite fast enough to run every locked env in
  one job is fast enough to run every `pre` env in one.

On any failure, a separate `report` job (`needs: test`,
`if: ${{ failure() }}`, `runs-on: ubuntu-slim`, `permissions: issues: write`)
opens or updates an issue from `.github/workflow_failure.md` (e.g.
`JasonEtco/create-an-issue`). The test job keeps the workflow's read-only
permissions and needs no step that re-fails it. Exemplar: sdcflows
`prerelease.yml` (nipreps/sdcflows#581). Reason: the jobs running nightly
wheels get no write access, and a run updates the issue once, not once per
failed env. Scheduled runs notify only the workflow's author otherwise.
Replace inline issue scripts with this, for uniformity across repos.

**Pitfall: "has no usable .tox-info.json"** after `tox c`. tox-uv 1.39.0 and
1.39.1 create env directories during `tox c` that tox >= 4.68.4 refuses to
run in. Upgrade tox-uv (fixed in 1.39.2); don't reorder `tox c` steps or add
`--recreate`.

## sdist job

A job that tests the built sdist (`test-packages` in sMRIPrep) keeps its
download, unpack and version checks, then runs `setup-pixi` inside the
unpacked sdist (it contains `pixi.lock`) with `locked: true` and
`pixi run -e dev test`. Gate: if `locked: true` fails because the sdist's
editable package version differs from the lock, stop and report; never drop
`locked`.

## Tests that need tools

Tests that skip without FSL, ANTs, FreeSurfer, … (skip markers, `has_fsl`,
`Info.version()` checks) often skip on Actions today and run only in
CircleCI's image. With the tools in `dev` and `min`, Actions runs them too.
Gate: measure locally first; if any fail, or the `dev` suite takes over ~30
minutes on 4 cores, stop and report before choosing between fixing them,
leaving them to CircleCI (exclude their paths on Actions), or dropping tools
from the Actions envs. Name the tests the survey found and their skip
conditions.

**Pitfall: TemplateFlow race under xdist on an empty cache.** Parallel
workers fetch the same template at once and fail. Fix: a pixi
`fetch-templates` task that `test` depends on
(`depends-on = ["fetch-templates"]`); tox `commands_pre` runs the same
script. Restore the TemplateFlow cache in CI as before.

## CircleCI

NiPreps repos often build the Docker image and run long tests on CircleCI.
Change it only as other goals require: remove a docs job that moves to
Actions (and its entries in other jobs' `requires`), follow a renamed
Dockerfile stage. It calls `python`/`pytest` from the image's `PATH`, so an
image whose interface is unchanged needs nothing else.

## Action pins

The plan's first commits refresh every pin: `uvx gha-update` on every
workflow the design doesn't delete, then `pre-commit autoupdate --freeze`
on an existing `.pre-commit-config.yaml` (`style.md`). Each is its own
commit, before any other change. New `uses:` lines added later get pinned
by `gha-update` too, with a `# vX` comment. Reason: zizmor flags
known-vulnerable pins on lines the work never touches, and refreshing
first keeps the bumps out of the functional commits. The design records no
SHAs.

## zizmor and Dependabot

- `zizmor.yml` (exemplar: sMRIPrep): `unpinned-uses` `ref-pin` policies for
  trusted actions; `dangerous-triggers` ignore for `pixi-lock-push.yml`
  (and any `workflow_run` docs workflow), each with a comment saying why.
  The hook itself is in `style.md`.
- Dependabot `github-actions` entry, quarterly, with `groups` and
  `cooldown`. Reason: security updates ignore the schedule (`uv-tox.md`),
  so a quarterly interval delays only routine bumps. A dependency joins the
  first group it matches (GitHub's options reference), so on the pixi
  track the `pixi-lock-action` group (`pixi.md`) goes first, and a `"*"`
  catch-all after it takes every other action into one PR:

  ```yaml
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: quarterly
    groups:
      # pixi track: the pixi-lock-action group (pixi.md) goes here, first
      actions:
        patterns: ["*"]
    cooldown:
      default-days: 7
  ```

- A maintainer must enable Dependabot security updates in the repository
  settings: say so in the design. Reason: the quarterly schedules rely on
  security updates arriving off-schedule.

**Pitfall: zizmor findings in the new workflows.** (1) Dependabot without
`cooldown` fails zizmor: add it. (2) Pre-release workflows must restore
caches read-only (`actions/cache/restore`) or by exact key only (cache
poisoning). (3) Inline suppressions go on the `with:` line
(`with: # zizmor: ignore[cache-poisoning]`), not the `uses:` line, so
`gha-update` keeps them. (4) A workflow without an explicit `permissions:`
block fails `excessive-permissions`: set `permissions: { contents: read }`
at the top and widen per job (`issues: write`). Fix or justify inline every
finding.

## Exemplars

sMRIPrep (`master`): `.github/workflows/build_test_deploy.yml` (test and
sdist jobs), `prerelease.yml`, `.github/workflow_failure.md`, `zizmor.yml`,
`.github/dependabot.yml`. nitransforms (`master`):
`.github/workflows/test.yml` (test-data cache with datalad). Exemplars may
still carry a daily cron or a different matrix; the decisions here win.
