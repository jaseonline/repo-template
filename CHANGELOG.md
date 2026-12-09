# Changelog

All notable changes to this project. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

- `reusable-claude-maintenance.yml` tells Claude to run one command per Bash call (no `cd`, subshells or `;`/`&&` chains), because `dontAsk` refuses a compound it can't match to the allowlist. A v1.7.0 run did that and stopped without a report. The prompt now always ends with the issue, listing any refused command, and checks README examples without running them.
- `reusable-claude-maintenance.yml` runs Claude Code with `--permission-mode dontAsk`. The action's default auto mode sent commands outside `--allowedTools` to a classifier instead of refusing them; a transcript showed `uv run pytest` running that way. The allowlist is now the limit.
- `reusable-claude-maintenance.yml` takes a `show_full_output` input (default `false`) that writes Claude's full transcript to the job log, so a caller can check which commands a run actually executed. Debug-mode reruns don't show the transcript.
- `reusable-claude-maintenance.yml` allows only the commands its prompt names. `npm:*`, `git:*` and `gh issue:*` gave way to `npm outdated`, `npm audit`, read-only `git log/show/diff/grep/status` and `gh issue create/list/view`, so text in an issue or PR can no longer lead the run to `npm install`, `npm run`, `git push` or `gh issue delete`. `Glob` and `Grep` are added for the TODO search.
- `reusable-claude-maintenance.yml` detects the ecosystem. Python repos get `setup-uv`, `uv tree --outdated`, `uv lock --check` and `pip-audit` on the exported lockfile. npm repos keep `npm outdated` and `npm audit`. The run can now list, view and comment on PRs.
- `standardise-repo` skill and `TEMPLATE.md` describe the shared workflow callers, the current workflow names and the R2 backup secrets; the `python-uv` Dependabot entry groups minor and patch updates.
- Initial project structure from `jaseonline/repo-template`.
