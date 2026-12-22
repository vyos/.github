# AGENTS.md

## Project purpose

Org-wide community-health repo for the `vyos` GitHub organisation. Hosts the canonical reusable GitHub Actions workflows (`workflow_call`) consumed across `vyos/*` repos, the `get-token` composite action, the central `typos` check and allowlist, plus PR-validation, mirror-reconciliation, and XML preprocessor scripts. Default branch is `production`; changes ship to all consumers immediately — no semver, no release process.

## Tech stack

- GitHub Actions YAML (11 reusable `workflow_call` workflows + 4 event-triggered workflows (`cla-check.yml`, `codeql.yml`, `get-token-smoke-test.yml`, `typos.yml`) under `.github/workflows/`; 1 composite action under `.github/actions/`).
- Python helpers (`scripts/check-pr-conflicts.py`, `scripts/override-default`, `scripts/transclude-template`).
- Minimal Python deps in `scripts/requirements.txt` (`requests>=2.32.0,<3.0.0`); `lxml` is pulled by consumer repos for the XML preprocessors.
- Shell helper (`.github/scripts/reconcile-rolling.sh`) used by the mirror pipeline.

## Build / test / run

No build system, test suite, or lockfile. To exercise a workflow before merging, call it from a consumer repo pinned to a feature branch (`uses: vyos/.github/.github/workflows/<name>.yml@<branch>`). `check-pr-merge-conflict.yml` accepts an `action-ref` input for this.

```
pip install -r scripts/requirements.txt
GITHUB_TOKEN=... GITHUB_REPOSITORY=vyos/.github GITHUB_EVENT_NAME=schedule \
  python scripts/check-pr-conflicts.py
python scripts/override-default <xml-dir>
python scripts/transclude-template <file.xml>
```

## Repository layout

- `.github/workflows/` (reusable) — staleness (`check-stale`), PR validation (`check-pr-merge-conflict`), linting (`lint-j2`, `lint-with-ruff`, `lint-with-darker-ruff`, `check-unused-imports`), security (`codeql-analysis`), LTS branch-name advisory (`lts-name-check-reusable`), package rebuilds (`trigger-rebuild-repo-package`, `trigger-and-wait-rebuild-repo-package`), mirror (`pr-mirror-repo-sync`). PR labeling, author-assign, title/commit-format, and base-branch conflict labeling moved to central Mergify rules in `vyos/mergify` (T8937 retirement). `check-pr-merge-conflict` is preserved — it covers the committed-conflict-marker case (T8934) that Mergify's `conflict` predicate cannot.
- `.github/workflows/` (event-triggered) — `cla-check` (calls the CLA reusable in `vyos/vyos-cla-signatures`), `codeql` (scans this repo via `codeql-analysis`), `get-token-smoke-test` (manual dispatch), `typos` (PRs to `rolling`/`circinus`/`sagitta`; enforced on product repos by an org ruleset, not by `uses:`).
- `.github/actions/get-token/` — composite action that mints a GitHub App installation token. Call it as a step; the token stays in the calling job.
- `.github/scripts/reconcile-rolling.sh` — rolling-branch reconciliation, run by `pr-mirror-repo-sync`.
- `_typos.toml` — central `typos` config and allowlist, read by `typos.yml` from `production`. Add confirmed false positives here.
- `.github/.typos.toml` — older `typos` config; no workflow in this repo reads it.
- `scripts/` — Python helpers.
- `profile/README.md` — rendered as the `vyos` org landing page.
- `CODEOWNERS`, `CONTRIBUTING.md`, `PRMirrorOnboarding.md`.

## Cross-repo context

This repo is the canonical workflow library for both orgs. Consumers reference workflows as `uses: vyos/.github/.github/workflows/<name>.yml@production` with no version pin. The mirror pipeline (`pr-mirror-repo-sync.yml`) runs only for repos listed in the central consumer list (`mirror/consumers.yaml` in the repo set by `CONSUMERS_REPO` in the workflow); the `MIRROR_ENABLED` variable is its kill-switch. `vyos/vyos-cla-signatures` provides the CLA reusable. `vyos-documentation` carries its own `lint-doc.yml` and `scripts/doc-linter.py`; they no longer live here.

## Conventions

- Commit / PR title format: `component: T12345: description`. Phorge task ID at https://vyos.dev mandatory. Enforced by Mergify merge protections (per-product-repo `invalid-task-id` rule + central `invalid-title`/`invalid-body`, T8966).
- This repo's own default branch is `production` (renamed from `current` in rollout 1c). Release-train branch model (in consumer repos, labeled by central Mergify base-branch rules): `rolling` (renamed from `current`), `circinus` (1.5 LTS), `sagitta` (1.4 LTS), `equuleus` (1.3 LTS).
- Backports: `@Mergifyio backport <branch>` (built-in Mergify command). The mirror pipeline does not inject these; it only marks mirror PRs with a `backport-pending` label.
- Workflows here must be reusable (`workflow_call`); avoid adding non-reusable workflows unless necessary (current exceptions: `cla-check.yml`, `codeql.yml`, `get-token-smoke-test.yml`, `typos.yml`).
- Many jobs include a non-fatal `bullfrogsec/bullfrog` v0.10.0 egress-audit step.
- Cross-org identity: the mirror pipeline and `lts-name-check-reusable` use GitHub App tokens from `get-token` (`vars.APP_CLIENT_ID`, `secrets.APP_PRIVATE_KEY`). The package-rebuild workflows still use the `PAT` and `REMOTE_OWNER` secrets.

## Notes for future contributors

- Any change merged to `production` ships to every consumer immediately. Test from a feature branch first via `uses:...@<branch>`.
- Onboarding a repo to the mirror pipeline: see `PRMirrorOnboarding.md` (outdated: it still describes `PAT`/`REMOTE_OWNER` secrets; `pr-mirror-repo-sync.yml` is authoritative).
- This repo is public: do not add references to internal resources.
- This file (`AGENTS.md`; `.github/copilot-instructions.md` is a symlink to it) is the authoritative working document for AI agents and contributors; keep it updated when conventions or layout change.
