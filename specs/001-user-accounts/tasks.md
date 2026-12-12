---
description: "Task list for feature 001: User Accounts and Sign-In"
---

# Tasks: User Accounts and Sign-In

**Input**: Design documents from `/specs/001-user-accounts/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Diagram approval gate**: plan.md shows "Status: APPROVED" (2026-12-11, after the change of hosting).

**Tests**: mandatory (constitution P5). Within each story, write the tests first and confirm they fail
before implementing.

**Pull requests**: one PR per phase or user story, with one commit per task whose message references
the task ID (constitution P12, v1.3.0). Each PR description lists its task IDs and added tests and
states whether the security exception applies. See "Delivery" below.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Delivery

| PR | Phase | Tasks | Security exception | Merge | Behavior check after merge (quickstart.md) |
|----|-------|-------|--------------------|-------|---------------------------------------------|
| 1 | Setup | T001–T005 | No | **Human**: CI does not exist yet | Builds and tests pass locally |
| 2 | Foundational | T006–T032 | **Yes**: sessions, authorization levels, rate limits, Turnstile, forwarded headers | Human | None (no user-visible behavior) |
| 3 | US1 Register and sign in | T033–T048 | **Yes**: passwords, sign-in, lockout | Human | Scenarios 1–5, 13–16 |
| 4 | US2 Continue with Google | T049–T054 | **Yes**: external authentication | Human | Scenario 11 |
| 5 | US3 Recover or change a password | T055–T061 | **Yes**: password handling, sessions | Human | Scenario 6 |
| 6 | US4 Sessions | T062–T065 | **Yes**: sessions | Human | Scenario 7 |
| 7 | US5 Delete an account | T066–T071 | **Yes**: authorization, sessions | Human | Scenarios 9, 10 |
| 8 | US6 Profile | T072–T078 | **Yes**: authorization (who sees the real name) | Human | Scenarios 8, 12 |
| 9 | Polish | T079–T082 | No, unless security-review fixes touch the areas above | Auto-merge (`gh pr merge --auto --squash`) | All scenarios (T082) |

**Before PR 2**, after PR 1 is merged, a human:
- installs `specs/001-user-accounts/ci/ci.yml` and `specs/001-user-accounts/ci/claude-review.yml` under
  `.github/workflows/` (P9);
- adds `build-and-test` and `review` as required status checks to the `Main` ruleset;
- enables "Allow auto-merge" in the repository settings.

From PR 2 on, every PR is gated by the build, all tests and the blocking review. An agent enables
auto-merge only on PRs marked "No" above; the review blocks a PR under the exception that has it
enabled.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1 to US6)
- Paths: `src/`, `src/Modules/Accounts/`, `tests/` at the repository root, as in plan.md
- `Accounts/` below is short for `src/Modules/Accounts/BeerAndFidget.Accounts/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Solution skeleton that builds and runs empty, so CI can be installed right after it

**Pull request**: PR 1 · security exception: no · auto-merge: no, a human merges (CI not installed yet) · behavior check after merge: build and tests pass locally

- [ ] T001 Create `global.json` (.NET 10 SDK), `Directory.Build.props` (net10.0, nullable, warnings as errors, invariant `C` culture for builds), `Directory.Packages.props` (central package versions) and `.editorconfig` at the repository root
- [ ] T002 Create `BeerAndFidget.slnx` with the empty projects from plan.md: `src/BeerAndFidget.Api`, `src/BeerAndFidget.Client`, `src/BeerAndFidget.Ui` (Razor Class Library), `src/Modules/Accounts/BeerAndFidget.Accounts.Contracts`, `src/Modules/Accounts/BeerAndFidget.Accounts`, and the four projects under `tests/`; set project references as in plan.md
- [ ] T003 [P] Create `compose.yaml` (PostgreSQL, Mailpit on ports 1025 and 8025) and `.env.example` with placeholder values only
- [ ] T004 [P] Create a multi-stage `Dockerfile` for `src/BeerAndFidget.Api` that also publishes the client and runs as a non-root user on port 8080, for local and portable runs (production uses code deployment, research R17)
- [ ] T005 Add the first test so CI has something to run: `tests/BeerAndFidget.ArchitectureTests/ProjectSettingsTests.cs` checks that every project under `src/` and `tests/` targets net10.0 with nullable and warnings as errors; if the test runner treats "zero tests ran" as a failure, ignore that result only for test projects that have no tests yet; `dotnet restore`, `dotnet build` and `dotnet test` with the commands in `specs/001-user-accounts/ci/ci.yml` pass

**Checkpoint**: PR 1 is merged by a human. A human then installs CI and the blocking review, sets the
required checks and enables auto-merge (see Delivery).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Infrastructure every user story needs

**Pull request**: PR 2 · security exception: **yes** · auto-merge: no · behavior check after merge: none

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Test infrastructure and architecture rules

- [ ] T006 Set up the test projects: xUnit v3 in all four; in `tests/BeerAndFidget.IntegrationTests/Infrastructure/` a Testcontainers PostgreSQL fixture, a `WebApplicationFactory` with `FakeTimeProvider`, a capturing fake email sender, a fake external sign-in handler, a test hook that sets the connection's remote IP address per request, and a fake siteverify HTTP handler that returns Cloudflare's documented responses for the official Turnstile test secret keys and fails any other outgoing request (research R18); bUnit in `tests/BeerAndFidget.Ui.Tests`
- [ ] T007 [P] Write architecture tests for plan.md rules 1 to 4 (contracts-only module references, internal-only module surface, own schema only, `Domain` without framework dependencies) in `tests/BeerAndFidget.ArchitectureTests/ModuleBoundaryTests.cs` and `LayerTests.cs`
- [ ] T008 [P] Write a hosting-independence test that fails if a `src/` project references a cloud-platform SDK package (plan.md rule 8, research R17) in `tests/BeerAndFidget.ArchitectureTests/HostingIndependenceTests.cs`
- [ ] T009 [P] Write localization tests in `tests/BeerAndFidget.ArchitectureTests/LocalizationTests.cs`: no literal text in Razor markup or in user-visible attributes (`placeholder`, `title`, `alt`, `aria-label`); no literal messages in Problem Details or validators; every language file has the same keys as the Czech one

### API host

- [ ] T010 Implement the host in `src/BeerAndFidget.Api/Program.cs`: Problem Details (RFC 9457) with stable `code`, workstation garbage collector, structured JSON logging, OpenTelemetry (export off unless configured), forwarded headers from the `ForwardedHeaders` settings only (`KnownProxies`, `KnownNetworks`, `ForwardLimit = 1`; not `ASPNETCORE_FORWARDEDHEADERS_ENABLED`; FR-070, research R18), security headers with a CSP allowing `https://challenges.cloudflare.com` in `script-src` and `frame-src`, `/health` without database access, `TimeProvider` registration, the required setting `App:PublicBaseUrl` (validated at start-up; the hostname never appears in code), static client files with fallback to `index.html`
- [ ] T011 Implement localization in `src/BeerAndFidget.Api/Localization/`: Czech as the neutral language, request culture from `Accept-Language`, and the supported-language list generated by `Directory.Build.targets` from the resource files present (P13: a new language needs only new files)
- [ ] T012 Generate the OpenAPI document at build time from `src/BeerAndFidget.Api`, and write integration tests in `tests/BeerAndFidget.IntegrationTests/ApiSurfaceTests.cs` checking that every endpoint except `/health` is in the document, that every endpoint requires sign-in unless explicitly public, and that the public endpoints are exactly GET `/health`, GET `/antiforgery`, GET `/sign-in-options`, POST `/registrations`, POST `/registrations/{id}/resend`, POST `/email-verifications`, POST `/sessions`, GET `/external/google/start`, GET `/external/callback`, GET `/external/pending`, POST `/external/complete`, POST `/password-resets` and POST `/password-resets/complete` (plan.md rules 5 and 6, FR-017)
- [ ] T013 Add per-IP rate limits (single instance, in memory), including the password sign-in limit (FR-069: setting `Security:SignInPerIpPerMinute`, default 20; 429 `sign_in_rate_limited` with `Retry-After` and a localized Czech message; not counted as failed attempts for the email), the global cap on password checks (FR-066: setting `Security:PasswordChecksPerMinute`, default 10, derived in research R13; when reached, 429 `password_checks_busy` with `Retry-After` and a localized Czech message; refused attempts not counted as failures), and the antiforgery check for every POST, PUT and DELETE in `src/BeerAndFidget.Api/Security/`, with integration tests in `tests/BeerAndFidget.IntegrationTests/SecurityTests.cs`
- [ ] T014 Write client IP integration tests in `tests/BeerAndFidget.IntegrationTests/Security/ClientIpTests.cs` (FR-069, FR-070): through a trusted proxy, two different client IPs are limited separately; a client-supplied `X-Forwarded-For` entry left of the proxy's entry, changed on every request, does not bypass the limit; from an untrusted peer, `X-Forwarded-For` is ignored and the peer's address is limited
- [ ] T015 [P] Write unit tests for `SignInThrottlePolicy` (FR-069, FR-072: 20 attempts per minute per IP; check required while 3 or more failures in the last 15 minutes, sliding; IPs independent; settings respected) in `tests/BeerAndFidget.Accounts.UnitTests/SignInThrottlePolicyTests.cs`
- [ ] T016 Implement `SignInThrottlePolicy` in `Accounts/Domain/SignInThrottlePolicy.cs` (settings `Security:CaptchaAfterFailedSignIns`, default 3, and `Security:CaptchaFailureWindowMinutes`, default 15) and its in-memory store in `Accounts/Infrastructure/HumanVerification/` (IP addresses never stored in the database or logged)
- [ ] T017 [P] Write integration tests for the Turnstile verifier in `tests/BeerAndFidget.IntegrationTests/Security/TurnstileTests.cs` (FR-071, FR-073, FR-074) with Cloudflare's official test keys and the fake siteverify handler, no network: the always-pass secret accepts `XXXX.DUMMY.TOKEN.XXXX`; the always-fail secret gives `captcha_failed`; the token-already-spent secret gives `captcha_failed`; a wrong `hostname` or `action` is rejected; a timeout gives 503 `captcha_unavailable`; a missing token gives `captcha_required`
- [ ] T018 Implement the Turnstile verifier in `Accounts/Infrastructure/HumanVerification/TurnstileVerifier.cs`: typed `HttpClient` to `https://challenges.cloudflare.com/turnstile/v0/siteverify` with a 5-second timeout, secret from `Turnstile:SecretKey` (required outside development, validated at start-up, never in code; development uses the official test keys), client IP as `remoteip`, `hostname` checked against `App:PublicBaseUrl` and `action` against the form; implement GET `/sign-in-options` (public; returns the Turnstile site key) in `Accounts/Endpoints/SignInOptionsEndpoints.cs`; Czech messages for `captcha_required`, `captcha_failed` and `captcha_unavailable`

### Accounts module base

- [ ] T019 Define the public contract in `src/Modules/Accounts/BeerAndFidget.Accounts.Contracts/Module/` (`UserId`, `ICurrentUser`, `IUserDirectory`, `UserSummary`, `IUserDataEraser`, `IFriendshipQuery`) as in contracts/accounts-module.md, and the module entry points `AddAccountsModule` and `MapAccountsEndpoints` in `Accounts/AccountsModule.cs`
- [ ] T020 Create `AccountsDbContext` (schema `accounts`) with ASP.NET Core Identity in `Accounts/Infrastructure/Persistence/`: the account entity with data-model.md `Account.Id`, `Account.UserName`, `Account.Email`, `Account.NormalizedEmail`, `Account.EmailConfirmed`, `Account.PasswordHash`, `Account.SecurityStamp`, `Account.AgeConfirmedAt`, `Account.Nickname`, `Account.RealName`, `Account.ResendTimes`, `Account.CreatedAt`; `ExternalLogin.Provider`, `ExternalLogin.ProviderKey`, `ExternalLogin.UserId`; both partial unique indexes from data-model.md; Identity lockout and `RequireUniqueEmail` off; initial migration applied at start-up
- [ ] T021 Store Data Protection keys in PostgreSQL in `Accounts/Infrastructure/Persistence/` (research R3)
- [ ] T022 [P] Write unit tests for `SessionPolicy` (14 days from last activity, daylight saving changes) in `tests/BeerAndFidget.Accounts.UnitTests/SessionPolicyTests.cs`
- [ ] T023 Implement `SessionPolicy` in `Accounts/Domain/SessionPolicy.cs` and the server-side session store (`ITicketStore`) in `Accounts/Infrastructure/Sessions/` with data-model.md `Session.KeyHash`, `Session.UserId`, `Session.Ticket`, `Session.CreatedAt`, `Session.ExpiresAt`; configure the Identity cookie (`HttpOnly`, `Secure`, `SameSite=Lax`), renewal on every authenticated request, and no security-stamp validation of sessions (research R5)
- [ ] T024 Add authorization levels Public, Signed in and Full (nickname required, else 403 `nickname_required`) with Full as the fallback policy, in `Accounts/Infrastructure/Authorization/`
- [ ] T025 Implement the email outbox in `Accounts/Infrastructure/Email/` with data-model.md `OutboxEmail.Id`, `OutboxEmail.UserId`, `OutboxEmail.Kind`, `OutboxEmail.CreatedAt`, `OutboxEmail.SentAt`, `OutboxEmail.Attempts`: send during the request with a 5-second timeout; retry failures with an in-memory timer and at start-up, never by polling the database (research R11); links built from `App:PublicBaseUrl`; senders for Brevo's HTTP API (production) and SMTP to Mailpit (development); integration tests in `tests/BeerAndFidget.IntegrationTests/Email/OutboxTests.cs`
- [ ] T026 Add housekeeping that runs at start-up and once a day in `Accounts/Infrastructure/Housekeeping/Housekeeping.cs`, with one cleanup per rule added by the stories that need it
- [ ] T027 Add the cleanup of expired sessions (data-model.md `Session.ExpiresAt` in the past) to `Accounts/Infrastructure/Housekeeping/Housekeeping.cs`, with integration tests using the fake clock (a session one second past expiry is removed, an active one stays) in `tests/BeerAndFidget.IntegrationTests/Housekeeping/SessionCleanupTests.cs`
- [ ] T028 Add the cleanup of sent emails 7 days after data-model.md `OutboxEmail.SentAt` to `Accounts/Infrastructure/Housekeeping/Housekeeping.cs`, with integration tests using the fake clock (sent 7 days plus one second ago is removed; younger and unsent emails stay) in `tests/BeerAndFidget.IntegrationTests/Housekeeping/OutboxCleanupTests.cs`

### Web client base

- [ ] T029 Create the client shell in `src/BeerAndFidget.Client/` and the base of `src/BeerAndFidget.Ui/`: layout, routing, Czech resources `Resources/Texts.resx`, API client sending the antiforgery header, Problem Details display, authentication state from GET `/me`, and redirect to the nickname page when it is missing; bUnit smoke test in `tests/BeerAndFidget.Ui.Tests/LayoutTests.cs`
- [ ] T030 Create the human-verification widget component in `src/BeerAndFidget.Ui/Components/HumanCheck.razor` (Turnstile explicit rendering through JS interop, site key from GET `/sign-in-options`, widget language from the current UI culture, localized fallback text when the widget cannot load), with bUnit tests using Cloudflare's test site keys `1x00000000000000000000AA` and `2x00000000000000000000AB` in `tests/BeerAndFidget.Ui.Tests/HumanCheckTests.cs`
- [ ] T031 Make `src/BeerAndFidget.Client` a PWA (service worker caching the app, "update available" banner from resources) and set the size options from research R16: Brotli pre-compression, `IsTrimmable` on our libraries, `icudt_no_CJK.dat`
- [ ] T032 Serve fingerprinted static files with long-lived `immutable` caching and `index.html` and the service worker without caching, with integration tests in `tests/BeerAndFidget.IntegrationTests/StaticFilesTests.cs`; add `build/check-client-size.sh`, which fails if the compressed first download of the published client exceeds 3 MB, which the installed CI already runs when the script exists, so CI needs no change

**Checkpoint**: the empty app builds, runs and passes all tests in CI.

---

## Phase 3: User Story 1 - Register and sign in with email (Priority: P1) 🎯 MVP

**Pull request**: PR 3 · security exception: **yes** · auto-merge: no · behavior check after merge: scenarios 1–5, 13–16

**Goal**: register with email and password, verify through a link, sign in, choose a nickname;
progressive lockout protects password sign-in.

**Independent Test**: register a new email, open the link, sign in, choose a nickname and reach the
app (quickstart scenarios 1 to 5).

### Tests for User Story 1 (MANDATORY) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T033 [P] [US1] Unit tests for `Nickname` (FR-019 to FR-021, FR-061, NFC, case-sensitive equality, spec scenarios 6, 7, 12, 13) in `tests/BeerAndFidget.Accounts.UnitTests/NicknameTests.cs`
- [ ] T034 [P] [US1] Unit tests for `ResendPolicy` (FR-075: a resend 59 seconds after the last refused and 60 seconds allowed; a 6th within 24 hours refused until the oldest is 24 hours old; time to wait returned) in `tests/BeerAndFidget.Accounts.UnitTests/ResendPolicyTests.cs`
- [ ] T035 [P] [US1] Unit tests for `PasswordRules` (FR-002, FR-003, FR-067: 10 and 128 characters accepted, 9 and 129 refused) and `PasswordLockoutPolicy` (FR-014, FR-058: series of 5, levels 1/5/15/60 minutes, stays at 60) in `tests/BeerAndFidget.Accounts.UnitTests/PasswordTests.cs`
- [ ] T036 [P] [US1] Integration tests for registration and verification (FR-001 to FR-008, FR-010, FR-011, FR-054 to FR-057, FR-067, FR-068, FR-075: identical responses, 20-minute and single-use links, existing-account notice, a 129-character password refused with the maximum stated, a 6th unverified registration discards the oldest with an identical response, 7-day cleanup; FR-071, FR-073, FR-074: a missing, failing or unverifiable check refuses the registration or resend with no account and no email; FR-075: a second resend within a minute and a 6th within 24 hours get 429 with `Retry-After`, also after an app restart; and the response does not depend on the email) in `tests/BeerAndFidget.IntegrationTests/Accounts/RegistrationTests.cs`
- [ ] T037 [P] [US1] Integration tests for password sign-in and lockout (FR-005, FR-012 to FR-014, FR-058; attempts while locked not counted; unknown emails locked the same way; FR-069, FR-072: the 21st attempt in a minute from one IP gets 429 with `Retry-After`, after 3 failures from one IP the next attempt needs a passed check, another IP is unaffected, a passed check lets the attempt proceed; FR-066 still applies behind both) in `tests/BeerAndFidget.IntegrationTests/Accounts/SignInTests.cs`
- [ ] T038 [P] [US1] Integration tests for nicknames (FR-018 to FR-025; two simultaneous requests for one nickname, exactly one succeeds) in `tests/BeerAndFidget.IntegrationTests/Accounts/NicknameEndpointTests.cs`
- [ ] T039 [P] [US1] bUnit tests for the registration (shows `HumanCheck` and sends its token), check-email (spam note; "Resend link" needs `HumanCheck` and shows the time to wait after `resend_rate_limited`), sign-in and nickname pages in `tests/BeerAndFidget.Ui.Tests/Accounts/RegistrationPagesTests.cs`

### Implementation for User Story 1

- [ ] T040 [P] [US1] Implement `Nickname` (rules for data-model.md `Account.Nickname`; length counted in code points after NFC) `PasswordRules` (FR-002, FR-067) and `ResendPolicy` (FR-075, using data-model.md `Account.ResendTimes`) in `Accounts/Domain/`
- [ ] T041 [P] [US1] Implement `PasswordLockoutPolicy` in `Accounts/Domain/PasswordLockoutPolicy.cs` and its storage in `Accounts/Infrastructure/Persistence/` with data-model.md `PasswordAttemptCounter.EmailHash`, `PasswordAttemptCounter.FailuresInSeries`, `PasswordAttemptCounter.LockLevel`, `PasswordAttemptCounter.LockedUntil`, `PasswordAttemptCounter.LastAttemptAt` (row lock per attempt; keyed hash secret from configuration)
- [ ] T042 [US1] Implement registration in `Accounts/Application/Registration/` and endpoints POST `/registrations` and `/registrations/{id}/resend` in `Accounts/Endpoints/RegistrationEndpoints.cs` with FluentValidation validators; the human-verification check first on both endpoints (FR-071, actions `register` and `resend`); resend limited by `ResendPolicy` with 429 `resend_rate_limited` and `Retry-After` (FR-075), recording the time in `Account.ResendTimes`; verification token provider with a 20-minute lifespan; keep at most 5 unverified registrations per email, discarding the oldest (FR-068); never use `FindByEmailAsync` (research R4)
- [ ] T043 [US1] Implement POST `/email-verifications` in `Accounts/Endpoints/RegistrationEndpoints.cs`: verify, then delete other unverified registrations for the email (FR-055)
- [ ] T044 [US1] Implement POST `/sessions`, DELETE `/sessions/current` and GET `/me` in `Accounts/Endpoints/SessionEndpoints.cs` and `MeEndpoints.cs`, including `email_not_verified` and 423 with `Retry-After`; checks in the order of research R18: per-IP limit, human-verification check when required (FR-072, action `sign-in`), lock, global cap, password; each failure recorded for the IP
- [ ] T045 [US1] Implement PUT `/me/nickname` in `Accounts/Endpoints/MeEndpoints.cs`, mapping the unique-index violation to 409 `nickname_taken`
- [ ] T046 [US1] Add cleanups for unverified registrations older than 7 days (data-model.md `Account.CreatedAt`) and attempt counters without an account (`PasswordAttemptCounter.LastAttemptAt`) to `Accounts/Infrastructure/Housekeeping/Housekeeping.cs`
- [ ] T047 [US1] Add Czech verification and "account already exists" email texts to `Accounts/Resources/`, and Czech error messages for every error code of this story
- [ ] T048 [US1] Implement the pages Register (18+ checkbox, `HumanCheck`), CheckEmail ("Didn't get the email? Check your spam folder" note; "Resend link" with `HumanCheck` and the time to wait), VerifyEmail (sends the POST), SignIn (shows `HumanCheck` after `captcha_required`) and ChooseNickname in `src/BeerAndFidget.Ui/Pages/Accounts/`, with texts in `src/BeerAndFidget.Ui/Resources/`

**Checkpoint**: User Story 1 works end to end and is the MVP.

---

## Phase 4: User Story 2 - Continue with Google (Priority: P2)

**Pull request**: PR 4 · security exception: **yes** · auto-merge: no · behavior check after merge: scenario 11

**Goal**: sign in with Google; the same verified email always leads to the same account.

**Independent Test**: with the fake provider, a new Google user confirms their age and chooses a
nickname; an existing password account is reached through Google (quickstart scenario 11).

### Tests for User Story 2 (MANDATORY) ⚠️

- [ ] T049 [P] [US2] Integration tests with the fake external handler (FR-015, FR-016, FR-026 to FR-031, FR-055, FR-056, FR-060; a successful Google sign-in resets the lock, FR-058) in `tests/BeerAndFidget.IntegrationTests/Accounts/ExternalSignInTests.cs`
- [ ] T050 [P] [US2] bUnit tests for the Google button (shown only when enabled) and the FinishSignUp page in `tests/BeerAndFidget.Ui.Tests/Accounts/ExternalSignInPagesTests.cs`

### Implementation for User Story 2

- [ ] T051 [US2] Register Google authentication only when configured, keeping the pending identity in Identity's external cookie, in `Accounts/Infrastructure/ExternalSignIn/GoogleConfiguration.cs`
- [ ] T052 [US2] Implement linking in `Accounts/Application/ExternalSignIn/ExternalSignInService.cs`: by data-model.md `ExternalLogin.Provider` and `ExternalLogin.ProviderKey` first, then by verified email; create the account only after age confirmation, with `Account.EmailConfirmed` set
- [ ] T053 [US2] Add the Google flag to GET `/sign-in-options`, and implement GET `/external/google/start`, GET `/external/callback`, GET `/external/pending` and POST `/external/complete` in `Accounts/Endpoints/ExternalSignInEndpoints.cs`
- [ ] T054 [US2] Implement the Google button on SignIn and the FinishSignUp page (18+ checkbox) in `src/BeerAndFidget.Ui/Pages/Accounts/`, with texts in resources

**Checkpoint**: User Stories 1 and 2 both work independently.

---

## Phase 5: User Story 3 - Recover or change a password (Priority: P2)

**Pull request**: PR 5 · security exception: **yes** · auto-merge: no · behavior check after merge: scenario 6

**Goal**: reset a forgotten password by email link and change a password while signed in.

**Independent Test**: request a reset, open the link, set a new password; the new one works, the old
one does not, and a lock is gone (quickstart scenario 6).

### Tests for User Story 3 (MANDATORY) ⚠️

- [ ] T055 [P] [US3] Unit tests for the fixed minimum response time helper in `tests/BeerAndFidget.Accounts.UnitTests/MinimumDurationTests.cs`
- [ ] T056 [P] [US3] Integration tests for reset and change (FR-007, FR-041 to FR-045, FR-059, FR-067, FR-071, FR-073; a reset request without a passed check is refused and sends no email; 10-minute links, earlier links invalid, all sessions ended, no account for unverified registrations) in `tests/BeerAndFidget.IntegrationTests/Accounts/PasswordTests.cs`
- [ ] T057 [P] [US3] bUnit tests for the ForgotPassword, ResetPassword and ChangePassword pages in `tests/BeerAndFidget.Ui.Tests/Accounts/PasswordPagesTests.cs`

### Implementation for User Story 3

- [ ] T058 [US3] Implement the minimum response time helper in `Accounts/Application/MinimumDuration.cs` and the reset token provider with a 10-minute lifespan that rotates data-model.md `Account.SecurityStamp` on each request (research R5)
- [ ] T059 [US3] Implement POST `/password-resets` and POST `/password-resets/complete` in `Accounts/Endpoints/PasswordEndpoints.cs`: the request first requires a passed human-verification check (FR-071, action `reset`); on completion, one transaction sets `Account.PasswordHash`, removes the lock and ends all sessions
- [ ] T060 [US3] Implement POST `/me/password` in `Accounts/Endpoints/PasswordEndpoints.cs`, ending all other sessions
- [ ] T061 [US3] Add the Czech reset email text, and implement the ForgotPassword (with `HumanCheck`), ResetPassword and ChangePassword pages in `src/BeerAndFidget.Ui/Pages/Accounts/`

**Checkpoint**: User Stories 1 to 3 work independently.

---

## Phase 6: User Story 4 - Stay signed in and control sessions (Priority: P2)

**Pull request**: PR 6 · security exception: **yes** · auto-merge: no · behavior check after merge: scenario 7

**Goal**: stay signed in for 14 days of inactivity per device; sign out of all devices.

**Independent Test**: two signed-in clients; inactivity is simulated with the fake clock; "Sign out of
all devices" signs out both (quickstart scenario 7).

### Tests for User Story 4 (MANDATORY) ⚠️

- [ ] T062 [P] [US4] Integration tests (FR-036 to FR-040: 13 days kept and renewed, 14 days plus one second ended, one-device sign-out, all-device sign-out, ended session rejected) in `tests/BeerAndFidget.IntegrationTests/Accounts/SessionTests.cs`
- [ ] T063 [P] [US4] bUnit tests for sign-out and "Sign out of all devices" in `tests/BeerAndFidget.Ui.Tests/Accounts/SessionControlsTests.cs`

### Implementation for User Story 4

- [ ] T064 [US4] Implement DELETE `/sessions` in `Accounts/Endpoints/SessionEndpoints.cs`
- [ ] T065 [US4] Add sign-out and "Sign out of all devices" to the profile page in `src/BeerAndFidget.Ui/Pages/Accounts/Profile.razor`, with texts in resources

**Checkpoint**: User Stories 1 to 4 work independently.

---

## Phase 7: User Story 5 - Delete an account (Priority: P2)

**Pull request**: PR 7 · security exception: **yes** · auto-merge: no · behavior check after merge: scenarios 9, 10

**Goal**: delete an account after typing the nickname; shared records show "Deleted user".

**Independent Test**: delete an account; sign-in fails, the nickname and email are free, and a fake
module's shared record shows "Deleted user" (quickstart scenarios 9 and 10).

### Tests for User Story 5 (MANDATORY) ⚠️

- [ ] T066 [P] [US5] Integration tests (FR-009, FR-046 to FR-052: exact nickname, no-nickname confirmation, fake `IUserDataEraser` that keeps a shared record, rollback when an eraser fails, nickname and email reuse, unknown ID reported as deleted, the `PasswordAttemptCounter` for the account's email removed, `UserSummary` never contains the email, user B cannot delete user A's account) in `tests/BeerAndFidget.IntegrationTests/Accounts/AccountDeletionTests.cs`
- [ ] T067 [P] [US5] bUnit tests for the DeleteAccount page and the `DeletedUser` component in `tests/BeerAndFidget.Ui.Tests/Accounts/DeletionTests.cs`

### Implementation for User Story 5

- [ ] T068 [US5] Implement `IUserDirectory` in `Accounts/Application/Users/UserDirectory.cs` (unknown ID means deleted, no email or real name)
- [ ] T069 [US5] Implement deletion in `Accounts/Application/Deletion/AccountDeletionService.cs`: one transaction runs every `IUserDataEraser`, then deletes all rows of the user from every Accounts table in data-model.md, including the data-model.md `PasswordAttemptCounter.EmailHash` row for the account's normalized email
- [ ] T070 [US5] Implement POST `/me/deletion` in `Accounts/Endpoints/MeEndpoints.cs`, removing the session cookie
- [ ] T071 [US5] Implement the DeleteAccount page and the shared `DeletedUser` component (localized label, distinct style, no link) in `src/BeerAndFidget.Ui/`

**Checkpoint**: User Stories 1 to 5 work independently.

---

## Phase 8: User Story 6 - Manage a profile (Priority: P3)

**Pull request**: PR 8 · security exception: **yes** · auto-merge: no · behavior check after merge: scenarios 8, 12

**Goal**: optional real name and photo, with the visibility rules.

**Independent Test**: add a name and photo, view the profile as another user (photo visible, real name
hidden), then remove both (quickstart scenarios 8 and 12).

### Tests for User Story 6 (MANDATORY) ⚠️

- [ ] T072 [P] [US6] Unit tests for `ProfileVisibility` (FR-063 to FR-065) in `tests/BeerAndFidget.Accounts.UnitTests/ProfileVisibilityTests.cs`
- [ ] T073 [P] [US6] Integration tests (FR-009, FR-032 to FR-035, FR-063, FR-064: 5 MB limit, non-image and damaged files, metadata removed, at most 512 x 512, real name hidden from non-friends and shown with a fake `IFriendshipQuery`; no response about another user contains the email; user B cannot change user A's real name or photo or read A's private data) in `tests/BeerAndFidget.IntegrationTests/Accounts/ProfileTests.cs`
- [ ] T074 [P] [US6] bUnit tests for the profile page in `tests/BeerAndFidget.Ui.Tests/Accounts/ProfilePageTests.cs`

### Implementation for User Story 6

- [ ] T075 [P] [US6] Implement `ProfileVisibility` in `Accounts/Domain/ProfileVisibility.cs` and the default `IFriendshipQuery` (no friends) in `Accounts/Application/Users/`
- [ ] T076 [P] [US6] Implement the photo processor with SkiaSharp in `Accounts/Infrastructure/Photos/PhotoProcessor.cs` (research R9), storing data-model.md `ProfilePhoto.UserId`, `ProfilePhoto.Content`, `ProfilePhoto.UpdatedAt`
- [ ] T077 [US6] Implement PUT `/me/real-name` (data-model.md `Account.RealName`), PUT and DELETE `/me/photo`, GET `/users/{id}` and GET `/users/{id}/photo` (versioned URL from `ProfilePhoto.UpdatedAt`, long-lived caching) in `Accounts/Endpoints/ProfileEndpoints.cs`
- [ ] T078 [US6] Implement the profile page (real name, photo upload and removal) in `src/BeerAndFidget.Ui/Pages/Accounts/Profile.razor`, with texts in resources

**Checkpoint**: all user stories work independently.

---

## Phase N: Polish & Cross-Cutting Concerns

**Pull request**: PR 9 · security exception: no, unless security-review fixes touch authentication, authorization, passwords, sessions or abuse protection (then yes) · auto-merge: yes, when the exception does not apply · behavior check after merge: all scenarios

- [ ] T079 [P] Add a test that logs never contain emails, passwords, link tokens, Turnstile tokens or client IP addresses, in `tests/BeerAndFidget.IntegrationTests/LoggingTests.cs`
- [ ] T080 [P] Review the feature against the OWASP Top 10 (P9) and record findings in `specs/001-user-accounts/security-review.md`
- [ ] T081 [P] Write `docs/deployment.md` following `docs/architecture/deployment.md`: App Service F1 on Linux in West Europe with code deployment, HTTPS Only, the `ForwardedHeaders` trusted networks (verify the real peer address once after the first deployment and narrow them if it is stable; research R18), a Cloudflare Turnstile widget (Free) limited to the app's hostname with its keys as app settings, secrets and `App:PublicBaseUrl` (the generated hostname) as app settings, Neon in Frankfurt, Brevo, the Google OAuth redirect address on `azurewebsites.net`, the cron-job.org keep-alive on `/health` every 5 minutes, quota monitoring, measuring the CPU cost of one password hash on F1 after the first deployment and adjusting `Security:PasswordChecksPerMinute` with the research R13 calculation, and the yearly Azure for Students renewal; draft `specs/001-user-accounts/ci/deploy.yml` (zip deployment) for a human to install
- [ ] T082 Run every scenario in `specs/001-user-accounts/quickstart.md` and record the results in the PR

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies
- **Foundational (Phase 2)**: depends on Setup; blocks all user stories
- **User Story 1 (Phase 3)**: depends on Foundational
- **User Stories 2 to 6 (Phases 4 to 8)**: depend on User Story 1, which provides sign-in and nicknames.
  After that they are independent of each other
- **Polish**: after the stories it covers

### User Story Dependencies

- **US1 (P1)**: Foundational only
- **US2, US3, US4, US5 (P2)**: US1
- **US6 (P3)**: US1. Its profile page shares `Profile.razor` with US4, so do not run T065 and T078 in parallel

### Within Each User Story

- Tests MUST be written and FAIL before implementation
- Domain rules before application services, services before endpoints, endpoints before pages
- Story complete before moving to the next priority

### Parallel Opportunities

- T003 and T004; T007, T008, T009 and T022
- All test tasks marked [P] within a story
- T040 and T041; T075 and T076
- After US1, the stories US2 to US6 can proceed in parallel

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together:
Task: "Unit tests for Nickname in tests/BeerAndFidget.Accounts.UnitTests/NicknameTests.cs"
Task: "Unit tests for PasswordRules and PasswordLockoutPolicy in tests/BeerAndFidget.Accounts.UnitTests/PasswordTests.cs"
Task: "Integration tests for registration in tests/BeerAndFidget.IntegrationTests/Accounts/RegistrationTests.cs"
Task: "Integration tests for sign-in and lockout in tests/BeerAndFidget.IntegrationTests/Accounts/SignInTests.cs"

# Then the two independent domain tasks:
Task: "Implement Nickname and PasswordRules in Accounts/Domain/"
Task: "Implement PasswordLockoutPolicy and its storage"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (PR 1)
2. A human installs CI and the blocking review (see Delivery); complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: run quickstart scenarios 1 to 5
5. Deploy or demo if ready

### Incremental Delivery

1. Setup + Foundational → foundation ready
2. US1 → MVP
3. US3 and US4 → recovery and session control
4. US2 → Google sign-in, once a Google OAuth client exists
5. US5 → account deletion
6. US6 → profile

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- One PR per phase or user story, one commit per task referencing its ID (P12)
- Stop at any checkpoint to validate story independently
- Implementation needs the .NET SDK in the sandbox: request Microsoft's download domains when starting T001
