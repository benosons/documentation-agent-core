# Setup: Filling In This Kit for a New Project

> **Purpose:** The procedure for turning every placeholder in `docs/` into a real project specification. Run once at the start of a project, by the AI agent together with the user. Until this procedure is finished, no application code may be written.
>
> **"User" in this document** means the person working with the agent who has the right to approve documents (the project owner), not the end user of the product being built.

---

## 1. Document Status
Every file in `docs/` (except this one) has a `> **Status:**` line in its header. Only four values are valid:

| Status | Meaning | May code be based on it? |
| :--- | :--- | :--- |
| `TEMPLATE` | Not filled in; still contains the kit's placeholders and examples. | No |
| `DRAFT` | Filled in, not yet approved by the user. | No |
| `FINAL` | Approved by the user. | Yes |
| `N/A` | Not relevant to this project. Write the reason on the same line: `N/A — reason`. The file is not deleted. | Ignored |

How to check: find the lines that start with `> **Status:**` in every file in `docs/`. Example in a POSIX shell: `grep -rn "^> \*\*Status:\*\*" docs/`; in other shells use an equivalent text search. A status line holds exactly one status value, so the result can be read directly.

Setup is complete when every document has status `FINAL` or `N/A`.

* **Must be `FINAL`:** `prd.md`, `architecture.md`, `rules.md`, `plan.md`. Items inside them that do not apply are filled with `Not applicable — reason`.
* **`design.md` may be `N/A`** if no person uses the system directly (example: a background process).
* **`database.md` may be `N/A`** only if the system stores no data *and* has no interface called by another party.

## 2. Rules for Reading Placeholders
* Text in square brackets, such as `[Feature Name]` or `[Example: ...]`, is a placeholder: replace all of it, including the brackets.
* Technology names, diagrams, and table rows that ship with the kit are **examples**. Replace or delete them to match the shape of the system being built (web, mobile, desktop, CLI, library, data service, device, and so on).
* Section headings and document structure are kept. A section that does not apply is filled with `Not applicable — reason`, not deleted.
* IDs (`F-xx`, `FR-xx`, `NFR-xx`, `SC-xx`, `EC-xx`) must refer to each other as described in the Traceability item in `rules.md` section 2.
* **One fact, one place.** If something is already written in its owning document, other documents only refer to the file name and section or ID; they do not copy the content. Topics that appear in several documents are divided by point of view:

  | Topic | Documents and their point of view |
  | :--- | :--- |
  | Usage flow | `prd.md` the features needed and their test scenarios · `design.md` what the user goes through step by step · `architecture.md` which components do the work |
  | Behavior on failure | `prd.md` the measurable target (NFR) and its test cases (EC) · `design.md` what the user sees · `architecture.md` what the components do |
  | Interface | `design.md` the experience from the user's side · `database.md` the exact contract (operations, arguments, result format, error codes) |
  | Who the users are | `prd.md` personas and their needs · `rules.md` roles and access rights, under the same names |
  | Third-party services | `prd.md` which services are needed and the cost limit · `architecture.md` the integration boundary and configuration variables |
  | Technology | `architecture.md` choices, versions, and how to run them · `rules.md` limits that must not be crossed |
  | Logging | `architecture.md` how to log · `rules.md` what must and must not be logged |
  | Features and time | `prd.md` the feature list · `plan.md` the split into phases |
  | Success | `prd.md` product metrics · `plan.md` phase exit criteria |

## 3. First Steps (Agent)
1. Check the status of every document.
2. If any is still `TEMPLATE`, ask the user which path to use:
   * **Path A — Interview:** the agent asks, the agent writes.
   * **Path B — Manual fill:** the user writes, the agent reviews.
3. The two paths may be mixed per document (for example, the user writes `prd.md` and is interviewed for the rest).
4. After `prd.md` is done, decide with the user whether this project needs an extra domain-specific document (see section 9).
5. Setup may span more than one session. At the end of each session, record the setup position in `memory/project-vault/active-context.md`: the last document worked on, questions still open, and the path chosen.

## 4. Filling Order
Each document depends on the ones above it, so work in order.

| No | Document | Answers | Depends on |
| :--- | :--- | :--- | :--- |
| 1 | `prd.md` | What is built, for whom, why, and how to prove it | — |
| 2 | `design.md` | How users interact | 1 |
| 3 | `architecture.md` | What it is built with, its components, how to run and release it | 1 |
| 4 | `database.md` | Data model and interface contract | 1, 3 |
| 5 | `rules.md` | Mandatory rules and security requirements | 1, 3, 4 |
| 6 | `plan.md` | Work order and phase exit criteria | 1 |

## 5. Path A — Interview
For each document, in the order above:

1. **Ask about relevance first** if the document may be `N/A`. If it is not relevant, mark it `N/A — reason` and move on.
2. **Ask from the placeholders.** The placeholders in the document are the list of questions. Do not ask what an earlier document or an earlier answer already settles; derive it yourself and ask for confirmation.
3. **A little at a time.** At most three questions per turn, in the user's language, not technical terms they have not used.
4. **If the user does not know or hands the decision over,** propose one concrete option with its reason, and write it in the document with the prefix `Agent proposal —` until approved; the prefix is removed when the user approves.
5. **Write, then mark `DRAFT`.** Show the user a summary of the document.
6. **After the user approves, mark `FINAL`** and move to the next document.

Do not invent content to go faster. Anything not yet decided is written as `Undecided — [what is pending]` and the document stays `DRAFT`.

## 6. Path B — Manual Fill
The user fills in the documents and changes their status to `DRAFT`. The agent then reviews every `DRAFT` document:

1. **Leftover placeholders.** Search for square brackets that were not replaced:
   `grep -rnE --exclude=setup.md '\[[^]x ][^]]*\]([^(]|$)' docs/`
   This command is an example for a POSIX shell. Not every match is a placeholder: square brackets are also legitimate in diagrams, code, or ordinary text (for example `command [options]`); judge each one.
2. **Leftover kit examples.** Example technologies, tables, or operations that do not match `architecture.md` section 1.
3. **Traceability.** Every `F-xx` has at least one `FR-xx`; every `FR-xx` with priority `Must Have` has at least one scenario.
4. **Contradictions between documents.** For example, a feature in `plan.md` that is not in `prd.md`, or a role in `rules.md` that does not match a persona in `prd.md`.

Report findings as a list; do not fix them silently. After the user resolves them or approves the agent's fixes, mark the document `FINAL`.

## 7. Closing Setup
Once every document is `FINAL` or `N/A`:

1. Replace the kit's `README.md` with the project README: overwrite `README.md` with the contents of `README.template.md`, delete `README.template.md`, then fill in the project name, summary, active phase, tech stack, and Quick Start steps that match `architecture.md` section 6.
2. Remove the kit's own files that are not part of the project: `LICENSE`, `CONTRIBUTING.md`, `CHANGELOG.md`, and the `.github/` folder. Delete them, or replace them with the project's own if the project needs them (ask the user about the project's license; do not inherit the kit's license without their decision).
3. Adjust `.gitignore` to the stack in `architecture.md` section 1. If the project uses Git and has no repository yet, offer to create one.
4. Change the status of Phase 1 in `plan.md` to `In Progress`.
5. Fill `memory/project-vault/active-context.md` with the active phase and the first step, replacing the setup position notes.
6. Make sure no placeholders remain in `README.md` and `active-context.md`.
7. Start work according to `plan.md`, under the rules in `rules.md`.

## 8. After Setup
A `FINAL` document may still change, under the *spec-first* rule in `rules.md` section 2: change the document first, ask for the user's approval, then change the code. Until the change is approved, the document's status goes back to `DRAFT`.

A `DRAFT` document after setup is complete is **not** a signal to redo setup. Only code that depends on that change is held; other work may continue.

## 9. Extra Domain-Specific Documents
The six built-in documents cover the common needs of software. If the project has an important aspect with no place in them, create a new document in `docs/`; do not force it into a document that does not fit.

| Project Type | Example Extra Document | Contents |
| :--- | :--- | :--- |
| Data / Machine Learning | `data.md` | Dataset sources & licenses, data splits, evaluation metrics, model pass threshold |
| Embedded / IoT | `hardware.md` | Target device, pins & protocols, power and memory limits, flashing procedure |
| Game | `game-design.md` | Core mechanics, rules, progression, assets |
| Integration / Migration | `integration.md` | Source & target systems, data mapping, cut-over and rollback plan |

Rules for extra documents:

1. The header follows the built-in format: title, a `> **Purpose:**` line, then a `> **Status:**` line, so the status command picks it up.
2. Its content is measurable and testable, with its own IDs where it needs to be referenced (example: `DR-01` for data requirements).
3. Add its row to the navigation map in the project README (`README.template.md` until setup is closed) and to the filling order in section 4.
4. Extra documents follow the same rule: they must be `FINAL` before code that depends on them is written.
