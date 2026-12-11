# Feature Specification: User Accounts and Sign-In

**Feature Branch**: `001-user-accounts`

**Created**: 2026-12-10

**Status**: Approved

**Input**: User description: "User accounts and sign-in. Users can create an account and sign in
either with email + password, or with 'Continue with Google' / 'Continue with Apple'. Covers
registration, nickname, profile, account linking, sessions, password reset and account deletion,
with a Czech UI. Out of scope: friends and friend search (including QR invites), nickname changes,
everything else in docs/roadmap.md." Sign in with Apple was later moved to the roadmap.

## User Scenarios & Testing *(mandatory)*

**Tests**: Automated tests are explicitly requested for every user story (constitution P5).

Story priorities (P1–P3) below rank the stories. References to the project's principles are always
written as "constitution P1", "constitution P13" and so on.

### User Story 1 - Register and sign in with email (Priority: P1)

A new user registers with an email and password, confirms they are 18 or older, verifies the
email through a link, signs in, chooses a nickname and starts using the app.

**Why this priority**: Without an account nobody can use the app; every other feature depends on it.

**Independent Test**: Register a new email, open the link from the email, sign in, choose a
nickname and reach the app.

**Acceptance Scenarios**:

1. **Given** a visitor with an unused email, **When** they register with it and a 10-character
   password and tick "I am 18 or older", **Then** they receive a verification link and see a screen
   telling them to check their email, with the note "Didn't get the email? Check your spam folder"
   and a clearly visible "Resend link" action.
2. **Given** a visitor on the registration form, **When** they submit a 9-character password,
   **Then** registration is refused with a message stating the minimum length.
3. **Given** a registered user who has not verified their email, **When** they sign in with the
   correct password, **Then** sign-in is refused and they can request a new verification link.
4. **Given** a registered user, **When** they open a valid verification link and then sign in,
   **Then** they are asked to choose a nickname.
5. **Given** a signed-in user without a nickname, **When** they try to open any other part of the
   app, **Then** they are returned to the nickname step.
6. **Given** a user "Pepa" exists, **When** a new user chooses "pepa", **Then** it is accepted.
7. **Given** a user "Pepa" exists, **When** a new user chooses "  Pepa  ", **Then** it is refused
   as already taken.
8. **Given** an email that already has an account, **When** someone registers with it, **Then** they
   see the same response as for an unused email, and the owner is told by email that an account
   already exists.
9. **Given** a visitor on the registration form, **When** they submit it without ticking "I am 18 or
   older", **Then** registration is refused and no account is created.
10. **Given** a verification link sent more than 20 minutes ago, **When** it is opened, **Then** the
    user is told it has expired and can choose "Resend link" to get a new one.
11. **Given** someone registered another person's email and never verified it, **When** the real owner
    registers with that email and verifies it, **Then** only the owner's password works.
12. **Given** a user choosing a nickname, **When** they submit "Žofie Nováková", "Иван_7" or
    "Νίκος-1", **Then** it is accepted.
13. **Given** a user choosing a nickname, **When** they submit ".Pepa", "Pepa_", "Pepa--Z" or "Pepa🍺",
    **Then** it is refused with the reason.
14. **Given** 4 failed password attempts in a row, **When** a 5th fails, **Then** password sign-in for
    that email is locked for 1 minute, even with the correct password.
15. **Given** a lock that has ended, **When** 5 more attempts in a row fail, **Then** the next lock
    lasts 5 minutes, then 15 minutes, then 1 hour for that and every further series.
16. **Given** an account with a password lock, **When** its owner continues with Google,
    **Then** they are signed in normally.
17. **Given** a visitor on the registration form, **When** they submit it without passing the
    human-verification check, **Then** registration is refused, no account is created and no email
    is sent.
18. **Given** 3 failed password sign-in attempts from one network address within 15 minutes, **When**
    anyone at that address tries to sign in again, **Then** they must first pass the
    human-verification check.
19. **Given** 20 password sign-in attempts from one network address within a minute, **When** a 21st
    arrives, **Then** it is refused with a message saying how long to wait.
20. **Given** a request whose forwarding information claims a different network address, **When** it
    is sent by the client itself, **Then** the limits still apply to the client's real address.
21. **Given** a verification link resent less than a minute ago, **When** the user chooses "Resend
    link" again, **Then** it is refused with the time to wait; after 5 resends within 24 hours, further
    resends are refused until the oldest of them is 24 hours old.

---

### User Story 2 - Continue with Google (Priority: P2)

A user signs in with their Google account instead of a password. If their verified email
already belongs to an account, they get into that same account.

**Why this priority**: It removes the biggest sign-up obstacle, but the app is usable without it.

**Independent Test**: Sign in with a Google account that is new to the app, choose a nickname, sign out, sign in again and reach the same account.

**Acceptance Scenarios**:

1. **Given** a visitor new to the app, **When** they continue with Google and tick "I am 18 or
   older", **Then** an account is created and they must choose a nickname before using the app.
2. **Given** a user with a verified password account, **When** they continue with Google using the
   same email, **Then** they are signed in to their existing account with their existing nickname.
3. **Given** a user who signed up with Google, **When** they set a password through "Forgotten
   password", **Then** both sign-in methods lead to the same account.
4. **Given** someone registered another person's email with a password and never verified it,
   **When** the real owner continues with Google using that email, **Then** the owner gets a new
   account and the earlier password does not work for it.
5. **Given** a visitor at the Google screen, **When** they cancel, **Then** they return to
   the sign-in screen and no account is created.
6. **Given** a visitor new to the app who continued with Google, **When** they do not tick "I
   am 18 or older", **Then** no account is created.

---

### User Story 3 - Recover or change a password (Priority: P2)

A user who forgot their password sets a new one through an email link. A signed-in user can change
their password.

**Why this priority**: Without recovery, a forgotten password means a lost account.

**Independent Test**: Request a reset, open the link, set a new password, and confirm the new
password works and the old one does not.

**Acceptance Scenarios**:

1. **Given** a user with an account, **When** they request a reset, open the link and set a valid
   password, **Then** they can sign in with it, the old password no longer works and all devices
   are signed out.
2. **Given** an email with no account, **When** someone requests a reset for it, **Then** they see
   the same response as for an existing account.
3. **Given** a reset link that was already used or has expired, **When** it is opened, **Then** the
   user is told it is no longer valid and can request a new one.
4. **Given** a user signed in on a phone and a laptop, **When** they change their password on the
   laptop, **Then** the laptop stays signed in and the phone is signed out.
5. **Given** an account with a password lock, **When** the owner completes a password reset, **Then**
   they can sign in with the new password immediately.
6. **Given** someone on the "Forgotten password" form, **When** they submit it without passing the
   human-verification check, **Then** the request is refused and no email is sent.

---

### User Story 4 - Stay signed in and control sessions (Priority: P2)

A user stays signed in on each device until they sign out or stop using it for 14 days. They can
sign out everywhere at once.

**Why this priority**: Repeated sign-ins discourage daily use, and a lost device must be securable.

**Independent Test**: Sign in on two devices, simulate inactivity on one, and use "Sign out of all
devices" on the other.

**Acceptance Scenarios**:

1. **Given** a signed-in user last active 13 days ago on this device, **When** they open the app,
   **Then** they are still signed in and the 14 days start again.
2. **Given** a signed-in user last active more than 14 days ago on this device, **When** they open
   the app, **Then** they must sign in again.
3. **Given** a user signed in on two devices, **When** they sign out on one, **Then** the other
   stays signed in.
4. **Given** a user signed in on two devices, **When** they choose "Sign out of all devices",
   **Then** both devices, including the current one, are signed out.

---

### User Story 5 - Delete an account (Priority: P2)

A user permanently deletes their account after a warning and after typing their nickname.

**Why this priority**: Users have a right to have their personal data erased.

**Independent Test**: Delete an account, then confirm that sign-in fails, the nickname is available
and no personal data remains.

**Acceptance Scenarios**:

1. **Given** a user "Pepa" on the deletion screen, **When** they type "pepa", **Then** deletion
   cannot be confirmed.
2. **Given** a user "Pepa" on the deletion screen, **When** they see the warning that deletion is
   irreversible, type "Pepa" and confirm, **Then** the account is deleted and all their devices are
   signed out.
3. **Given** a deleted account "Pepa", **When** a new user chooses the nickname "Pepa", **Then** it
   is accepted and they see none of the previous owner's data or records.
4. **Given** a record shared with another user, **When** one participant deletes their account,
   **Then** the other still sees the record, with that participant shown as "Deleted user".
5. **Given** a deleted account, **When** its former owner registers again with the same email,
   **Then** they get a new, empty account.

---

### User Story 6 - Manage a profile (Priority: P3)

A user adds, changes or removes their real name and profile photo.

**Why this priority**: It makes the app more personal but is entirely optional.

**Independent Test**: Add a name and photo, reload the profile, then remove both.

**Acceptance Scenarios**:

1. **Given** a signed-in user, **When** they save a real name and a 5 MB photo, **Then** both appear
   in their profile.
2. **Given** a signed-in user, **When** they upload a photo larger than 5 MB, **Then** it is refused
   with a message stating the limit, and the current photo stays.
3. **Given** a user with a name and photo, **When** they remove both, **Then** the profile shows
   neither and the app remains fully usable.
4. **Given** a user with a real name and photo, **When** a signed-in user who is not their friend views
   their profile, **Then** that user sees the nickname and photo but not the real name.

### Edge Cases

- **Two users choose the same nickname at the same moment**: exactly one succeeds; the other is told
  it is taken.
- **Nickname of only whitespace, or under 3 characters after trimming**: refused.
- **The same accented letter encoded differently** (for example "é" as one character or as "e" plus an
  accent): treated as the same nickname, and counted as one character.
- **Lookalike nicknames from different alphabets** (for example Latin "Pepa" and Cyrillic "Рера"):
  accepted as different nicknames.
- **Someone chooses the nickname "Deleted user"** (or its Czech equivalent): allowed, so deleted users
  are marked in a way that a nickname cannot imitate.
- **Email typed with different letter case**: treated as the same email.
- **Verification link opened on another device**: the email is verified; the user then signs in on
  any device.
- **Email repeatedly registered before verification**: a link activates only the password from its
  own registration attempt; once the email is verified by any method, the others stop working. At
  most 5 attempts are kept; a 6th discards the oldest, with the same response as always.
- **Many password checks at once across all users**: further checks wait until the next minute
  (FR-066); attempts refused this way do not count as failed attempts.
- **Password reset requested for an unverified registration**: handled as an email with no account, so
  no reset link is sent; the user registers again or resends the verification link.
- **Attempt made while password sign-in is locked**: refused without checking the password, and not
  counted as a failed attempt.
- **Repeated failed attempts for an email that has no account**: locked in the same way, so the lock
  does not reveal whether the account exists.
- **Google provides no verified email for a new user**: sign-in is refused with an
  explanation.
- **The user's email at Google changes later**: they still reach their original account.

- **Google is unavailable**: the user sees an error; password sign-in still works.
- **Account abandoned at the nickname step**: the user returns to that step at the next sign-in, and
  can also delete the account there.
- **Uploaded file is not an image, or is damaged**: refused; the current photo stays.
- **Friends on the same pub Wi-Fi share one network address**: they share the per-address limits, so
  after 3 failed attempts among them everyone there sees the human-verification check.
- **The human-verification service is unavailable**: registration, password reset requests and
  sign-ins that need the check are refused with "try again later"; other sign-ins still work.
- **JavaScript or the verification widget is blocked in the browser**: actions that need the check
  cannot be completed; the message says so.

## Requirements *(mandatory)*

### Functional Requirements

Requirements use EARS notation (constitution P6). IDs are permanent, so later additions appear out
of numerical order. "The system" means BeerAndFidget.

#### Registration and email verification

- **FR-001**: The system MUST allow visitors to register with an email and a password, both required.
- **FR-002**: If a chosen password has fewer than 10 characters, then the system MUST reject it and
  state the minimum length.
- **FR-003**: The system MUST NOT impose composition rules on passwords (such as required digits or
  symbols).
- **FR-067**: If a chosen password has more than 128 characters, then the system MUST reject it and
  state the maximum length.
- **FR-004**: When a visitor registers with an email that has no account, the system MUST send a
  single-use verification link, valid for 20 minutes, to that email.
- **FR-005**: If a user enters a correct password while their email is unverified, then the system
  MUST refuse sign-in and offer to send a new verification link.
- **FR-054**: While a user is waiting to verify their email, the system MUST show a clearly visible
  "Resend link" action that sends a new verification link, together with a note to check the spam
  folder.
- **FR-055**: When an email is verified by any method (verification link or Google), the system
  MUST discard every other unverified registration for that email, including its password.
- **FR-068**: When a visitor registers with an email that already has 5 unverified registrations,
  the system MUST discard the oldest of them, including its password and link, and MUST respond
  exactly as to any other registration (FR-007).
- **FR-006**: When a visitor registers with an email that already has an account, the system MUST
  leave that account unchanged and notify its owner by email.
- **FR-007**: The system MUST NOT reveal, in any registration or password reset response, whether an
  email has an account.
- **FR-008**: When a registration remains unverified for 7 days, the system MUST delete it.
- **FR-009**: The system MUST NOT show or otherwise disclose a user's email to other users.
- **FR-010**: The system MUST treat emails that differ only in letter case as the same email.

#### Age and eligibility

- **FR-011**: The system MUST require a visitor to tick an "I am 18 or older" checkbox before creating
  an account by any sign-in method.
- **FR-056**: If the checkbox is not ticked, then the system MUST NOT create an account.
- **FR-057**: The system MUST NOT ask for or store a date of birth.

#### Sign-in

- **FR-012**: When a user with a verified email submits the correct email and password, the system
  MUST sign them in.
- **FR-013**: If the submitted email or password is wrong, then the system MUST refuse sign-in with
  one message that does not say which was wrong.
- **FR-014**: If 5 password attempts in a row fail for an email, then the system MUST lock password
  sign-in for that email: for 1 minute after the first series of 5, 5 minutes after the second,
  15 minutes after the third, and 1 hour after the fourth and every further series.
- **FR-058**: When a user signs in successfully, the system MUST reset the failed-attempt counter and
  the lock escalation.
- **FR-059**: When a user completes a password reset, the system MUST remove the lock and reset the
  failed-attempt counter and the lock escalation.
- **FR-060**: While password sign-in is locked, the system MUST still allow sign-in
  with Google.
- **FR-066**: If the number of password checks across all users in the current minute has reached the
  configured cap (10 by default), then the system MUST refuse further password checks until the
  minute ends, with a "try again later" message and the time to wait. Password checks are sign-in,
  registration, password reset completion and password change. This is an accepted exception to
  FR-001, FR-012, FR-041 and FR-043: it protects the free host's daily processor quota, without which
  the app would stop for everyone until midnight UTC. It is the last-resort safeguard against
  distributed attacks, after FR-069 and FR-072.

#### Abuse protection

Limits below are defaults; each is a setting. "Network address" means the client's IP address.

- **FR-069**: If 20 password sign-in attempts have arrived from one network address within the
  current minute, then the system MUST refuse further password sign-in attempts from that address
  until the minute ends, with a localized message and the time to wait. Attempts refused this way
  MUST NOT count as failed attempts for the email (FR-014).
- **FR-070**: The system MUST take the client's network address from forwarding information only when
  a trusted proxy of the hosting platform added it; forwarding information supplied by the client
  MUST NOT change the address used for limits.
- **FR-071**: The system MUST require a passed human-verification check for every registration, every
  request to resend a verification link and every password reset request, and MUST NOT create a
  registration or send an email without one.
- **FR-075**: If a verification link was resent for a registration less than 1 minute ago, or 5 times
  within the last 24 hours, then the system MUST refuse to resend it, with a localized message and the
  time to wait.
- **FR-072**: While 3 or more password sign-in attempts from one network address have failed within
  the last 15 minutes, the system MUST require a passed human-verification check for every password
  sign-in attempt from that address.
- **FR-073**: The system MUST verify every human-verification result on the server, accept it only
  once and only for this app and the form it was issued for. If the result is missing or fails, then
  the system MUST refuse the action with a localized message that does not depend on whether the
  email has an account (FR-007).
- **FR-074**: If the human-verification service cannot be reached, then the system MUST refuse the
  action that needs the check, with a localized "try again later" message.
- **FR-015**: The system MUST offer sign-in with Google; it is the only supported external provider
  (constitution P9).
- **FR-016**: If sign-in with Google fails or is cancelled, then the system MUST return the
  user to the sign-in screen without creating an account.
- **FR-017**: While a visitor is not signed in, the system MUST allow access only to registration,
  email verification, sign-in and password reset.

#### Nickname

- **FR-018**: While a signed-in user has no nickname, the system MUST allow them only to choose a
  nickname, sign out or delete their account.
- **FR-019**: When a user submits a nickname, the system MUST remove leading and trailing whitespace
  before checking and storing it.
- **FR-020**: The system MUST accept a nickname only if it has 3 to 20 characters and consists solely of
  Latin, Cyrillic or Greek letters (including diacritics), digits 0–9 and the separators space, dot,
  underscore and hyphen. Characters are counted as Unicode code points after NFC normalization.
- **FR-061**: If a nickname starts or ends with a separator, or contains two separators in a row, then
  the system MUST reject it.
- **FR-021**: The system MUST keep nicknames unique and case-sensitive, and MUST match them by exact
  letter case wherever they are looked up.
- **FR-022**: If a nickname is invalid or taken, then the system MUST reject it and state the reason.
- **FR-023**: Merged into FR-021.
- **FR-024**: The system MUST NOT offer a way to change a chosen nickname.
- **FR-025**: The system MUST identify users in all stored records by a permanent internal ID, never
  by nickname.

#### Account linking

- **FR-026**: The system MUST NOT allow more than one account with the same verified email.
- **FR-027**: When a user first signs in with Google using a verified email that belongs to
  an account, the system MUST sign them in to that account.
- **FR-028**: When a user first signs in with Google using a verified email that has no
  account and confirms their age (FR-011), the system MUST create an account with that email already
  verified.
- **FR-029**: The system MUST NOT link a Google identity to an unverified registration; FR-055
  applies instead.
- **FR-030**: When a user returns with a Google identity already linked to an account, the
  system MUST sign them in to that account even if the email at the provider has changed.
- **FR-031**: If Google provides no verified email for an identity that is not yet linked,
  then the system MUST refuse sign-in and explain why.
- **FR-062**: The system MUST NOT offer a way to change an account's email.

#### Profile

- **FR-032**: The system MUST allow users to add, change and remove an optional real name of up to
  100 characters at any time.
- **FR-033**: The system MUST allow users to add, replace and remove an optional profile photo of up
  to 5 MB at any time.
- **FR-034**: If an uploaded photo exceeds 5 MB or is not a valid JPEG, PNG or WebP image, then the
  system MUST reject it, state the reason and keep the current photo.
- **FR-035**: When a photo is uploaded, the system MUST remove embedded metadata such as location.
- **FR-063**: The system MUST make a user's nickname and photo visible to any signed-in user who finds
  them.
- **FR-064**: The system MUST show a user's real name only to that user and their friends.
- **FR-065**: The system MUST allow further friend-only items to be added to the profile later without
  changing the visibility of existing items.

#### Sessions

- **FR-036**: While a user has been active on a device within the last 14 days and has not been
  signed out, the system MUST keep them signed in on that device.
- **FR-037**: When a device has been inactive for more than 14 days, the system MUST require the
  user to sign in again on it.
- **FR-038**: When a user signs out, the system MUST end the session on that device only.
- **FR-039**: When a user chooses "Sign out of all devices" in the profile, the system MUST end all
  their sessions, including the current one.
- **FR-040**: When a session has been ended, the system MUST reject every later request made with it.

#### Password change and reset

- **FR-041**: When a user with a password submits their current password and a valid new one, the
  system MUST change the password and end their sessions on all other devices.
- **FR-042**: When a password reset is requested for an email that has an account, the system MUST
  send a single-use link, valid for 10 minutes, and invalidate earlier reset links.
- **FR-043**: When a user sets a password through a valid reset link, the system MUST replace any
  existing password and end all their sessions.
- **FR-044**: If a verification or reset link is expired, used or invalid, then the system MUST
  refuse it and offer to send a new one.
- **FR-045**: Where an account has no password, the system MUST let the user set one through the
  password reset link.

#### Account deletion

- **FR-046**: When a user starts deleting their account, the system MUST warn that it is
  irreversible and ask them to type their nickname.
- **FR-047**: If the typed nickname does not match exactly, including letter case, then the system
  MUST NOT delete the account.
- **FR-048**: While a user has no nickname, the system MUST require an explicit confirmation of
  deletion instead of a typed nickname.
- **FR-049**: When deletion is confirmed, the system MUST delete all the user's personal data and own
  data (profile, sign-in methods, friendships, limits, vault, drink history) and end all their
  sessions.
- **FR-050**: When an account is deleted, the system MUST make its nickname and email available for
  new accounts.
- **FR-051**: When an account is deleted, the system MUST keep records other users depend on, with no
  personal data of the deleted user.
- **FR-052**: The system MUST show the deleted participant in such records as "Deleted user", marked
  so that no nickname can imitate it.

#### Language

- **FR-053**: The system MUST present all user-facing texts, including error messages and emails, in
  Czech from localization resources (constitution P13).

### Key Entities *(include if feature involves data)*

- **User account**: A person using the app. Has a permanent internal ID, one verified email (private,
  never changes), confirmation of being 18 or older and, once chosen, one unique nickname.
- **Sign-in method**: A way into an account: a password or Google. An account has at least one
  and may have both.
- **Profile**: Optional photo (visible to signed-in users) and real name (friends only) of one account.
- **Session**: A signed-in device of one account, with its time of last activity.
- **Email link**: A single-use, time-limited link that verifies an email or resets a password.
- **Deleted user**: The anonymous stand-in for a deleted account in records others depend on.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A new user can register by email, verify it and choose a nickname in under 3 minutes,
  excluding email delivery time.
- **SC-002**: A new user can get into the app with Google, including choosing a nickname,
  in under 1 minute.
- **SC-003**: 95% of verification and reset emails are sent within 1 minute of the request.
- **SC-004**: In 100% of tested combinations of sign-in methods, one verified email leads to exactly
  one account.
- **SC-005**: After "Sign out of all devices", a password change, a reset or account deletion, 100%
  of affected devices lose access by their next action.
- **SC-006**: After account deletion, a search of all live data finds none of the user's personal
  data.
- **SC-007**: A user's email is absent from 100% of the information available to other users.
- **SC-008**: 100% of user-facing texts in this feature are in Czech, with none hardcoded.

## Assumptions

- **Friends**: the friends feature does not exist yet, so for now nobody but the user sees their real
  name.
- **Photo visibility**: "anyone who finds the user" means signed-in users; visitors see no profiles.
- **External profile data**: the name and photo held by Google are not imported.
- **Inactivity**: counted separately for each device; any use of the app while signed in is activity.
- **Manual linking**: accounts with different emails cannot be joined.
- **Deletion scope**: friendships, limits, vault, drink history and shared records do not exist yet.
  Each feature that adds them must also cover deletion under FR-049 to FR-052.
- **Backups**: deleted data may remain in backups for up to 30 days; it is not restored to use.
- **Human-verification check**: provided by Cloudflare Turnstile, which processes visitor data (IP
  address and browser signals) to tell people from bots, on the forms where the check appears. It
  receives no account or drinking data.
- **Network addresses**: used only in memory for the limits above, for at most 15 minutes; they are
  not stored or logged by the app.

### Dependencies

- An email delivery service, an app registration with Google and a human-verification service
  (Cloudflare Turnstile, free). Any recurring cost needs human approval first (constitution P11).
- Diagrams approved by a human are required before implementation (constitution P3).

### Out of Scope

- Friends and friend search, including QR invites
- Nickname changes
- Sign in with Apple (on the roadmap)

- Changing an account's email
- Everything else in docs/roadmap.md
