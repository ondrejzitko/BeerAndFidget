# Implementation Plan: User Accounts and Sign-In

**Branch**: `001-user-accounts` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-user-accounts/spec.md`

## Summary

Users register with email and password or continue with Google, choose a nickname, manage a
profile and sessions, and can delete their account. As the first feature, it also creates the solution
skeleton: a modular monolith with one module (Accounts), a Blazor WebAssembly client built on a shared
Razor Class Library, four test projects, and localization.

ASP.NET Core Identity handles passwords, links and external logins. The project adds only what
Identity lacks: exact 14-day sessions, progressive lockout, nickname rules and layered abuse protection
(per-IP limits, Cloudflare Turnstile, global password-check cap). Reasons and
alternatives are in [research.md](research.md).

## Technical Context

**Language/Version**: C# on .NET 10 (LTS)

**Primary Dependencies**: ASP.NET Core minimal APIs, ASP.NET Core Identity, EF Core, Blazor
WebAssembly, FluentValidation, SkiaSharp, OpenTelemetry; Cloudflare Turnstile over HTTPS (no SDK)

**Storage**: PostgreSQL, including photos, sessions and encryption keys

**Testing**: xUnit v3, bUnit, Testcontainers (PostgreSQL), ArchUnitNET

**Target Platform**: any host for standard ASP.NET Core apps (production: Azure App Service F1 on Linux,
code deployment); current desktop and mobile browsers, installable as a PWA

**Project Type**: Web application, modular monolith

**Performance Goals**: spec SC-001 to SC-003 while the host is awake; no load target for the first version

**Constraints**: 0 EUR/month; hosting-independent code (research R17); F1 quotas of 60 CPU minutes
a day and 165 MB outbound data a day; compressed first download of the client at most 3 MB

**Scale/Scope**: up to about 100 users; 6 user stories, 74 functional requirements

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Checked before research and again after design. "Open" items need a human decision.

| Principle | Result | How the plan complies |
|-----------|--------|-----------------------|
| P1 Technology stack | Pass | .NET 10, Blazor WebAssembly, PostgreSQL with EF Core, Razor Class Library |
| P2 Modular monolith | Pass | One deployable unit; module rules in the component diagram, enforced by architecture tests |
| P3 Design first | Pass | Diagrams approved, see below |
| P4 API contracts | Pass | [HTTP contract](contracts/http-api.md): versioned DTOs, FluentValidation, Problem Details, OpenAPI test |
| P5 Testing | Pass, CI pending | Four test projects; a human installs the [CI draft](ci/ci.yml) right after the Setup PR |
| P6 Requirements notation | Pass | The spec uses EARS and Given/When/Then |
| P7 Domain rules | Pass | Rules in the domain layer; UTC only; fake clock and daylight saving tests |
| P8 Extensibility | Pass | Checked against docs/roadmap.md, see below |
| P9 Security | Pass | Identity only; sign-in required by default; layered abuse protection ([research R18](research.md)); secrets only in configuration; workflows installed only by a human |
| P10 Observability | Pass | Structured logs, OpenTelemetry; no emails, passwords or links in logs |
| P11 Cost | Pass | 0 EUR/month, no payment card on file, see Infrastructure Costs |
| P12 Workflow | Pass (v1.3.0, PR #15) | One PR per phase or user story, one commit per task; [blocking review draft](ci/claude-review.yml); security-exception PRs merged by a human ([tasks.md, Delivery](tasks.md)) |
| P13 Localization | Pass | Czech resources; tests reject hardcoded texts |

**Roadmap check (P8)**: nickname and email changes stay possible because everything refers to the
internal ID. The PWA keeps a later offline queue for logging drinks possible. Mobile apps reuse the Razor Class Library and API. Drinks, games and activities become
separate modules. Nothing on the roadmap is blocked.

## Architecture Diagrams *(mandatory)*

| Diagram | File | Change in this feature |
|---------|------|------------------------|
| C4 context | [context.md](../../docs/architecture/context.md) | new; Cloudflare Turnstile added |
| C4 container | [container.md](../../docs/architecture/container.md) | new; client is a PWA; Cloudflare Turnstile added |
| C4 component | [component.md](../../docs/architecture/component.md) | new |
| C4 deployment | [deployment.md](../../docs/architecture/deployment.md) | new; Cloudflare Turnstile and trusted-proxy settings added |
| Sequence: email registration | [email-registration.md](../../docs/architecture/sequences/001-user-accounts-email-registration.md) | new; Turnstile check added |
| Sequence: Google sign-in | [external-sign-in.md](../../docs/architecture/sequences/001-user-accounts-external-sign-in.md) | new |
| Sequence: lockout and reset | [lockout-and-reset.md](../../docs/architecture/sequences/001-user-accounts-lockout-and-reset.md) | new; per-IP limit and Turnstile added |
| Sequence: account deletion | [account-deletion.md](../../docs/architecture/sequences/001-user-accounts-account-deletion.md) | new |

### Diagram Approval Gate

*GATE: A human MUST approve the diagrams before `/speckit-tasks` or any implementation.*

**Status**: APPROVED

**Approved by**: Ondřej Zítko

**Approved on**: 2026-12-11

Approved again after adding layered abuse protection (Cloudflare Turnstile, trusted-proxy settings,
and the check and resend limit in the sequences). The approval came with the decision to protect
"Resend link" the same way, applied in the same commit.

<!--
  AI agents MUST leave the status PENDING. They may record APPROVED, with the approver and date, only
  after a human explicitly approves the diagrams. Any later change to a diagram resets it to PENDING.
-->

## Infrastructure Costs *(mandatory)*

Expected total: **0 EUR/month**. No payment card is on file anywhere, so nothing can be charged by
surprise. Confirm the limits with each provider first (see [research R13](research.md)).

| Choice | Purpose | Expected monthly cost | Cheaper alternative considered | Why not the alternative | Human approval |
|--------|---------|-----------------------|--------------------------------|-------------------------|----------------|
| Azure App Service F1, Linux, West Europe, Azure for Students | API and client | 0 EUR; does not use the student credit | None below 0 EUR. Also free: Render | Slow wake-up | Chosen by Ondřej Zítko, 2026-12-11 |
| cron-job.org | Keep-alive ping | 0 EUR | None below 0 EUR. Also free: UptimeRobot | Either works | Chosen by Ondřej Zítko, 2026-12-11 |
| Neon, free, Frankfurt | PostgreSQL | 0 EUR | None below 0 EUR. Also free: Supabase | Pauses inactive projects | Not needed: free |
| Brevo, free, no own domain | Email | 0 EUR | None below 0 EUR. Also free: Resend | Needs a paid domain | Chosen by Ondřej Zítko, 2026-12-11 |
| Cloudflare Turnstile, Free | Human-verification check (FR-071, FR-072) | 0 EUR; unlimited challenges, up to 20 widgets | None below 0 EUR. Also free: hCaptcha | Harder puzzles for users | Chosen by Ondřej Zítko, 2026-12-11 |
| GitHub Actions | CI and deployment | 0 EUR (public repository) | None below 0 EUR. Also free: manual deployment | Error-prone | Not needed: free |
| Claude PR review | Review (P12) | 0 EUR extra with an existing Claude subscription | None below 0 EUR. Costlier: API key | Billed per use | Not needed if a subscription exists |

**Yearly action**: Azure for Students does not renew automatically. Renew it each year, or the app is
decommissioned.

## Privacy Notes

Services that process personal data for this feature:

| Service | Data | When |
|---------|------|------|
| Azure App Service | Requests, including IP addresses, in platform logs | Every request |
| Neon | All stored account data | Always |
| Brevo | Email address and email content | Verification, reset and notice emails |
| Google | Identity confirmation | Only for users who choose Google |
| Cloudflare Turnstile | Visitor IP address and browser signals ([privacy addendum](https://www.cloudflare.com/turnstile-privacy-policy/)) | Registration, reset requests, and sign-in after repeated failures |

The app keeps client IP addresses in memory for at most 15 minutes for the limits and never stores or
logs them. A user-facing privacy notice listing these services and why they are used is not part of
this feature, but it is required before inviting the first users (docs/roadmap.md, launch
prerequisites).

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
└── tasks.md

docs/
├── deployment.md        # Azure setup steps (written in the Polish phase)
└── architecture/
    ├── context.md
    ├── container.md
    ├── component.md
    ├── deployment.md
    └── sequences/
```

### Source Code (repository root)

```text
BeerAndFidget.slnx
global.json                  # Pins the .NET SDK
Directory.Build.props        # Shared settings, warnings as errors
Directory.Packages.props     # All package versions in one place
Dockerfile                   # Local and portable runs; production uses code deployment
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
8. No cloud-platform SDK packages in `src/` (research R17).

Rules 5 and 6 run in the integration test project because they need the running API.

## Delivery Notes

- **Order**: skeleton first, then user stories by priority. One PR per phase or user story, one
  commit per task (P12); the PR list, security exceptions and behavior checks are in
  [tasks.md, Delivery](tasks.md).
- **CI timing**: right after the Setup PR (PR 1), a human installs `ci.yml` and the blocking
  `claude-review.yml`, makes `build-and-test` and `review` required checks on `main`, and enables
  "Allow auto-merge". From PR 2 on, every PR is gated by the build, all tests and the review.
- **Review**: the installed `claude-review.yml` (PR #13) is advisory. The draft replaces it with a
  blocking version that fails on BLOCK, on errors and without a verdict.
- **Merging**: PRs under the security exception (PR 2 to PR 8 in this feature) are merged by a
  human after reading the review comment and the list of added tests. Others are set to auto-merge.
- **Behavior checks**: after each user story PR, a human runs that story's quickstart scenarios.
- **Hosting**: production is Azure App Service F1 with code deployment. A human sets up the deploy
  workflow and the keep-alive after `docs/deployment.md` is written.
- **Sandbox**: implementation needs the .NET SDK; Microsoft's download domains will be requested then.

## Complexity Tracking

No constitution violations to justify.
