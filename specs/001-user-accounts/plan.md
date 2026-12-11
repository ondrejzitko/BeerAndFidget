# Implementation Plan: User Accounts and Sign-In

**Branch**: `001-user-accounts` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-user-accounts/spec.md`

## Summary

Users register with email and password or continue with Google, choose a nickname, manage a
profile and sessions, and can delete their account. As the first feature, it also creates the solution
skeleton: a modular monolith with one module (Accounts), a Blazor WebAssembly client built on a shared
Razor Class Library, four test projects, and localization.

ASP.NET Core Identity handles passwords, links and external logins. The project adds only what
Identity lacks: exact 14-day sessions, progressive lockout and nickname rules. Reasons and
alternatives are in [research.md](research.md).

## Technical Context

**Language/Version**: C# on .NET 10 (LTS)

**Primary Dependencies**: ASP.NET Core minimal APIs, ASP.NET Core Identity, EF Core, Blazor
WebAssembly, FluentValidation, SkiaSharp, OpenTelemetry

**Storage**: PostgreSQL, including photos, sessions and encryption keys

**Testing**: xUnit v3, bUnit, Testcontainers (PostgreSQL), ArchUnitNET

**Target Platform**: Linux container; current desktop and mobile browsers

**Project Type**: Web application, modular monolith

**Performance Goals**: spec SC-001 to SC-003 while the host is awake; no load target for the first version

**Constraints**: 0 EUR/month target; Cloud Run with 1 instance and 512 MiB, no processor time between
requests; the host and database scale to zero

**Scale/Scope**: up to about 100 users; 6 user stories, 65 functional requirements

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Checked before research and again after design. "Open" items need a human decision.

| Principle | Result | How the plan complies |
|-----------|--------|-----------------------|
| P1 Technology stack | Pass | .NET 10, Blazor WebAssembly, PostgreSQL with EF Core, Razor Class Library |
| P2 Modular monolith | Pass | One deployable unit; module rules in the component diagram, enforced by architecture tests |
| P3 Design first | Pass | Diagrams approved, see below |
| P4 API contracts | Pass | [HTTP contract](contracts/http-api.md): versioned DTOs, FluentValidation, Problem Details, OpenAPI test |
| P5 Testing | Pass, CI pending | Four test projects; a human adds the [CI draft](ci/ci.yml) |
| P6 Requirements notation | Pass | The spec uses EARS and Given/When/Then |
| P7 Domain rules | Pass | Rules in the domain layer; UTC only; fake clock and daylight saving tests |
| P8 Extensibility | Pass | Checked against docs/roadmap.md, see below |
| P9 Security | Pass | Identity only; sign-in required by default; workflows drafted, not installed |
| P10 Observability | Pass | Structured logs, OpenTelemetry; no emails, passwords or links in logs |
| P11 Cost | **Open** | Cloud Run egress to Europe may cost cents a month, see Infrastructure Costs |
| P12 Workflow | Pass, review pending | One task per PR; a human adds the [review draft](ci/claude-review.yml) |
| P13 Localization | Pass | Czech resources; tests reject hardcoded texts |

**Roadmap check (P8)**: nickname and email changes stay possible because everything refers to the
internal ID. Mobile apps reuse the Razor Class Library and API. Drinks, games and activities become
separate modules. Nothing on the roadmap is blocked.

## Architecture Diagrams *(mandatory)*

| Diagram | File | Change in this feature |
|---------|------|------------------------|
| C4 context | [context.md](../../docs/architecture/context.md) | new |
| C4 container | [container.md](../../docs/architecture/container.md) | new |
| C4 component | [component.md](../../docs/architecture/component.md) | new |
| Sequence: email registration | [email-registration.md](../../docs/architecture/sequences/001-user-accounts-email-registration.md) | new |
| Sequence: Google sign-in | [external-sign-in.md](../../docs/architecture/sequences/001-user-accounts-external-sign-in.md) | new |
| Sequence: lockout and reset | [lockout-and-reset.md](../../docs/architecture/sequences/001-user-accounts-lockout-and-reset.md) | new |
| Sequence: account deletion | [account-deletion.md](../../docs/architecture/sequences/001-user-accounts-account-deletion.md) | new |

### Diagram Approval Gate

*GATE: A human MUST approve the diagrams before `/speckit-tasks` or any implementation.*

**Status**: APPROVED

**Approved by**: Ondřej Zítko

**Approved on**: 2026-12-11

The approval came with requested changes, applied in the same commit: Apple removed, and the
verification link extended to 20 minutes with a spam-folder note.

<!--
  AI agents MUST leave the status PENDING. They may record APPROVED, with the approver and date, only
  after a human explicitly approves the diagrams. Any later change to a diagram resets it to PENDING.
-->

## Infrastructure Costs *(mandatory)*

Expected total: **0 EUR/month, possibly a few cents for Cloud Run egress**. No service has been signed
up for. Confirm every limit with the provider first (see [research R13](research.md)).

| Choice | Purpose | Expected monthly cost | Cheaper alternative considered | Why not the alternative | Human approval |
|--------|---------|-----------------------|--------------------------------|-------------------------|----------------|
| Google Cloud Run, request-based, `europe-west1` | API and client | 0 EUR within the free allowance | None below 0 EUR. Also free: Render | Waking takes about a minute | Chosen by Ondřej Zítko, 2026-12-11 |
| Cloud Run egress to Europe | Delivering the app | About 0.12 USD per GB, likely cents | None below that. Also free: hosting in the US | Higher latency for Czech users | **PENDING** |
| Artifact Registry | Container images | 0 EUR (under 0.5 GB) | None below 0 EUR. Also free: GitHub Container Registry | Pulls from outside Google may cost egress | Not needed: free |
| Neon, free, Frankfurt | PostgreSQL | 0 EUR | None below 0 EUR. Also free: Supabase | Pauses inactive projects | Not needed: free |
| Brevo, free, no own domain | Email | 0 EUR | None below 0 EUR. Also free: Resend | Needs a paid domain | Chosen by Ondřej Zítko, 2026-12-11 |
| GitHub Actions | CI | 0 EUR (public repository) | None below 0 EUR. Also free: tests run by hand | Does not enforce P5 | Not needed: free |
| Claude PR review | Review (P12) | 0 EUR extra with an existing Claude subscription | None below 0 EUR. Costlier: API key | Billed per use | Not needed if a subscription exists |

**Cost protection**: Cloud Run needs a billing account with a payment card. Set a budget alert at
1 EUR and limit the service to 1 instance. An alert does not stop spending.

## Project Structure

### Documentation (this feature)

```text
specs/001-user-accounts/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── http-api.md
│   └── accounts-module.md
├── ci/                  # Workflow drafts for a human to install
│   ├── ci.yml
│   └── claude-review.yml
└── tasks.md             # Created by /speckit-tasks after diagram approval

docs/architecture/
├── context.md
├── container.md
├── component.md
└── sequences/
```

### Source Code (repository root)

```text
BeerAndFidget.slnx
global.json                  # Pins the .NET SDK
Directory.Build.props        # Shared settings, warnings as errors
Directory.Packages.props     # All package versions in one place
Dockerfile
compose.yaml                 # Local PostgreSQL and test mailbox

src/
├── BeerAndFidget.Api/                    # Host: startup, authentication, errors, OpenAPI, static files
├── BeerAndFidget.Client/                 # Blazor WebAssembly, thin shell
├── BeerAndFidget.Ui/                     # Razor Class Library: pages, components, Czech texts
└── Modules/
    └── Accounts/
        ├── BeerAndFidget.Accounts.Contracts/   # Public contract
        └── BeerAndFidget.Accounts/             # Internal
            ├── Domain/                         # Rules, no framework dependencies
            ├── Application/                    # Use cases
            ├── Infrastructure/                 # EF Core, Identity, email, photos
            ├── Endpoints/                      # Minimal APIs, validators
            └── Resources/                      # Czech error messages and emails

tests/
├── BeerAndFidget.Accounts.UnitTests/     # Domain rules
├── BeerAndFidget.IntegrationTests/       # API against real PostgreSQL (Testcontainers)
├── BeerAndFidget.Ui.Tests/               # UI components (bUnit)
└── BeerAndFidget.ArchitectureTests/      # Module boundaries, layers, localization
```

**Structure Decision**: every module gets two projects, a public contract and an internal
implementation, so the compiler blocks most boundary violations. Layers inside a module are folders
checked by architecture tests; separate projects per layer would be too much for this size.

### What the architecture tests enforce

1. A module references other modules only through `*.Contracts` (P2).
2. Outside its contract, a module exposes only its registration method (P2).
3. Each module uses only its own database schema (P2).
4. `Domain` depends on nothing but .NET; endpoints and UI contain no domain types (P7).
5. Every endpoint requires sign-in or is explicitly public (P9).
6. Every client endpoint appears in OpenAPI (P4).
7. No hardcoded user-facing texts; all languages have the same keys (P13).

Rules 5 and 6 run in the integration test project because they need the running API.

## Delivery Notes

- **Order**: skeleton first, then user stories by priority. Each task is one PR.
- **CI timing**: add `ci.yml` right after the skeleton is merged. Earlier, there is nothing to build
  and every PR would fail. Then make `build-and-test` a required check on `main`.
- **Review timing**: `claude-review.yml` can be added now.
- **Sandbox**: implementation needs the .NET SDK and access to NuGet, which are not available yet.

## Complexity Tracking

No constitution violations to justify.
