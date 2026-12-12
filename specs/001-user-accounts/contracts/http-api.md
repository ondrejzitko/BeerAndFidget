# Contract: HTTP API v1

Base path `/api/v1`. The exact schema is the OpenAPI document generated in CI (constitution P4).
Request and response DTOs live in `BeerAndFidget.Accounts.Contracts`, namespace `Http.V1`.

## Conventions

- **Authentication**: session cookie (`HttpOnly`, `Secure`, `SameSite=Lax`). Every endpoint requires
  sign-in unless marked Public (P9).
- **CSRF**: every POST, PUT and DELETE needs the antiforgery header.
- **Errors**: RFC 9457 Problem Details with a stable `code` and a localized message. Validation errors
  list fields in `errors`.
- **Client IP**: taken from `X-Forwarded-For` only when sent by a trusted proxy (FR-070).
- **Human verification**: requests that need it carry `turnstileToken`. Errors: 400
  `captcha_required` (missing), 400 `captcha_failed` (rejected), 503 `captcha_unavailable` (service
  unreachable, FR-074).
- **Access levels**: *Public*: anyone. *Signed in*: any session, even without a nickname (FR-018).
  *Full*: signed in with a nickname; otherwise 403 `nickname_required`.

## Endpoints

| Method and path | Access | Request | Success | Errors |
|-----------------|--------|---------|---------|--------|
| GET `/antiforgery` | Public | - | 200 token | - |
| GET `/sign-in-options` | Public | - | 200 whether Google is enabled, Turnstile site key | - |
| POST `/registrations` | Public | email, password, ageConfirmed, turnstileToken | 202 registrationId, same for any email, after the email is sent | 400, `captcha_*` |
| POST `/registrations/{id}/resend` | Public | turnstileToken | 202 for any ID | 429 `resend_rate_limited` + `Retry-After` (FR-075), `captcha_*` |
| POST `/email-verifications` | Public | userId, token | 204 | 400 `link_invalid` |
| POST `/sessions` | Public | email, password, turnstileToken when required | 204 + cookie | 401 `invalid_credentials`, 403 `email_not_verified` (with registrationId), 423 `password_locked` + `Retry-After`, 429 `sign_in_rate_limited` + `Retry-After`, `captcha_*` |
| GET `/external/google/start` | Public | - | redirect | 404 if not enabled |
| GET `/external/callback` | Public | from the provider | redirect into the client | redirect with error code |
| GET `/external/pending` | Public, external cookie | - | 200 provider, email | 404 |
| POST `/external/complete` | Public, external cookie | ageConfirmed | 204 + cookie | 400, 404 |
| POST `/password-resets` | Public | email, turnstileToken | 202 for any email, after a fixed minimum time | 429, `captcha_*` |
| POST `/password-resets/complete` | Public | userId, token, newPassword | 204 | 400 `link_invalid` or validation |
| GET `/me` | Signed in | - | 200 own account | 401 |
| PUT `/me/nickname` | Signed in | nickname | 204 | 400, 409 `nickname_taken`, 409 `nickname_already_set` |
| DELETE `/sessions/current` | Signed in | - | 204 | 401 |
| POST `/me/deletion` | Signed in | nickname, or confirmed if none is set | 204 | 400 `confirmation_mismatch` |
| DELETE `/sessions` | Full | - | 204, all devices | 401 |
| PUT `/me/real-name` | Full | realName or null | 204 | 400 |
| PUT `/me/photo` | Full | image file | 204 | 400 `photo_invalid`, 413 `photo_too_large` |
| DELETE `/me/photo` | Full | - | 204 | - |
| POST `/me/password` | Full | currentPassword, newPassword | 204, other devices signed out | 400 |
| GET `/users/{id}` | Full | - | 200 nickname, photo URL, realName only for self or friends | 404 |
| GET `/users/{id}/photo` | Full | - | 200 JPEG | 404 |

`email_not_verified` is returned only for a correct password, so it reveals nothing to strangers.
Any endpoint may return 429 when the per-IP rate limit is exceeded. POST `/registrations`, POST
`/sessions`, POST `/password-resets/complete` and POST `/me/password` also return 429
`password_checks_busy` with `Retry-After` when the global cap on password checks is reached (FR-066).
A password over 128 characters is a validation error (FR-067).

Operational, not in OpenAPI: GET `/health` (Public). It does not touch the database, so Neon can sleep.
