# Interface & Interaction Design

> **Purpose:** A guide to the user experience: the kind of interface, the step-by-step interaction flow, and how the system behaves when it responds, before implementation begins. It applies to any interface a person uses, whether a screen, a command, or an API used by developers. This document holds the experience from the user's side; the exact contract (operation names, arguments, result format, error codes) is in `database.md` section 3.
>
> **Status:** `TEMPLATE` *(status meanings: [`setup.md`](setup.md))*

---

## 1. Interaction Form & Design Principles
* **Interaction Form:** `[How users interact on the target platform in prd.md section 4. Example: touch screen, screen with mouse/keyboard, text commands, calls from code, voice]`
* **Character / Tone:** `[Example: clean and concise, friendly, formal, playful]`
* **Visual Identity:** *(fill with `Not applicable — reason` for a non-visual interface)*
  * Main Colors & Their Use: `[Example: primary, accent, background, success/warning/error states]`
  * Typography: `[Heading font & body font]`
* **Design Links:** `[URL of wireframes / mockups / sample output, or "None"]`

## 2. Step-by-Step Interaction Flow (End-to-End)
*One row per step the user goes through: a screen, a command, or a call.*

| No | Step (Screen / Command / Call) | Actor | Input & Main Action | Result / Next Step |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `[Example: first entry point]` | `[Example: new user]` | `[What is seen/typed/sent]` | `[What happens and where it leads]` |
| **2** | `[Example: main view]` | `[Example: user]` | `[Main actions available]` | `[Result & next step]` |
| **3** | `[Example: core flow]` | `[Example: user]` | `[Data input, main interaction]` | `[Confirmation / final output]` |

## 3. Interaction Specification
* **Usage Contexts & Their Differences:** `[Where and with what the system is used, and what differs in each context. Example: desktop with mouse/keyboard vs phone with touch; interactive terminal vs called from a script]`
* **System Feedback:** `[How the user knows the system is working, succeeded, or is waiting. Example: progress indicator, confirmation message, empty state]`
* **How the Usability Target Is Met:** `[The design used to meet the related NFR in prd.md section 4. Example: color contrast, touch target size, keyboard navigation, help text, machine-readable output]`

## 4. Error Handling in the Interface
* **Error Message Principles:** `[Example: clear, polite, no raw technical codes, states what the user can do]`
* **Degraded Conditions:** `[Behavior when the connection drops, is slow, or a process stops. Example: status notice, automatic retry, resume from the last point]`
