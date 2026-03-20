# Cloud Architecture Overview

This monorepo contains a simple full-stack TODO application with a React frontend, an Express API, and an in-memory data store.

```mermaid
flowchart LR
    U[User]
    F[React Frontend]
    A[Express API]
    S[In-Memory Store]

    U -->|Uses| F
    F -->|HTTP requests| A
    A -->|Reads and writes task data| S
```

## Components

- `User`: Interacts with the TODO app through the browser.
- `React Frontend`: Renders the user interface and sends requests to the API.
- `Express API`: Handles application logic and exposes endpoints for the frontend.
- `In-Memory Store`: Holds application data during runtime without external persistence.

## Sequence Diagram: Create a TODO

This sequence shows the happy path for a user creating a new TODO item in the application.

```mermaid
sequenceDiagram
    actor User
    participant Frontend as React Frontend
    participant API as Express API
    participant Store as In-Memory Store

    User->>Frontend: Enter TODO details and submit
    Frontend->>API: POST /todos
    API->>Store: Save new TODO in memory
    Store-->>API: Return saved TODO
    API-->>Frontend: 201 Created + TODO payload
    Frontend-->>User: Show new TODO in the list
```

Note: The TODO data is stored only in memory, so it does not persist outside the running application.
