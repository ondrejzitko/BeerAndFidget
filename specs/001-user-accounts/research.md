# Research: User Accounts and Sign-In

Checked on 2026-12-11. Hosting figures come from web search results; the providers' own pages could
not be opened from the sandbox. **Confirm every limit on the provider's site before signing up.**

## R1: Runtime

- **Decision**: .NET 10, the latest LTS, supported until November 2028 ([policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)).
- **Rationale**: required by constitution P1. .NET 11 is newer but STS.
- **Alternatives**: .NET 11, rejected by P1.

## R2: One web origin

- **Decision**: the API serves the Blazor WebAssembly files. Client and API share one origin.
- **Rationale**: one deployable unit (P2), first-party cookies, no CORS, one free host.
- **Alternatives**: client on Cloudflare Pages or Azure Static Web Apps (also free). The first load
  would not wait for a sleeping API, but cookies would become cross-site unless both shared a paid domain.

## R3: Sessions

- **Decision**: ASP.NET Core Identity cookie authentication with a server-side session store in
  PostgreSQL (`ITicketStore`, a standard extension point). The expiry is renewed on every authenticated
  request. Data Protection keys are stored in PostgreSQL.
- **Rationale**: the default sliding cookie renews only after half its lifetime, so a user could be
  signed out after 7 to 14 days of inactivity, breaking FR-036. Server-side sessions also end at once
  (FR-039 to FR-041), and stored keys survive restarts of a free host.
- **Alternatives**: plain cookies with security-stamp checks (wrong timing); bearer tokens in browser
  storage (exposed to XSS).

## R4: Unverified registrations

- **Decision**: each registration attempt is its own ASP.NET Core Identity user with
  `EmailConfirmed = false`. A partial unique index allows one *verified* user per email. The Identity
  user name is the internal ID. At most 5 unverified attempts per email are kept.
- **Rationale**: FR-055 needs several attempts with different passwords, while P9 forbids custom
  password storage. Identity hashes every password.
- **Consequence**: `FindByEmailAsync` fails when an email has several rows, so it MUST NOT be used.
- **Alternatives**: a separate pending-registration table with its own hash, rejected by P9.

## R5: Email links

- **Decision**: Identity's data-protection tokens, with two token providers: verification links last
  20 minutes and reset links 10 minutes. Verification links become invalid once the email is verified.
  Requesting a reset changes the security stamp, which invalidates earlier links. Links open a client
  page that sends a POST.
- **Rationale**: no custom tokens (P9); a POST keeps mail scanners from using up the link. Verification
  links are longer because emails may first land in spam.
- **Consequence**: sessions MUST NOT be validated against the security stamp. Otherwise anyone could
  sign a user out by requesting a reset for their email. R3 ends sessions instead.

## R6: Lockout

- **Decision**: own domain policy and table, keyed by a keyed hash of the email. Identity's lockout is off.
- **Rationale**: Identity supports only one fixed duration and would also block Google sign-in
  (FR-060). The table also covers emails with no account, so it reveals nothing.
- **Accepted risk**: FR-014 lets anyone lock another person's password sign-in by guessing. The victim
  can still use Google or a password reset.
- **Also**: per-IP rate limits on public endpoints and per-email limits on sending.

## R7: Google sign-in

- **Decision**: `Microsoft.AspNetCore.Authentication.Google`, enabled only when configured. Only an
  email Google marks as verified is used for linking.
- **Sign in with Apple**: removed from the first version and moved to the roadmap. It needs the
  [Apple Developer Program](https://developer.apple.com/programs/enroll/) at 99 USD a year.
- **Rationale**: the external-login design is provider-neutral, so Apple can be added later without
  changing the data model.

## R8: Nicknames

- **Decision**: trim, normalize to Unicode NFC, then check the whitelist. Unique index with the
  byte-wise `C` collation.
- **Rationale**: exact-case uniqueness, while "é" stored in two ways counts as one nickname.
- **Detail**: accented letters with no single-character Unicode form are rejected.

## R9: Photos

- **Decision**: decode, resize to at most 512 x 512, re-encode as JPEG and store in PostgreSQL. SkiaSharp (MIT).
- **Rationale**: removes metadata (FR-035), keeps photos around 100 KB, needs no file storage.
- **Alternatives**: object storage (another service); ImageSharp (more complex license).

## R10: Localization

- **Decision**: `.resx` resources with Czech as the neutral language. The build derives the list of
  languages from the resource files present. The API returns localized messages plus stable error codes.
- **Rationale**: a new language needs only new files (P13).
- **Test**: scans Razor markup and API messages for literal text, and checks that all languages have
  the same keys.

## R11: Sending email

- **Decision**: an outbox table stores the kind of email and the user ID, never the link. The email is
  sent while the request is being handled, and the response follows. Unsent emails are retried when the
  instance starts and before the next email-sending request.
- **Rationale**: Cloud Run's free, request-based billing pauses the processor after a response
  ([docs](https://docs.cloud.google.com/run/docs/troubleshooting)), so background sending would stall.
- **Timing (FR-007)**: registration always sends one email, to a new or an existing account. Password
  reset sends nothing for unknown emails, so its response waits for a fixed minimum time.
- **Housekeeping**: expired registrations, old counters and sent emails are removed at instance start.
  Queries also ignore expired rows, so a late cleanup never changes behavior.

## R12: Account deletion across modules

- **Decision**: modules implement `IUserDataEraser`; Accounts runs them all in one database transaction.
- **Rationale**: all data is deleted or none is. Accounts needs no knowledge of other modules.
- **Alternatives**: background events, which would leave data behind for a while.

## R13: Hosting

| Need | Choice | Main limits | Alternatives |
|------|--------|-------------|--------------|
| API and client | **Google Cloud Run**, request-based billing, region `europe-west1` | Monthly free allowance per billing account: 2 million requests, 180,000 vCPU-seconds, 360,000 GiB-seconds ([pricing](https://cloud.google.com/run/pricing)). Scales to zero. Needs a billing account with a payment card | Render (free, no card, about 1 minute to wake). Azure App Service F1 (free, 60 CPU minutes a day) |
| Container images | **Artifact Registry** | 0.5 GB free storage; keep only the last 3 images | GitHub Container Registry (pulls from outside Google may cost egress) |
| PostgreSQL | **Neon** Free, AWS `eu-central-1` (Frankfurt) | 0.5 or 1 GB (sources differ), 100 compute hours a month, sleeps after 5 minutes ([limits](https://neon.com/faqs/free-plan-limits-and-quotas)) | Supabase Free (pauses inactive projects) |
| Email | **Brevo** Free, HTTP API, no own domain | 300 emails a day, after account approval; the sender address is replaced, so emails may land in spam ([help](https://help.brevo.com/hc/en-us/articles/14925263522578-Comply-with-Gmail-Yahoo-and-Microsoft-s-requirements-for-email-senders)) | Resend (free, but needs an own domain) |

**Cloud Run findings**

- **Egress**: the free 1 GB of outbound traffic covers North America only. Traffic to Europe is
  reported at about 0.12 USD per GB. The web client is a few MB per first visit, so tens of users
  would cost cents a month.
- **Free-tier regions**: sources disagree on whether the free allowance applies outside some US
  regions. `europe-west1` is a Tier 1 (cheapest) region; Frankfurt (`europe-west3`) is Tier 2.
- **Processor**: request-based billing gives no processor time between requests, hence R11.
- **Settings**: at most 1 instance, 512 MiB, startup CPU boost. Secrets in Secret Manager (6 free versions).
- **Protection**: a budget alert at 1 EUR. It notifies but does not stop spending.
- **Cold start**: a few seconds for .NET plus about a second to wake Neon.

These figures come from web search results; Google's and Neon's pages could not be opened from the
sandbox. **Confirm them in the Google Cloud console before deploying.**

## R14: CI and deployment

- **Decision**: GitHub Actions, free for public repositories. Claude review uses a
  `CLAUDE_CODE_OAUTH_TOKEN` from an existing Claude subscription.
- **Deployment**: out of scope for this feature. A later task adds a deploy workflow that a human
  installs (P9).
- **Alternative**: an Anthropic API key, billed per use (P11 approval needed).

## R15: Libraries

| Purpose | Choice | Alternative |
|---------|--------|-------------|
| Validation | FluentValidation (P4) | - |
| Tests | xUnit v3, bUnit, Testcontainers, FakeTimeProvider | NUnit |
| Architecture tests | ArchUnitNET | NetArchTest (less maintained) |
| OpenAPI | Built-in `Microsoft.AspNetCore.OpenApi` | Swashbuckle |
| Logging, telemetry | Built-in structured logging, OpenTelemetry (export off by default) | Serilog |

Package versions are pinned during implementation; NuGet is not reachable from the sandbox yet.
