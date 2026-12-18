# 02 — Auth & Authorization

**Purpose:** create accounts, issue JWTs, authenticate REST and WebSocket requests, and gate every group operation on membership. There is **no OAuth** in this project — username/password + JWT only.

*Code pointer (reference only): `internal/user/service.go`, `internal/middleware/auth.go`.*

## Where it fits

```
Signup / Login (public) ──> users table ──> JWT ──> stored in sessionStorage
                                                    │
                        ┌───────────────────────────┴──────────────────────┐
                        │ REST: Authorization: Bearer <jwt>                │
                        │ WS:   /ws/groups/:id?token=<jwt>                 │
                        └───────────────────────────┬──────────────────────┘
                                                    ▼
                                  auth middleware → userID in context
                                                    ▼
                                  memberships check (authorization)
```

## Flow

### A. Signup — `POST /api/auth/signup`

1. Body binds to `{user_name, email, password}`. Bad JSON → `400`.
2. Service calls `SELECT EXISTS(SELECT 1 FROM users WHERE username = $1)`. If a row exists, signup is rejected.
3. Password is hashed with bcrypt (`GenerateFromPassword`, default cost). The plaintext is never stored.
4. `INSERT INTO users (email, username, password_hash) VALUES ($1,$2,$3)`; `id` and `created_at` come from DB defaults (`gen_random_uuid()`, `now()`).
5. Returns `201`. **No token is returned by signup** — the client immediately calls login.

### B. Login — `POST /api/auth/login`

6. Body binds to `{user_name, password}`.
7. `SELECT id, username, email, password_hash, created_at FROM users WHERE username = $1`.
8. `bcrypt.CompareHashAndPassword(hash, plaintext)`. A missing user or bad password both become the same generic `invalid credentials` error — no username enumeration.
9. Parse the UUID user id and sign an HS256 JWT with claims `userID` (UUID string) and `exp` (now + 24h).
10. Returns `200 {"message":"Login successfull","token":"<jwt>"}`.

### C. Client session

11. The login form toggles between signup and login. On success it calls `setSession(token, username)` and lifts the decoded session into React state.
12. Token and username are stored in **`sessionStorage`** (keys `chat.token`, `chat.username`) — tab-scoped, cleared when the tab closes. Older docs say localStorage; the code uses sessionStorage.
13. `getSession()` base64url-decodes the JWT payload *without verifying the signature* (the server does that), checks `exp * 1000 <= Date.now()`, and returns `{token, userId, username}`. An expired token is treated as no session.
14. Every REST call adds `Authorization: Bearer <token>` through `authHeaders()`. A `401` response clears the session and triggers the global `onUnauthorized` handler, which returns the app to the login screen.

### D. Authentication (who are you?)

15. **REST:** the `Auth` middleware requires the `Bearer ` prefix, calls the shared token parser, validates HMAC method + signature + claims, parses `userID` as a UUID, stores it in the Gin context as `userID`, then continues. Anything else → `401`.
16. **WebSocket:** browsers cannot set headers on the handshake, so the WS route uses `AuthQuery`, which reads `?token=` from the URL. Same parser, same context value. Tradeoff: query strings commonly land in access logs.

### E. Authorization (may you do this?)

17. Group and REST-message routes sit behind the Bearer middleware. Inside each handler a helper resolves the user from context and queries `memberships (group_id, user_id)`. Failures: `ErrNotMember → 403`, `ErrGroupNotFound → 404`, anything else → `500`.
18. This gate covers: group detail, history, add-member, leave, and `POST /api/message/:id`. Listing groups is naturally scoped by `WHERE m.user_id = $1`, and the discover list uses `NOT EXISTS` for groups not yet joined.
19. Join is special: you call it precisely because you are not a member yet. It checks that the group exists, then inserts into `memberships` with `ON CONFLICT DO NOTHING` — idempotent, so double-clicking Join is harmless.

### F. WebSocket authorization

20. Before upgrading, one query joins `memberships` to `users` to get both membership and username. A non-member gets a plain `403` instead of a socket that opens but receives nothing.
21. The username is stored on the connection and later used in typing frames and presence-related frames.

Reference-only token payload:

```json
{ "userID": "9f0c...uuid", "exp": 1780000000 }
```

## Key points

- **`userID` from the verified JWT is the only identity source.** `sender_id` is never taken from a client request body.
- **One parser, two transports.** Header for REST, query for WS; identical validation rules.
- **`password_hash` is never serialized** — the model excludes it from JSON.
- **Error messages for login are deliberately identical** for "no such user" and "wrong password".
- **No refresh token, no revocation list.** Tokens live 24h; logout is client-side session clearing only.
- **Two checks are always required:** authentication (token) and authorization (`memberships`).

## Middleware comparison

| | `Auth` | `AuthQuery` |
|---|---|---|
| Token source | `Authorization: Bearer ...` | `?token=...` |
| Used by | `/api/group/*`, `/api/message/*` | `/ws/groups/:id` |
| Why | Standard for REST | Browsers can't set headers on WS handshake |
| Downside | None significant | Token can appear in access logs |
| Result | `c.Set("userID", uuid)` | Same |

## Authorization matrix

| Endpoint | Token required | `memberships` check | Failure |
|---|---|---|---|
| `GET /api/group/` | yes | implicit (filter by user) | 401 |
| `GET /api/group/?available=true` | yes | implicit (`NOT EXISTS`) | 401 |
| `POST /api/group/` | yes | no — creator is added | 401 |
| `GET /api/group/:id` | yes | yes | 403 / 404 |
| `GET /api/group/:id/messages` | yes | yes | 403 / 404 |
| `POST /api/group/:id/join` | yes | group existence only | 404 |
| `POST /api/group/:id/members` | yes | yes | 403 |
| `DELETE /api/group/:id/members/me` | yes | yes | 403 |
| `POST /api/message/:id` | yes | yes | 403 |
| `GET /ws/groups/:id` | query token | yes, **before upgrade** | 401 / 403 / 404 |

## Worked example

Alice signs up (`lt_alice`) → bcrypt hash stored in `users` → login returns a JWT with `userID=<alice-uuid>` → browser stores it in `sessionStorage` → `GET /api/group/?available=true` sends the Bearer token → server parses it, filters `NOT EXISTS` memberships → Alice clicks Join on group G → `INSERT INTO memberships ... ON CONFLICT DO NOTHING` → `GET /api/group/G/messages` now passes the membership check → `GET /ws/groups/G?token=...` passes both checks and upgrades the socket. Bob, who never joined G, gets `403` on the history call and `403` on the WS upgrade.

## Topics explained

**JWT / HS256 in detail.** A JWT is `base64url(header).base64url(payload).base64url(signature)`. With HS256 the signature is `HMAC-SHA256(header.payload, secret)`. The server recomputes it with the same secret; any changed claim breaks it. Verifying the *algorithm* matters: without that check an attacker could submit `alg: none` or swap an HMAC token for an asymmetric one and trick verification.

**bcrypt vs plain hashes.** SHA-256 is fast — an attacker with a leaked table can try billions of guesses per second. bcrypt is salted and intentionally slow/costly, so each guess is expensive. You cannot decrypt a bcrypt hash; you can only hash a candidate and compare.

**Authentication vs authorization.** Authentication answers "who are you?" (JWT). Authorization answers "may you access this specific group?" (`memberships`). A system with only the first would let any logged-in user read any group's history. The membership gate is repeated on every per-group route, not just at login.

**Why check membership before the WS upgrade?** Once the server replies `101 Switching Protocols`, it can no longer return a normal HTTP error. Checking first turns a non-member into a clean `403`; doing it after upgrade would leave a socket that silently receives nothing and confuses the client. The same query also fetches the username, avoiding a second DB round-trip.

**Why UUIDs?** Predictable integer IDs invite enumeration and make it easy to guess other groups' IDs. UUIDv4 is opaque; combined with the membership check it makes "guess a group ID" impractical.

**Idempotency.** `ON CONFLICT DO NOTHING` on the composite primary key (`group_id`, `user_id`) means repeated Join requests are safe, which matters because users double-click and clients retry.

**sessionStorage vs localStorage.** `sessionStorage` is per-tab and disappears when the tab closes; `localStorage` survives restarts and is shared across tabs. The code chooses the former, so a new tab requires signing in again.

## Failure modes

| Situation | Behavior |
|---|---|
| Duplicate username/email | Signup rejected (username checked in service; DB unique constraints back it up) |
| Wrong password / unknown user | Same generic `invalid credentials` error |
| Missing `Bearer ` prefix | `401 missing bearer token` |
| Tampered or expired JWT | `401 invalid token` |
| Token in WS query | Works, but may be logged by proxies |
| Non-member accesses group | `403 not a member of this group` |
| Non-member opens WS | `403` returned before upgrade |
| Token expires mid-chat | Next REST call gets 401 → UI logs out; socket remains until it closes |
| Double-click Join | Harmless due to `ON CONFLICT DO NOTHING` |

## Summary

Signup bcrypt-hashes a password into `users`; login verifies it and signs an HS256 JWT with `userID` + 24h `exp`. The browser keeps it in `sessionStorage` and sends it as a Bearer header for REST or `?token=` for the WS handshake. Both paths validate through one parser and set a verified UUID in the request context. Every group operation then checks `memberships`; the WebSocket checks before upgrading and reuses the same query to fetch the username. Identity always comes from the token, never the client body. No OAuth, no refresh tokens, no server-side revocation.

## Possible interview questions

1. Is there OAuth in this project? *Cue: no — username/password + JWT only.*
2. What claims are in the JWT and what is the lifetime? *Cue: `userID` UUID, `exp` 24h, HS256.*
3. Why does WS use a query token instead of Bearer? *Cue: browsers can't set handshake headers; risk is log leakage.*
4. Why check the JWT signing algorithm? *Cue: algorithm-confusion / `alg: none` attacks.*
5. Where does `sender_id` come from when saving a message? *Cue: verified JWT claim in context.*
6. How do you stop a user reading another group's history? *Cue: `memberships` gate on every group route → 403.*
7. Why check membership before upgrading the socket? *Cue: can't send HTTP errors after 101; also fetch username in one query.*
8. bcrypt vs SHA-256? *Cue: salted, slow, comparison-only.*
9. Why are UUIDs used instead of integer IDs? *Cue: opaque, non-enumerable.*
10. What happens when the token expires? *Cue: 401 → clear session → login screen.*
11. How is double-join handled? *Cue: `ON CONFLICT DO NOTHING` on composite PK.*
12. What's the security tradeoff of sessionStorage? *Cue: tab-scoped and cleared on tab close; also no XSS protection beyond not using localStorage.*
