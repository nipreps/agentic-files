# Docs

Docs builds from the lock, and contributor docs that name the old tools.

**Docs host: unchanged, never in this skill.** RTD stays RTD; gh-pages stays
gh-pages. Changing the host is a separate decision.

## Read the Docs

Build from the locked docs env. `.readthedocs.yaml` (exemplar:
nitransforms):

- pixi: `build.jobs.create_environment` installs the one pixi version (via
  `asdf`); `build.jobs.install` runs `pixi install -e docs --locked`;
  `build.jobs.build.html` runs the docs task into `$READTHEDOCS_OUTPUT/html`.
- uv: `build.jobs.pre_create_environment` installs uv (via `asdf`),
  `build.jobs.create_environment` runs `uv venv $READTHEDOCS_VIRTUALENV_PATH`
  (shape: acres `.readthedocs.yaml`); `build.jobs.install` runs
  `uv sync --active --locked --group doc` with
  `VIRTUAL_ENV=$READTHEDOCS_VIRTUALENV_PATH`, and RTD's own Sphinx build
  runs from that venv.

The install comes from the lock. Reason: local and live builds then use the
same versions. Keep `sphinx.configuration` and any build step that already
works; only the install changes (e.g. `--frozen` → `--locked`). On uv, don't
add a custom `build.jobs.build.html` or `-W`. If warnings should fail the
build, that goes in the `docs` tox env or task, not on RTD. Gate: if
`--locked` fails on RTD's shallow
clone (the editable package gets a different version), stop and report;
never drop `--locked`. Simulate it from a `git clone --depth 1`.

## gh-pages

One Actions `docs.yml`: build from the locked docs env on PRs (upload the
HTML as an artifact), deploy on the default branch and tags. Keep the
existing publish layout exactly: versioned directories, `versions.json`,
inventories. Drop CircleCI docs jobs and duplicate or dead
builds (e.g. a workflow guarded by `repository_owner != 'nipreps'` never
runs upstream). Run the deploy steps' Python through the docs env. Exemplar:
sMRIPrep `.github/workflows/docs.yml`. Reason: one build, from the lock,
which PRs exercise exactly as deploys do.

**The deploy job pushes with `GITHUB_TOKEN`**, never a deploy key: drop any
`ssh-key:` input, and give that job alone `permissions: contents: write`
(the workflow stays `contents: read`, `ci.md`). Its checkout keeps
credentials, with `# zizmor: ignore[artipacked]` on the `with:` line saying
`git push` needs them and nothing is uploaded. Reason: niworkflows'
`ssh-key: ${{ secrets.NIPREPS_DEPLOY }}` named a secret that didn't exist,
so checkout fell back to the token, and the new `contents: read` broke the
push (nipreps/niworkflows@f102889).

**The build job checks out the full history** (`fetch-depth: 0`), as the
deploy job does. Reason: a VCS-versioned package (hatch-vcs,
setuptools-scm) reads its version from the tags, so a shallow clone puts a
placeholder version in the built docs.

## Docs dependencies

`docs/requirements.txt` becomes the `doc` dependency group and is deleted.
Drop upper bounds and entries nothing in `docs/` uses; keep a floor or
exclusion only where an extension needs it. pixi: a `docs` environment
(`["doc"]`) and a `docs` task taking the output directory or Makefile
variables (`SPHINXOPTS`, `BUILDDIR`) as arguments; conda `pandoc` or
`graphviz` in `doc` if the build needs them.

**Pitfall: docs envs on the newest Python may lack wheels** (h5py had no
wheel for the newest Python). Fix: add the `conda` feature to `docs`, or
pin the docs env's Python to the newest minor with wheels, with a comment
saying why.

## Sphinx config

`docs/conf.py` follows the `doc` floors, as other tool config does
(`python-and-dependencies.md`). The design lists its edits:

- **Extensions built into Sphinx at the floor:** load the built-in and drop
  the package from `doc` (`sphinxcontrib-apidoc` → `sphinx.ext.apidoc`,
  Sphinx >= 8.2; `sphinxcontrib-napoleon` → `sphinx.ext.napoleon`).
  Built-in apidoc always writes `api/modules.rst`; link it from a toctree or
  add it to `exclude_patterns`, or `-W` fails.
- **Extensions nothing uses:** `ifconfig` without `.. ifconfig::`,
  `coverage` unless CI runs `-b coverage` (a check CI doesn't run checks
  nothing; the `sphinx-quickstart` Makefile's `-b coverage` target is no
  evidence, and stays as generated), `githubpages` off gh-pages.
  Keep `doctest` wherever docs or docstrings show `>>>` examples,
  directives or not. If `sphinx-build -b doctest` fails, that goes under
  "Left to the builder".
- **`autodoc_mock_imports`:** keep a module only where the locked docs env
  lacks it, or its import is slow or has side effects (time it in that env
  with a clean `HOME`). Reason: the docs env installs the package's
  dependencies, so most mocks are left from unlocked builds, and a mock
  hides real signatures.
- **Intersphinx:** build with `-n` and count links per site in the built
  HTML. Map each project unresolved references point to, drop inventories
  that resolve nothing, fix docstring references with wrong paths, and list
  what stays unresolved in the design instead of in `nitpick_ignore`.
  Reason: an unmapped project leaves dead links, and an unused inventory is
  a fetch that fails a `-W` build when its site is down.
- **Defaults, old names, dead references:** drop options at their default
  (`pygments_style = None`; `master_doc`, renamed `root_doc`, default
  `index`), settings for extensions not loaded (`scv_*`), paths that don't
  exist (`templates_path`), and fallbacks for Pythons below
  `requires-python` (`importlib_metadata`).
- **Static assets:** read each file `html_js_files` and `html_css_files`
  load, and drop those that need what the theme doesn't ship (jQuery, gone
  since Sphinx 6), then `html_static_path` if it empties. On gh-pages, a
  version switcher fed by `versions.json` is live unless its template or
  DOM hook is missing.

Gate: build with `-W` before and after, then diff the `api/` pages and the
HTML with asset hashes (`?v=…`) stripped. Any difference beyond assets
removed on purpose: stop and report.

## Contributor docs

Update what names old tools or versions: `CLAUDE.md`/`AGENTS.md`,
CONTRIBUTING, install docs, README and badges (renamed workflows).
Development setup shows the new commands (`pixi run -e dev test`; on
uv+tox, `uv sync` and `uv run pytest` for daily work and `tox run` for the
matrix; the docs build, `pre-commit install`); tox described as
pre-release only on the pixi track; a pip alternative uses
`pip install -e . --group test`. Where the repo adds a changelog fragment
per change (scriv `changelog.d/`, towncrier `newsfragments/`), add one in
its categories (a Python drop, the infrastructure change); otherwise leave
the changelog, which is written at release. Update existing docs only:
where a repo documents no development setup, don't add one here.
