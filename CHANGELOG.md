# Changelog

## v1.0.1

- Improved Version 14 legacy `.catalog` compatibility:
  - Support `[0, 0, 1]` and `[0, 0, 2]` inter-record boundary markers.
  - Handle `ItemType = 2` link/shortcut records cleanly without blocking adjacent file streams.
  - Support 5-byte stream headers used by `coibot1` agent records.
- Clarified workspace folder renaming and cleanup behavior in `UPDATING.md`.

## v1.0.0

- Initial public release: local Windows 11 (64-bit) portable and self-contained builds, archive inspection, selective export, session comparison, and security audit workbook generation.

## Preview releases

Preview builds are published through [Releases](../../releases). Each release includes its own notes, Windows package details, and SHA-256 checksum.
