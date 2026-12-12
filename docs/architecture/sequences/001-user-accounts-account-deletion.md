# Sequence: Account Deletion

Covers FR-046 to FR-052. Paths are under `/api/v1`. The Games module is a **future** module, shown to
prove that the design works. Feature 001 has no such module, so its tests use a fake one.

```mermaid
sequenceDiagram
    autonumber
    actor U as User Pepa
    actor O as Other participant
    participant C as Web client
    participant A as Accounts module
    participant G as Games module (future)
    participant D as Database

    U->>C: Delete account
    C-->>U: Warning that it is irreversible, asks for the nickname
    U->>C: Types the nickname and confirms
    C->>A: POST /me/deletion
    alt Nickname does not match exactly
        A-->>C: 400, nothing deleted
    else Nickname matches
        A->>D: Begin transaction
        loop Every registered IUserDataEraser
            A->>G: EraseAsync(user ID, transaction)
            G->>D: Delete the user's own data
            G->>D: Keep relay results, which hold only the user ID
        end
        A->>D: Delete profile, photo, sign-in methods, sessions and account
        A->>D: Commit, any failure rolls everything back
        A-->>C: 204, session cookie removed
        C-->>U: Account deleted
    end

    Note over A,D: Nickname and email are free again. The random user ID is never reused.

    O->>C: Opens relay results
    C->>G: GET relay results
    G->>A: IUserDirectory.GetUsersAsync(user IDs)
    A-->>G: Unknown ID is reported as deleted, without a name
    G-->>C: Participant marked as deleted
    C-->>O: Deleted user label from localization, distinct style, no link
```
