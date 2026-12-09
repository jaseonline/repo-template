# Changelog

All notable changes to this project. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

- `reusable-claude-maintenance.yml` detects the ecosystem. Python repos get `setup-uv`, `uv tree --outdated`, `uv lock --check` and `pip-audit` on the exported lockfile. npm repos keep `npm outdated` and `npm audit`. The run can now list, view and comment on PRs.
- `standardise-repo` skill and `TEMPLATE.md` describe the shared workflow callers, the current workflow names and the R2 backup secrets; the `python-uv` Dependabot entry groups minor and patch updates.
- Initial project structure from `jaseonline/repo-template`.
