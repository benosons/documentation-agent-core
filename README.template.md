# [Project Name]

> **[A 1–2 sentence summary of this product/application and the main problem it solves.]**

## Project Status
* **Active Phase:** `[Phase 1: Phase Name]` *(the official reference is `docs/plan.md`)*
* **Version:** `v0.1.0`
* **Main Tech Stack:** `[Example: Next.js + FastAPI + PostgreSQL + Redis]`

---

## Documentation Map (`docs/`)

Use the `docs/` folder as the single source of truth before writing code. AI coding assistants enter through [`AGENTS.md`](AGENTS.md), which points them to the rules, the active phase, and the latest context.

Features, requirements, and scenarios refer to each other by ID in `docs/prd.md`: `F-xx` → `FR-xx`/`NFR-xx` → `SC-xx`/`EC-xx`.

| Reading Order | Document | Main Focus |
| :--- | :--- | :--- |
| **0. Setup** | [`docs/setup.md`](docs/setup.md) | The procedure for filling in this kit for a new project & status meanings. |
| **1. Rules & Direction** | [`docs/rules.md`](docs/rules.md) | Mandatory rules, dependency isolation, security & privacy. |
| | [`docs/plan.md`](docs/plan.md) | Work phases & the exit criteria for each. |
| **2. Product** | [`docs/prd.md`](docs/prd.md) | Problem, users, features, measurable requirements, test scenarios, and metrics. |
| | [`docs/design.md`](docs/design.md) | Interaction form, step-by-step flow, and error handling. |
| **3. System** | [`docs/architecture.md`](docs/architecture.md) | Tech stack, folder structure, components, data flows, testing, environments & release. |
| | [`docs/database.md`](docs/database.md) | Data model and interface contract/API. |

---

## Quick Start (Local)

*The steps below are examples; adjust them to `docs/architecture.md` section 6 when closing setup.*

1. **Clone the repository & enter the project directory:**
   ```bash
   git clone [REPO_URL]
   cd [project-folder-name]
   ```
2. **Prepare the environment configuration:**
   ```bash
   [Example: cp .env.example .env]
   ```
3. **Start the infrastructure services:**
   ```bash
   [Example: docker compose up -d]
   ```
4. **Install dependencies in isolation (see `docs/rules.md`) and run the application:**
   * `[Backend example: python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt]`
   * `[Frontend example: pnpm install && pnpm dev]`
