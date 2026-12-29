# Changelog

All notable changes to Disctreo are documented here.

## v1.3.4 - 2026-12-29

### Added
- Discord Phoenix detection: when a `phoenix-*` install is found for the selected client, a notice with a link to DPS is shown and `PATCH` is disabled (`RESTORE` stays available). This avoids patching an Electron install that Discord no longer runs.
- Interface language switch `EN` / `ID` in the footer, saved in `%LOCALAPPDATA%\DisctreoInjector\language.txt`. All UI and log text is translated.
- `COPY LOG` button (copies the log text to the Windows clipboard) and `OPEN FOLDER` button (opens `%LOCALAPPDATA%\DisctreoInjector`) next to the log header.
- Documentation: `SECURITY.md`, `PRIVACY.md`, `TERMS.md`, GitHub issue templates (bug report / feature request / config) and `.github/RELEASE_TEMPLATE.md`.

### Changed
- eframe is built with its `clipboard` feature so `COPY LOG` reaches the Windows clipboard.
- The app data folder helper `engine::data_dir()` is used for consent, language and cache paths.

## v1.3.3 - 2026-12-22

### Changed
- The voice module payload and Discord's original module are now served from GitHub release assets (tag `payload`) instead of an external host. The payload stays SHA-256 pinned in the code.
- README: network table updated, header and links aligned with DPS.

## v1.3.2 - 2026-12-22

### Added
- Risk notice and consent dialog before the first patch: the checkbox starts unticked, `Continue` stays disabled until it is ticked, and `Cancel` changes nothing. The consent is stored locally with the notice version and shown again when the text changes. `RESTORE` works without consent.
- `README.id.md` (Indonesian README), and the notice text in the README.

## v1.3.1 - 2026-12-22

### Changed
- `PATCH` is now transactional: the backup is verified (CRC-32 per file) before anything is modified, and a failure during install rolls the module back automatically and says so.
- Tests: added a rollback test (a payload that fails on its second file leaves the module unchanged) and a shared lock so tests that set environment variables do not race.

## v1.3.0 - 2026-12-22

### Added
- Module status next to the Discord version: `ORIGINAL`, `PATCHED` or `NOT FOUND`, read from the installed files.
- Confirmation dialog before `PATCH` and `RESTORE`, explaining what will be changed and downloaded.
- Download progress in percent, and download errors now include a retry hint.

### Changed
- `BUILD VERSION` is now a read-only field labelled `DISCORD VERSION`.
- The footer link `Source` is now `GitHub`.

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
