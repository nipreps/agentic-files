# Docker

## Install from the lock

The image installs a **named** environment from the lock, never every one:

- pixi: a build stage `FROM ghcr.io/prefix-dev/pixi:<v>` (the one pixi
  version, `pixi.md`) runs `pixi install -e <env> --frozen`, first with
  `--skip <pkg>` on `pixi.lock` and `pyproject.toml` alone (dependency
  layer cache), then on the full source. `pixi shell-hook -e <env>` writes
  the activation script (minus `PATH`, which is set in the final stage).
  The final stage copies `.pixi/envs/<env>` and points `PATH`, `FSLDIR` and
  similar variables at it. Exemplar: nitransforms `Dockerfile`; fMRIPrep
  `Dockerfile` for a production image.
- uv: `uv sync --locked` with the groups or extras the image needs, each
  named; `--no-editable` for a production image. Never `--all-groups` or
  `--all-extras`: like `pixi install --all`, they install every test and
  docs dependency.

Keep the image's current role. Reason: CircleCI jobs and users run what
the image holds today.

- Tests run in the image (CircleCI): one image on `dev` (niworkflows).
- The repo already splits test and production images: a test stage on
  `dev` and a separate production stage on the env holding the `production`
  feature (sMRIPrep's `smriprep` env).

Keep other stages (FreeSurfer, AFNI, Workbench copies, TemplateFlow
prefetch, labels), their base images and their env vars. A TemplateFlow
prefetch stage on its own small image fetches data, not the package's
environment, so the unlocked-install anti-goal does not cover it. Replace
micromamba and wheel-building stages; delete `env.yml`. Verify:
`docker build`, then `--version` of each tool and an import of the package in
the image.

**Pitfall: `pixi install --all` (or `-a`) in Dockerfiles or scripts**
installs every test environment. Fix: name the environments needed.

## Wrappers

**Pitfall: wrappers that hard-code the container's Python path** (e.g. a
`PKG_PATH` with `python3.12/site-packages` for `--patch`) break when the
image's Python changes, and tie the wrapper to one minor. Fix: mount each
patched package at `/patches/<pkg>` read-only and pass
`-e PYTHONPATH=/patches`; drop the path constant and any "keep in sync"
comment. Verify with a `--dry-run` (add one if missing) that prints the
command and exits. Search the org's other wrappers for the same constant;
report any found there, as a non-goal here.
