# Changelog

All notable changes to the ryl VS Code extension are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.6]

### Changed

- Bundle ryl 0.32.0 (was 0.31.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.32.0).

## [0.5.5]

### Changed

- Bundle ryl 0.31.0 (was 0.30.1). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.31.0).

## [0.5.4]

### Changed

- Bundle ryl 0.30.1 (was 0.30.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.30.1).

## [0.5.3]

### Changed

- Bundle ryl 0.30.0 (was 0.29.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.30.0).
- Restricted Mode runs ryl with `RYL_OFFLINE=1`, so an untrusted
  workspace cannot download remote schemas or raise approval prompts.

## [0.5.2]

### Changed

- Bundle ryl 0.29.0 (was 0.28.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.29.0).

## [0.5.1]

### Changed

- Bundle ryl 0.28.0 (was 0.27.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.28.0).

## [0.5.0]

### Added

- `ryl.diagnosticMode` chooses which files ryl reports problems for:
  `openFilesOnly` (default) or `workspace`. A change applies without restarting
  the server.

### Changed

- Bundle ryl 0.27.0 (was 0.26.1). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.27.0).
- Problems now show for open files only, as Ruff's extension does; ryl used to
  scan every YAML file in the workspace. To bring that back, set
  `"ryl.diagnosticMode": "workspace"`.

## [0.4.0]

### Added

- `ryl: Fix all auto-fixable problems in workspace` (`ryl.fixAllWorkspace`) runs
  `ryl check --fix` over every workspace folder with the configured
  `ryl.configPath`, then reports how many problems were fixed and remain.

## [0.3.3]

### Changed

- Bundle ryl 0.26.1 (was 0.26.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.26.1).

## [0.3.2]

### Changed

- Bundle ryl 0.26.0 (was 0.25.1). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.26.0).

## [0.3.1]

### Changed

- Bundle ryl 0.25.1 (was 0.25.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.25.1).

## [0.3.0]

### Changed

- Bundle ryl 0.25.0 (was 0.24.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.25.0).
- Format Document now runs `ryl format` with the config's `[format]` settings,
  for YAML files and YAML embedded in Markdown; 0.2.x applied the safe lint fixes.
  Fix-all and `ryl.fixOnSave` still apply the safe fixes.
- A warning names any enabled lint rule whose options conflict with `[format]`.

### Fixed

- Changing `ryl.fixOnSave` no longer restarts the language server, so a save
  made just after it still formats.

## [0.2.3]

### Changed

- Bundle ryl 0.24.0 (was 0.23.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.24.0).

## [0.2.2]

### Changed

- Bundle ryl 0.23.0 (was 0.22.0). See its
  [release notes](https://github.com/owenlamont/ryl/releases/tag/v0.23.0).

## [0.2.1]

### Changed

- Bundle ryl 0.22.0 (was 0.18.1). Diagnostics now honour a document's `%YAML`
  version directive, and `YAMLLINT_CONFIG_FILE` is read only when it points at a
  yamllint YAML config.

### Fixed

- A `.config/ryl.toml` config file is discovered again. Discovery landed in ryl
  0.19.0 and the extension still bundled 0.18.1, which predates it
  ([ryl#399](https://github.com/owenlamont/ryl/issues/399)).
- The `tags` rule no longer misses a tag split across a `%TAG` directive.

## [0.2.0]

### Added

- Lint YAML embedded in Markdown (front matter and fenced ```yaml blocks) in the
  editor: Markdown files are forwarded to `ryl server`, which lints them when the
  ryl config opts in via `[files].markdown`. Live diagnostics, hover, and fix-all
  work on Markdown; per-line disable and rename remain YAML-only.

### Fixed

- Diagnostics are no longer reported twice in the editor. This bundles ryl 0.18.1,
  whose language server no longer pushes diagnostics to a client that also pulls
  them (the two were landing in separate diagnostic collections).

## [0.1.0]

### Added

- Initial extension: a thin client over `ryl server` (ryl's language server)
  providing live diagnostics, fix-all, document formatting, hover, anchor/alias
  rename, and disable-rule quick fixes for YAML files.
- A per-platform ryl binary is bundled with the extension, with override via the
  `ryl.path` setting, a workspace virtual environment, the system `PATH`, or
  `ryl.importStrategy: useBundled`.
- Settings: `ryl.enable`, `ryl.path`, `ryl.importStrategy`, `ryl.configPath`,
  `ryl.fixOnSave`, `ryl.trace.server`.
- Commands: `ryl.fixAll`, `ryl.restart`, `ryl.showClientLogs`, `ryl.showServerLogs`.
