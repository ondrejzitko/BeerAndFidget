# BeerAndFidget Constitution

This constitution defines the principles that every spec, plan and line of code in BeerAndFidget
MUST follow.

## Principle Format

Every principle consists of:

1. **ID and title**: a short identifier (P1–P13) used to reference the principle in specs, plans
   and reviews.
2. **Rules**: statements using RFC 2119 keywords:
   - MUST / MUST NOT: mandatory, no exceptions.
   - SHOULD / SHOULD NOT: required unless a documented reason exists.
   - MAY: optional.
3. **Rationale**: one sentence explaining why the principle exists; used to decide cases the rules
   do not cover.
4. **Verification**: how compliance is checked (an automated test, a CI check, AI review, or human
   review).

## Core Principles

### P1 – Technology stack

- The backend MUST be an ASP.NET Core REST API (minimal APIs) on the latest .NET LTS.
- The frontend MUST be Blazor WebAssembly.
- Data MUST be stored in PostgreSQL and accessed via EF Core.
- UI components MUST live in a Razor Class Library so they can be reused in a future .NET MAUI app
  (Android, iOS).

**Rationale**: one language (C#) across the whole stack and a path to mobile without a rewrite.

**Verification**: AI review and human review of new projects and dependencies.

### P2 – Modular monolith

- The application MUST be a single deployable unit split into modules.
- Modules and their boundaries MUST be defined in the approved C4 component diagram in /docs.
  Changing module boundaries MUST go through the same diagram review.
- Each module MUST expose an explicit public contract.
- A module MUST NOT access another module's internal types or database tables.

**Rationale**: a rule changes in one place, the module split can evolve without changing this
constitution, and modules can later be split into services if ever needed.

**Verification**: architecture tests in CI.

### P3 – Design first

- Every feature MUST start with a spec and Mermaid diagrams in /docs.
- Diagrams MUST follow the C4 model (context, container, component); key flows MUST have sequence
  diagrams.
- Implementation MUST NOT start before a human approves the diagrams.

**Rationale**: the human controls the design; AI writes the code.

**Verification**: AI review and human review; the plan references the approved diagrams.

### P4 – API contracts

- Every endpoint MUST use explicit, versioned request/response DTOs.
- Every input MUST be validated (FluentValidation).
- Errors MUST be returned as RFC 9457 Problem Details.
- Every endpoint consumed by a client (web or mobile) MUST be documented via OpenAPI. Operational
  endpoints (health checks, metrics) MAY be excluded.

**Rationale**: the web client today and a mobile client later rely on stable, predictable
contracts.

**Verification**: integration tests for validation and error responses; OpenAPI generated in CI; a
test fails if a client endpoint is missing from the OpenAPI document.

### P5 – Testing

- Domain logic MUST have unit tests.
- Integration tests MUST run against real PostgreSQL (Testcontainers).
- Module boundaries MUST be covered by architecture tests.
- Every PR MUST build and pass all tests in CI before merge.

**Rationale**: AI-written code is trusted only when tests prove it.

**Verification**: required status check on main.

### P6 – Requirements notation

- Functional requirements MUST be written in EARS notation (ubiquitous, When, While, Where,
  If … then), each with a unique ID.
- Acceptance scenarios MUST use Given/When/Then.

**Rationale**: unambiguous requirements that map directly to tests.

**Verification**: AI review and human review of every spec.

### P7 – Domain rules

- All business rules (limits, vault, bets, transfers, calorie conversion) MUST live in the domain
  layer, never in UI or endpoints.
- All timestamps MUST be stored in UTC and converted to local time only for display.

**Rationale**: one source of truth for game rules, shared by web and mobile.

**Verification**: architecture tests; unit tests for time handling, including daylight saving
transitions.

### P8 – Extensibility

- Features MUST NOT be implemented before they have an approved spec.
- The design SHOULD keep the items listed in docs/roadmap.md possible without major refactoring.

**Rationale**: the first version stays small without designing into dead ends.

**Verification**: AI review and human review of every plan against docs/roadmap.md.

### P9 – Security

- Secrets MUST NOT be committed to the repository.
- Authentication MUST use ASP.NET Core Identity; custom password storage or token handling MUST
  NOT be implemented. Supported external login providers are defined in the spec.
- Every endpoint MUST require authentication unless explicitly marked as public, and MUST verify
  that the caller is authorized to access the requested data.
- The code SHOULD follow the OWASP Top 10 guidance.
- Files under .github/workflows MUST be changed only by a human.

**Rationale**: the repository is public and AI agents work in it.

**Verification**: GitHub secret scanning and push protection; integration tests proving a user
cannot access another user's data; the agent token has no Workflows permission; AI review.

### P10 – Observability

- The application MUST use structured logging from day one.
- It SHOULD export OpenTelemetry traces and metrics.

**Rationale**: problems in production are found from logs and traces, not guesses.

**Verification**: AI review and human review.

### P11 – Cost

- Any infrastructure choice that incurs a recurring cost MUST be approved by a human before it is
  introduced.
- Every infrastructure choice MUST state its expected monthly cost and at least one cheaper
  alternative that was considered.
- Free tiers SHOULD be preferred when they meet the requirements.

**Rationale**: spending is always a deliberate human decision, never a side effect of AI design
choices.

**Verification**: AI review and human review of the infrastructure plan.

### P12 – Workflow

- Changes MUST reach main only via pull requests, squash merged.
- Feature work MUST be delivered as one PR per phase or user story of tasks.md. Inside the PR,
  each task MUST be its own commit whose message references the task ID (for example `T012`).
  Documentation, constitution and maintenance PRs are exempt but MUST have a single purpose.
- Commit messages MUST follow Conventional Commits.
- Everything in the repository MUST be in English, except localization resources (P13).
- Every PR MUST receive an automated review by a separate Claude instance that checks the change
  against this constitution, for security problems and for missing tests of new behavior, and
  gives a verdict of PASS or BLOCK. The review MUST be a required check that fails on BLOCK, on
  any error and when no verdict is given.
- Every feature PR description MUST list its task IDs and the tests it adds, and state whether the
  security exception below applies.
- A PR MAY be merged automatically (GitHub auto-merge, squash) once all required checks pass: the
  CI build with all tests (P5) and the automated review.
- **Security exception**: PRs that change authentication, authorization, password handling,
  sessions or abuse protection MUST NOT be auto-merged. A human reads the automated review comment
  and the list of added tests, then merges. Constitution amendments are never auto-merged either
  (see Governance).
- After each user story is merged, a human MUST check its behavior using that story's scenarios in
  quickstart.md.

**Rationale**: the human reviews behavior and security-sensitive changes instead of every line of
code; routine changes merge once machines have verified them.

**Verification**: branch ruleset on main with the CI build and the automated review as required
checks; the automated review checks the PR description; human merge of security-exception PRs;
human behavior check after each user story.

### P13 – Localization

- All user-facing texts (UI labels, messages, and error messages returned by the API) MUST come
  from localization resources; hardcoded user-facing strings MUST NOT be used.
- Adding a new language MUST require only new resource files, no code changes.
- Czech is the only language for now.

**Rationale**: the app is Czech-only today, but adding languages must stay cheap.

**Verification**: a test that fails on hardcoded user-facing strings where feasible; AI review;
human review.

## Governance

### Authority

This constitution takes precedence over all other project practices, templates and guidance. Where
a spec, plan or task conflicts with it, the constitution wins and the conflicting document MUST be
corrected.

### Amendment procedure

1. An amendment is proposed as a pull request that changes only this file, following P12.
   AI agents MAY draft amendments.
2. The pull request description states the changed principles, the reason for the change and the
   proposed version bump.
3. Only a human MAY approve and merge an amendment.
4. Specs, plans and code that the amendment makes non-compliant are listed in the pull request and
   brought into compliance in follow-up pull requests.

### Versioning policy

The constitution version follows semantic versioning (MAJOR.MINOR.PATCH):

- **MAJOR**: a principle is removed or redefined in a backward-incompatible way, or a rule is made
  stricter so that existing compliant work becomes non-compliant.
- **MINOR**: a principle or section is added, or guidance is materially expanded.
- **PATCH**: clarifications, wording and typo fixes with no change in meaning.

Each amendment updates the version and the **Last Amended** date below. Principle IDs are never
reused: a removed principle keeps its ID retired.

### Compliance review

- Specs, plans and reviews reference principles by ID (for example "P4").
- Every plan checks itself against all principles before design and again before implementation.
- A deviation from a SHOULD rule MUST be documented with its reason in the plan of the affected
  feature.
- The automated PR review (P12) checks every PR against this constitution. A human additionally
  reviews PRs under the P12 security exception and every amendment.

**Version**: 1.3.0 | **Ratified**: 2026-12-05 | **Last Amended**: 2026-12-12
