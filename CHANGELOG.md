# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `CHANGELOG.md`, `SECURITY.md`, `.gitignore` and a pre-commit configuration (gitleaks, ShellCheck, basic file checks).

### Changed

- Container images in the release workflow are pinned to a digest.
- Dependabot runs on Mondays at 06:00 Europe/Prague.

### Fixed

- Sway is detected in shells that did not inherit `$SWAYSOCK` or hold the socket of an ended session (for example a tmux server started before Sway): the live socket is looked up in `$XDG_RUNTIME_DIR`.
- CI: the package content check no longer pipes `tar` into `grep -q` (SIGPIPE under `pipefail`).

## [1.0.1] - 2026-11-25

### Added

- Arch Linux package (`.pkg.tar.zst`) next to the `.deb`.
- CI on every pull request and push to `main` (syntax check, ShellCheck, trial build of both packages) and Dependabot for GitHub Actions.

### Changed

- nfpm 2.49.0, GitHub Actions updated and pinned to commit SHAs.
- README updated; ShellCheck warnings fixed.

## [1.0.0] - 2026-11-07

### Added

- Sway support alongside Hyprland.
- `.deb` package for the Icenux APT repository (nfpm), release workflow and `--version`.

### Changed

- The TUI is in English; screenshots retaken on Sway.
- Repository links point to the Icenux organization.

## [v1.0] - 2026-08-14

### Added

- First release: TUI for managing monitors in Hyprland, persistence wired into `hyprland.conf`, truecolor markers.

[Unreleased]: https://github.com/Icenux/displays/compare/1.0.1...HEAD
[1.0.1]: https://github.com/Icenux/displays/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/Icenux/displays/compare/v1.0...1.0.0
[v1.0]: https://github.com/Icenux/displays/releases/tag/v1.0
