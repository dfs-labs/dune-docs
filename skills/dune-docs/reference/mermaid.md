# Mermaid templates

Use only `flowchart`, `sequenceDiagram` and `erDiagram`: GitHub renders these reliably. Replace the example names
with the repo's real ones. Each block goes in a fenced block tagged `mermaid`.

## System context

```mermaid
flowchart LR
    user["User"] --> app["Web app"]
    app --> db[("Database")]
    app --> ext["External API"]
```

## Components

```mermaid
flowchart TB
    subgraph client["Client"]
        ui["UI components"]
        state["State hooks"]
    end
    subgraph server["Server"]
        api["API routes"]
        svc["Services"]
    end
    ui --> state
    state --> api
    api --> svc
    svc --> store[("Storage")]
```

## Sequence (one key flow)

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Browser
    participant API as API
    participant DB as Database
    U->>UI: Submit form
    UI->>API: POST /items
    API->>DB: insert item
    DB-->>API: row
    API-->>UI: 201 with item
    UI-->>U: Show new item
```

## Data model

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    USER {
        uuid id PK
        text email
    }
    ORDER {
        uuid id PK
        uuid user_id FK
        timestamptz created_at
    }
    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        int quantity
    }
```

## Pitfalls that break GitHub rendering

- Quote any label containing spaces, brackets, parentheses, slashes or punctuation: `a["POST /items (create)"]`.
- Node ids are plain words with no spaces or hyphens: `apiRoutes`, not `api-routes`. Never use `end` as an id.
- Do not use `;` or `%%` inside labels. Use `<br/>` for line breaks inside a quoted label.
- In `sequenceDiagram`, a `participant` alias with a space is fine, but message text must not contain `;` or `#`.
- In `erDiagram`, entity and attribute names have no spaces; attribute types are single words (`text`, `uuid`, `int`).
  Use `PK`, `FK` or `UK` as keys. Relationship labels with spaces must be quoted.
- Keep a diagram under about 15 nodes. Split it rather than shrinking the text.
- Do not use `click`, custom `classDef` colours or `%%{init}%%` blocks: GitHub ignores or rejects some of them.
- Every arrow points at a node that exists in the same diagram.
