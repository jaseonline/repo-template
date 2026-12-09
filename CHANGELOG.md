# Changelog

All notable changes to this project. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

- `reusable-claude-maintenance.yml` allows only the commands its prompt names. `npm:*`, `git:*` and `gh issue:*` gave way to `npm outdated`, `npm audit`, read-only `git log/show/diff/grep/status` and `gh issue create/list/view`, so text in an issue or PR can no longer lead the run to `npm install`, `npm run`, `git push` or `gh issue delete`. `Glob` and `Grep` are added for the TODO search.
- `reusable-claude-maintenance.yml` detects the ecosystem. Python repos get `setup-uv`, `uv tree --outdated`, `uv lock --check` and `pip-audit` on the exported lockfile. npm repos keep `npm outdated` and `npm audit`. The run can now list, view and comment on PRs.
- `standardise-repo` skill and `TEMPLATE.md` describe the shared workflow callers, the current workflow names and the R2 backup secrets; the `python-uv` Dependabot entry groups minor and patch updates.
- Initial project structure from `jaseonline/repo-template`.
