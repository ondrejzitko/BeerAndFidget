# Contract: Accounts Module

What other modules may use. It lives in `BeerAndFidget.Accounts.Contracts`, namespace `Module`.
Everything else in Accounts is internal (constitution P2).

| Type | Kind | Purpose |
|------|------|---------|
| `UserId` | value type | Permanent internal user ID. The only user reference other modules store |
| `ICurrentUser` | provided by Accounts | The signed-in user's `UserId` |
| `IUserDirectory` | provided by Accounts | Names and photos for a list of IDs |
| `IUserDataEraser` | **implemented by other modules** | Deletes a user's data when their account is deleted |
| `IFriendshipQuery` | **implemented by the future Friends module** | Whether two users are friends. Until then, always "no" |

## `IUserDirectory.GetUsersAsync(ids)`

Returns one `UserSummary` per requested ID: `Id`, `IsDeleted`, `Nickname`, `PhotoUrl`.

- An unknown ID returns `IsDeleted = true` with no other data (FR-052).
- The label "Deleted user" comes from localization in the UI, in a style no nickname can imitate.
- The result never contains the email or real name.

## `IUserDataEraser.EraseAsync(userId, transaction, cancellationToken)`

- Accounts calls every registered implementation inside one database transaction.
- It MUST delete the user's own data and MUST keep records other users depend on, with no personal data
  beyond the user ID.
- It MUST use the given transaction. Throwing cancels the whole deletion.
