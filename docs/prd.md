# Product & Requirements

> **Purpose:** Describes what is being built, for whom, why, within which constraints, and how to prove the result is correct: features, measurable requirements, and their test scenarios. No implementation detail.
>
> **Status:** `TEMPLATE` *(status meanings: [`setup.md`](setup.md))*

---

## 1. Summary & Project Constraints
* **Product Name:** `[Product / system name]`
* **Project Type:** `[Commercial product / Client work / Internal system / Open source / Research or experiment]`
* **Owner & Decision Maker:** `[Who funds the project and who decides priorities]`
* **Problem:** `[The real problem users face today]`
* **Solution:** `[How this system solves it, and why an existing solution is not used instead]`
* **Budget & Time Limits:** `[Constraints that affect technical decisions. Example: deadline, maximum running cost per month; or "None"]`
* **Maintenance After Release:** `[Who maintains the system and fixes bugs]`

## 2. Users (Personas)
| Persona | Short Description | Main Problem | Goal |
| :--- | :--- | :--- | :--- |
| **Persona 1 (Primary)** | `[Example: end user / customer / developer using the library]` | `[The problem they face]` | `[What they want to achieve]` |
| **Persona 2 (Secondary)** | `[Example: admin / operator / partner; delete this row if there is none]` | `[The problem they face]` | `[What they want to achieve]` |

## 3. Scope
### A. Feature List
*Every feature that will be built, with no schedule; which feature belongs to which phase is set in `plan.md`. Give each a unique ID (`F-01`, `F-02`, and so on).*

* **`F-01` [Feature Name 1]:** `[Its value to the user and its main behavior]`
* **`F-02` [Feature Name 2]:** `[Its value to the user and its main behavior]`

### B. Out of Scope
* `[Something deliberately not built, with the reason]`
* `[Something often assumed to be included that is not]`

## 4. System Requirements
* **Target Platform:** `[Desktop Web / Mobile Web / Native Mobile / Desktop / CLI / API / Library / Device]`
* **Minimum Environment:** `[Lowest supported version. Example: browser, operating system, runtime, or hardware]`
* **Language & Localization:** `[Example: English (default), Indonesian (optional)]`
* **Third-Party Services Required:** `[Example: payments, messaging, file storage; or "None"]`
* **Other Assumptions & Constraints:** `[Technical or operational constraints that must be understood from the start]`

### A. Functional Requirements
*The **Feature** column refers to an ID in section 3; a requirement with no originating feature should be questioned. Priority scale: `Must Have` (the phase cannot pass without it), `Should Have` (important, may follow later), `Could Have` (if time allows).*

| ID | Feature | Requirement | Priority |
| :--- | :--- | :--- | :--- |
| **FR-01** | `F-01` | `[Example: The system must process user input and store the result]` | Must Have |
| **FR-02** | `F-02` | `[Example: The system must export a data summary to the specified format]` | Should Have |

### B. Non-Functional Requirements
*Each target is a number or a condition that can be tested. Delete categories that do not apply; add others when needed (example: compatibility, resource usage).*

| ID | Category | Measurable Target |
| :--- | :--- | :--- |
| `NFR-01` | **Performance** | `[Example: 95% of main operations complete in < 300 ms on the target device]` |
| `NFR-02` | **Reliability** | `[Example: available at least 99.5% per month; or never corrupts data on failure]` |
| `NFR-03` | **Resilience** | `[Example: user input is not lost when the connection or process is briefly interrupted]` |
| `NFR-04` | **Usability** | `[Example: meets the applicable accessibility standard; help text is available for every command]` |

## 5. Test Scenarios
*Every `Must Have` requirement has at least one scenario. The **Tests** line refers to IDs in section 4.*

### SC-01: `[Main flow name. Example: from first entry to first result]`
* **Tests:** `[FR-01]`
* **Given:** `[Example: a new user opens the system for the first time]`
* **When:** `[Example: the user provides valid input and runs the main action]`
* **Then:** `[Example: the result is stored and a success confirmation appears]`

### Edge Cases & Failures
| ID | Tests | Condition | Expected Behavior |
| :--- | :--- | :--- | :--- |
| **EC-01** | `[FR-01]` | `[Example: input is invalid or exceeds a limit]` | `[Example: rejected with a clear message; other valid input is not lost]` |
| **EC-02** | `[NFR-03]` | `[Example: the connection or process is interrupted mid-task]` | `[Example: the task resumes on recovery, with no duplicate data]` |

## 6. Success Metrics
| Metric | Target | How It Is Measured |
| :--- | :--- | :--- |
| `[Example: share of users who complete the main flow; time saved per task]` | `[Example: >= 75%]` | `[Example: event logging, data query, survey]` |
