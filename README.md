# vyos/.github

Shared GitHub configuration for the `vyos` organization: reusable GitHub Actions workflows, a composite action, and community-health files.

The default branch is `production`. Consumers reference it without a version pin, so a merge here takes effect in every consumer immediately.

## Reusable workflows

Call a workflow from a job in the consumer repository:

```yaml
jobs:
  codeql:
    permissions:
      actions: read
      contents: read
      security-events: write
    uses: vyos/.github/.github/workflows/codeql-analysis.yml@production
    with:
      languages: "['python']"
```

| Workflow | Purpose | Inputs (default) |
| --- | --- | --- |
| [`check-pr-merge-conflict.yml`](.github/workflows/check-pr-merge-conflict.yml) | Adds or removes the `conflicts` label based on merge state and committed conflict markers | `action-ref` (`production`) |
| [`check-stale.yml`](.github/workflows/check-stale.yml) | Marks issues stale after 90 days and PRs after 30 days; never closes them | none |
| [`check-unused-imports.yml`](.github/workflows/check-unused-imports.yml) | Runs Pylint's unused-import check on changed files under a path and comments on the PR | `check_file_path` (`src/migration-scripts/`) |
| [`codeql-analysis.yml`](.github/workflows/codeql-analysis.yml) | CodeQL scanning | `languages` (`['python']`), `codeql-cfg-path`, `build-mode`, `build-command` |
| [`lint-j2.yml`](.github/workflows/lint-j2.yml) | Runs j2lint on the `data` directory | none |
| [`lint-with-darker-ruff.yml`](.github/workflows/lint-with-darker-ruff.yml) | Runs Darker and Graylint (`ruff check`) against the PR base | none |
| [`lint-with-ruff.yml`](.github/workflows/lint-with-ruff.yml) | Runs `ruff check` and `ruff format --diff` on changed Python files | none |
| [`lts-name-check-reusable.yml`](.github/workflows/lts-name-check-reusable.yml) | Posts a non-blocking comment when a PR title or body names an LTS branch | none |
| [`pr-mirror-repo-sync.yml`](.github/workflows/pr-mirror-repo-sync.yml) | Mirrors merged PRs to the target organization and syncs the branch | `sync_branch` (`rolling`) |
| [`trigger-rebuild-repo-package.yml`](.github/workflows/trigger-rebuild-repo-package.yml) | Triggers a package build | `branch` (required), `package_name` (required), `REF` (`main`) |
| [`trigger-and-wait-rebuild-repo-package.yml`](.github/workflows/trigger-and-wait-rebuild-repo-package.yml) | Triggers a package build and waits for the result | same as above |

Both `trigger-*` workflows build only when the calling event is a merged pull request or `workflow_dispatch`; on any other event the job is skipped. They require the secrets `REMOTE_OWNER`, `REMOTE_REUSE_REPO`, `GPG_KEY_ID`, and `PAT`. `lts-name-check-reusable.yml` and `pr-mirror-repo-sync.yml` use the `get-token` action and need `secrets.APP_PRIVATE_KEY` and `vars.APP_CLIENT_ID`; `pr-mirror-repo-sync.yml` also needs `vars.REMOTE_OWNER`.

Setting a secret in the consumer repository is not enough; the calling job must pass it. The `trigger-*` workflows declare their secrets, so pass them by name:

```yaml
jobs:
  rebuild:
    uses: vyos/.github/.github/workflows/trigger-rebuild-repo-package.yml@production
    with:
      # Empty on workflow_dispatch; pass a branch explicitly there.
      branch: ${{ github.event.pull_request.base.ref }}
      package_name: my-package
    secrets:
      REMOTE_OWNER: ${{ secrets.REMOTE_OWNER }}
      REMOTE_REUSE_REPO: ${{ secrets.REMOTE_REUSE_REPO }}
      GPG_KEY_ID: ${{ secrets.GPG_KEY_ID }}
      PAT: ${{ secrets.PAT }}
```

`lts-name-check-reusable.yml` and `pr-mirror-repo-sync.yml` do not declare `APP_PRIVATE_KEY`, so their callers must use `secrets: inherit`, which works only within the same organization or enterprise:

```yaml
jobs:
  lts-name-check:
    uses: vyos/.github/.github/workflows/lts-name-check-reusable.yml@production
    secrets: inherit
```

## `get-token` action

[`get-token`](.github/actions/get-token/action.yml) is a composite action that mints a GitHub App installation token. Use it as a step; the token is available to later steps in the same job.

```yaml
steps:
  - id: token
    uses: vyos/.github/.github/actions/get-token@production
    with:
      owner: vyos
      client-id: ${{ vars.APP_CLIENT_ID }}
      private-key: ${{ secrets.APP_PRIVATE_KEY }}
  - run: gh api repos/vyos/vyos-1x --jq .default_branch
    env:
      GH_TOKEN: ${{ steps.token.outputs.token }}
```

| Input | Required | Description |
| --- | --- | --- |
| `owner` | yes | Organization that owns the App installation |
| `client-id` | yes | GitHub App client ID |
| `private-key` | yes | GitHub App private key (PEM) |
| `repositories` | no | Comma- or newline-separated repositories to scope the token to; default is all in the installation |
| `permissions` | no | JSON object of permission overrides; honours `contents`, `pull_requests`, `issues`, `workflows`, `metadata` |

Output: `token`.

## Other workflows

These are not called with `uses:`.

- [`typos.yml`](.github/workflows/typos.yml): spell-checks PRs using the central allowlist in [`_typos.toml`](_typos.toml). Add confirmed false positives there.
- [`cla-check.yml`](.github/workflows/cla-check.yml): runs the CLA check from `vyos/vyos-cla-signatures`.
- [`codeql.yml`](.github/workflows/codeql.yml): runs CodeQL on this repository.
- [`get-token-smoke-test.yml`](.github/workflows/get-token-smoke-test.yml): manual test of `get-token`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md). To test a workflow change before merging, call it from a consumer repository at your branch: `uses: vyos/.github/.github/workflows/<name>.yml@<branch>`.

Some changes need more than the branch reference:

- `check-pr-merge-conflict.yml`: also set `action-ref: <branch>`. Otherwise it runs the `production` copy of `scripts/check-pr-conflicts.py`.
- `pr-mirror-repo-sync.yml`: the repository named by `CONSUMERS_REPO` in the workflow must have a branch with the same name, and `mirror/consumers.yaml` on it must list the calling repository. A missing branch fails the run. The run succeeds with the mirror skipped if the repository is not listed, the base branch is not in its `sync_branches`, or `vars.MIRROR_ENABLED` is `false`.
- `get-token` changes: `lts-name-check-reusable.yml` and `pr-mirror-repo-sync.yml` call `get-token@production`. Point those references at your branch while testing and restore them before merging, or run `get-token-smoke-test.yml` from your branch. The smoke test only checks that a default token is issued; it does not cover `repositories` or `permissions`.
