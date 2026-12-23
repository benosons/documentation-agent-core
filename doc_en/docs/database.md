# Data Model & Interface Contract

> **Purpose:** Defines the data model (what is stored and in what shape), how data changes over time, and the interface contract between system components.
>
> **Status:** `TEMPLATE` *(status meanings: [`setup.md`](setup.md))*

---

## 1. Data Model
* **Storage Form:** `[Example: relational database, document database, key-value, local files, in memory only, or "Stores no data"]`

*The diagram below is an example for relational storage; replace it with the project's entities. For other forms, draw the equivalent structure (nested documents, file layout, message schema). For a system with no data storage, fill sections 1 and 2 with `Not applicable — reason`.*

```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : has
    ENTITY_A {
        id id PK
        string name
        timestamp created_at
    }
    ENTITY_B {
        id id PK
        id entity_a_id FK
        timestamp created_at
    }
```

## 2. Main Data Structure Specification
*Repeat this block for every entity (table, collection, file type, or message type).*

### Entity: `[entity_name]`
| Field | Data Type | Rules | Notes |
| :--- | :--- | :--- | :--- |
| `[Example: id]` | `[Example: UUID]` | `[Example: unique, required]` | `[Unique identifier]` |
| `[Example: created_at]` | `[Example: time with zone]` | `[Example: required, automatic]` | `[Creation time]` |

* **Fast Access / Indexes:** `[Fields often used to search or sort]`
* **Structure Changes:** `[How the data structure is changed without breaking old data. Example: migration tool, schema version numbering, conversion on read]`

---

## 3. Interface Contract / API
*How other components or outside parties use this system: endpoints, commands, messages, or public functions.*

* **Interface Type:** `[Example: REST, GraphQL, events/messages, CLI commands, library functions]`
* **Base Address / Entry Point:** `[Example: /api/v1, the CLI command name, or the public module name]`
* **Standard Result Format:** `[A consistent output shape for success and failure. Example: an object containing status, data, and error]`

### Main Operations
| Operation | Address / Name | Access | Short Description |
| :--- | :--- | :--- | :--- |
| `[Example: POST]` | `[Example: /auth/login]` | `[Public]` | `[Authenticate the user and issue a token]` |
| `[Example: GET]` | `[Example: /resources]` | `[Login required]` | `[Fetch a paginated list of data]` |
| `[Example: POST]` | `[Example: /resources]` | `[Login required]` | `[Create new data]` |

* **Idempotency Rules & Error Codes:** `[How repeated operations are handled and how failures are reported. Example: an Idempotency-Key header and HTTP codes 400/401/403/404/422/429/500; or exit codes for a CLI]`
