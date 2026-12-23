# Changelog

Notable changes to the kit are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers follow [Semantic Versioning](https://semver.org/).

Projects that already copied the kit do not change when the kit is updated; this log helps decide which changes are worth bringing into those projects.

## Unreleased

### Changed
* The kit now ships in two languages as two self-contained folders: `doc_en/` (English) and `doc_id/` (Indonesian). Copy one folder as the project root.
* The kit's own files (`LICENSE`, `CONTRIBUTING.md`, `CHANGELOG.md`, `.github/`) stay at the repository root and are no longer copied into projects, so the setup closing step that removed them is gone.
* Root files and issue templates are in English; issue templates renamed to "Usage report" and "Change proposal", with labels `usage-report` and `proposal`.

## 0.2.0 — 2026-12-23

### Changed
* The documents in `docs/` were condensed from thirteen to seven: `prd.md` now holds requirements (`FR`/`NFR`), test scenarios (`SC`/`EC`), and project constraints; `architecture.md` holds the tech stack, code standards, testing, environments, and release; `rules.md` holds security and privacy.
* The documents that must be `FINAL` are now `prd.md`, `architecture.md`, `rules.md`, `plan.md`; `design.md` and `database.md` may be `N/A`.
* `plan.md` uses one detail block repeated per phase.

### Removed
* `business.md`, `srs.md`, `scenario.md`, `technical.md`, `environment.md`, `security.md`, and `memory.md` (the content still in use was merged into the documents above; the session routine is in `AGENTS.md`).
* The pricing matrix, adoption and retention strategy, user stories, content bank, and the `memory/project-vault/sessions/` and `archive/` folders.

**For projects already using 0.1.0:** no migration is needed; this change only affects new copies of the kit.

## 0.1.0 — 2026-12-18

Initial version.

### Added
* Twelve neutral specification skeletons in `docs/` and one memory strategy document.
* A setup procedure (`docs/setup.md`) with two filling paths: interview by the agent, or manual fill reviewed by the agent.
* Document status (`TEMPLATE`, `DRAFT`, `FINAL`, `N/A`) checked by the agent at the start of every session.
* The feature → requirement → scenario traceability chain (`F-xx` → `FR-xx` → `SC-xx`).
* The agent entry point (`AGENTS.md`, `CLAUDE.md`) and active-context notes across sessions.
* The "one fact, one place" rule with the division of topics between documents.
* A mechanism for adding domain-specific documents.
* A kit-specific README, separate from the project README skeleton (`README.template.md`).
* The MIT license, contributing guide, and issue and pull request templates.
* Setup closing steps that replace the kit README and remove the kit's own files.
