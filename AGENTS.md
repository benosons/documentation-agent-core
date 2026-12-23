# Instructions for AI Coding Assistants

This file is read automatically by AI assistants at the start of a session. It only points the way; the full rules are in `docs/`.

## First step in every session: check document status
Find the lines that start with `> **Status:**` in every file in `docs/` (example: `grep -rn "^> \*\*Status:\*\*" docs/`).

* **Any `TEMPLATE` left:** the project has not finished setup. Run the procedure in [`docs/setup.md`](docs/setup.md) and do not write application code.
* **No `TEMPLATE`, but a `DRAFT`:** a specification change is waiting for the user's approval. Finish that document first (see `docs/setup.md` section 8); do not write code that depends on it.
* **All `FINAL` or `N/A`:** continue to the section below.

## Required reading before editing code
1. [`docs/rules.md`](docs/rules.md) — mandatory rules & limits.
2. [`docs/plan.md`](docs/plan.md) — the active phase and what is forbidden in it.
3. [`memory/project-vault/active-context.md`](memory/project-vault/active-context.md) — latest status & next steps.

Other documents in `docs/` are read as the task requires; the map is in [`README.md`](README.md) (until setup is closed: `README.template.md`). Documents with status `N/A` are ignored.

## While working
* If a request or the code contradicts `docs/`, stop and ask the user which is correct; do not choose yourself.
* If the answer changes the specification (architecture, data model, interface contract, or requirements): update the document in `docs/` first, ask for approval, then change the code.

## Before ending the session
* Update `memory/project-vault/active-context.md`: what was finished, new decisions, next steps.
