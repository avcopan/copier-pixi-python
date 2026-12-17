# copier-pixi-python

A Copier template for Pixi-based Python packages.
`template/` (`_subdirectory`) is what gets generated.
The repo root has its own tooling that mirrors the generated projects (tbump releases, Lefthook hooks, `pixi run init`/`hooks`).
[`README.md`](README.md) is the reference for how everything works.
Agents in generated repos are pointed at it (the Home Repo's AGENTS.md), so a change updates the README sections it affects in the same commit.
Read the relevant section before changing anything.
The Rust counterpart is [copier-pixi-rust](https://github.com/avcopan/copier-pixi-rust); keep the two consistent when a change applies to both.
Test `pixi run copier-update` and releases by hand in a real project generated from the template.

## Workflow

- Generate a scratch project, including uncommitted template changes:
  `pixi exec --spec copier copier copy --vcs-ref=HEAD --defaults -d package_name=my_pkg -d author_name=x -d author_email=x@x.x -d github_org_name=x -d prefix_channel=x/x <abs path to this repo> <dest>`.
  Use absolute paths, because a relative template path is stored relative to the cwd.
- `pixi run test` (`tests/test_template.py`, 30–50 s locally with a warm cache, about 35 s in CI) generates a project, runs its `pixi run init` and `pixi run pre-commit`, checks for a clean tree, and builds the docs and the conda package.
  This end-to-end test is the only template test.
  Extend it by running more of the generated project's real tasks.
  Don't add render or file-list tests: they are redundant once the integration test passes, and they break on every small change.
  The test must stay readable: if testing a task needs non-trivial setup (e.g. `copier-update`, which needs a released template snapshot), verify it by hand instead.
  Run it locally when a change can break a generated project's tasks or build: `pixi.toml.jinja`, `pyproject.toml.jinja`, `lefthook.yaml`, `template/scripts/`, `template/.github/`, `great-docs.yml.jinja`, `copier.yml`, or the generated source and tests.
  For other changes, such as `.gitignore`, READMEs, CHANGELOG or comments, push the branch and let CI's `test` workflow run it.
  Always run it before preparing a release.
- `pixi run pre-commit` runs this repo's own hooks (Ruff on `tests/` only, actionlint, clean-tree check).
- Releases: add CHANGELOG `[Unreleased]` entries, then `pixi run release X.Y.Z` (tbump tags and pushes; `release.yml` runs the test, then makes a GitHub release).
  Work on a feature branch and push it after committing; push `main` only when the user asks for that push, and never force-push.
  The user does all releases: commit and prepare a release (CHANGELOG entries, passing test, clean tree), then say the version to use, but never run `pixi run release`.
  `copier update` follows the latest tag.
  README-only changes are not released, since they don't affect generated projects.
  Check `git describe --tags` before claiming that something is unreleased.

## Conventions

- Keep the template minimal.
  Rank proposed additions (CI hardening, extra metadata, platform matrices) by value against complexity, and give a do/optional/skip recommendation.
  Recommend only what fixes a real failure or confusion, and prefer the smallest fix.
- Explanations go in the template repo's `README.md`.
  `template/README.md.jinja` stays minimal.
- README style: one sentence per line, as full sentences.
  Use bold lead-ins ending with a period (`**Documentation.**`), menu names in backticks (`Settings > Pages`), and links written as "[these instructions](...)".
  Setup sections first say briefly what a command does, then list the required manual steps as bold numbered items, so they can't be missed.
  Lump minor prompts into one line, and link out for details.
- Dependency bounds follow the dependency policy in the Home Repo (`docs/dependencies.md`: in-house packages `==` their release; `requires-python` and core packages SPEC 0, other external ones `>=latest`; no upper bounds; newest dev tools); that includes the template's own `requires-python` (`>= 3.13`, since Python 3.12 dropped out of SPEC 0 in 2026 Q4).
- Pixi environments: only split them for test isolation.
  `test` stays separate from `dev`, so that the tests catch run dependencies that are missing but that `dev` happens to provide.
  Docs and other tools go in the `dev` feature, grouped with comments; separate docs environments were tried before and only complicated things.
- Split independent changes into separate commits and review rounds.

## Pitfalls

- Local dependencies (`scripts/local.sh`, `pixi run local start|stop`), checked 2026-10-30 with tetramol and a local automol:
  - The published dependency goes in `pyproject.toml` (`pixi run add`), plus a `pypi-conda-map` entry if it isn't on conda-forge under that name.
    Only the `# local:true` line is needed in `pixi.toml` `[dependencies]` (e.g. `automol = { path = "../automol" }`); a `# local:false` line is redundant.
    The exception is a PyPI-only dependency (`pypi-conda-map` → `false`, e.g. qcdata): it needs both lines in `[pypi-dependencies]`, since nothing else installs it (see the README).
  - `pixi run local start` runs in the `dev` env, so it fails when the local:false state can't solve (e.g. the bound asks for an unreleased version); `./scripts/local.sh start` works then.
  - pixi intersects the path dependency with the pyproject bound, so the local checkout's version must satisfy the bound (equal it, for an in-house `==` pin).
    Bump the version in the dependency's repo before raising the bound.
  - Until the dependency's new code is released, `pixi run pre-commit` (which runs `local stop` and tests against the published version) fails. Use `pixi run pre-commit-local`.
  - `start` and `stop` stash and restore `.pixi/` and `pixi.lock` as `.pixi_local_{true,false}*`, seeding `true` from `false` with rsync hardlinks. This worked as designed.
- Sandboxed agents: pixi builds need the sandbox disabled (activation scripts write to `/tmp`).
  `.git/hooks` and `.git/config` are read-only, so the user must run `pixi run lefthook install`, `pixi run init` and `pixi run hooks on|off`.
  The installed hook script contains the repo's absolute path, so after a repo moves, the hooks need `pixi run lefthook install`.
  `hooks on` only unsets `core.hooksPath`.
  Inside the sandbox, `~/.gitconfig` is hidden: commit with `git -c user.name=... -c user.email=...`.
  Commits made in the sandbox skip the hooks, so run `pixi run pre-commit` first.
- Inside an activated pixi env (Lefthook under `pixi run`, direnv), the active env overrides a task's `default-environment`.
  That is why the hook steps use an explicit `-e`.
- `solve-strategy = "lowest"` (not `lowest-direct`).
  `ca-certificates`/`tzdata` are constrained in the `lowest` feature.
- Lefthook 2.2:
  - Command names sort numerically (`10-` runs after `2-`).
  - In a YAML-merge override, the entry needs its own `run:`.
  - Stashing unstaged changes needs at least one commit.
  - `output: [summary, failure]` still prints a failing step's own output. Piped output then has no colour codes (they were all in the box drawing), so `colors` stays at its default. `--colors auto` doesn't override `colors:` in the config; `--colors on` does.
- The `check-clean` hook (`git diff --exit-code`) rejects commits while other changes are unstaged.
  To commit part of the tree, run `git stash push --keep-index --include-untracked` first.
- A project generated from a dirty template records a nonexistent `_commit`, so `copier update` fails with "Unknown revision".
  That is why `copier-update` is tested by hand.
  Inline conflicts are unmerged in the index (stage 1 = old template, 2 = project, 3 = new template).
- Great Docs: the template targets released v0.17.0 (root `great-docs.yml`, `great-docs/_site/`).
  The upstream `main` branch (and its docs site and skills) use a different `docs/` layout.
  The 0.17.0 wheel doesn't bundle its skills; they are vendored in `template/.agents/skills/` (`template/.claude/skills` is a symlink to it, kept by `_preserve_symlinks: true`) via `git archive v0.17.0 skills/`.
  `great-docs init` prompts unless its `.gitignore` entries already exist.
- The `.gitignore` entry for the docs build dir is anchored (`/great-docs/`), because otherwise it also ignores `.agents/skills/great-docs/`.
  Run `git check-ignore` when vendoring files.
- Ruff formats Python blocks in `.md`, so `.agents` and `.claude` are excluded from Ruff.
- Copier validators: use Python string methods (e.g. `isidentifier()`); there are no regex filters.
