# Sequence: Progressive Lockout and Password Reset

Covers FR-007, FR-013, FR-014, FR-042 to FR-044, FR-058 to FR-060, FR-066, FR-069 to FR-074. Paths are under `/api/v1`.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant C as Web client
    participant A as Accounts module
    participant D as Database
    participant E as Email service
    participant T as Cloudflare Turnstile

    U->>C: Email and password
    C->>A: POST /sessions
    A->>A: Client IP from the trusted proxy only
    alt 20 attempts from this IP in the current minute
        A-->>C: 429 sign_in_rate_limited with Retry-After
    else 3 or more failures from this IP in the last 15 minutes and no valid token
        A-->>C: 400 captcha_required. The client shows the widget, the user retries with a token
    end
    A->>D: Read the attempt counter for this email, with a row lock
    alt Password sign-in is locked
        A-->>C: 423 with remaining time, password not checked, attempt not counted
    else Correct password and verified email
        A->>D: Reset counter and lock level, create session
        A-->>C: 204 and session cookie
    else Wrong password or unknown email
        A->>D: Add 1 to the counter
        opt 5th failure of the series
            A->>D: Lock for 1 min, next time 5 min, 15 min, then 1 hour. Counter back to 0
        end
        A-->>C: 401, or 423 if this attempt caused the lock. Failure counted for the IP too
    end

    Note over U,A: Google sign-in ignores the lock. A successful one also resets it.

    U->>C: Forgotten password, enters email, passes the check
    C->>A: POST /password-resets with the token
    A->>T: Verify the token (siteverify)
    alt Token missing, rejected or Turnstile unreachable
        A-->>C: 400 captcha_*, or 503. No email
    end
    opt Email has an account
        A->>D: Invalidate earlier reset links, queue email
        A->>E: Send the email
    end
    A-->>C: 202 after a fixed minimum time, same response for any email
    opt Email has an account
        E-->>U: Reset link, valid for 10 minutes
        U->>C: Opens link, enters new password
        C->>A: POST /password-resets/complete
        alt Link expired, used or invalid
            A-->>C: 400 link_invalid, offer a new link
        else Link valid
            A->>D: One transaction: save password, remove lock, reset counter and level, delete all sessions
            A-->>C: 204
            C-->>U: Sign in with the new password, no waiting
        end
    end
```
