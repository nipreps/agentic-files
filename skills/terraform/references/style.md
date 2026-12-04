# Style

## Hooks

pre-commit, `.pre-commit-config.yaml`, revs frozen by
`pre-commit autoupdate --freeze` at execution time. An existing config's
revs are refreshed in one of the plan's first commits (`ci.md`, Action
pins), before hooks are added:

- `pre-commit-hooks`: non-rewriting checks only (`check-yaml`,
  `check-toml`, `check-added-large-files` excluding `pixi.lock`), plus any
  fixers the repo already runs. Reason: new fixers would rewrite unrelated
  files.
- `ruff-check` (`--fix --show-fixes`), restricted to the repo's existing
  linter rules: flake8's `E`, `W`, `F` and its ignores, say. Remove the old
  linter's config (`[tool.flake8]`, `.flake8`, `.pep8speaks.yml`).
- **`ruff-format` only where the repo already uses ruff format, or where
  the frozen rev changes fewer than 10 lines tree-wide**, as counted by
  `ruff format --diff`. It then gets one standalone formatting commit,
  before the hook lands, covering every file it rewrites, Markdown code
  blocks included.
  Otherwise no `ruff-format`. Reason: in nitransforms it would have
  rewritten 28 of 38 files.
- `codespell`, with `[tool.codespell]` skipping lockfiles, SVGs, notebooks
  and build output; `ignore-words-list` for real identifiers.
- `zizmor` (config in `ci.md`).
- `uv-lock` on the uv+tox track (`uv-tox.md`).

The survey counts what each new hook flags tree-wide. The design fixes
exactly those lines (typos, the lines ruff flags) or excludes a path and
says why (e.g. notebooks the old linter never checked); it never restyles
other lines. The one exception is `ruff-format`'s standalone commit.

**Pitfall: ruff's pycodestyle `E1`/`E2`/`E3` rules are preview-only** (all
but `E101`). They have been in preview since ruff added them (0.0.269; `E3`
0.2.2), per <https://docs.astral.sh/ruff/rules/>, and still were in 0.17.6:
`ruff check --isolated --select E1,E2,E3` reports nothing on a file with
E111/E201/E231/E302 errors, while `--preview` reports all of them. Without
preview, ruff enforces far less than flake8 did. Fix:
`[tool.ruff.lint] preview = true`.

## Enforcement

pre-commit.ci, with a `ci:` block:

```yaml
ci:
  autoupdate_schedule: quarterly
  autoupdate_commit_message: "chore: update pre-commit hooks"
  autofix_prs: false # new configs only
```

`autofix_prs: false` goes only in a repo new to pre-commit.ci. Where the
repo already runs it (a `ci:` block, a pre-commit.ci badge, or
`pre-commit-ci[bot]` commits in `git log`), keep its autofix setting as it
is, including an absent key (on). Reason: whether the bot pushes fixes to
contributors' PRs is the maintainers' call, already made.

Remove the CI lint jobs it replaces. Reason: hook versions update
themselves, and contributors get checks without a workflow to maintain.
A maintainer must enable pre-commit.ci for the repo: say so in the design.
Match the commit message to the repo's commit format.

pre-commit.ci gives hooks no network or token at run time (`uv-tox.md`).
zizmor needs no `ci: skip`: without a token it runs its offline audits
only (1.33.1: "running in offline mode by default"). Its online audits,
such as known-vulnerable action pins, run only where a contributor runs it
with `GH_TOKEN`.
