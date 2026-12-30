# Changelog

## v1.0.3

- Added OTBI dashboard dependency discovery across every supplied verified catalog, including recursive scans for pages, analyses, prompts, saved filters, and action links.
- Added a downloadable CSV copy plan listing dependency depth, link type, parent object, referenced catalog path, and supplied/missing status.
- Added **Custom catalog** to select supplied dashboard objects, assign custom names and target subfolders, keep unselected shared page links on their seeded Oracle paths, and export one rolled-up `.catalog` archive with `rewrite-mapping.csv`.
- Updated the User Guide (Markdown, HTML, and PDF) with step-by-step screenshots for Custom Dashboard Rewrite and verification after unarchiving.
- Fixed stale localization captions on renamed custom OTBI objects, softened dark-mode banner contrast, and fixed the dashboard dependency banner race condition when switching between saved sessions.

## v1.0.2

- Bursting SQL filenames now use the burst name followed by `_bursting` (for example, `globalReports_bursting.sql`), making them easier to find in inspection and exported folders.
- Bursting SQL includes a multiline comment with the burst name, enabled flag, bursting node (split by), and delivery key (deliver by).

## v1.0.1

- Expanded compatibility for older `.catalog` exports, including archives containing linked/shortcut entries and scheduled BI Agents.
- Clarified safe upgrade steps and workspace folder handling in `UPDATING.md`.

## v1.0.0

- Initial public release: local Windows 11 (64-bit) portable and self-contained builds, archive inspection, selective export, session comparison, and security audit workbook generation.

## Preview releases

Preview builds are published through [Releases](../../releases). Each release includes its own notes, Windows package details, and SHA-256 checksum.
