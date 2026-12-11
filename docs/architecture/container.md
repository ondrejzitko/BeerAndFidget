# C4 Level 2: Containers

The runnable parts of BeerAndFidget. The API also serves the client's static files, so the whole
application is one deployable unit (constitution P2) on one web origin.

```mermaid
flowchart TB
    user(["<b>Visitor or user</b><br/>[Person]"])

    subgraph system["BeerAndFidget"]
        client["<b>Web client</b><br/>[Container: Blazor WebAssembly PWA]<br/>Runs in the browser, cached by a service worker,<br/>Czech UI, built on the shared Razor Class Library"]
        api["<b>API</b><br/>[Container: ASP.NET Core, .NET 10]<br/>REST endpoints, business rules,<br/>serves the client's static files"]
        db[("<b>Database</b><br/>[Container: PostgreSQL]<br/>Accounts, sessions, photos,<br/>email outbox, encryption keys")]
    end

    google["<b>Google</b><br/>[External system]"]
    email["<b>Email service</b><br/>[External system]"]
    turnstile["<b>Cloudflare Turnstile</b><br/>[External system]"]

    user -->|"Uses (HTTPS)"| client
    client -->|"Calls /api/v1 (JSON over HTTPS, session cookie)"| api
    api -.->|"Delivers static files (HTTPS)"| client
    api -->|"Reads and writes (EF Core)"| db
    api -->|"OAuth 2.0, OIDC"| google
    api -->|"HTTP API"| email
    client -->|"Loads the widget, gets a token (HTTPS)"| turnstile
    api -->|"Verifies the token (siteverify, HTTPS)"| turnstile

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef container fill:#438dd5,color:#fff,stroke:#2e6295
    classDef external fill:#6b6b6b,color:#fff,stroke:#4a4a4a
    class user person
    class client,api,db container
    class google,email,turnstile external
    style system fill:none,stroke:#888,stroke-dasharray:5 5
```

A future .NET MAUI app would be a second client of the same API, reusing the Razor Class Library.
Where these containers run is shown in the [deployment diagram](deployment.md).
