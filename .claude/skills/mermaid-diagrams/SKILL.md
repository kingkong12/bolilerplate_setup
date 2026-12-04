---
name: mermaid-diagrams
description: Write Mermaid diagrams (flowcharts, sequence, ER, state, class, gantt) in markdown files, READMEs, PR descriptions or docs. Use when the user asks for a diagram, architecture sketch, data flow, request lifecycle, database schema picture, or state machine, or says "mermaid".
---

# Mermaid diagrams

Write diagrams as fenced ```mermaid blocks inside markdown. GitHub, VS Code previews and most doc tools render them.

## Choose the diagram type

| Need | Type | Header |
|---|---|---|
| Process, decision logic, architecture | Flowchart | `flowchart TD` (or `LR`) |
| Request/response between parts over time | Sequence | `sequenceDiagram` |
| Database tables and relations | ER | `erDiagram` |
| Lifecycle of one thing (order, form, auth) | State | `stateDiagram-v2` |
| Types and their relations | Class | `classDiagram` |
| Schedule | Gantt | `gantt` |

## Patterns for this project (Next.js App Router)

Request through a Route Handler:

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as page.tsx (Server Component)
    participant R as /api/items route.ts
    participant D as Database
    B->>P: GET /items
    P->>D: query items
    D-->>P: rows
    P-->>B: streamed HTML
    B->>R: POST /api/items
    R->>R: validate body
    R->>D: insert
    R-->>B: 201 JSON
```

Component tree / architecture:

```mermaid
flowchart TD
    layout["app/layout.tsx"] --> page["app/page.tsx"]
    page --> list["components/ItemList (server)"]
    list --> card["components/ItemCard (client)"]
```

## Syntax rules that prevent broken renders

- Quote labels containing special characters: `A["app/page.tsx (server)"]`. Parentheses, slashes, colons, `#`, `<`, `>` and braces break unquoted labels.
- Node IDs are plain words with no spaces or hyphens (`authCheck`, not `auth-check`); put display text in the label.
- `end` is reserved in flowcharts; never use it as a node ID (`endNode["End"]`).
- In sequence diagrams `->>` is a solid call and `-->>` is a dashed reply. Use `participant X as Long Name` for readable aliases.
- ER cardinality: `||--o{` means one to zero-or-many. Example: `USER ||--o{ ORDER : places`.
- Use `subgraph Name ... end` to group related nodes; keep each diagram under roughly 15 nodes, and split larger ones into several diagrams.
- No trailing semicolons or HTML is needed; use `<br/>` inside a quoted label only when a line break is essential.

## Workflow

1. Name what the diagram must show in one sentence; drop anything that does not serve it.
2. Pick the type from the table, and draw from what the code actually does: read the files before diagramming them.
3. After writing, re-check every label with special characters is quoted and no node is named `end`.
4. If the user can preview it, suggest opening the markdown preview to confirm it renders.
