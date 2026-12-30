# Google OAuth refresh-token lifetime, Calendar incremental sync, WorkManager interval

Checked against Google's and Android's documentation on 2026-12-29.

## Refresh-token lifetime

- A Google Cloud project whose OAuth consent screen is configured for an **external** user type with publishing status **Testing** is issued a refresh token that expires in **7 days**. The exception: requested scopes are only a subset of name, email and profile (`userinfo.email`, `userinfo.profile`, `openid`).
- Other documented ways a refresh token stops working: the user revoked access, the token went unused for six months, the user changed their password and the token holds Gmail scopes, the account exceeded its live-token cap, time-based access expired, or an admin restricted a requested service.
- Cap: 100 live refresh tokens per Google account per OAuth client ID. Creating another invalidates the oldest without warning. The cap does not apply to service accounts.
- Practical effect: a personal tool that stays in Testing needs re-authorization weekly. Publishing the consent screen "In production" removes the 7-day limit. Forum answers say a token minted while in Testing may keep the old expiry, so mint a new one after switching. That last point is from forum answers, not Google's documentation.

Source: <https://developers.google.com/identity/protocols/oauth2>

## Calendar incremental sync

- `events.list` returns a `nextSyncToken`. Persist it, then pass it as `syncToken` on later calls to get only the resources that changed since.
- When the result is paginated, `nextSyncToken` is present only on the last page. Repeat the same query parameters plus the `pageToken` until it appears.
- Results always include deleted entries so the client can drop them.
- A change a client writes itself comes back through the next incremental sync as a change. A client that reprocesses changed events needs its own check (for example a fingerprint of the fields it cares about) to avoid reacting to its own writes.

Source: <https://developers.google.com/workspace/calendar/api/guides/sync>

## Android background work

- `PeriodicWorkRequest` has a minimum repeat interval of **15 minutes**, the same as `JobScheduler`. Timing is not exact and the system may defer runs (Doze).

Source: <https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work>
