# C4 Level 1: System Context

Who uses BeerAndFidget and which external systems it depends on.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Not signed in"])
    user(["<b>User</b><br/>[Person]<br/>Signed in, has an account"])
    app["<b>BeerAndFidget</b><br/>[Software system]<br/>Weekly alcohol limits<br/>with gamification"]
    google["<b>Google</b><br/>[External system]<br/>Sign-in provider"]
    email["<b>Email service</b><br/>[External system]<br/>Sends verification and reset emails"]
    turnstile["<b>Cloudflare Turnstile</b><br/>[External system]<br/>Human-verification check"]

    visitor -->|"Registers, signs in"| app
    user -->|"Manages account and profile"| app
    app -->|"Verifies identity (OAuth 2.0, OIDC)"| google
    app -->|"Sends emails (HTTPS)"| email
    visitor -.->|"Passes the check in the browser"| turnstile
    app -->|"Verifies check results (HTTPS)"| turnstile
    email -.->|"Delivers links (email)"| visitor
    email -.->|"Delivers links and notices (email)"| user

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef system fill:#1168bd,color:#fff,stroke:#0b4884
    classDef external fill:#6b6b6b,color:#fff,stroke:#4a4a4a
    class visitor,user person
    class app system
    class google,email,turnstile external
```

Google receives no drinking data. It only confirms who the user is. Cloudflare Turnstile sees the
visitor's IP address and browser signals on registration, password reset and, after repeated
failures, sign-in; it receives no account or drinking data. Sign in with Apple is on the
roadmap.
