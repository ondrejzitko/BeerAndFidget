# Sequence: First Google Sign-In

Covers FR-011, FR-015, FR-016, FR-018, FR-026 to FR-031, FR-055, FR-056. Paths are under `/api/v1`.

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant C as Web client
    participant A as Accounts module
    participant P as Google
    participant D as Database

    V->>C: Continue with Google
    C->>A: GET /external/google/start
    A-->>V: Redirect to the provider
    V->>P: Signs in and consents
    alt Cancelled or failed
        P-->>A: Error
        A-->>C: Back to sign-in screen, nothing created
    else Success
        P-->>A: Provider user ID, email, email-verified flag
        A->>D: Look up the provider user ID
        alt Identity already linked
            A->>D: Create session, even if the provider email changed
            A-->>C: Into the app
        else Provider gives no verified email
            A-->>C: Back to sign-in screen with an explanation
        else Verified email belongs to an account
            A->>D: Link identity to that account, create session
            A-->>C: Into the app
        else Verified email has no account
            Note over C,A: Identity waits in a short-lived encrypted cookie, no account exists yet
            A-->>C: Finish sign-up screen
            V->>C: Ticks the 18+ checkbox
            C->>A: POST /external/complete
            A->>D: Create verified account, link identity, delete unverified registrations for the email
            A->>D: Create session
            A-->>C: 204 and session cookie
        end
    end

    opt Signed in, but no nickname yet
        C-->>V: Choose a nickname
        V->>C: Nickname
        C->>A: PUT /me/nickname
        A-->>C: 204, or 400 / 409 and the user tries again
        C-->>V: App opens
    end
```
