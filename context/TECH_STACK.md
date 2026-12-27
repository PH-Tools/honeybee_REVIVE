---
DATE: 2026-07-15
STATUS: CANONICAL
---

# honeybee-REVIVE — Tech Stack

## Runtime

- **IronPython 2.7** for the model-extension code (loaded into Rhino via `honeybee_grasshopper_REVIVE`; `# -*- Python Version: 2.7 -*-` headers).
- **CPython ≥ 3.10** for the analysis/reporting code (pandas) and for tests/CI.

## Dependencies

Runtime (`pyproject.toml`): `honeybee-energy`, `pandas`, `ph-units`, and the ADORB calc via **PH-ADORB**. `pandas` is used only in the CPython-only paths (`honeybee_revive/output/`, dev scripts) — see `CODING_STANDARDS.md`.

Dev extras: `pytest`, `coverage`, etc.

## Packaging

- setuptools + wheel; five packages (`honeybee_revive`, `honeybee_energy_revive`, `honeybee_revive_standards`, `honeybee_revive_measures`, `ladybug_revive`). `honeybee_revive_standards` ships JSON via package-data. Published to PyPI as **`honeybee-REVIVE`**.

## Testing

- **pytest** — `python -m pytest`. Coverage via `coverage` (HTML → `_coverage_html/`). Tests mirror the packages (`test_honeybee_revive/`, `test_ladybug_revive/`, …).

## Formatting

- **Black** + **ruff** (line length 120), per the PH-Tools convention.

## Versioning & release

- **`main` requires CI and allows auto-merge.** The ruleset *main: CI must pass* requires the PR checks, so a PR can arm auto-merge and GitHub merges it once they pass. Repository admins (direct planning pushes) and the deploy key *Release bump (CI)* bypass it. The release job in `.github/workflows/ci.yml` pushes with that key (secret `RELEASE_DEPLOY_KEY`), because GitHub Actions' own token cannot bypass a repository ruleset. The key is written to disk only inside the push step; checkout keeps no credentials, so the dependencies, builds and tests in the same job never see it. Version commits carry `[skip ci]` (`message` under `[tool.bumpversion]`), and the job checks the marker before it pushes. An empty secret, a removed or read-only key, or a missing bypass all fail the release at the push step, before anything is published: fix the key or the ruleset, then run the workflow again.
- A push to `main` releases a version if anything outside `planning/`, `context/`, `docs/`, `.github/`, markdown and `.gitignore` changed since the latest release tag, whichever push brought it. A push that lands during a release makes that release's version push fail; the run of the later push then releases both changes, even if that push holds only docs. A run releases only code that it tested: if newer shippable code is on `main` when it reaches the release job, it releases nothing, and the run of the newer commit releases both changes. This holds for a manual run too, and the job's queue keeps every waiting run (`queue: max`). If the checks of the newer commit fail, nothing is released until a later push fixes them. If the newer commit has no run (`[skip ci]` in its message), run the CI workflow by hand on `main`.
- The version goes up by a patch, unless a pull request merged since the latest tag has the label `bump:minor` or `bump:major`; the highest label counts, for a manual run too. A label therefore still counts if a later run releases the change.
- **A release that failed at the PyPI upload:** its tag is already pushed. Re-run the failed job, or run the CI workflow by hand on `main`. The job finds that the latest tag is missing from PyPI (`.github/scripts/is_on_pypi.py`), builds that tag and uploads it, without a new version. Anything merged after the tag needs one more run. A build that fails pushes no tag, because the package is built first.
- **A release that reached PyPI but has no GitHub Release:** recover it the same way. The job finds the gap (`.github/scripts/has_github_release.py`) and creates the GitHub Release for that tag, without a new version. Both lookups check the latest tag only: once a newer version is tagged, an older one that never reached PyPI stays off it, and a missing GitHub Release must be made by hand (`gh release create <tag> --verify-tag --generate-notes`). If PyPI or GitHub does not answer, the run stops before it changes anything.
- `.github/tests/` tests the release job and runs in the `Tests` job. It is not under `tests/`, because a change there releases a version. The release decision and `test_release_job.py` are the same in honeybee_REVIVE, PH_units, honeybee_ref, PH_ADORB and PH_GH_Component_IO: change all five together. The recovery of a failed release and `test_publish_recovery.py` are the same in the first four, because PH_GH_Component_IO does not publish to PyPI. `is_on_pypi.py` and `has_github_release.py` are also the same files in PHX and honeybee_ph.
- Version in `pyproject.toml` `[project] version`. GitHub-Release-driven build/deploy via `.github/workflows/ci.yml`; `.github/workflows/notify-hub.yml` triggers a ph-docs rebuild.

## Docs

- `docs/` is a **spoke** in the ph-docs Astro hub (`index.md`, `nav.yml`, `getting-started.md`, `packages.md`). `nav.yml` already references a planned `api/` tree that does not yet exist on disk (generated at build time; see `context/AUTODOC.md`). Do not restructure `docs/`. See `docs/.instructions.md`.
