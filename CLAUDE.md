## What this repo is

The GitHub profile README for github.com/MsShawnP. `README.md` is the whole product: it renders on the profile page. There is no build and no app.

## Figures and the canon

- Every Cinderhaven figure in `README.md` must match the platform canon: `reference/CINDERHAVEN_CANONICAL.md` in the cinderhaven-data-platform repo. Locally the vendored `reference/canonical_values.json` is the copy to read.
- `reference/canonical_values.json` and `reference/supersedes.txt` are vendored copies. Refresh them only with `scripts/refresh_canonical.py`; never edit them by hand.
- `python scripts/check_canonical_drift.py` is the only CI check; it runs on every push and pull request and fails on any retired figure. A gitleaks pre-commit hook (`.pre-commit-config.yaml`) guards secrets locally.

## State files

Read `PLAN.md` and `HANDOFF.md` at session start; `DECISIONS.md` and `FAILURES.md` as relevant. This repo is public: state files hold only what a stranger may read.

## Design System

Read `../../reference/lailara-design-system/LAILARA_DESIGN_SYSTEM.md` (path relative to this checkout under `projects/active/`; from any other location it is `<projects>/reference/lailara-design-system/`) before any visual work — colors, typography, layout, components, charts, voice, interactions. It is the single source of truth.

---
