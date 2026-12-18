# TripSquad Connectors: Concepts

> [!quote] Pitch A member connects Google Drive, links **one folder to a group**, and others browse and download from it. Receivers need no account of their own: everything uses the **sender's token**.

## 1. Three things to keep apart

|Thing|Meaning|Limit|
|---|---|---|
|**Credential**|your permission to use your Drive|one per user per provider|
|**Connector**|credential + folder, linked to a group|one per group per sender|
|**Access row**|which member may use it|one per connector per receiver|

You authorize Google once and reuse it across groups.

## 2. Connecting (OAuth)

You approve on Google's page; your app never sees your password.

```mermaid
sequenceDiagram
    participant A as App
    participant B as Backend
    participant G as Google
    A->>B: give me a login URL
    B-->>A: URL + random state
    A->>G: user approves
    G->>B: callback with code + state
    B->>G: exchange code
    G-->>B: access + refresh tokens
    B-->>A: deep link back to the app
```

- **state:** a single-use ticket (5 min) proving you started this request.
- **Access token:** short-lived, used to call Drive.
- **Refresh token:** long-lived, gets new access tokens. Asked for with **offline access**.
- **Deep link:** `tripsquad://...` reopens the app from the browser.
- Tokens are **encrypted at rest** (pgcrypto); the key is kept outside the database.
- Before a Drive call, a token expiring within 60 s is refreshed.

## 3. Adapters (the main design idea)

Like a **travel plug adapter**: the app has one plug shape, and each provider gets a fitting adapter.

- **Interface:** the common actions (authenticate, list, upload, download).
- **Generic adapter:** reads each provider's URLs and field names from a JSONB column (`endpoints_config`), so a new provider can be just a database row.
- **Custom adapter:** code for special cases. Drive needs one for its upload format and search syntax.
- **Factory:** returns the custom adapter if registered, otherwise the generic one.

## 4. Using the folder

- **Browse:** check permission → check cache → on a miss, ask Drive and save for 5 min.
- **Download:** **streaming** passes the file through in pieces, without holding it all in memory.
- **Upload:** sender only; clears the cache so the new file shows up.

## 5. Trade-off to mention

Using the sender's token is simple, but if the sender disconnects, everyone loses access.

## Weak spots, in brief

> [!warning] Mention if asked XSS on the callback page, client secret stored in plaintext, no lock on token refresh, `view` permission still allows download.

## Self-test

> [!question]- Why an adapter interface? The rest of the app doesn't need to know which provider it is using.

> [!question]- Access vs refresh token? One is used for calls; the other gets a new one when it expires.

> [!question]- Whose token does a receiver use? The sender's.