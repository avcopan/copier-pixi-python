# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.2.3] - 2026-12-16

### Fixed
- `.gitignore`: ignore `/_freeze/`, Quarto's cache of executed cells, which Great Docs copies back to the project root after a build that runs code cells.

## [0.2.2] - 2026-12-16

### Changed
- `docs` workflow: also builds the documentation site on pull requests, so a page that fails to render shows up before the merge instead of after it. Only pushes to `main` (and manual runs) upload and deploy the site, and the concurrency group is per branch (`docs-<ref>`), so PR builds don't queue behind deployments while runs on `main` still deploy one at a time, in push order. A new push to a pull request cancels its older docs build.

## [0.2.1] - 2026-12-15

### Changed
- `lefthook.yaml`: a comment on the `check-clean` step explains that it is meant to pass only during a commit. While changes are unstaged (e.g. `pixi run pre-commit` before `git add`), it fails, which misled people and agents into chasing a non-problem.
- `lefthook.yaml`: quieter hook output. Lefthook prints only the summary and the output of failing steps (`output: [summary, failure]`), instead of about 4 KB of box drawing and colour codes per commit, all of which ended up in an agent's context. Colours stay on in a terminal, and piped output, as an agent sees it, now has no colour codes. Set `LEFTHOOK_OUTPUT` to see more.

## [0.2.0] - 2026-12-11

### Removed
- The `.claude/rules/` files (`python-style.md`, `dependencies.md`) and the `write-tests` skill. The coding standards and the dependency policy now live in a shared Home Repo, read during review instead of loaded into every session, and Matt Pocock's `tdd` skill takes over from `write-tests`. `pixi run copier-update` deletes them from a generated project.

### Changed
- Dependency bounds: SPEC 0 lower bounds apply only to `requires-python` and to core packages likely to share an environment (SPEC 0's list plus pydantic); other external packages keep the `>=latest` floor that `uv add` writes.

## [0.1.29] - 2026-12-08

### Changed
- `test-lowest` runs without coverage (`--no-cov`), in `pixi run test-lowest` and in the `test` workflow's `test-lowest` leg; the workflow step is renamed from "Run tests with coverage report" to "Run tests". Its Python predates 3.14, so branch coverage can't use coverage's fast `sys.monitoring` core, which made protomol's run 4× slower (388 s with coverage, 96 s without). The `test` environment still checks the coverage gate.

## [0.1.28] - 2026-12-08

### Added
- `pixi run release` stops if `CHANGELOG.md` has no entries under `[Unreleased]` (the new `changelog-check` task, `scripts/changelog-check.sh`), before it runs `test-lowest` or changes anything. Before, an empty `[Unreleased]` became an empty version entry and empty GitHub release notes. The template repo's own release has the same check.

## [0.1.27] - 2026-12-07

### Added
- `.claude/rules/python-style.md`: an "Imports" section. Code inside the package imports from the package with relative imports (`from .codec import Codec`, `from ..native import NativeOutput`); tests, which are outside the package, use absolute ones.

## [0.1.26] - 2026-12-04

### Changed
- The `write-tests` skill:
  - When the output is indexed by the input (one row per input temperature, atom, or species), a test asserts that the output's index matches the input's, and is named for it (`test_decode_temperatures_match_the_input_temperatures`).
  - A test names what it checks, not a vague noun: `test_decode_matches_mess_output`, not `test_decode_returns_the_table`.

## [0.1.25] - 2026-12-04

### Changed
- `uv.lock` is gitignored: `pixi run add` runs `uv add`, which leaves one behind.

## [0.1.24] - 2026-12-04

### Changed
- `pixi run test-one` runs pytest quietly (`-q --tb=no --no-header --no-summary`), so only what the test prints is shown.

## [0.1.23] - 2026-12-03

### Added
- `.claude/rules/python-style.md`: the order of items in a module (main class first, exceptions and private helpers last) and in a class body (constructors, then mutators, accessors, derived properties and algorithms, then dunder methods and private methods), with the import-time limits on that order.

## [0.1.22] - 2026-12-03

### Changed
- The `write-tests` skill, after its first use:
  - The test plan is a numbered list of node IDs, each with the bug it catches, approved in
    plain text even when the user asked for the tests to be written.
  - Each test is checked by breaking the behavior it claims to catch.
  - Each piece of logic is tested once, at the layer that owns it, and only the behaviors the
    feature is for.
  - A new section on inputs: generic inputs for generic code, few test classes, each layer
    tested without the one above it, a feature shown by contrast.
  - Errors are checked by a specific exception class, never by their message.
  - Tests are named for the behavior, and files for the module under test.
  - Roundtrips are no longer the preferred kind of test, and the rules ruff already enforces
    (docstrings present, `import pytest`) are gone.
- The starter tests follow it: `tests/test_layer1.py` and `tests/test_layer2.py` replace
  `tests/test_<package>.py`, and the version-printing `test_stub` is gone.

## [0.1.21] - 2026-12-03

### Added

- A `write-tests` agent skill (`.agents/skills/write-tests/`) that keeps Claude's tests few and high-signal: it proposes a one-line-per-test plan for approval before writing any, keeps to a small budget (each test must catch a bug no other test catches), prefers roundtrips and invariants to hard-coded values and rejects tautological ones, tests through the public interface with mocks only at system boundaries, leaves types, lint and imports to the commit hooks, and uses doctests for usage

## [0.1.20] - 2026-12-03

### Added

- `pixi run test-one <test>` runs one pytest test by its node ID relative to `tests/` (e.g. `test_mod.py::test_func`) and shows what it prints, as `pytest <test> -s --no-cov` run in `tests/` in the `test` environment, without the coverage report. Same name as copier-pixi-rust's `test-one`

## [0.1.19] - 2026-12-01

### Changed

- In-house packages are pinned exactly: `.claude/rules/dependencies.md` now says that a dependency on one of your own packages is `==` its release, in `pyproject.toml` and `pixi.toml` alike (`pixi run add <package>==<version>`), while external packages keep their SPEC 0 lower bounds and no upper bounds. `test-lowest` keeps these pins at their release (an `==` pin allows only one version), and the rules say never to lower one to make it pass. After updating, switch existing `>=` bounds on in-house packages to `==`.

## [0.1.18] - 2026-12-01

### Changed

- Faster pre-commit hook: it no longer runs `test-lowest`, and its test step skips tests marked `slow` (`pytest -m "not slow"`; the `slow` marker is registered in `pyproject.toml`). The `test` workflow still runs the full suite with both the newest and the lowest dependency versions, and `pixi run release` now runs `test-lowest` before `tbump`.

## [0.1.17] - 2026-11-23

### Changed

- `UV_NO_SYNC=1` in the `dev` environment, so `pixi run add`, `pixi run remove` and `pixi run uv ...` only update `pyproject.toml` and `uv.lock` and no longer sync a `.venv` in the project root. A stray `.venv` made great-docs run Quarto with it (it prefers `.venv/bin/python`), which broke `pixi run docs-build` (`No module named 'pygments'`). Delete an existing `.venv` after updating

## [0.1.16] - 2026-11-18

### Removed

- The `pixi run skills` task (`uvx library-skills --all --yes`). It cannot link skills in a Pixi project: the project is installed in editable mode, so library-skills also searches the project tree, finds a copy of each skill in every environment under `.pixi/`, skips them all as name collisions, and deletes existing links into another environment as orphaned. Elsewhere it only linked the skills of tool dependencies (FastAPI and Typer, through import-linter). Link dependency skills by hand instead (see the README)

## [0.1.15] - 2026-11-18

### Changed

- The vendored agent skills live in `.agents/skills/` (the agent-neutral location), and `.claude/skills` is a symlink to it (`_preserve_symlinks: true` in `copier.yml`), because Claude Code only reads `.claude/`. Ruff excludes `.agents` as well as `.claude`

### Added

- `pixi run skills` (`uvx library-skills --all --yes`) links the agent skills that your dependencies ship (SQLModel, FastAPI, ...) into `.agents/skills/`. With the symlink there is one set of links, so the `--claude` flag is not needed

### Migration

Before `copier update` (copier cannot replace a real `.claude/skills` folder with the symlink):

1. If the project has skill links of its own in `.claude/skills/` (such as `sqlmodel`), note them.
2. `git rm -r .claude/skills` and commit.
3. Run `pixi run copier-update`. It deletes the new skill files through the symlink, so restore them by copying `template/.agents/skills` from the template clone into `.agents/skills/`.
4. Links that were tracked in `.agents/skills/` survive the update. Recreate the others by hand (`ln -s ../../.pixi/envs/default/lib/python3.X/site-packages/<pkg>/.agents/skills/<pkg> .agents/skills/<pkg>`), and commit. Don't use `pixi run skills`: it was removed in the next release, because it deletes such links (see there).

## [0.1.14] - 2026-11-13

### Fixed

- Zed ran pyrefly, pyright and pylsp alongside ty, because the `"..."` in `.zed/settings.json` stood for every Python language server not named in the list, including the ones Zed's own default list turns off. The list is now just `["ty", "ruff"]`.

## [0.1.13] - 2026-11-12

### Added

- The release workflow first checks that the version tag is on `main`, and stops otherwise, so that a tag on another branch can't publish a release.

### Changed

- The `prefix_channel` question also accepts a prefix.dev primary channel, which has no owner part: `<channel>` instead of `<owner>/<channel>`.

## [0.1.12] - 2026-11-09

### Changed

- `pixi run init` also sets up a clone of an existing project: in a directory that is already a Git repository, it skips `git init` and the initial commit (which used to commit any uncommitted changes) and doesn't print the commands for adding a remote

## [0.1.11] - 2026-11-09

### Added

- Floors in the `lowest` feature for old transitive packages that break `test-lowest` on Python 3.13 (`typing-extensions >=4.12`, `libstdcxx-ng >=13`), and PyPI wheels only (`no-build = true`), so that unbounded transitive PyPI dependencies don't resolve to ancient source releases.
- `.claude/rules/dependencies.md`, which tells Claude Code how to bound dependency versions: [SPEC 0](https://scientific-python.org/specs/spec-0000/) lower bounds for run dependencies, no upper bounds without a specific reason, and the newest versions of dev and test tools.

## [0.1.10] - 2026-11-02

### Added

- `.zed/settings.json`, which sets up Zed to match the pre-commit hooks: format on save with Ruff (which also sorts imports), and ty instead of basedpyright (see "Set Up Zed" in the README)

## [0.1.9] - 2026-10-30
### Changed
- The `prefix_channel` question asks for the full channel path, `<owner>/<channel>`, and rejects other values. A bare `<owner>` is not a channel, so publishing to it failed with `HTTP 403: Not authorized`.

## [0.1.8] - 2026-10-30

### Added

- A `conflicts` task (`pixi run conflicts`), which checks for unresolved merge conflict markers on its own, e.g. after a merge; the check is now in `scripts/conflicts.sh`, which the pre-commit hook and the `copier-update` instructions run directly, so that it also works when `pixi.toml` itself has conflicts
- `.vscode/extensions.json`, which recommends the Python (Ruff, ty), direnv, Tombi (for TOML schemas), GitHub Actions, and YAML extensions, so that VS Code loads the Pixi `dev` environment from `.envrc` (see "Set Up VS Code" in the README)
- `.vscode/settings.json`: format on save with Ruff, ty instead of Pylance, and pytest in the Testing view (`test` environment)

### Fixed

- Tombi warned that `pixi.toml` defines tables out of order; `[environments]` now comes before the `[feature.*]` tables, and `[feature.test.tasks]` follows `[feature.test.dependencies]`
- Ruff's `PLR2004` (magic value) failed on literal expected values in tests; it is now ignored in `tests/`

## [0.1.7] - 2026-10-21

### Fixed

- Rerunning a release that failed partway failed again on the packages that were already uploaded; the publish tasks now skip existing files (`pixi upload prefix --skip-existing`, `uv publish --check-url`)

### Added

- `docs.yml` lets a running Pages deployment finish before starting the next one (`concurrency: pages`)

## [0.1.6] - 2026-10-21

### Fixed

- PyPI showed no license; `license = "MIT"` and `license-files = ["LICENSE"]` are now set in `pyproject.toml`
- The GitHub link printed by `pixi run release` used the package name instead of the repository name

## [0.1.5] - 2026-10-20

### Fixed

- The PyPI page had no description; `readme = "README.md"` is now set in `pyproject.toml`

## [0.1.4] - 2026-10-20

### Fixed

- The `great-docs` agent skill was missing from `.claude/skills/`, because the `.gitignore` entry for the Great Docs build directory also matched it (the entry is now anchored as `/great-docs/`)

## [0.1.3] - 2026-10-20

### Added

- A pre-commit hook that fails on unresolved merge conflict markers and lists where they are

### Changed

- `pixi run init` ends with a reminder to link the documentation site under "About" on GitHub

## [0.1.2] - 2026-10-20

### Added

- A `repo_name` question, used for `[project.urls]` in `pyproject.toml`, which adds links to the GitHub repository in the documentation site

### Changed

- `great-docs.yml` is now part of the template (instead of being created by `pixi run init`), with the API reference discovered automatically and the PyPI link removed

## [0.1.1] - 2026-10-20

### Added

- A `pixi run copier-update` task, which runs `copier update` and commits the update if there are no conflicts, or else prints the conflicted files, the commands to commit, and a vimdiff cheat sheet
- `pixi run init` offers to set Git's merge tool to vimdiff

## [0.1.0] - 2026-10-20

### Added

- Documentation with Great Docs: `pixi run init` creates the default `great-docs.yml`, `pixi run docs-build` and `pixi run docs-preview` build and preview the site, and a docs workflow deploys it to GitHub Pages on every push to `main`
- The Great Docs agent skills (from great-docs v0.17.0) in `.claude/skills/`

## [0.0.2] - 2026-10-20

### Added

- Pre-commit hooks for the template repository (Ruff for the template test and actionlint for its workflows), and a `pixi run init` task to set up a clone

## [0.0.1] - 2026-10-20

### Added

- Initial release of the template, generating Pixi projects for pure Python development with:
  - Packaging and release for Conda (prefix.dev) with Pixi and for PyPI with UV
  - Formatting and linting with Ruff, import linting with Lint-Imports, and static typing with Ty
  - Testing with PyTest, with the newest and with the lowest compatible dependency versions
  - GitHub Actions workflow linting with actionlint
  - Git hooks with LeftHook
  - Versioning and release triggering with tbump
  - GitHub Actions workflows for testing and for publishing packages and GitHub releases
