# Media Connectors: Interview Revision Notes

*Revision note for TripSquad's cloud-storage sharing feature (Go + Gin + Postgres + OAuth 2.0).*

## 1. The 30-second pitch

Users connect their own cloud storage (Google Drive today) through OAuth, link **one folder per group**, and group members can browse and download files from it while the sender uploads. The core design is a **two-layer adapter system**: a Go interface (`ICloudStorageAdapter`) defines the behavior, and a generic REST adapter driven by a JSONB `endpoints_config` column in the database implements it for any provider. A custom adapter (Google Drive) can override it where a provider needs special handling. A factory picks the custom adapter if one is registered, otherwise falls back to the generic one, so **adding a provider can be just a database INSERT**. OAuth tokens are encrypted at rest with pgcrypto. Receivers never connect their own account: everything runs on the **sender's token**.

One line to remember: **"An adapter interface plus a config-driven generic implementation, encrypted tokens with auto-refresh, single-use OAuth state, and receivers riding the sender's credential."**

## 2. How the flow works

**Connect an account (OAuth)**

1. App asks the backend for an auth URL for a provider. The backend checks the provider is active, builds the URL with a random `state` (stored for 5 minutes), and asks for offline access so it gets a refresh token.
2. The app opens the URL in an in-app browser session.
3. The provider redirects to the backend's **public** callback route.
4. The backend validates the `state` (single-use, deleted on use), exchanges the code for tokens, **requires a refresh token**, encrypts both tokens, fetches the provider user's profile, and saves the credential.
5. The callback returns a small HTML page that redirects to the app's deep link (`tripsquad://connectors/callback?status=connected`). A deep-link hook in the app then routes to the right screen.

**Link a folder to a group**

1. Sender lists their own folders (or creates one) using their own credential.
2. They connect a folder. The service checks group membership, checks there is only one connector per sender per group, verifies the token can access the folder, and creates the connector.
3. Every other group member gets default access automatically.

**Browse and download**

1. Authorize: caller is the sender or has an access row.
2. File list checks a **5-minute cache** first, otherwise refreshes the sender's token if needed and calls the provider, then caches the result.
3. Download streams the file from the provider to the client as an attachment.

**Upload**

1. Sender only. The file goes to the provider, and the cache for that connector is invalidated.

**Token refresh (on every provider call)**

- If the access token expires within 60 seconds, decrypt the refresh token, call the provider to refresh, re-encrypt, and save. Otherwise do nothing.

## 3. Where things live (for reference only)

- **Adapter layer:** interface, factory, generic REST adapter, Google Drive adapter, token service.
- **Security:** a crypto helper wrapping Postgres pgcrypto, and an OAuth state repository.
- **Service:** one large coordinator for all connector logic. Handler and routes map 15 endpoints.
- **Migrations:** 017 creates 5 tables, 018 seeds the Google Drive provider and its endpoint config.
- **Frontend:** a typed API service, a deep-link hook, and screens for cloud-storage settings, the media hub, a connect wizard, a file browser, and an access editor.

## 4. Tech and libraries (important ones)

- **Gin:** routing. Note the radix-tree constraint.
- **PostgreSQL** with **pgcrypto** (`PGP_SYM_ENCRYPT` / `PGP_SYM_DECRYPT`), JSONB, and `SELECT ... FOR UPDATE`.
- **net/http** only for provider calls, with no Google SDK.
- **OAuth 2.0 Authorization Code flow** with `state` and offline access (refresh tokens).
- **Frontend:** `expo-web-browser` for the OAuth session, `expo-linking` for deep links, and a React Native / Expo app. *(Confirm the exact versions before the interview.)*

## 5. Database design

- **oauth\_providers:** one row per provider. Holds `client_id`, the client secret, `auth_uri`, `token_uri`, scopes, and the **`endpoints_config` JSONB** that describes how to call the provider's API.
- **oauth\_states:** the CSRF `state`, provider, optional user ID (nullable because login uses it too), and an expiry. A background ticker purges expired rows.
- **user\_connector\_credentials:** encrypted access and refresh tokens, expiry, and the provider account's identity. `UNIQUE(user_id, provider_id)`, so one credential per user per provider, reused across groups.
- **media\_connectors:** links one credential and one folder to one group. `UNIQUE(group_id, sender_id)`, so one connector per sender per group.
- **media\_connector\_access:** one row per receiver with a `view` or `download` permission. `UNIQUE(connector_id, receiver_id)`.
- **media\_files\_cache:** cached file listings with `cache_expires_at`.

**Key idea:** credentials belong to the user, connectors bind a credential and folder to a group, and access rows control who in the group can see it.

## 6. Core concepts to be able to explain

- **OAuth 2.0 authorization code flow.** User approves at the provider, the provider redirects back with a one-time code, and the backend exchanges it for tokens. The client secret never reaches the app.
- **`state` parameter.** A random value stored server-side and checked on callback. It protects against CSRF and login-injection. Here it is single-use and consumed in a transaction with `FOR UPDATE`.
- **Access token vs refresh token.** The access token is short-lived and used on API calls. The refresh token is long-lived and used to get new access tokens. Offline access is needed to receive one.
- **Encryption at rest.** Tokens are encrypted in Postgres with pgcrypto, with the key coming from an environment variable (32 bytes as 64 hex characters).
- **Adapter pattern.** A common interface hides each provider's differences, so the rest of the app is provider-agnostic.
- **Factory + registry.** Custom adapters register themselves in `init()`. The factory returns a registered one or falls back to the generic adapter.
- **Config-driven integration.** The provider's endpoints, field mappings, and request templates live in JSONB, not code.
- **Read-through cache.** Check the cache first, call the provider on a miss, then store the result with a TTL. Invalidate on writes.
- **Race conditions on check-then-act.** Refresh-if-expired done by two requests at once can double-refresh.
- **Deep links.** A custom URL scheme that sends the user from the browser back to the app after OAuth.
- **Streaming.** Downloads pass the provider's stream straight through, with no full file in memory.
- **Gin radix routing.** Two different param names at the same path position cause a panic, so the connector routes are nested under `/by-id/:connectorId`.

## 7. Why this, not that (design decisions)

**Why an adapter interface?** So the service, handlers, and UI never know which provider they talk to. Adding Dropbox or OneDrive means a new adapter or a new config row, not changes across the app.

**Why a config-driven generic adapter on top?** Most REST storage APIs are similar: list, upload, download, with different paths and field names. Describing that in JSONB means a new provider needs no code or deploy. The limit is exotic flows, which is why Drive has a custom adapter.

**Why does Google Drive still need a custom adapter?** Its upload needs a special multipart format and its search queries need Google-specific escaping, which the generic config cannot express.

**Why net/http instead of Google's SDK?** The adapter must work for any provider with one interface. An SDK would tie the design to one vendor and add a heavy dependency.

**Why encrypt tokens in Postgres with pgcrypto?** Tokens are as sensitive as passwords. Encrypting them means a database leak or backup does not expose them. The key is kept outside the database.

**Why refresh tokens just in time (60 seconds before expiry)?** No background refresher is needed, and tokens are refreshed only when used. The 60 seconds covers clock drift and request latency.

**Why require a refresh token on connect?** Without one, access would die within an hour and the feature would silently break. It is better to fail at connect time.

**Why one credential per user per provider, reused across groups?** A user should authorize Google once, not once per group. Connectors then reference the credential.

**Why do receivers use the sender's token?** It is simple: receivers do not need a Google account, and folders are shared without changing Drive permissions. The cost is that availability depends on one person's connection, and a disconnect breaks the feature for everyone.

**Why a 5-minute cache for file listings?** It cuts provider API calls and latency. Five minutes is a freshness compromise, and uploads invalidate it.

**Why one table for the OAuth state and also the login flow?** Same concept (short-lived, single-use, tied to a flow), so one table and one purge job. That is why `user_id` is nullable.

**Why default-grant access to all members?** Sharing a folder with a group usually means "share with everyone". The sender can narrow it afterward.

## 8. Bugs and gaps, each with a fix

| Issue | Why it matters | Fix |
| --- | --- | --- |
| **XSS on the public callback page.** The `scheme` query parameter is inserted into HTML and a meta-refresh tag without proper escaping, using a hand-rolled encoder. | An attacker's crafted link runs JavaScript on the backend's origin, with no login needed. The most serious bug. | Use Go's `html/template` or `url.QueryEscape` plus HTML escaping, and allow-list the scheme value. |
| **Provider client secret stored in plaintext.** The column is named `client_secret_encrypted`, but the value is used directly with no decryption. | Secrets at rest are unprotected, and the name is misleading. | Encrypt on write and decrypt on read like the tokens, or load secrets from the environment. |
| **Token refresh has no concurrency guard.** Two parallel requests can both refresh. | Providers that rotate refresh tokens can invalidate one copy, breaking the credential until re-auth. | Wrap check-and-refresh in a row lock or `pg_advisory_xact_lock`, as the split-payment code already does. |
| **View permission is not enforced.** Any access row allows download. | `view` vs `download` is stored and editable but meaningless. | Check the permission level in the download path. |
| **Disconnect leaves connectors active.** The credential becomes inactive, but connectors stay on. | File calls fail later with a raw "credential not found" error. | Deactivate or flag connectors on disconnect, and return a clear "owner disconnected" error. |
| **Connect-folder is not transactional.** The connector is created, then default access is granted separately. | A failure in between leaves a connector with no receivers. | Do both in one transaction. |
| **`GetAccess` returns all rows to any member**, contradicting its own comment. | Leaks names and avatars of other receivers. | Return only the caller's row unless they are the sender. |
| **All download errors return 403 with the internal message.** | Wrong status codes and leaked internals. | Map errors properly (404, 502, 500) with generic messages. |
| **Missing membership check** on listing folders and creating folders. | Non-members can probe which folders are linked to a group. | Check membership first, like connect-folder does. |
| **Cache rows are never deleted.** | The table grows forever. | Add a periodic purge job. |
| **No upload limits, no retries or backoff, no download audit trail, no folder pagination.** | Abuse risk, flakiness on provider errors, no accountability. | Add size and type limits, retry with backoff, log downloads, handle page tokens. |

Fix priority: the XSS, the plaintext secret, the refresh race, then permission enforcement.

## 9. Most important interview questions

**Q1. Walk me through connecting Google Drive.** The app requests an auth URL. The backend stores a random single-use `state` and returns a Google URL with offline access. The user approves in a browser session, Google redirects to the backend callback, the backend validates and consumes the state, exchanges the code, encrypts the tokens, saves the credential, and redirects back into the app by deep link.

**Q2. Explain your adapter design.** A Go interface covers authentication, folders, and files. A factory returns a registered custom adapter for a provider, or falls back to a generic adapter driven by JSONB config. The rest of the code only knows the interface.

**Q3. How would you add Dropbox?** First try a database row with the right endpoints and field mappings. If auth or upload is unusual, write a small custom adapter and register it in `init()`.

**Q4. What is the `state` parameter for and how do you handle it?** It prevents CSRF on the callback. I store a random value with a short TTL and consume it exactly once, using a transaction with `SELECT ... FOR UPDATE` and a delete, so it cannot be replayed.

**Q5. How do you store and refresh tokens?** Both are encrypted with pgcrypto using a key from the environment. Before every provider call, a token service checks the expiry. If it is within 60 seconds, it uses the refresh token to get a new access token, re-encrypts, and saves it.

**Q6. What race condition exists in token refresh?** Two concurrent requests can both see an expired token and both refresh. If the provider rotates refresh tokens, one request gets an invalid token and the credential breaks. The fix is a lock around check-then-refresh, such as a Postgres advisory lock.

**Q7. What is the most serious security issue?** The public callback page builds HTML with an unescaped query parameter, which allows reflected XSS on my backend's origin. I would escape with a proper template library and allow-list the redirect scheme.

**Q8. Is the client secret protected?** Not properly. The column is named "encrypted" but the value is plaintext and used directly. Tokens are encrypted, but the secret should be too, or kept in environment configuration or a secrets manager.

**Q9. Why do receivers use the sender's token, and what are the downsides?** It keeps things simple: no per-user setup and no Drive permission changes. The downside is a single point of failure: if the sender disconnects or their token breaks, everyone loses access. I warn the sender of affected groups on disconnect.

**Q10. How does caching work and what are its limits?** Listings are cached for 5 minutes per connector, only for plain list requests (no search or page token). Uploads invalidate it. Expired rows are never deleted, and provider-side changes are only picked up after the TTL.

**Q11. How do you enforce who can access files?** The sender always can. Others need an access row. The sender controls the list, and receivers must be group members. The gap is that the `view` vs `download` level is stored but not enforced.

**Q12. Why do the routes use `/by-id/:connectorId`?** Gin's radix tree panics if two different param names appear at the same position, and `:provider` already occupies it. Nesting under a fixed segment avoids the conflict.

**Q13. How do downloads work without loading the file in memory?** The adapter returns a stream (reader plus name, type, and size), and the handler pipes it to the response with an attachment header.

**Q14. How would you make this production-ready?** Fix the XSS and secret handling, add a refresh lock, enforce permissions, make connect transactional, add upload limits, retries and backoff with circuit breaking, a cache purge job, download audit logging, and tests with a fake adapter.

**Q15. How would you test the adapter layer?** Unit-test the generic adapter against an `httptest` server with sample configs, test the token service with a fake adapter for the refresh paths (including concurrency), and integration-test the OAuth callback with a stub provider.

## 10. Quick-recall cheat sheet

- **Flow:** auth URL → provider consent → public callback → consume state → exchange code → encrypt and store → deep link to the app.
- **State TTL:** 5 minutes for connectors, single-use. A background ticker purges expired rows.
- **Token refresh:** when expiry is within 60 seconds. A refresh token is required at connect time.
- **Encryption:** pgcrypto, key from an environment variable (64 hex characters).
- **Uniqueness:** one credential per (user, provider). One connector per (group, sender). One access row per (connector, receiver).
- **Cache:** 5 minutes, only on plain listings, invalidated on upload.
- **Permissions:** sender can do everything. Receivers need an access row. Upload, update-access, and delete are sender-only.
- **Endpoints:** 15 in total, in three groups (account level, group level, `/by-id/:connectorId`).
- **Top flaws to volunteer:** callback XSS, plaintext client secret, refresh race, `view` permission not enforced.
- **Closing line:** *"The architecture is the strength: a clean interface with config-driven providers. The weaknesses are in the security details, and I know exactly which ones I would fix first: the callback escaping, the secret handling, and locking the token refresh."*
