# Documentation Agent Core

A documentation starter kit for building any application or system together with an AI agent.

The kit contains empty specification skeletons and the procedure for filling them in. Copy it into a new project, fill it in with the agent (by interview or by writing it yourself), and the agent only writes code after you approve the specification. Its content is not tied to any programming language, framework, or type of system.

## Who It Is For

* Developers or teams building software with an AI coding assistant who want the agent to work from a written specification, not from guesses.
* Any type of project: web, mobile, desktop, CLI, library, backend service, internal system.

## How It Works

* **Document status.** Every document in `docs/` has status `TEMPLATE`, `DRAFT`, `FINAL`, or `N/A`. The agent checks this at the start of every session and writes no code while the specification is not approved.
* **Two ways to fill it in.** The agent interviews you and writes the documents, or you write them yourself and the agent reviews them.
* **Traceability.** Features (`F-xx`) are broken down into requirements (`FR-xx`), then into test scenarios (`SC-xx`), so every line of code can be traced to its reason.
* **Phased work.** Phases and their exit criteria are written up front, so the agent does not build features before their time.
* **Memory across sessions.** One active-context file is updated at the end of every session, so the next session does not start from zero.

## Getting Started

1. Copy the contents of this repository as a new project folder, without its `.git` folder, then create your own repository if you use Git.
2. Open the folder in your AI coding assistant and send the message: **"Start project setup."** The assistant reads [`AGENTS.md`](AGENTS.md), finds the documents still at `TEMPLATE`, and runs [`docs/setup.md`](docs/setup.md).
   * `AGENTS.md` is read automatically by many assistants; `CLAUDE.md` makes Claude Code read it too. If your assistant reads neither, start your message with: "Read AGENTS.md and follow it."
3. Choose how to fill it in; you may mix per document:
   * **Interviewed by the agent:** answer its questions; the agent writes the documents.
   * **Fill it in yourself:** replace the placeholders in a document, change its status line from `TEMPLATE` to `DRAFT`, then ask the agent to review it.
4. Approve each document so its status becomes `FINAL`. Once all are `FINAL` or `N/A`, the agent closes setup: it replaces this README with your project's README, removes the kit's own files, and starts work on Phase 1.

## What Is in the Kit

| Location | Contents |
| :--- | :--- |
| [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md) | The AI agent's entry point. |
| [`docs/setup.md`](docs/setup.md) | The procedure for filling in the kit, status meanings, and how topics are divided between documents. |
| The rest of `docs/` | Six specification skeletons: product & requirements, design, architecture, data, rules & security, and plan. The map is in [`README.template.md`](README.template.md). |
| [`README.template.md`](README.template.md) | The README skeleton for your project; it replaces this file when setup is closed. |
| `memory/project-vault/` | Active-context notes across sessions. |

The `LICENSE`, `CONTRIBUTING.md`, and `CHANGELOG.md` files and the `.github/` folder belong to the kit, not to your project; all are removed when setup is closed.

## Contributing

Usage reports are the most valuable contribution: the type of project you built, the parts of setup that were confusing, and the placeholders that did not fit. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE). The documents you produce by filling in this kit are entirely yours, and do not need to carry the kit's license or attribution.
