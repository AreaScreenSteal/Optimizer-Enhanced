# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 17.0.x | ✅ |
| 16.x (upstream) | upstream tracker |

## Reporting

Private advisory. Include version, Windows build, and the profile or tweak applied.

In scope: undo store integrity, service state handling, profile parsing, elevation prompts, registry path escaping.

## Targets

Ack 48 h · assessment 5 days · fix 10 days for high severity.

## Critical class

* Any apply that writes without a preceding undo point.
* Any restore that touches keys outside its own diff.
* Any elevation prompt that runs a path from an unverified profile field.

## Build provenance

* Tag linked in release notes; Release build on a clean VM (Windows 11 23H2, .NET 8 SDK).
* Tweak definitions reviewed against the target Windows build before tagging.
* `SHA256SUMS.txt` per release, SHA-256 sums in each release note.

## Privilege model

The app runs unelevated until a machine-wide tweak needs more. The undo store stays user-readable; only HKLM and service writes elevate.
