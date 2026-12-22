# Changelog

All notable changes to Disctreo are documented here.

## v1.2.1 - 2026-12-22

### Added
- Source code published in this repository: the Rust injector and `payload/index.js`.
- GitHub Actions release workflow that builds from source and attaches build provenance attestations.

### Changed
- The payload is pinned by SHA-256 (`PAYLOAD_SHA256`) and verified before installing.
- Update downloads are verified against the GitHub release asset digest.
- Discord's original module is signature-checked before a RESTORE installs it.

## v1.2.0 - 2026-12-21

### Added
- `RESTORE` now brings back Discord's original voice module: it checks the Authenticode signature of the installed module and of the newest backup, and when the backup is itself patched it downloads the untouched module from the Disctreo host instead.
- The untouched module is published at `https://disctreo-host.vercel.app/discord_voice_original.zip`.

## v1.1.3 - 2026-12-21

### Changed
- The injector log no longer shows file paths. It reports the client and module names only (`Targeting: DiscordCanary voice module`, `Backing up discord_voice-2`), so the install and backup locations are not exposed.

## v1.1.2 - 2026-12-21

### Fixed
- The icon corners were opaque white instead of transparent.

## v1.1.1 - 2026-12-21

### Changed
- New Disctreo icon (dark disc with a teal ring, a teal bar and two white level pills), used by the app, the README and the Discord release announcement.

## v1.1.0 - 2026-12-21

### Added
- Discord Development is now a patch target, next to Stable, PTB and Canary.
- The Disctreo icon is shown in the README.

### Fixed
- The `Source` link in the injector footer now opens the GitHub repository; it
  relied on eframe's URL handling, which did not fire.

## v1.0.2 - 2026-12-20

### Added
- Automatic update check against GitHub Releases at startup.
- `UPDATE` button: downloads the new build, swaps the exe and restarts the app.

## v1.0.1 - 2026-12-20

### Changed
- English UI, log messages, README and CHANGELOG.
- Version label at the bottom of the window.

## v1.0.0 - 2026-12-20

### Added
- Initial release of the Disctreo Injector (Rust).
- Automatic `discord_voice` module patching for Discord / PTB / Canary.
- Automatic backup and a `RESTORE` button.
- Automatic Discord restart after patching.
- Custom dark, transparent UI with a console log.
