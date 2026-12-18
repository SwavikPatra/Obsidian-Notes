# 02 — Auth & Authorization

**Purpose:** create accounts, issue JWTs, authenticate REST and WebSocket requests, and gate every group operation on membership. There is **no OAuth** in this project — username/password + JWT only.

*Code pointer (reference only): `app/user/service.py`, `app/user/handler.py`, `app/middleware/auth.py`, `app/user/routes.py`.*

## Where it fits

```
Signup / Login (public) ──> users table ──> JWT ──> stored in sessionStorage
                                                     │
                         ┌───────────────────────────┴──────────────────────┐
                         │ REST: Authorization: Bearer <jwt>                │
                         │ WS:   /ws/groups/:id?token=<jwt>                 │
                         └───────────────────────────┬──────────────────────┘
                                                     ▼
                              require_user → verified userID (str)
                                                     ▼
                                   memberships check (authorization)
```

## Flow

### A. Signup — `POST /api/auth/signup`

1. Body is validated into `SignupIn {user_name, email, password}` by Pydantic. Bad JSON / validation error → `400 {"error":"Error in input","err":...}`.
2. `UserService.signup` calls `UserRepo.user_exists` → `SELECT EXISTS(SELECT 1 FROM users WHERE username = $1)`, then `email_exists` for the email. Either hit → `DuplicateUserError`.
3. Password is hashed with `bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()`. The plaintext is never stored.
4. `UserRepo.create_user` runs `INSERT INTO users (email, username, password_hash) VALUES ($1,$2,$3)`; `id` and `created_at` come from DB defaults (`gen_random_uuid()`, `now()`). An `asyncpg.UniqueViolationError` is translated to `DuplicateUserError`.
5. Returns `201 {"Success":"User created successfully."}`. **No token is returned by signup** — the client immediately calls login.

### B. Login — `POST /api/auth/login`

6. Body binds to `LoginIn {user_name, password}`.
7. `UserRepo.get_by_username` runs `SELECT id, username, email, password_hash, created_at FROM users WHERE username = $1`.
8. `bcrypt.checkpw(password.encode(), stored_hash.encode())`. A missing user or a bad password both raise `InvalidCredentialsError("invalid credentials")` — no username enumeration.
9. `jwt.encode({"userID": str(user["id"]), "exp": now + 24*60*60}, secret, algorithm="HS256")`.
10. Returns `200 {"message":"Login successfull","token":"<jwt>"}`. (The spelling is part of the contract.)

### C. Client session

11. The login form toggles between signup and login. On success it calls `setSession(token, username)` and lifts the decoded session into React state.
12. Token and username are stored in **`sessionStorage`** (keys `chat.token`, `chat.username`) — tab-scoped, cleared when the tab closes. Older docs say localStorage; the code uses sessionStorage.
13. `getSession()` base64url-decodes the JWT payload *without verifying the signature* (the server does that with PyJWT), checks `exp * 1000 <= Date.now()`, and returns `{token, userId, username}`. An expired token is treated as no session.
14. Every REST call adds `Authorization: Bearer <token>` through `authHeaders()`. A `401` response clears the session and triggers the global `onUnauthorized` handler, which returns the app to the login screen.

### D. Authentication (who are you?)

15. **REST:** the `require_user` dependency reads the `Authorization` header; if it starts with `Bearer `, it strips the prefix, otherwise it falls back to `?token=`. With neither it raises `HTTPException(401, "missing bearer token")`.
16. `parse_token` calls `jwt.decode(token, secret, algorithms=["HS256"])`, requires a non-empty string `userID` claim, and validates it with `uuid.UUID(user_id)`. Any `PyJWTError`, `ValueError` or `TypeError` → `401 invalid token`.
17. **WebSocket:** browsers cannot set headers on the handshake, so `app/ws/handler.py` calls the same `parse_token` on `?token=` itself and closes with code `4401` if it fails. Same parser, same claim rules. Tradeoff: query strings commonly land in access logs.

### E. Authorization (may you do this?)

18. Group and REST-message routes depend on `require_user`. Inside each handler the service checks group existence then `memberships`: `NotMemberError → 403`, `GroupNotFoundError → 404`.
19. This gate covers: group detail, history, add-member, leave, and `POST /api/message/:id`. Listing groups is naturally scoped by `WHERE m.user_id = $1` (`by_user`), and the discover list uses `NOT EXISTS` for groups not yet joined (`available`).
20. Join is special: you call it precisely because you are not a member yet. `GroupHandler.join` checks group existence → `404`, then calls `GroupRepo.join` with `ON CONFLICT DO NOTHING` — idempotent, so double-clicking Join is harmless.
21. `GET /api/auth/me` is a test/echo route that returns the verified `user_id`.

### F. WebSocket authorization

22. Before `websocket.accept()`, one query (`GroupRepo.member_info`) joins `memberships` to `users` to get both membership and username. A non-member gets close code `4403` instead of a socket that opens but receives nothing; a bad group UUID gets `4400`.
23. The username is stored on the `Client` and later used in typing frames and the `sender_name` field of message frames.

Reference-only token payload:

```json
{ "userID": "9f0c...uuid", "exp": 1780000000 }
```

## Key points

- **`userID` from the verified JWT is the only identity source.** `sender_id` is never taken from a client request body.
- **One parser, two transports.** `parse_token` is shared by the REST dependency and the WS handler; identical validation rules, different failure signaling (HTTP 401 vs close 4401).
- **`password_hash` is never serialized** — the Pydantic `User` model has no such field.
- **Error messages for login are deliberately identical** for "no such user" and "wrong password".
- **No refresh token, no revocation list.** Tokens live 24h; logout is client-side session clearing only.
- **Two checks are always required:** authentication (token) and authorization (`memberships`).
- **409 is the duplicate signal** at signup; the Go version returned 400 in some paths — the Python handler maps `DuplicateUserError` to 409.

## Middleware comparison

| | `require_user` (REST) | `parse_token` (WS) |
|---|---|---|
| Token source | `Authorization: Bearer ...` or `?token=...` | `?token=...` only |
| Used by | `/api/group/*`, `/api/message/*`, `/api/auth/me` | `/ws/groups/:id` |
| Why | Standard for REST, query fallback for tests/upgrade | Browsers can't set headers on WS handshake |
| Downside | None significant | Token can appear in access logs |
| Result | `str` userID injected by `Depends` | `str` userID, or close 4401 |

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
| `GET /api/auth/me` | yes | no | 401 |
| `GET /ws/groups/:id` | query token | yes, **before accept** | 4401 / 4403 |

## Worked example

Alice signs up (`lt_alice`) → bcrypt hash stored in `users` → login returns a JWT with `userID=<alice-uuid>` → browser stores it in `sessionStorage` → `GET /api/group/?available=true` sends the Bearer token → `GroupRepo.available` filters with `NOT EXISTS` → Alice clicks Join on group G → `INSERT INTO memberships ... ON CONFLICT DO NOTHING` → `GET /api/group/G/messages` now passes the membership check → `GET /ws/groups/G?token=...` passes both checks and is accepted. Bob, who never joined G, gets `403` on the history call and close code `4403` on the WS upgrade.

## Topics explained

**JWT / HS256 in detail.** A JWT is `base64url(header).base64url(payload).base64url(signature)`. With HS256 the signature is `HMAC-SHA256(header.payload, secret)`. PyJWT recomputes it with the same secret; any changed claim breaks it. Verifying the *algorithm* matters: without `algorithms=["HS256"]`, an attacker could submit `alg: none` or swap an HMAC token for an asymmetric one and trick verification.

**bcrypt vs plain hashes.** SHA-256 is fast — an attacker with a leaked table can try billions of guesses per second. bcrypt is salted and intentionally slow/costly, so each guess is expensive. You cannot decrypt a bcrypt hash; you can only hash a candidate and compare (`bcrypt.checkpw`).

**Authentication vs authorization.** Authentication answers "who are you?" (JWT). Authorization answers "may you access this specific group?" (`memberships`). A system with only the first would let any logged-in user read any group's history. The membership gate is repeated on every per-group route, not just at login.

**Why check membership before the WS upgrade?** Once the server calls `websocket.accept()`, it can no longer return a normal HTTP error. Checking first turns a non-member into a clean WebSocket close (`4403`); doing it after upgrade would leave a socket that silently receives nothing and confuses the client. The same query also fetches the username, avoiding a second DB round-trip.

**Why UUIDs?** Predictable integer IDs invite enumeration and make it easy to guess other groups' IDs. UUIDv4 is opaque; combined with the membership check it makes "guess a group ID" impractical. The Python port also parses group path segments with `uuid.UUID` (`parse_group_id`) and rejects invalid ones with 400.

**Idempotency.** `ON CONFLICT DO NOTHING` on the composite primary key (`group_id`, `user_id`) means repeated Join requests are safe, which matters because users double-click and clients retry.

**sessionStorage vs localStorage.** `sessionStorage` is per-tab and disappears when the tab closes; `localStorage` survives restarts and is shared across tabs. The code chooses the former, so a new tab requires signing in again.

## Failure modes

| Situation | Behavior |
|---|---|
| Duplicate username/email | Signup → `409`; service checks first, DB unique constraints back it up |
| Wrong password / unknown user | Same generic `invalid credentials` `401` |
| Missing token | `401 missing bearer token`; WS closes with `4401` |
| Tampered or expired JWT | `401 invalid token`; WS closes with `4401` |
| Invalid group UUID | REST `400 invalid group id`; WS close `4400` |
| Non-member accesses group | `403 not a member of this group` |
| Non-member opens WS | Close `4403` before `accept()` |
| Token expires mid-chat | Next REST call gets 401 → UI logs out; socket remains until it closes |
| Double-click Join | Harmless due to `ON CONFLICT DO NOTHING` |
| Redis unavailable | Auth/group REST unaffected; only live delivery and presence degrade |

## Summary

Signup bcrypt-hashes a password into `users`; login verifies it and signs an HS256 JWT with `userID` + 24h `exp`. The browser keeps it in `sessionStorage` and sends it as a Bearer header for REST or `?token=` for the WS handshake. Both paths validate through `parse_token`; REST injects the verified UUID via `require_user`, WS closes with 4401/4403 before `accept()` and reuses the membership query to fetch the username. Every group operation then checks `memberships`. Identity always comes from the token, never the client body. No OAuth, no refresh tokens, no server-side revocation.

## Possible interview questions

1. Is there OAuth in this project? *Cue: no — username/password + JWT only.*
2. What claims are in the JWT and what is the lifetime? *Cue: `userID` UUID, `exp` 24h, HS256 via PyJWT.*
3. Why does WS use a query token instead of Bearer? *Cue: browsers can't set handshake headers; risk is log leakage.*
4. Why check the JWT signing algorithm? *Cue: algorithm-confusion / `alg: none` attacks; pass `algorithms=["HS256"]`.*
5. Where does `sender_id` come from when saving a message? *Cue: verified JWT claim via `require_user` / `parse_token`.*
6. How do you stop a user reading another group's history? *Cue: `memberships` gate on every group route → 403.*
7. Why check membership before upgrading the socket? *Cue: can't send HTTP errors after accept; also fetch username in one query.*
8. bcrypt vs SHA-256? *Cue: salted, slow, comparison-only via `checkpw`.*
9. Why are UUIDs used instead of integer IDs? *Cue: opaque, non-enumerable; also validated with `uuid.UUID`.*
10. What happens when the token expires? *Cue: 401 → clear session → login screen.*
11. How is double-join handled? *Cue: `ON CONFLICT DO NOTHING` on composite PK.*
12. What's the security tradeoff of sessionStorage? *Cue: tab-scoped and cleared on tab close; also no XSS protection beyond not using localStorage.*
