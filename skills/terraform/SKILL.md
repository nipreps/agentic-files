---
name: terraform
description: >
  Use when modernizing a NiPreps or related Python repository's development
  infrastructure: moving tox, env.yml/micromamba or unlocked environments to
  locked pixi or uv+tox environments, with CI workflows, pre-commit, docs
  builds and Docker to match, or when asked to "terraform" a repo. Produces a
  design doc, not changes.
---

# Terraform a repository

Survey a repository and write **one design doc** for moving its development
infrastructure to locked environments. Make no changes to the repository.
Planning and execution come later, in the user's own workflow.

NiPreps assumptions, true of most targets: GitHub Actions for tests, often
CircleCI for heavier tests on the Docker image; TemplateFlow templates and
datalad-hosted test data fetched at test time; `linux-64` only; conda tools
(FSL, ANTs, AFNI, Workbench) from the FSL channel and conda-forge; a
lockfile change that no pre-commit hook makes (`pixi lock`,
`uv lock --upgrade`) is its own commit recorded with `datalad run`, while
the `uv-lock` hook's changes go in the commit that prompts them; bot identity
`nipreps[bot]` / `bot@nipreps.org`. Related repos (e.g. nipy/nitransforms)
follow the same practice.

Out of scope: non-Python repos, and repos with several manifests or
lockfiles. Say so and stop.

## Steps

1. **Conventions.** Read the repo's contribution guide, `AGENTS.md` /
   `CLAUDE.md`, PR template, `.pre-commit-config.yaml` and recent `git log`:
   commit and branch format, hooks, LLM policy. If LLM contributions are
   banned, stop: tell the user, write nothing.
2. **Survey** (table below). Read large files by excerpt. Record each finding
   with `file:line`.
3. **Track.** Pick pixi or uv+tox (below), then load the references that
   apply.
4. **Lookups** (table below).
5. **Write the design** from the template. Ask the user only questions whose
   answer changes what gets built, one at a time. Where you cannot ask, list
   them under "Open questions" and continue with your default, marked
   _(my call)_. Never ask what the survey, a lookup or a rule in the
   references settles; a check only the builder can run (does an image
   import, do newly enabled tests pass) goes under "Left to the builder",
   with what changes for each outcome.
   Where a reference changes what the repo does today (e.g. drops a
   scheduled test run), state the change and its reason in the goal; it
   is not a question. Before finishing, test each open question: if a
   reference states the answer (an env's role, which env a stage or image
   uses), delete it and state the change in the goal. Today's state wins
   only where a reference says to keep it.
6. **Hand off.** The user approves the doc; planning follows in their own
   workflow.

**Where the doc goes:** wherever the user or their workflow says. Never commit
it to the target repo unasked. If nothing says, ask.

## Survey

| Find                                                                                                                                                                                                                                    | Feeds                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Conda-only needs: `env.yml`, existing `[tool.pixi]`, micromamba in Dockerfiles, tool binaries (FSL, ANTs, AFNI, Workbench, …)                                                                                                           | track                       |
| Every pixi version reference (workflows, Dockerfile image tag, RTD config) and any mismatch                                                                                                                                             | pixi version                |
| `requires-python` (or `python_requires` in `setup.cfg`/`setup.py`), classifiers, CI Python matrix; compiled dependencies' wheels on the newest Python                                                                                   | Python support              |
| Dependency floors, pins (`project.dependencies`, or `install_requires`/`extras_require` in `setup.cfg`/`setup.py`); each extra, its packages and who installs it (install docs, CI, Dockerfiles, consumers); consumers pinning git refs | floors, groups, merge order |
| tox config and envs, wherever it lives: `tox.ini`, `setup.cfg` (`[tox:tox]`, `[testenv]`), `pyproject.toml` (`[tool.tox]`, `legacy_tox_ini`); which envs anything uses; test splits, free-threaded envs, tox-gh-actions                 | tox                         |
| Workflows and the OSes they test on, CircleCI, schedules, pre-release jobs, lint jobs, action pinning, zizmor, Dependabot                                                                                                               | CI                          |
| Docs host and where it builds; `docs/requirements.txt`                                                                                                                                                                                  | docs                        |
| How Docker installs the package, which env; each tool stage and what runs its commands; wrappers that hard-code container paths                                                                                                         | Docker                      |
| Pre-commit config, linters and their rules, what new hooks would flag tree-wide (counts)                                                                                                                                                | style                       |
| Development-tool config (`[tool.pytest.ini_options]`, `[tool.coverage]`, `[tool.mypy]`, `.coveragerc`, `docs/conf.py`, …) and the config warnings each tool prints                                                                      | tool config                 |
| Tool-gated tests (skip markers on FSL, ANTs, FreeSurfer, …), test-data fetching, suite runtime                                                                                                                                          | CI, gates                   |
| Contributor docs (`CLAUDE.md`/`AGENTS.md`, CONTRIBUTING, install docs, badges) naming old tools                                                                                                                                         | docs updates                |
| Default branch name                                                                                                                                                                                                                     | CI triggers, merge order    |

**Old packaging** (metadata in `setup.py`/`setup.cfg`, no `[project]`
table):

- **uv+tox track:** moving the metadata to `[project]` is a required part
  of Goal 1, done before `uv.lock` is created. Reason: without `[project]`,
  uv locks the root as a virtual project, so `uv.lock` holds only the
  dependency groups, not the package or its `install_requires`; lock-runner
  envs, Dependabot `uv` and the stale-lock check then miss every runtime
  dependency.
- **pixi track:** ask the user whether to move it. If they decline, the
  design edits `python_requires`, classifiers and floors where they live
  (`setup.cfg`/`setup.py`), and copies the `conda` feature's floors from
  `install_requires`. Without a way to ask, make it an open question and
  continue with the move _(my call)_.
- Either way, `[tool.tox]` goes in `pyproject.toml`.

Note what already matches the target state (a committed lock, dependency
groups, pre-commit). The design keeps it and says so; it does not redo it.

## Track

- **pixi** if the repo needs conda packages: tools, or packages not on PyPI.
- **uv+tox** otherwise.
- **The repo already uses pixi but needs no conda packages:** ask the user
  which track, right after the survey and before anything else. Their call.
  Without a way to ask, make it the first open question and continue with
  pixi _(my call: least churn)_.

Reason: of the two, only pixi locks conda packages; uv's lock is simpler
and platform-independent.

## References

Load each when its area is in the design:

| File                                                                | Load for                                                         |
| ------------------------------------------------------------------- | ---------------------------------------------------------------- |
| [python-and-dependencies.md](references/python-and-dependencies.md) | always: Python support, floors, extras vs groups, merge order    |
| [pixi.md](references/pixi.md)                                       | pixi track: manifest, pixi version, lock freshness, verification |
| [uv-tox.md](references/uv-tox.md)                                   | uv+tox track: `uv.lock`, tox-uv runners, Dependabot, CI matrix   |
| [tox.md](references/tox.md)                                         | always: `[tool.tox]`, pre-release tests                          |
| [ci.md](references/ci.md)                                           | GitHub Actions, CircleCI, action pins, zizmor, tool-gated tests  |
| [docs.md](references/docs.md)                                       | docs builds (RTD or gh-pages), contributor docs                  |
| [style.md](references/style.md)                                     | pre-commit, ruff, codespell, pre-commit.ci                       |
| [docker.md](references/docker.md)                                   | a Dockerfile or a wrapper that runs the image                    |

The references name exemplar files in sMRIPrep, nitransforms and fMRIPrep
(default branch, `master`). Read them for full shapes, and check each against
the target state here: exemplars lag, and where they differ, the references
win.

## Run-time lookups

Never write these from memory or copy them from an exemplar.

| Value                            | Source                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| pixi version                     | `gh api repos/nipreps/pixi-lock-action/tags` → highest version tag; then the default `pixi-version` input of `check/action.yml` at that tag. Tags, not releases: a tag can have no release (1.0.0 has none). Without `gh` auth: `git ls-remote --tags https://github.com/nipreps/pixi-lock-action`, then `https://raw.githubusercontent.com/nipreps/pixi-lock-action/<tag>/check/action.yml`. |
| `pixi-lock-action` tag and SHA   | the same tags call; the design records the tag and no SHA (not even as provenance); `gha-update` pins it at execution                                                                                                                                                                                                                                                                         |
| Supported Pythons, SPEC 0 floors | <https://devguide.python.org/versions/> and <https://scientific-python.org/specs/spec-0000/>, against today's date                                                                                                                                                                                                                                                                            |
| Development-tool floors          | `uv pip compile --python-version 3.X -` with the tools' names on stdin, 3.X the `requires-python` floor; each tool's resolved version is its floor                                                                                                                                                                                                                                            |
| Action SHAs                      | `uvx gha-update` at execution time, first on every kept workflow (`ci.md`); the design says so and records no SHAs                                                                                                                                                                                                                                                                            |
| Conda package for a tool         | `pixi search -c conda-forge '*<tool>*'`; the FSL channel's packages are the keys of `https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/public/channeldata.json`. Then confirm the package ships the command: `pixi exec -c conda-forge -s <pkg> -- <command> -help`, or `info/paths.json` in the package.                                                                                      |
| Hook revs                        | `pre-commit autoupdate --freeze` at execution time, first on an existing config (`style.md`)                                                                                                                                                                                                                                                                                                  |

**If a lookup fails** (no network, or `gh` unauthenticated and its fallback
fails), write the value as "unverified: run `<lookup>`" and go on. Never substitute a remembered value.

## Design-doc template

Use these sections, in this order. Mark each guess _(my call)_ and each user
answer _(user's call)_.

```markdown
# <Repo>: <target state in a few words>

Repository: <owner/name>, branch <suggestion in the repo's branch format>
from <remote>/<default branch> (<short SHA>).

## Intent

<Target state in 2–3 sentences. Track and why. Exemplars named, with refs.
What already matches the target and is kept.>

## Approaches

<Only where a real choice exists: options, trade-off, which is chosen and by
whom. Otherwise omit the section; the track goes in Intent.>

## Goals

### 1. Python support and floors

<Project type and support-table row; requires-python, classifiers; SPEC 0
floors for core scientific packages, as of the lookup date; other floors;
development-tool floors and their config edits.
Old packaging: the move to [project] (required on uv+tox).>

### 2. Environments

<pixi manifest or uv lock and tox envs; editable package in the manifest,
non-editable in production. Floors only; pins only on each environment's
Python. Existing pins and their replacements.>

### 3. Extras and dependency groups

<One line per extra: name → group | extra | removed, because <reason>.>

### 4. tox

<[tool.tox] in pyproject.toml; which envs; files and sections deleted.>

### 5. CI

<Test and pre-release workflows; schedules; lock freshness; action pins via
gha-update; zizmor; Dependabot (cooldown); CircleCI.>

### 6. Docs

### 7. Style

### 8. Docker and wrappers

### 9. Contributor docs

<Each goal names files and lines. A goal with nothing to change says so in
one line.>

## Non-goals

## Anti-goals

<The standard list, then repo-specific ones.>

## Constraints

<pixi version and how it was found; lock commits; the repo's commit, branch
and hook rules with file:line; LLM-policy disclosure if required.>

## Verification

<The standard checks that apply, then repo-specific ones. The gates that
apply, as stop-and-report steps.>

## Merge order

<Downstream consumers (git pins, locks of this repo), consumers on a Python
being dropped, default-branch renames. "None" if none.>

## Left to the builder

<Each check, and what changes for each outcome: "if <check> fails,
<what changes, including the env list, CI matrix and this design>".>

## Open questions

<Only if some could not be asked.>
```

**Standard gates.** Include each that the survey triggers, as "stop and
report; never weaken the lock to pass":

- `locked: true` fails on an unpacked sdist (a job that tests the sdist).
- `--locked` fails on RTD's shallow clone.
- Tests that newly run because tools are now installed fail, or the suite
  takes over ~30 minutes.

**Standard anti-goals:**

- CI, Docker or docs installing from an unlocked environment where a lock
  exists.
- Exact pins outside each environment's Python.
- Pre-release environments in `pixi.lock`.
- Style-only edits to lines the new hooks don't flag.
- Any change to where or how docs publish.

**Standard verification:**

- `pixi list -e min` / tox `min`: Python and every direct dependency at its
  floor (pixi: numpy-built packages from conda).
- `min` and newest-env (pixi `dev`, uv+tox's last `py3XX`) tests pass,
  with the same pass/fail set as the base.
- Docs build without new warnings.
- `pre-commit run --all-files` passes.
- `tox c` parses every tox env, and `tox c -m pre` the pre-release envs
  (where the package has runtime dependencies; on uv+tox they are only in the
  `pre` label).
- Lock check passes: `pixi lock --check` or `uv lock --check`.
- Docker build, and tool `--version` checks in the image, where a container
  runtime exists.
