# C4 Deployment: Production

Where the containers run. **Everything platform-specific is in this diagram and in deployment
configuration**; the application itself is a standard ASP.NET Core app that also runs locally and in a
container (research R17 of feature 001).

```mermaid
flowchart TB
    subgraph device["User's device"]
        browser["<b>Browser</b><br/>Web client (PWA),<br/>cached by a service worker"]
    end

    subgraph azure["Microsoft Azure: Azure for Students subscription, West Europe"]
        subgraph plan["App Service plan F1 (Free), Linux"]
            app["<b>Web app</b><br/>API and client static files,<br/>code deployment, not a container<br/>name.azurewebsites.net, HTTPS only"]
        end
    end

    subgraph neon["Neon Free: AWS eu-central-1, Frankfurt"]
        db[("<b>PostgreSQL</b><br/>sleeps after 5 idle minutes")]
    end

    brevo["<b>Brevo</b> Free<br/>Email HTTP API"]
    google["<b>Google</b><br/>OAuth client"]
    cron["<b>cron-job.org</b><br/>Keep-alive"]
    gha["<b>GitHub Actions</b><br/>Build, test, deploy"]

    browser -->|"HTTPS, same origin"| app
    app -->|"TLS, EF Core"| db
    app -->|"HTTPS"| brevo
    app -->|"OAuth 2.0, OIDC"| google
    cron -->|"GET /health every 5 min,<br/>no database access"| app
    gha -->|"Zip deployment"| app

    classDef node fill:#438dd5,color:#fff,stroke:#2e6295
    classDef external fill:#6b6b6b,color:#fff,stroke:#4a4a4a
    class browser,app,db node
    class brevo,google,cron,gha external
    style device fill:none,stroke:#888
    style azure fill:none,stroke:#888
    style plan fill:none,stroke:#888,stroke-dasharray:5 5
    style neon fill:none,stroke:#888
```

## Platform settings

| Setting | Value | Why |
|---------|-------|-----|
| HTTPS Only | On | No plain HTTP |
| Always On | Not available on F1 | Replaced by the keep-alive ping |
| `ASPNETCORE_FORWARDEDHEADERS_ENABLED` | `true` | Correct scheme and client IP behind the platform proxy |
| Other settings and secrets | App settings (environment variables) | No platform SDK in the code |

## Local and portable run

`compose.yaml` starts PostgreSQL and a test mailbox; the app runs with `dotnet run` or from the
`Dockerfile`. No Azure service is needed.
