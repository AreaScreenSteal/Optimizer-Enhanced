# Changelog

All notable changes to **Optimizer — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 17.0.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [17.0.1] — 2026-12-11

### Added
- CLI: `--profile`, `--tweak`, `--undo-point`, `--restore`, `--diff`, `--maintenance`.
- Profile schema version and export/import guard.

### Fixed
- Restore could overwrite keys changed after the undo point; changed keys are now listed and kept.
- Service state was not captured for four tweaks in the Privacy profile.

### Changed
- Installer signed; undo store moved to `%APPDATA%\Optimizer-Enhanced\undo` (readable unelevated).

## [Unreleased]

### Added

### Changed

### Fixed

## [17.0.0] — 2026-11-21

### Added
- Undo points before every apply, tagged, 14-day protection, diffed restore, `.reg` export.
- Profiles: Gaming, Privacy, Minimal as plain files.
- Telemetry endpoint map from live config plus connection sampling, with side-effect notes.
- Conflict review (mouse acceleration vs. custom curves, HDR vs. colour profiles).
- Maintenance scheduling (temp, logs, update cache).
- Impact panel: pending count, reboot flags, registry/service counts.

### Changed
- Tweak list groups by profile relevance, not alphabetically.
- Watson crash forwarding kept on by default.

### Removed
- Two placebo tweaks upstream still ships (`LargeSystemCache`, `Superfetch` toggle on SSDs).

## Upstream baseline (inherited)

* 16.7 — 2026-09-03 — 25H2 service table.
* 16.6 — 2026-07-19 — debloat list refresh.
