# Research: User Accounts and Sign-In

Checked on 2026-12-11. Azure figures come from Microsoft's official documentation source
([MicrosoftDocs/azure-docs](https://github.com/MicrosoftDocs/azure-docs)), because learn.microsoft.com is
blocked in the sandbox. Neon and Brevo figures come from web search results. **Confirm the limits on
the provider's site before signing up.**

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
  user name is the internal ID. At most 5 unverified attempts per email are kept; a 6th discards the
  oldest, and the response stays identical (FR-068, FR-007).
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
  sent while the request is handled, with a 5-second timeout, and then the response is returned. After
  a failure, an in-memory timer retries with increasing delays. Unsent emails are also picked up when
  the app starts.
- **Rationale**: this works the same on every host, including hosts that pause between requests, so it
  meets the hosting-independence rule (R17). Retries never poll the database, so Neon can sleep (R13).
- **Timing (FR-007)**: registration always sends one email, to a new or an existing account. Password
  reset sends nothing for unknown emails, so its response waits for a fixed minimum time.
- **Housekeeping**: expired registrations, old counters and sent emails are removed at start-up and
  once a day. Queries also ignore expired rows, so a late cleanup never changes behavior.
- **Reviewed after Cloud Run was dropped**: kept, because none of it depends on the host.

## R12: Account deletion across modules

- **Decision**: modules implement `IUserDataEraser`; Accounts runs them all in one database transaction.
- **Rationale**: all data is deleted or none is. Accounts needs no knowledge of other modules.
- **Alternatives**: background events, which would leave data behind for a while.

## R13: Hosting

| Need | Choice | Main limits | Alternatives |
|------|--------|-------------|--------------|
| API and client | **Azure App Service F1** (Free), Linux, code deployment, West Europe, on the existing Azure for Students subscription | See below | Render (free, about 1 minute to wake). Google Cloud Run (needs a payment card; egress to Europe is charged) |
| PostgreSQL | **Neon** Free, AWS `eu-central-1` (Frankfurt) | 0.5 or 1 GB (sources differ), 100 compute hours a month, sleeps after 5 minutes ([limits](https://neon.com/faqs/free-plan-limits-and-quotas)) | Supabase Free (pauses inactive projects) |
| Email | **Brevo** Free, HTTP API, no own domain | 300 emails a day, after account approval; the sender address is replaced, so emails may land in spam ([help](https://help.brevo.com/hc/en-us/articles/14925263522578-Comply-with-Gmail-Yahoo-and-Microsoft-s-requirements-for-email-senders)) | Resend (free, but needs an own domain) |
| Keep-alive | **cron-job.org** (free), GET `/health` every 5 minutes | External service; needs an account | UptimeRobot (free, 5-minute checks). GitHub Actions schedule (delays common; paused after 60 days without repository activity) |

**F1 limits** ([limits table](https://github.com/MicrosoftDocs/azure-docs/blob/main/includes/azure-websites-limits.md), [quotas](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/app-service/web-sites-monitor.md), [Always On](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/app-service/configure-common.md))

| Limit | Value | Effect on the design |
|-------|-------|----------------------|
| CPU per day | 60 minutes, reset at midnight UTC | Tight per-IP limits on password endpoints. Password hashing is the main CPU cost |
| CPU per 5 minutes | 3 minutes | Same |
| Outbound data per day | 165 MB, reset at midnight UTC | Small, cached client (R16). Cached photos |
| Memory | 1,024 MB per plan | Workstation garbage collector |
| Storage | 1 GB | Nothing stored on disk; all data is in PostgreSQL |
| Instances | 1, shared | In-memory rate limiting and retries are fine |
| Custom domain | None; `*.azurewebsites.net` with Microsoft's certificate | HTTPS Only on. UI and API share one origin |
| Always On | Not available; the app unloads after 20 idle minutes | Keep-alive ping every 5 minutes |
| Quota exceeded | App stopped with HTTP 403 until the quota resets | Accepted risk, see below |

**Azure for Students** ([about](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/education-hub/about-azure-for-students.md), [FAQ](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/education-hub/faq.md))

- 100 USD credit for 12 months, no payment card. F1 is free, so the credit is not used.
- **It does not renew automatically.** Renew each year while still a student, or the subscription is
  cancelled and deployed resources are decommissioned, with 90 days to upgrade to pay-as-you-go.
- Region restrictions are not documented; confirm in the portal that West Europe accepts F1.

**Global cap on password checks (FR-066)**

Password hashing is the most expensive operation: Identity uses PBKDF2 with HMAC-SHA512 and 100,000
iterations. On a shared, 32-bit F1 core one hash is estimated at **0.1 CPU seconds**; this is an
estimate to be measured after the first deployment (task T081), and the cap is a setting, so it can be
adjusted without code changes.

| Quota | Budget | Share given to hashing | Hashes allowed | Per minute |
|-------|--------|------------------------|----------------|------------|
| CPU per day | 3,600 s | 40% = 1,440 s | 14,400 a day | 14,400 / 1,440 min = **10** |
| CPU per 5 minutes | 180 s | 40% = 72 s | 720 per 5 min | 144 |

The daily quota is the binding one, so the cap is **10 password checks per minute**, the same for all
users together. Even an attacker using it fully all day consumes 10 x 1,440 x 0.1 s = 1,440 s = 24 CPU
minutes, leaving 36 minutes a day for everything else; per 5 minutes it uses 5 s of the 180 s allowed.
For about 100 users with 14-day sessions, 10 checks a minute is far above normal use.

**Accepted risks**

- **Quota denial of service**: someone sending many sign-in attempts could use up the daily CPU and
  stop the app until midnight UTC. Mitigations: per-IP limits, the global cap above, and the lockout,
  which skips password checks.
- **Cap denial of service**: the same attacker can keep the cap full, so real users get "try again
  later" for password operations. Accepted (FR-066): it is temporary and keeps the app running,
  while existing sessions and Google sign-in are not affected.
- **Confirmed in the portal (Ondřej Zítko, 2026-12-11)**: .NET 10 on Linux with code deployment, and F1 in
  West Europe, are available on the subscription. The app is deployed framework-dependent.
- **Hostname**: the default address gets a random suffix (for example
  `beerandfidget-<random>.westeurope-01.azurewebsites.net`). It MUST NOT appear in code; email links
  use the public base address from configuration (R17).

## R14: CI and deployment

- **Decision**: GitHub Actions, free for public repositories. Claude review uses a
  `CLAUDE_CODE_OAUTH_TOKEN` from an existing Claude subscription.
- **Deployment**: code deployment (zip) to App Service from a GitHub Actions workflow that a human
  installs (P9). Containers on F1 are reported to fail warm-up after idle, so they are not used there.
- **Alternative**: an Anthropic API key for the review, billed per use (P11 approval needed).

## R15: Libraries

| Purpose | Choice | Alternative |
|---------|--------|-------------|
| Validation | FluentValidation (P4) | - |
| Tests | xUnit v3, bUnit, Testcontainers, FakeTimeProvider | NUnit |
| Architecture tests | ArchUnitNET | NetArchTest (less maintained) |
| OpenAPI | Built-in `Microsoft.AspNetCore.OpenApi` | Swashbuckle |
| Logging, telemetry | Built-in structured logging, OpenTelemetry (export off by default) | Serilog |

Package versions are pinned during implementation; NuGet is not reachable from the sandbox yet.

## R16: Client download size and PWA

- **Decision**: publish with Brotli pre-compression (on by default), the default `partial` trimming
  plus `IsTrimmable` on our own libraries, and `icudt_no_CJK.dat` globalization data. Serve fingerprinted
  files with long-lived `immutable` caching. Make the client a PWA whose service worker caches the app,
  with an "update available" banner when a new version is deployed. A size budget test fails if the
  compressed first download exceeds 3 MB.
- **Rationale**: the 165 MB/day limit allows roughly 50 first downloads a day; returning visitors load
  from the cache. `no_CJK` covers Czech and every other language that could be added without code
  changes (P13); a custom ICU file would be smaller but would need regenerating for each new language.
- **Not now**: an offline queue for logging drinks is a later feature. The PWA keeps it possible (P8).
- **Sources**: [globalization](https://github.com/dotnet/AspNetCore.Docs/blob/main/aspnetcore/blazor/globalization-localization.md),
  [compression](https://github.com/dotnet/AspNetCore.Docs/blob/main/aspnetcore/blazor/host-and-deploy/webassembly/index.md),
  [trimming](https://github.com/dotnet/AspNetCore.Docs/blob/main/aspnetcore/blazor/host-and-deploy/configure-trimmer.md),
  [PWA](https://github.com/dotnet/AspNetCore.Docs/blob/main/aspnetcore/blazor/progressive-web-app/index.md).

## R17: Hosting independence

- **Decision**: the application is a standard ASP.NET Core app with no hosting-platform SDKs or
  platform-specific code. Platform differences live only in deployment configuration: the deploy
  workflow, environment variables and portal settings. The same build runs locally, in the Dockerfile's
  container and on App Service.
- **Examples**: trusted proxies for forwarded headers through the `ForwardedHeaders` settings (R18);
  settings, including the public base address `App:PublicBaseUrl`, through environment variables; no
  hostname in code; no reliance on a local disk. Cloudflare Turnstile is called over plain HTTPS, with
  no vendor SDK.
- **Enforcement**: an architecture test fails if a `src/` project references a cloud-platform SDK
  package (names starting with `Azure.`, `Microsoft.Azure.`, `Google.Cloud.` or `AWSSDK.`).

## R18: Abuse protection in layers

| Layer | Protects | Rule |
|-------|----------|------|
| 1. Per-IP sign-in limit | Accounts and CPU, against one source | 20 password sign-in attempts per minute per IP (FR-069). High enough for friends sharing one pub Wi-Fi address |
| 2. Cloudflare Turnstile | Brevo's 300 emails a day; accounts | Always on registration, "Resend link" and reset requests (FR-071); on sign-in while an IP has 3 or more failures in 15 minutes (FR-072) |
| 2b. Resend limit | Brevo's quota | 1 resend a minute and 5 in 24 hours per registration (FR-075), stored on the registration so restarts do not reset it |
| 3. Lockout per email | One account | Progressive lockout (FR-014) |
| 4. Global password-check cap | Daily CPU quota, against distributed attacks | 10 password checks per minute for everyone (FR-066, R13) |

Order of checks on POST `/sessions`: per-IP limit, Turnstile if required, lock, global cap, password.
Cheap checks come first, so refused requests cost no hashing and no database access where possible.

**Client IP behind App Service (FR-070)**

- App Service terminates TLS at its front end and adds `X-Forwarded-For` and `X-Forwarded-Proto`
  ([Microsoft](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/app-service/configure-language-dotnetcore.md)).
- `ASPNETCORE_FORWARDEDHEADERS_ENABLED` is **not** used: it accepts forwarded headers from any peer
  ([ASP.NET Core docs](https://github.com/dotnet/AspNetCore.Docs/blob/main/aspnetcore/host-and-deploy/proxy-load-balancer.md)).
- **Decision**: the forwarded headers middleware reads `ForwardedHeaders:KnownProxies` and
  `ForwardedHeaders:KnownNetworks` from configuration, with `ForwardLimit = 1`, so only the rightmost
  `X-Forwarded-For` entry (the one the platform adds) is used. Entries a client adds further left are
  ignored, and requests from untrusted peers keep their own address. Locally and in the container
  the lists are empty, so forwarded headers are ignored.
- **Production values**: App Service has no fixed proxy address. Microsoft's App Service guide
  uses the private ranges `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`; this is safe because
  the app is reachable only through the front end. After the first deployment, the real peer
  address is checked once and the setting narrowed if it is stable (task T081).

**Cloudflare Turnstile**

- **Plan**: Free: unlimited challenges, up to 20 widgets, 10 hostnames per widget
  ([plans](https://github.com/cloudflare/cloudflare-docs/blob/production/src/content/docs/turnstile/plans.mdx)). Czech is supported (`cs`).
- **Server-side check**: POST to `https://challenges.cloudflare.com/turnstile/v0/siteverify` with the
  secret key and the client IP; tokens are single-use and expire after 5 minutes. The app also
  checks that the returned `hostname` matches `App:PublicBaseUrl` and `action` matches the form.
- **Keys**: the site key is public and served by GET `/sign-in-options` (part of the Turnstile task, so it
  exists before Google sign-in); the secret key is the
  `Turnstile:SecretKey` setting, required in production and validated at start-up. Neither is in
  code. Development uses Cloudflare's test keys.
- **Unavailable service**: fail closed (FR-074), confirmed by Ondřej Zítko on 2026-12-11. Failing open
  would let bots through exactly when verification is down. Timeout 5 seconds.
- **Browser**: Content Security Policy allows `https://challenges.cloudflare.com` in `script-src` and
  `frame-src` ([CSP](https://github.com/cloudflare/cloudflare-docs/blob/production/src/content/docs/turnstile/reference/content-security-policy.mdx)). The widget language follows the UI
  culture, so a new language needs no code change (P13). The script loads from Cloudflare, so it
  does not count against F1's outbound data.
- **Tests**: Cloudflare's official test keys ([testing](https://github.com/cloudflare/cloudflare-docs/blob/production/src/content/docs/turnstile/troubleshooting/testing.mdx)): site keys
  `1x00000000000000000000AA` (always passes) and `2x00000000000000000000AB` (always fails); secret keys
  `1x0000000000000000000000000000000AA` (passes), `2x0000000000000000000000000000000AA` (fails) and
  `3x0000000000000000000000000000000AA` (token already spent); dummy token `XXXX.DUMMY.TOKEN.XXXX`.
  Tests make no network calls: a fake HTTP handler stands in for siteverify and returns the
  responses Cloudflare documents for each test secret key, and it fails any other outgoing request.
  The production code path is unchanged.
- **Privacy**: Turnstile processes visitor IP and browser signals under Cloudflare's
  [Turnstile privacy addendum](https://www.cloudflare.com/turnstile-privacy-policy/).
- **Alternatives**: hCaptcha (free, harder puzzles for users); Google reCAPTCHA (free tier with a
  monthly limit, more data to Google).
