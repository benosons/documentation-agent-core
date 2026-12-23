# Rules & Security

> **Purpose:** Mandatory rules for developers and AI coding assistants during development, including the security and privacy requirements the system must meet.
>
> **Status:** `TEMPLATE` *(status meanings: [`setup.md`](setup.md))*

---

## 1. Dependency Isolation
* **Principle:** All dependencies are installed inside the project folder with locked versions (for applications: a committed *lockfile*; for libraries: explicitly declared version ranges). Global installation for project needs is forbidden.
* **Support Services:** Services needed during development (database, cache, and the like) run isolated per project, not installed manually on the host OS.
* **How, concretely:** written in `architecture.md` section 6; this rule only sets the limit.

## 2. Documents First, Code Second
* **Document Status:** Writing application code is forbidden while any document in `docs/` has status `TEMPLATE`; finish the procedure in `setup.md` first. How to treat a `DRAFT` document after setup is covered in `setup.md` section 8.
* **Respect the Active Phase:** Writing code for a later phase's features is forbidden until the active phase passes its exit criteria. Phase contents and how to move between phases are set in `plan.md`.
* **Spec-First:** Any change to requirements, architecture, data model, or interface contract must update the related file in `docs/` before the code changes.
* **Traceability:** Feature `F-xx` → requirement `FR-xx`/`NFR-xx` → scenario `SC-xx`/`EC-xx`, all in `prd.md`. Mention the related IDs in the change description; code with no originating `FR` means its specification has not been written.

## 3. Code Standards
* **No Secrets in the Repository:** Writing API keys, passwords, or tokens into source code is forbidden. Keep them outside the code (example: environment variables, an uncommitted `.env` file, or a *secret manager*).
* **Respect Component Boundaries:** Code must not violate the "Must Not" column in `architecture.md` section 3.
* **Change History Convention:** `[Example: Conventional Commits (feat:, fix:, docs:, refactor:, test:, chore:)]`
* **Project-Specific Rules:** `[Rules specific to this project, or "None"]`

## 4. Security & Privacy
*Fill items that do not apply with `Not applicable — reason`.*

* **Data Handled:** `[Types of data and their sensitivity. Example: personal data, financial data, public data only, or "Stores no user data"]`
* **Governing Regulations:** `[Example: the applicable data protection law, internal organization policy, or "None"]`
* **Data Retention & Deletion:** `[How long data is kept and how deletion requests are served]`
* **Who May Use the System:** `[Example: the public without an account, registered users, employees only, the device owner only, or other services]`
* **Authentication Mechanism:** `[Example: login session, short-lived token, SSO, API key, operating-system-level permission]`
* **Roles & Access Rights:** *(role names match the personas in `prd.md` section 2)*

  | Role | Main Access Rights | Limits |
  | :--- | :--- | :--- |
  | `[Example: user]` | `[Access to their own data]` | `[Cannot access other users' data]` |
  | `[Example: admin]` | `[Content management & reports]` | `[Actions are recorded in the audit log]` |

* **Untrusted Input Entry Points:** `[Where outside data enters. Example: public endpoints, forms, uploaded files, CLI arguments, queue messages, configuration files, devices/sensors]`
* **Validation & Limits:** `[Example: schema validation at every entry point, rate limiting, file size limits]`
* **Data Protection in Transit & at Rest:** `[Example: encryption of all network traffic, password hashing, local file encryption]`
* **Main Threats & Mitigations:** `[Use the reference list that fits the system type. Example: OWASP Top 10 for web, command injection for CLI, physical access for devices]`
* **Dependency Checks:** `[Example: periodic vulnerability scans, official package sources only]`
* **Must Be Logged (Audit Log):** `[Example: repeated failed logins, role changes, transactions, data exports]`
* **Must Not Be Logged:** `[Example: credentials, tokens, personal data that is not needed]`
* **If a Secret Leaks:** `[Example: rotate the affected key immediately and review access logs]`

## 5. Limits for AI Coding Assistants
* The entry point and reading order for every session are in `AGENTS.md` (root); do not duplicate rules there.
* Work on one small task at a time, and do not change files outside the scope of the task without confirmation.
* Do not change a document's status to `FINAL` without the project owner's approval.
* Day-to-day decisions are recorded in `memory/project-vault/active-context.md`. A decision that permanently changes the architecture is moved to the ADR table in `architecture.md` section 7.
