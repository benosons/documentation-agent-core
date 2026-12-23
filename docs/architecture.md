# Architecture & Engineering

> **Purpose:** Describes with what and how the system is built: technology, repository structure, components and their boundaries, data flows, code and testing standards, and how to run and release it.
>
> **Status:** `TEMPLATE` *(status meanings: [`setup.md`](setup.md))*

---

## 1. Tech Stack
*One row per layer that actually exists in this system; add or delete rows as needed.*

| Layer | Technology / Library | Version | Reason |
| :--- | :--- | :--- | :--- |
| `[Language & Runtime]` | `[Example: Python / TypeScript + Node.js / Go / Dart]` | `[vX.x]` | `[Reason]` |
| `[Interface: UI / CLI / API]` | `[Example: React / Flutter / CLI framework / HTTP framework]` | `[vX.x]` | `[Reason]` |
| `[Core Logic]` | `[Example: backend framework, domain library, engine]` | `[vX.x]` | `[Reason]` |
| `[Data Storage]` | `[Example: relational database, local files, key-value store; delete the row if there is none]` | `[vX.x]` | `[Reason]` |
| `[Distribution]` | `[Example: container + server, app store, package registry, installer]` | `-` | `[Reason]` |

## 2. Repository Folder Structure
*Replace the block with the real project structure. The kit's `docs/`, `memory/`, `AGENTS.md`, and `CLAUDE.md` are kept.*

```text
project-root/
├── [source code folder]    # Example: src/, or apps/web + apps/api for a monorepo
├── [test folder]           # Example: tests/
├── docs/                   # Specifications (single source of truth)
├── memory/                 # Active context across sessions
├── AGENTS.md               # AI assistant entry point (CLAUDE.md imports it)
└── README.md
```

## 3. Components & Their Boundaries
*Use Mermaid or an ASCII diagram. The diagram below is an example for a client-server system; replace it entirely to match the shape of the system (a single process, a pipeline, an on-device application, and so on).*

```mermaid
flowchart LR
    Client[Interface] --> Core[Core Logic]
    Core --> Store[(Data Storage)]
    Core --> Ext[External Service]
```

*One row per box in the diagram. The "Must Not" column guards the boundaries between components.*

| Component | Responsibility | Must Not |
| :--- | :--- | :--- |
| `[Example: Interface]` | `[Display data, accept input, initial validation]` | `[Hold business rules]` |
| `[Example: Core Logic]` | `[Business rules, authorization, data processing]` | `[Depend on presentation details]` |
| `[Example: Data Storage]` | `[Persistent storage]` | `[Be accessed directly from the interface]` |
| `[Example: External Integration]` | `[Communication with third-party services]` | `[Leak third-party formats into the core logic]` |

## 4. Key Data Flows
1. **`[Main Flow Name]` flow:** `[Sequence of steps from trigger to result. Example: user sends input → interface validates → core logic processes → data is stored → result is returned]`
2. **Background flow:** `[Example: heavy task is queued → worker executes → status is updated; or "None"]`
3. **Failure flow:** `[What a component does when another component is unavailable. Example: retry, queue, cancel the whole operation]`

## 5. Code Standards & Testing
* **Linter & Formatter:** `[Example: Ruff for Python, ESLint/Prettier for JS/TS, gofmt for Go]`
* **Error Handling & Logging:** `[Failure-handling pattern, log format and levels]` *(what must and must not be logged is in `rules.md` section 4)*
* **Test Types:** `[What is tested at each level. Example: unit tests for core logic; integration tests against real data storage; end-to-end tests following the SC-xx scenarios in prd.md section 5]`
* **Test Command:** `[The single command developers and the agent use to run all tests]`

## 6. Environments & Release
*All installation follows the isolation limits in `rules.md` section 1.*

* **Required on the Machine:** `[Tools installed once and how to check their version. Example: language runtime, package manager, container runtime]`
* **Installing Project Dependencies:** `[Install command that stays isolated inside the project folder]`
* **Local Support Services:** `[How to run the services needed during development. Example: compose file, emulator; or "None"]`
* **Run Command:** `[Command to run the system on a developer machine]`
* **Configuration Variables:** `[List every variable the system reads and what it is for, then copy the list into a .env.example file at the root with secret values left empty. Example: APP_ENV, APP_SECRET_KEY, third-party service URLs and keys; or "Not applicable — reason"]`

| Environment | Code Source | Location | Data Storage |
| :--- | :--- | :--- | :--- |
| **Local** | `[Example: working branch]` | `[Example: http://localhost:3000, or the developer machine]` | `[Example: local container]` |
| **Production** | `[Example: main branch, or a release tag]` | `[Example: https://domain.com, app store, package registry]` | `[Example: production database]` |

*Add rows for other environments if used (example: staging).*

* **Automated Checks Before Merging:** `[Example: lint → test → build; or "Run manually"]`
* **Release Procedure:** `[Example: build → data migration → restart → health check; publish to an app store or package registry; or "Manual release"]`
* **Backup & Recovery:** `[What is backed up, how often, and how to restore it; or "Not applicable — reason"]`

## 7. Architecture Decisions (ADR)
| Date | Decision | Main Reason | Consequence |
| :--- | :--- | :--- | :--- |
| `[YYYY-MM-DD]` | `[Example: one modular application for the first phase]` | `[Fast to develop and easy to release]` | `[Requires discipline about module boundaries]` |
