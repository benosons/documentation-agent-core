# Execution Plan

> **Purpose:** The phased work map with exit criteria for each phase, to keep work from spreading beyond the active phase.
>
> **Status:** `TEMPLATE` *(status meanings: [`setup.md`](setup.md))*

---

## 1. Phase Map
*The number and names of phases are free; a small project may have one phase. Valid statuses: `Planned`, `In Progress`, `Done`. Only one phase may be `In Progress`.*

| Phase | Phase Name | Main Focus | Target Date | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | `[Example: Core]` | `[Build the core flow and validate it with early users]` | `[Date / week, or "-"]` | `Planned` |
| **Phase 2** | `[Example: Expansion]` | `[Supporting features deferred from Phase 1]` | `[Date / week, or "-"]` | `Planned` |

## 2. Phase Details
*Repeat the block below for every phase. Each work item refers to a feature or requirement ID in `prd.md`.*

### Phase 1: `[Phase Name]`
* **In Scope:**
  - [ ] `[Example: set up the repository and the isolated environment]`
  - [ ] `[Example: F-01 — core flow (FR-01)]`
* **Forbidden in This Phase:**
  * `[Example: F-02 and every feature not yet needed to validate the core flow]`
* **Exit Criteria:**
  * `[Measurable criteria. Example: all SC/EC scenarios for Phase 1 requirements pass with no critical bugs]`

## 3. Phase Transition Rules
1. The agent proposes moving to the next phase by showing evidence for each exit criterion; the project owner decides.
2. Once approved: change the old phase's status to `Done` and the next phase's to `In Progress` in the table in section 1.
3. This document is the reference for the active phase. Update `README.md` and `memory/project-vault/active-context.md` to match it.
4. After the last phase is `Done`, new work requires a new phase in this document first.
