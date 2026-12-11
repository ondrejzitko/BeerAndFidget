# Sequence: Email Registration with Verification

Covers FR-001 to FR-008, FR-011, FR-018 to FR-022, FR-054 to FR-056, FR-071, FR-073 to FR-075. Paths are under `/api/v1`.

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant C as Web client
    participant A as Accounts module
    participant D as Database
    participant E as Email service
    participant T as Cloudflare Turnstile

    V->>C: Email, password, 18+ checkbox
    V->>T: Passes the check in the widget
    T-->>C: Token
    C->>A: POST /registrations with the token
    A->>T: Verify the token (siteverify)
    alt Token missing, rejected or Turnstile unreachable
        A-->>C: 400 captcha_required or captcha_failed, or 503 captcha_unavailable. No email
    end
    A->>A: Validate password length and age confirmation
    alt Invalid input
        A-->>C: 400 with reasons in Czech
    else Valid, email has no account
        A->>D: Save unverified registration with hashed password, queue email
        A->>E: Send the verification email
        A-->>C: 202
    else Valid, email already has an account
        A->>D: Leave account unchanged, queue notice to its owner
        A->>E: Send the notice
        A-->>C: 202, identical response
    end
    C-->>V: Check your email. Didn't get it? Check your spam folder. Resend link
    E-->>V: Verification link, valid for 20 minutes

    opt Email lost or link expired
        V->>C: Resend link, passes the check
        C->>A: POST /registrations/{id}/resend with the token
        A->>T: Verify the token (siteverify)
        alt Token rejected, Turnstile unreachable, or resent under 1 minute ago or 5 times in 24 hours
            A-->>C: 400 captcha_*, 503, or 429 resend_rate_limited with Retry-After
        else Allowed
            A->>D: Record the resend time
            A->>E: Send a new link
            A-->>C: 202
        end
        E-->>V: New verification link
    end

    V->>C: Opens the link
    C->>A: POST /email-verifications
    alt Link expired, used or invalid
        A-->>C: 400 link_invalid
        C-->>V: Offer Resend link
    else Link valid
        A->>D: Mark email verified, delete other unverified registrations for it
        A-->>C: 204
        V->>C: Signs in with email and password
        C->>A: POST /sessions
        A->>D: Create session
        A-->>C: 204 and session cookie
        loop Until the nickname is accepted
            C-->>V: Choose a nickname
            V->>C: Nickname
            C->>A: PUT /me/nickname
            A->>A: Trim and check allowed characters
            A->>D: Save, a unique index decides ties
            A-->>C: 204, or 400 invalid, or 409 taken
        end
        C-->>V: App opens
    end
```
