# Python support and dependencies

Both tracks. Feeds Goals 1 and 3 and the Merge order section.

## Python support

Classify the project, then take its row:

| Project type                                    | Supported Pythons                                                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Library                                         | Every CPython release not yet end-of-life (about 5 years after release). Floor: oldest non-EOL release. |
| Library depending on scientific Python packages | SPEC 0; SPEC 0 + 1 year only where the project says so.                                                 |
| Reusable application                            | Releases under 3 years old.                                                                             |
| Script or terminal application                  | Releases under 2 years old.                                                                             |

- Most NiPreps packages depend on numpy, scipy and nibabel: SPEC 0. Reason:
  the scientific stack drops Pythons on that schedule, so an older floor is
  untestable at the stack's own floors.
- **Check dates, don't estimate.** Compare today's date with the release and
  EOL dates on <https://devguide.python.org/versions/> and the SPEC 0 table.
  Write the date you checked into the design.
- A plain library's floor comes from EOL status, not SPEC 0. Dropping
  faster than its row needs a justifying `pyproject.toml` comment.
- Applications may drop older Pythons sooner, at the maintainers'
  discretion.
- **Changes when:** the repo states its own policy (README, contributing
  docs, a `pyproject.toml` comment). Floors that happen to match a longer
  window are not a stated policy.
- A drop touches `requires-python`, classifiers, the CI matrix, tox
  `env_list`, the `min` Python pin, and docs naming the version.
- **The newest test env (pixi `dev`, the last uv+tox `py3XX`) runs on the
  newest minor where every compiled dependency has wheels.** Settle it in
  the survey: in `uv.lock`, every package with `cpXY` wheels needs the
  newest minor's tag (nipost's h5py had `cp314` but no `cp315`); without a
  lock, resolve for that Python (`uv pip compile --python-version 3.X`) and
  check the compiled packages' wheels on PyPI. Not `--only-binary :all:`,
  which also rejects sdist-only pure-Python packages. If one lacks them,
  that env takes the newest minor that has them, with a comment naming the
  package, and the other `py3XX` envs are the minors strictly between `min`
  and it. The newer minor stays in `requires-python` and the classifiers.
  Reason: a builder who finds this mid-build reworks the env list and CI
  matrix the design fixed.

## Floors, not pins

- **Core scientific packages** (numpy, scipy, matplotlib, pandas,
  scikit-image, scikit-learn, …: the SPEC 0 table) get their SPEC 0 floors as
  of today: the oldest release whose support window has not ended on today's
  date. Not the quarter's drop list, which names releases weeks before their
  windows end. Raise any lower floor; keep a higher one.
- **Development tools** (pytest and its plugins, coverage, mypy, sphinx:
  what the dependency groups install to test, type-check or build docs)
  get their newest release that supports the `requires-python` floor
  (lookup in `SKILL.md`). Reason: `min` tests the package's floors, not its
  tools'; a tool only has to run on every supported Python, and old ones
  break on new config (`tox.md`, nested TOML arrays). Their config follows
  the new floors (Development-tool config).
- **Exception: packages a group installs to test compatibility with**,
  though the package doesn't depend on them (nilearn, templateflow). They
  follow the runtime rules: SPEC 0 for core scientific packages; other
  floors stay.
- **Other floors stay**, raised only where `min` cannot resolve or run them,
  and then to the lowest version that works. Reason: a floor is a promise
  `min` tests; raising it without cause drops users for nothing.
- Declare every package the code imports directly, even one another
  dependency pulls in.
- The manifest (`project.dependencies`, groups, pixi features) states lower
  bounds only; the lockfile holds exact versions. `==` and `X.Y.*` appear
  only on each environment's Python. Turn each existing pin into a floor
  (`X.Y.*` → `>=X.Y`); the lock keeps the version until an update. Reason:
  pins in the manifest duplicate the lock and stop `min` from testing
  floors.

**Pitfall: floors that don't resolve.** `nipype >= 1.9` gave 1.9.1 because
1.9.0 requires `numpy<2`; there is no py313 conda build of `pyyaml` 6.0.1.
Fix: raise the stated floor to what resolves (`nipype >= 1.9.1`,
`pyyaml >= 6.0.2`).

## Development-tool config

Config written for older tools stays behind when their floors rise, with
cruft from before the old floor too. For every tool with config, not only
pytest (`[tool.pytest.ini_options]`, `[tool.coverage]`, `[tool.mypy]`,
`[tool.ruff]`, or `pytest.ini`, `setup.cfg`, `.coveragerc`, `mypy.ini`),
the design lists the edits (`docs/conf.py`: `docs.md`):

- **Config warnings:** run the tool in the locked working env (pixi `dev`,
  uv's `.venv`) and take every warning it prints about its config (pytest
  `PytestConfigWarning`, ruff deprecated settings, mypy unrecognized
  options, coverage "Unrecognized option").
- **Each option the config sets, looked up in the tool's current
  configuration reference** (those entries only, not the whole docs): drop
  it where its value is the default at the new floor
  (`junit_family = "xunit2"`, pytest >= 6); rename a deprecated or aliased
  name (`xfail_strict` → `strict_xfail`); fold options into one the floor
  offers (`--strict-config` and `--strict-markers` → `strict = true`,
  pytest >= 9); take the extending form where an option replaces a default
  list the config means to keep (ruff `exclude` repeating the defaults →
  `extend-exclude`). `minversion` becomes the new floor or goes.

Keep settings that are choices, not defaults (`-x`, `filterwarnings`, a
`norecursedirs` that replaces the default list). Rerun the suite after:
pytest's `strict` also turns on `strict_parametrization_ids`. Reason: a
changelog read from the old floor misses cruft older than it, and the
reference entries for the options in use are a short read.

## Extras vs dependency groups

Decide **each extra separately**, one line each in the design:

- Only contributors and CI install it (tests, docs, style): it becomes a
  `[dependency-groups]` entry (`test`, `doc`).
- Users install it: it stays an extra.
- Nothing installs it (e.g. a `style` extra for a linter no job runs, a
  duplicate `docs` beside `doc`): remove it.
- Alias extras users rely on (`all`) stay, pointing at the extras that
  remain.

**Reason:** Dependabot treats groups as development dependencies and extras
as production ones, which decides how it files security updates.

**Changes when:** a consumer installs the extra (e.g. another repo's CI runs
`pip install pkg[test]`); then it stays, or the consumer moves first.

Find who installs each extra: install docs, CI, Dockerfiles, tox `extras`,
and consumers (`gh search code 'pkg[extra]'`, the NiPreps org first).
**Don't decide by import search:** some extras only switch on behavior in a
dependency and are never imported (duecredit, indexed_gzip).

Groups install with `pip install --group test` (pip >= 25.1), tox
`dependency_groups` (tox >= 4.22) and `uv sync --group`; pixi includes a
group as the feature of the same name, so it needs no copy under
`[tool.pixi.feature.test]`. Rename `tests` to `test` when converting, to
match the feature.

## Consumers and merge order

Find the repos that depend on this one (`gh search code` for
`<pkg> @ git+`, `<pkg>>=`, the NiPreps org first) and how: a release floor,
a git ref, or a lock. Code search needs `gh` auth; without it, read the
likely consumers' `pyproject.toml` on their default branches
(`https://raw.githubusercontent.com/nipreps/<repo>/<branch>/pyproject.toml`;
for a NiPreps library: fMRIPrep, sMRIPrep, NiBabies, MRIQC, dMRIPrep,
SDCFlows). Then write the Merge order section:

- **Python drop.** A consumer that locks this repo from git and still tests
  the dropped Python breaks at its next lock (e.g. sMRIPrep dropping 3.12
  breaks a consumer that locks `smriprep@master` and tests 3.12 in `min`):
  the consumer drops first, or the break is accepted. A consumer on releases
  only stops receiving new versions (accepted under SPEC 0).
- **Pitfall: default-branch renames break consumers pinning `@master`**
  (fMRIPrep's `niworkflows @ git+…@master` after niworkflows moved to
  `main`). Fix: the consumer moves its ref first; flag it in the design.
