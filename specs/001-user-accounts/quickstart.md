# Quickstart: Validating User Accounts

How to prove the feature works. Available once the tasks are implemented.

## Prerequisites

- .NET 10 SDK
- Docker (for the local database, the test mailbox and integration tests)

No Google or email credentials are needed: local runs use a test mailbox, and tests use fake
sign-in providers.

## Run

```bash
docker compose up -d                          # PostgreSQL and the test mailbox
dotnet run --project src/BeerAndFidget.Api    # API and web client
```

Open the address shown in the console. Emails appear in the test mailbox at <http://localhost:8025>.

## Automated tests

```bash
dotnet test
```

Expected: all unit, integration, UI and architecture tests pass. Integration tests start their own
PostgreSQL.

## Manual scenarios

| # | Do this | Expect | Story |
|---|---------|--------|-------|
| 1 | Register, open the emailed link, sign in, choose a nickname | A note about the spam folder and "Resend link" shown after registering; the app opens at the end | 1 |
| 2 | Register without the 18+ checkbox | Refused | 1 |
| 3 | Wait 20 minutes, then open the link | Expired, "Resend link" offered | 1 |
| 4 | Choose `.Pepa`, then `Pepa--Z`, then a taken nickname | Each refused with a reason | 1 |
| 5 | Enter a wrong password 5 times | Locked for 1 minute, even with the right password | 1 |
| 6 | While locked, reset the password | Sign-in works immediately | 3 |
| 7 | Sign in on two browsers, "Sign out of all devices" | Both are signed out | 4 |
| 8 | Upload a 6 MB photo | Refused, the old photo stays | 6 |
| 9 | Delete the account with the wrong nickname case, then the right one | Refused, then deleted | 5 |
| 10 | Register again with the same email and nickname | Accepted, empty account | 5 |
| 11 | With Google configured: sign in using the email of a password account | Same account opens | 2 |
| 12 | As a second user who is not a friend, open the first user's profile | Nickname and photo shown; real name and email not shown | 6 |

| 13 | Set `Turnstile__SiteKey=2x00000000000000000000AB` and `Turnstile__SecretKey=2x0000000000000000000000000000000AA` (Cloudflare's always-fail test keys), then register | Refused; no email in Mailpit | 1 |
| 14 | With the always-pass test keys, enter a wrong password 3 times | The human-verification widget appears before the 4th attempt | 1 |
| 15 | Send 21 sign-in requests within a minute from one machine | The 21st gets 429 with `Retry-After` | 1 |
| 16 | On the check-email screen, choose "Resend link" twice within a minute | The second is refused with the time to wait | 1 |

Time-dependent rules (14 days, 7 days, long locks) are covered by automated tests with a fake clock.
