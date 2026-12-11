# Data Model: User Accounts and Sign-In

All tables live in the PostgreSQL schema `accounts`. Times are UTC. ASP.NET Core Identity's own columns
are listed only where a rule depends on them.

## Account (Identity user)

One row is either an account (`EmailConfirmed = true`) or an unverified registration (`false`).

| Field | Type | Rules |
|-------|------|-------|
| `Id` | UUID | Permanent, random, never reused. The only reference to a user elsewhere (FR-025) |
| `UserName` | text | Always equals `Id`; required by Identity, never shown |
| `Email`, `NormalizedEmail` | text | Required. Never disclosed (FR-009), never changes (FR-062) |
| `EmailConfirmed` | bool | `false` until verified |
| `PasswordHash` | text, null | Written only by Identity. Null for Google-only accounts |
| `SecurityStamp` | text | Invalidates reset links (research R5) |
| `AgeConfirmedAt` | timestamp | Required (FR-011). No date of birth (FR-057) |
| `Nickname` | text, null | 3 to 20 characters, NFC, whitelist (FR-020, FR-061). Set once (FR-024) |
| `RealName` | text, null | Up to 100 characters. Visible to self and friends (FR-064) |
| `CreatedAt` | timestamp | Unverified rows are deleted after 7 days (FR-008) |

**Indexes**: unique `NormalizedEmail` where `EmailConfirmed`; unique `Nickname` (collation `C`) where not null.

**States**:

```text
Unverified --verify link--> Verified, no nickname --choose nickname--> Active --delete--> (removed)
Unverified --7 days, or email verified another way--> (removed)
(none) --Google + age confirmed--> Verified, no nickname --delete--> (removed)
```

## ExternalLogin (Identity user login)

| Field | Type | Rules |
|-------|------|-------|
| `Provider`, `ProviderKey` | text | Primary key. The provider's permanent user ID (FR-030) |
| `UserId` | UUID | Account, deleted with it |

## ProfilePhoto

| Field | Type | Rules |
|-------|------|-------|
| `UserId` | UUID | Primary key, deleted with the account |
| `Content` | bytes | Re-encoded JPEG, at most 512 x 512, no metadata. Upload limit 5 MB = 5 x 1024 x 1024 bytes |
| `UpdatedAt` | timestamp | Used for caching |

## Session

| Field | Type | Rules |
|-------|------|-------|
| `KeyHash` | bytes | Primary key. Hash of the session key in the cookie |
| `UserId` | UUID | Account, deleted with it |
| `Ticket` | bytes | Encrypted with Data Protection |
| `CreatedAt`, `ExpiresAt` | timestamp | `ExpiresAt` = last activity + 14 days (FR-036, FR-037) |

## PasswordAttemptCounter

| Field | Type | Rules |
|-------|------|-------|
| `EmailHash` | bytes | Primary key. Keyed hash of the normalized email; the email itself is not stored |
| `FailuresInSeries` | int | 0 to 4 |
| `LockLevel` | int | 0 to 4. Locks of 1, 5, 15, 60 minutes; stays at 4 |
| `LockedUntil` | timestamp, null | |
| `LastAttemptAt` | timestamp | Counters without an account are removed after 30 days of no attempts |

Removed on successful sign-in, password reset (FR-058, FR-059) and account deletion.

## OutboxEmail

| Field | Type | Rules |
|-------|------|-------|
| `Id` | UUID | Primary key |
| `UserId` | UUID | Recipient, deleted with the account |
| `Kind` | enum | `VerifyEmail`, `ResetPassword`, `AccountExists` |
| `CreatedAt`, `SentAt`, `Attempts` | | Sent during the request; failures retried by an in-memory timer and at start-up. Removed 7 days after sending. Never contains the link |

## DataProtectionKey

Managed by ASP.NET Core. Holds the keys that encrypt cookies, sessions and links.

## Domain rules (no persistence)

| Type | Rule |
|------|------|
| `Nickname` | Trim, normalize, whitelist, separators |
| `PasswordLockoutPolicy` | Series of 5 and escalation |
| `PasswordRules` | At least 10 characters; at most 128 to limit hashing cost |
| `SessionPolicy` | 14 days from the last activity |
| `ProfileVisibility` | Nickname and photo: signed-in users. Real name: self and friends. Every new item must declare its visibility (FR-065) |
