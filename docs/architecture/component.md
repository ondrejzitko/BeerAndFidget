# C4 Level 3: Components of the API

This diagram defines the module boundaries (constitution P2). Blue parts are built in feature 001.
**Dashed modules are placeholders**: their names and split are only indicative, and each needs its own
spec and an approved update of this diagram.

```mermaid
flowchart TB
    client["<b>Web client</b><br/>[Container]"]

    subgraph api["API (one deployable unit)"]
        host["<b>API host</b><br/>[Component]<br/>Startup, authentication, error format,<br/>OpenAPI, localization, static files"]

        subgraph accounts["Accounts module"]
            core["<b>Accounts</b><br/>[Component, internal]<br/>Endpoints, application,<br/>domain rules, persistence"]
            contract["<b>Accounts.Contracts</b><br/>[Component, public contract]<br/>API DTOs, IUserDirectory,<br/>IUserDataEraser, IFriendshipQuery"]
        end

        friends["Friends"]
        drinking["Drinking<br/>limits, vault, drink history"]
        activities["Activities<br/>Strava, calorie conversion"]
        games["Games<br/>beer relays, bets, transfers, events"]
    end

    schema[("<b>accounts</b><br/>[PostgreSQL schema]")]
    future[("One schema per<br/>future module")]
    ext["Google,<br/>email service"]

    client -->|"/api/v1"| host
    host -->|"registers"| core
    core -->|"implements"| contract
    core -->|"EF Core"| schema
    core --> ext
    friends -.-> contract
    drinking -.-> contract
    activities -.-> contract
    games -.-> contract
    friends -.-> future
    drinking -.-> future
    activities -.-> future
    games -.-> future

    classDef component fill:#85bbf0,color:#000,stroke:#5d82a8
    classDef container fill:#438dd5,color:#fff,stroke:#2e6295
    classDef external fill:#6b6b6b,color:#fff,stroke:#4a4a4a
    classDef planned fill:none,stroke:#999,stroke-dasharray:5 5
    class host,contract,core component
    class client,schema container
    class ext external
    class friends,drinking,activities,games,future planned
    style api fill:none,stroke:#888,stroke-dasharray:5 5
    style accounts fill:none,stroke:#2e6295
```

## Boundary rules

1. A module uses another module only through its `*.Contracts` project.
2. Each module owns one PostgreSQL schema. There are no cross-schema queries or foreign keys.
3. Everything in a module outside its contract is `internal`, except its registration method.
4. Accounts depends on no other module. Other modules store a user's permanent ID, never the nickname.
5. Account deletion runs the other way around: modules implement `IUserDataEraser`, and Accounts calls
   them without knowing which modules exist.

Architecture tests check rules 1 to 4; an integration test checks rule 5.
