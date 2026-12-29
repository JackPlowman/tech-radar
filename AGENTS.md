# Tech Radar — AI Agent Instructions

## Project Overview

Personal static Tech Radar site hosted on GitHub Pages, rendering technology entries across 4 quadrants and 4 rings using **D3.js v7** (`d3.v7.min.js`) and **Zalando Tech Radar `radar-0.12.js`** (loaded via CDN), backed by JSON Schema validation and Playwright ARIA snapshot E2E tests in Python (`uv`).

## Architecture & Key Components

- `github-pages/index.html`: main page loading `d3.v7.min.js` and `radar-0.12.js`, managing light/dark theme switching (`localStorage` + `prefers-color-scheme`), fetching `./config.json`, and initializing `radar_visualization(...)` on `svg#radar` (`1450x1000`).
- `github-pages/config.json`: **primary data file** defining `date` (`YYYY.MM`) and `entries`.
- `github-pages/radar.css` and `github-pages/dark-mode.css`: light and dark theme stylesheets (`body.dark-mode`).
- `tests/schema_validation/config.schema.json`: JSON Schema (Draft-07, `additionalProperties: false`) validating `config.json`. CI copies `github-pages/config.json` into `tests/schema_validation/` before validating.
- `tests/ui/test_tech_radar.py`: Playwright suite verifying page title (`Jack Plowman's Tech Radar`), `#theme-toggle` (`dark-mode` class), and accessibility/content regression via `to_match_aria_snapshot` against `tests/ui/__snapshots__/tech-radar-home.aria`.
- `tests/ui/generate_snapshot.py`: captures a raw Chromium ARIA snapshot into `tests/ui/__snapshots__/tech-radar-home.aria`. When refreshing the snapshot, retain regex patterns for Firefox SVG spacing.
- `.github/actions/setup-tests-dependencies/action.yml`: composite action setting up Python, `uv`, Just, and optional Playwright browsers.
- `.github/tool-configurations/`: centralized linter and scanner configs (`.markdownlint-cli2.jsonc`, `.linkspector.yml`, `.yaml-lint.yml`, `trivy.yml`, `labeller.yml`, `labels.yml`).

## Critical Data Structure (`github-pages/config.json`)

The schema enforces `additionalProperties: false` at both top level and entry level:

- Top-level keys: `date` (`^\d{4}\.\d{2}$`, e.g. `"2025.07"`) and `entries` (non-empty array).
- Entry fields (all 6 required):
  - `quadrant` (`0..3`): `0` = Tools, `1` = Platforms & Cloud Services, `2` = Languages & Frameworks, `3` = Techniques & Methodologies
  - `ring` (`0..3`): `0` = EXPERIENCED, `1` = TRIAL, `2` = WATCH, `3` = MAINTAIN
  - `label`: non-empty string (`minLength: 1`, `maxLength: 100`)
  - `active`: boolean
  - `moved` (`-1..1`): `-1` = moved out, `0` = no change, `1` = moved in
  - `link`: valid URI string (checked post-deploy by Linkinator)

Example entry:

```json
{
  "quadrant": 2,
  "ring": 0,
  "label": "Python",
  "active": true,
  "moved": 0,
  "link": "https://www.python.org/"
}
```

## Commands & Workflows

Prefer `just` from the repository root (`Justfile` wires `mod tests 'tests/tests.just'`).

### Local Development

```bash
python3 -m http.server
# Open http://localhost:8000/github-pages/
```

### Schema Validation & UI Tests (`tests/tests.just`)

```bash
# Validate config.json against config.schema.json (mirroring CI)
cp github-pages/config.json tests/schema_validation/config.json
just tests::validate-schema

# Install dependencies and browsers
just tests::install             # uv sync --all-extras
just tests::playwright-install  # Install browser binaries and OS deps

# Run E2E tests (pytest ui -vv --reruns 2)
just tests::run                                        # Uses DEFAULT_PROJECT_URL
just tests::run "http://localhost:8000/github-pages/"  # Custom URL
just tests::run-ci chromium                            # Specific browser against DEFAULT_PROJECT_URL

# Regenerate Chromium ARIA snapshot
just tests::generate-snapshot "http://localhost:8000/github-pages/" chromium

# Python quality checks
just tests::ruff-checks         # Ruff format + lint check (target: py315)
just tests::ruff-fix            # Ruff format + lint fix (--unsafe-fixes)
just tests::ty-check            # Type check with ty
just tests::uv-lock-check       # Verify uv.lock is up to date
```

### Repo-Wide Checks (Root `Justfile`)

```bash
just prettier-check       # Check formatting across the repo
just prettier-format      # Format files with Prettier
just format               # Format all Justfiles
just format-check         # Check Justfile formatting
just editorconfig-check   # Validate .editorconfig compliance
just gitleaks-detect      # Secret scanning
just actionlint-check     # GitHub Actions syntax/lint checks
just zizmor-check         # GitHub Actions security audit (--persona=auditor)
just prek-check           # Validate .pre-commit-config.yaml
just actions-lock-check   # Verify .github/workflows/actions.lock
just install-git-hooks    # Install git hooks via prek
just update               # Relock actions and update prek hooks
```

## Deployment, CI & Pitfalls

- **ARIA snapshot maintenance:** Any change to `github-pages/config.json` or `github-pages/index.html` alters the rendered page tree and will break `test_radar_visual_regression` unless `tests/ui/__snapshots__/tech-radar-home.aria` is updated. Retain Firefox SVG spacing patterns when refreshing snapshots. `.editorconfig` intentionally exempts `tests/ui/__snapshots__/*` from EOF/newline/trailing-whitespace checks.
- **Python tooling (`tests/pyproject.toml`):** Requires Python `~=3.15.3` and `uv` `~=0.14.0`, with Ruff `select = ["ALL"]` + `E501` (`target-version = "py315"`), `ty`, and `vulture`.
- **GitHub Pages pipeline (`.github/workflows/deploy.yml`):** Builds `./github-pages` with `actions/jekyll-build-pages` into `./_site`, deploys via `actions/deploy-pages`, and then runs post-deploy Playwright UI tests across `firefox`, `chromium`, and `webkit` plus Linkinator link checks against the live site.
- **Self-contained workflows:** `.github/workflows/*.yml` are inlined directly in this repository (not external reusable workflows), with SHA-pinned Actions tracked in `.github/workflows/actions.lock`.
- **Repository hygiene:** Use LF (`\n`) line endings with a single trailing newline (except snapshot exemptions), keep `config.json` links live and valid, use signed commits, and open squash-merge PRs.
