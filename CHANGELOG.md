# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.1] — 2026-08-20

### Fixed

- Default daily notes folder reference corrected from `Daily Notes` to `Daily-Notes` — reports were silently returning zero matches for anyone whose folder doesn't match the hardcoded default, with no error shown
- README line reference for the `dv.pages()` call corrected to match the current line number

[0.3.1]: https://github.com/ModrichLabs/obsidian-timekeep-dataview-report/compare/v0.3.0...v0.3.1

## [0.3.0] — 2026-07-09

### Added

- `LFY` report type — reports on the complete last (immediately preceding) financial year, e.g. 1 July 2025 to 30 June 2026 when run during FY 2026-2027

[0.3.0]: https://github.com/ModrichLabs/obsidian-timekeep-dataview-report/compare/v0.2.0...v0.3.0

## [0.2.0] — 2026-06-18

### Added

- `CHANGELOG.md` — release history following Keep a Changelog format
- `CONTRIBUTING.md` — guidelines for reporting issues, suggesting features, and submitting pull requests
- `CODE_OF_CONDUCT.md` — contributor covenant adapted from v2.1
- `SECURITY.md` — vulnerability reporting policy with private disclosure process
- `.github/ISSUE_TEMPLATE/bug_report.md` — structured bug report template
- `.github/ISSUE_TEMPLATE/feature_request.md` — structured feature request template
- `.github/PULL_REQUEST_TEMPLATE.md` — pull request template with summary, testing, and checklist fields
- README links to all new community files

[0.2.0]: https://github.com/ModrichLabs/obsidian-timekeep-dataview-report/compare/v0.1.0...v0.2.0

## [0.1.0] — 2026-06-18

### Added

- `timesheet-report-template.md` — Dataview JS template that aggregates Timekeep entries by client name across daily notes, with support for FYTD, YTD, MTD, and WTD reporting periods
- `modrich-labs-timesheet-report.css` — optional CSS snippet for table formatting
- Full README with installation and configuration instructions

[0.1.0]: https://github.com/ModrichLabs/obsidian-timekeep-dataview-report/releases/tag/v0.1.0
