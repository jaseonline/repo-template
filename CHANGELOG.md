# Changelog

All notable changes to this project. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

## 1.10.0 - 2026-12-13

- `reusable-r2-backup.yml` uploads and prunes with the AWS CLI on the runner instead of `NX1X/Cloudflare-R2-backup-action`, so the R2 keys never reach a third-party action. Inputs, secrets, object names and the per-repo age prune are unchanged.
- Secret scanning is left to gitleaks (super-linter's `GITLEAKS`). Removed `git-guardian.yml`, and `.github/linters/trivy.yaml` drops Trivy's `secret` scanner. Repos that copied either file should remove them too.

## 1.9.0 - 2026-12-13

- Removed `prettier-fix.yml`. Prettier is deliberately off (Biome and ruff format), and the workflow committed to `main` and PR branches with a write token.
- Removed `update-readme-date.yml` and the README's `Last updated` line. It added a bot commit after every push to `main` and raced the Prettier commit.
- `reusable-claude.yml` (`@claude`):
  - **Breaking for callers that rely on the default `allowed_tools`:** it drops `ls`, `cat`, `mkdir` and `mv`, which reach outside the workspace (including `.git/config`, which holds the checkout token). Read, Glob and Grep cover looking at files; `git mv` stays.
  - Runs one at a time per issue or PR (`concurrency`, not cancelled), with a 30-minute timeout.
  - Takes a `show_full_output` input.
- `reusable-claude-review.yml` skips fork and draft PRs (forks get no secrets), cancels the review in progress when a new push arrives, has a 20-minute timeout and takes `show_full_output`.
- `reusable-claude-maintenance.yml` has a 30-minute timeout.
- Every action pin in the reusable Claude workflows carries its version comment (`actions/checkout` v7.0.1, `claude-code-action` v1.0.296). The `artipacked` zizmor ignores move to the step's `with:` line.
- `git-guardian.yml` skips Dependabot and fork PRs, which get no `GITGUARDIAN_API_KEY`, and passes `GITHUB_PULL_BASE_SHA` so a PR scan covers the PR's commits.
- `super-linter.yml` cancels a PR's lint run in progress when a new push arrives.
- Weekly maintenance and the R2 backup run at 02:23 and 02:41 UTC on Sundays instead of both at midnight.

## 1.0.0 to 1.8.3

- `reusable-claude-review.yml` tells Claude to start from `gh pr view --json files` and `gh pr diff`. The checkout is a single commit, so the review tried `git diff` against the base, found no merge base and reviewed the whole tree instead of the change.
- `reusable-claude-review.yml` keeps the checkout credentials. With `track_progress`, the action fetches the PR head (`git fetch origin --depth=20 <sha>`) before configuring its own git auth, so on a private repo the review failed at setup with "could not read Username". The action removes the checkout credential before Claude runs.
- `reusable-claude-maintenance.yml` files its report with `gh issue create --body-file`. Under `dontAsk`, an inline multi-line `--body` can be refused even though `gh issue create` is allowed, so a run could finish without a report. The allowlist adds `Edit` for the one report file in `runner.temp`, which lets the Write tool create it.
- `reusable-claude-review.yml` runs with `--permission-mode dontAsk`, and its prompt asks for one command per Bash call, so the review can run only its listed `gh pr` commands and the inline-comment tool.
- `reusable-claude.yml` (`@claude`) runs with `--permission-mode acceptEdits`: workspace edits still work, and commands off `allowed_tools` are refused instead of going to the auto-mode classifier. An appended system prompt asks for one command per Bash call.
  - **Breaking for callers that rely on the default `allowed_tools`:** it drops `git:*`, `npm:*`, `npx:*`, `node:*` and `rm:*`.
  - The new default allows read-only git, `git mv`, `npm ci`, `npm test`, `npm run lint`, `uv sync`, `uv run pytest`, `gh pr view/diff/list/comment`, `gh issue view/list/comment`, `ls`, `cat`, `mkdir` and `mv`. Formatters (ruff, Biome) are not in the default.
  - Commit, push and `git rm` still work through the action's own wrappers. Pass `allowed_tools` to add anything else a repo needs.
- `reusable-claude-maintenance.yml` tells Claude to run one command per Bash call (no `cd`, subshells or `;`/`&&` chains), because `dontAsk` refuses a compound it can't match to the allowlist. A v1.7.0 run did that and stopped without a report. The prompt now always ends with the issue, listing any refused command, and checks README examples without running them.
- `reusable-claude-maintenance.yml` runs Claude Code with `--permission-mode dontAsk`. The action's default auto mode sent commands outside `--allowedTools` to a classifier instead of refusing them; a transcript showed `uv run pytest` running that way. The allowlist is now the limit.
- `reusable-claude-maintenance.yml` takes a `show_full_output` input (default `false`) that writes Claude's full transcript to the job log, so a caller can check which commands a run actually executed. Debug-mode reruns don't show the transcript.
- `reusable-claude-maintenance.yml` allows only the commands its prompt names. `npm:*`, `git:*` and `gh issue:*` gave way to `npm outdated`, `npm audit`, read-only `git log/show/diff/grep/status` and `gh issue create/list/view`, so text in an issue or PR can no longer lead the run to `npm install`, `npm run`, `git push` or `gh issue delete`. `Glob` and `Grep` are added for the TODO search.
- `reusable-claude-maintenance.yml` detects the ecosystem. Python repos get `setup-uv`, `uv tree --outdated`, `uv lock --check` and `pip-audit` on the exported lockfile. npm repos keep `npm outdated` and `npm audit`. The run can now list, view and comment on PRs.
- `standardise-repo` skill and `TEMPLATE.md` describe the shared workflow callers, the current workflow names and the R2 backup secrets; the `python-uv` Dependabot entry groups minor and patch updates.
- Initial project structure from `jaseonline/repo-template`.
