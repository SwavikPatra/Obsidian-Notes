# Auth and OAuth: First-Read Note (TripSquad)

> [!abstract] What this is A note you can read top to bottom and come away understanding the whole auth system, including every step of the Google login, without asking anyone. Sections 1-4 cover passwords, tokens and sessions. Sections 5-8 are OAuth in depth (the part worth reading slowly). Sections 9-14 cover identity, storage, trade-offs and weaknesses. Section 15 is the Q&A.

> [!quote] Pitch (say this first) "Two login methods, email/password and Google, both ending in the **same token pair**: a **15-minute HS256 access JWT** and a **rotating, opaque refresh token** (hashed in the DB, 30 days, reuse detection revokes the whole token family). A global **default-deny middleware** protects every route that isn't on a public allowlist.
> 
> Logout revokes the refresh-token families, so a stolen session can't be renewed. Google login uses **authorization code + PKCE + state + nonce** and validates the ID token claims. **No auth token travels in the login redirect URL**: the backend hands the app a 2-minute, single-use session code, **bound to the app's own PKCE verifier**, which the app exchanges for the token pair.
> 
> On web the tokens live in **HttpOnly cookies**; on native the refresh token is in SecureStore. I also block an **account-takeover** case: if a Google email matches an existing password account, I refuse to auto-link."

**Keywords:** token pair · default-deny · refresh rotation · reuse detection · authorization code · PKCE · state · nonce · session code · HttpOnly

---

## 1. The big picture (read this before anything else)

Whichever way you log in, you end up holding the same two things, the **token pair**:

- **Access token**: a signed JWT, valid 15 minutes. You attach it to every API request.
- **Refresh token**: a random string, valid 30 days, stored hashed in my database. You use it only to get a new access token when the old one expires.

The rest of the app never knows whether you logged in with a password or Google. That's deliberate: one door out, many doors in.

**Google login has two separate handoffs.** Mixing them up is the most common confusion, so name them now:

||Between|Job|Mechanism|
|---|---|---|---|
|**Layer 1**|Google ↔ my backend|Prove who the user is|OAuth 2.0 / OIDC authorization code flow|
|**Layer 2**|My backend ↔ my app|Get the result into the app safely|A short-lived single-use "session code"|

Why two layers? On mobile, the user logs in inside the **system browser**, but the result is needed by the **native app**. The browser and the app share no cookies and no storage. The only bridge is a deep link (`tripsquad://...`), and a deep link is a leaky channel. So the backend can't just pass tokens across; it passes a throwaway ticket instead.

> [!tip] Analogy to hold onto Google is the passport office. My backend is the hotel front desk: it checks your passport (layer 1), then issues its own room key (the token pair). Getting that key up to your room across a lobby full of strangers is layer 2: the desk doesn't hand the key over loudly, it gives you a one-time claim slip that only works for you.

---

## 2. Password authentication basics

- **Hashing vs encryption:** hashing is one-way (you can verify, never recover). Encryption is reversible. Passwords are hashed, never encrypted.
- **Salt:** a random per-user value mixed into the hash. The same password produces different hashes for different users, which kills precomputed rainbow tables and hides duplicate passwords.
- **Pepper:** a secret kept _outside_ the DB (env var or HSM). It helps if only the DB leaks. It supplements salt, never replaces it.
- **Why bcrypt, not SHA-256:** SHA-256 is built to be fast, so a GPU can try billions of guesses a second. bcrypt is deliberately slow, salted and adaptive (raise the cost as hardware improves). Mine uses the library default, cost 10, meaning 2^10 rounds. Only the first 72 bytes of the password count. Modern alternatives: **argon2id** (memory-hard, the current default recommendation) and scrypt.
- **Brute force vs credential stuffing:** brute force = many guesses against one account. Credential stuffing = email/password pairs leaked from _other_ sites, tried across many accounts. Defenses: rate limits, breached-password checks, 2FA.
- **Generic errors:** wrong email and wrong password both return the same 401, so attackers can't discover which emails are registered. Also keep _timing_ similar: do a dummy bcrypt compare for unknown users, or response time leaks the answer.
- **Password reset design (what a good one looks like):** random single-use token (at least 128 bits), store only its **hash**, short expiry (15-60 min), invalidate on use, revoke existing sessions after a reset, and respond identically whether or not the email exists.
- **Email verification:** a single-use link before you trust an email address. Important before ever linking accounts.

```python
# Reset token: email the raw token, store only its hash.
raw = secrets.token_urlsafe(32)                      # 256 bits, goes in the email link
stored = hashlib.sha256(raw.encode()).hexdigest()    # DB leak != usable tokens
# A fast hash is fine HERE: the token is high-entropy, unlike a human password.
```

**TripSquad signup/signin:** signup validates the username (3-20 chars, lowercase letters/digits/underscore), checks email and username uniqueness (409 if taken), hashes with bcrypt, inserts the user, and returns the token pair. Signin finds the user, compares with bcrypt, and returns the pair, with the same generic 401 for every failure.

---

## 3. The access token: JWT

A JWT is `header.payload.signature`, each part base64url-encoded. The signature is `HMAC_SHA256(header.payload, secret)`. Edit the payload and the signature no longer matches, so verification fails.

- The payload is **readable, not encrypted**. Never put secrets in it.
- It is **stateless**: verifying needs only the secret, no DB lookup. That's why it's fast, and also why revoking one is hard (nothing on the server says "this one is cancelled").
- Mine lives **15 minutes** and carries `user_id, email, exp, iat, nbf, iss=tripsquad, sub, jti`.

**HS256 vs RS256:** HS256 uses one shared secret to both sign and verify, which is fine for a single backend. RS256 signs with a private key and verifies with a public key (published as JWKS), which suits many services. My key-lookup function rejects any non-HMAC algorithm, which blocks the `alg: none` trick and algorithm-confusion attacks.

**Sessions vs JWT:**

||Server sessions|JWT|
|---|---|---|
|State lives|On the server (shared store)|In the token, on the client|
|Revoke|Easy (delete the session)|Hard|
|Scale|Needs a shared store|Easy|
|**Mine**|A hybrid: short stateless JWT **plus** refresh tokens in the DB||

**How every request is checked:**

```text
CORS (origin allowlist) → Logger → AuthMiddleware (global) → ActivityMiddleware → handler

AuthMiddleware:
  route in the public allowlist?  → let it through
  token from Authorization: Bearer (native) or the HttpOnly cookie (web)
  missing or malformed            → 401
  signature + expiry check (no DB lookup) → fail: 401, ok: put user_id/email in context
```

The public list is keyed `"METHOD /route-template"`. Anything _not_ on it is protected. That's **default-deny**: forgetting to protect a route is impossible (it's protected by default), while forgetting to unprotect one shows up immediately as a 401. Default-allow fails the dangerous way.

---

## 4. Refresh tokens: how logout really works

A pure JWT can't be revoked, because the server keeps no record of it. So there are three ways to get revocation:

- **Short access token + refresh token in the DB (what I built).** Logging out revokes the refresh token. Worst case, an already-issued access token keeps working until it expires (15 minutes).
- **`jti` denylist.** Store the ID of every revoked token (Redis with a TTL, or a table). Revokes one token instantly but costs a lookup on every request. I built this first, then dropped it.
- **`tokens_valid_after` on the user.** Reject any token whose `iat` is older. Instant revoke-everything with one cached lookup per request. Not built; it's the fix for the 15-minute gap.

**My refresh token design:**

- **Opaque random, not a JWT.** 32 bytes from `crypto/rand`, base64url-encoded. It must be revocable, so it needs a DB row anyway; making it a JWT would add nothing.
- **Stored hashed.** Only the SHA-256 hex goes in the DB. The raw token is shown to the client once. A DB leak therefore hands out no working sessions. (A fast hash is fine because the token is 256 bits of randomness, not a guessable password.)
- **Rotation.** Every refresh revokes the presented row, inserts a successor (same `family_id`, fresh 30-day expiry) and mints a new access JWT. A family is one login chain.
- **Reuse detection.** If an already-used or expired token is presented, someone copied it. I revoke every live token in that family and return 401. The thief and the real user both get kicked out, and the real user logs in again. Annoying, but safe.
- **Row lock.** The lookup is `SELECT ... FOR UPDATE`, so two simultaneous refreshes of one token can't both win.

```python
row = select_for_update(token_hash=sha256(raw))        # lock: no concurrent double-spend
if row.revoked or row.expired:
    revoke_family(row.family_id); raise Unauthorized   # replay => assume theft, kill the chain
revoke(row); new = insert(family_id=row.family_id)     # old dies, successor lives
```

**Logout:** always returns 200 and always clears cookies. If a valid access JWT is present, it revokes **all** of the user's refresh families (every device). Otherwise, if a refresh token is given, it revokes just that family (this device). Either way, an access JWT already issued stays valid until its 15 minutes run out. A purge job deletes expired refresh rows.

---

## 5. OAuth and OIDC from scratch

### 5.1 The problem OAuth solves

Before OAuth, a site that wanted your Google data asked for your Google _password_. That's absurd: it gets full access, forever, and you can only revoke it by changing the password. OAuth replaces it with a **limited key**: the user approves specific permissions on Google's own page, and the app receives a token that can do only that, and can be revoked.

### 5.2 OAuth vs OIDC

- **OAuth 2.0 = authorization** ("this key card opens the gym and the pool, but not the vault").
- **OIDC (OpenID Connect) = authentication on top of OAuth** ("here is an ID card saying who this person is"). It adds the **ID token**, a signed JWT with claims about the user. "Sign in with Google" is OIDC; the `openid` scope is what asks for it.
- TripSquad uses **OIDC for login** and **plain OAuth for the Drive connector**.
- Google's ID token is **not** my session token. I verify it once, extract the identity, then issue my _own_ token pair. Google's tokens never leave the backend.

### 5.3 The cast

|Actor|In TripSquad|OAuth name|
|---|---|---|
|The person|End user|Resource owner|
|The app|Expo app (mobile or web)|Not the OAuth client here, just the UI|
|**My backend**|Go server|**The OAuth client** (it holds the secret and talks to Google)|
|Google|accounts.google.com|Authorization server + identity provider|

A key design choice: the **backend** is the OAuth client, not the app. So the app never holds any OAuth secrets, and Google's tokens never touch the device.

### 5.4 Vocabulary you'll meet

|Term|What it is|
|---|---|
|`client_id`|Public ID of my app, registered with Google|
|`client_secret`|Private password of my backend, only used server-to-server|
|`redirect_uri`|Where Google sends the browser after login. Must exactly match what's registered|
|`scope`|What I'm asking for. For login: `openid email profile`|
|`code`|Short-lived, single-use voucher Google gives the browser. Worthless without the secret|
|`state`|Random value I generate, to tie the callback to the request I started|
|`nonce`|Random value I generate that Google embeds inside the ID token|
|`code_challenge` / `code_verifier`|The two halves of PKCE (section 7)|
|ID token|Signed JWT from Google: who the user is|

### 5.5 Front channel vs back channel

- **Front channel:** anything passing through the user's browser: URLs, redirects. Visible, loggable, interceptable. Treat as hostile.
- **Back channel:** server-to-server HTTPS. Safe.

The golden rule of the authorization code flow: **only a worthless, short-lived `code` goes through the front channel; the valuable tokens only travel over the back channel.** The old "implicit flow" put tokens in the URL, which is why it's deprecated.

---

## 6. Google login, step by step (layer 1, then layer 2)

```mermaid
sequenceDiagram
    participant App
    participant Browser
    participant Backend
    participant Google
    App->>Backend: POST /auth/google/url
    Backend-->>App: auth_url (state, nonce, PKCE challenge inside)
    App->>Browser: open auth_url
    Browser->>Google: user logs in and consents
    Google-->>Browser: 302 to /auth/google/callback?code&state
    Browser->>Backend: GET /auth/google/callback?code&state
    Backend->>Google: POST /token (code, client_secret, code_verifier)
    Google-->>Backend: id_token
    Backend-->>Browser: session code (redirect or deep link)
    Browser->>App: tripsquad://auth-callback?code=ticket
    App->>Backend: POST /auth/google/exchange (code, code_verifier)
    Backend-->>App: access + refresh tokens
```

**Step 1. The app asks the backend for a login URL** (`POST /auth/google/url`, public route). There are **two separate PKCE pairs** in this flow, so keep them apart:

- **The app's pair (for layer 2).** Before calling, the app generates its own verifier + S256 challenge and keeps the verifier (`sessionStorage` on web, AsyncStorage on native). It sends only the **challenge** in the request body (`code_challenge`).
- **The backend's pair (for the Google leg).** The backend generates its own verifier + challenge for talking to Google.

The backend also generates a random `state` and `nonce`. It stores everything in `oauth_states` (valid 10 minutes), keyed by `state`: nonce, its own verifier, and the app's challenge (`client_code_challenge`). Then it builds Google's URL containing `client_id`, `redirect_uri`, `scope`, `state`, `nonce` and _its own_ `code_challenge`, and returns it. _Why server-side:_ the secrets and checks stay out of the app. _If skipped:_ nothing to verify against later.

**Step 2. The app opens that URL in a browser.** Web: same tab (`window.location.href`), with the app's verifier waiting in `sessionStorage`. Native: `openBrowserAsync` (the verifier waits in AsyncStorage), and its return value is ignored on purpose (the deep link is the only path in; reading the result as well caused a double-exchange bug).

**Step 3. The user logs in on Google's page and consents.** My app never sees the password. This is the whole point of OAuth.

**Step 4. Google redirects the browser to my callback** with `?code=...&state=...`. This is the _only_ inbound call from Google, and it carries only the code, not tokens.

**Step 5. The backend consumes the state.** It looks up the `state` row with `SELECT ... FOR UPDATE` and deletes it in the same transaction. The lock means two simultaneous callbacks can't both use it; the delete makes it single-use. An unknown or expired state is rejected. _Why:_ this proves the callback belongs to a login _I_ started. _If skipped:_ login CSRF (the attacker logs you into _their_ account).

**Step 6. The backend swaps the code for tokens (back channel).** It POSTs to Google's token endpoint with the `code`, its `client_secret` and the PKCE `code_verifier`. Google hashes the verifier, compares it with the challenge from step 1, and replies with the ID token (response body, over HTTPS). Google never "calls" the backend with tokens; the backend asks, Google answers in the same HTTP response. _Why the secret:_ only my server can redeem the code. _Why the verifier:_ even a stolen code is useless to someone who didn't start the flow.

**Step 7. The backend verifies the ID token.**

|Claim|Check|Stops|
|---|---|---|
|signature|Google's `tokeninfo` endpoint confirms it|Forged tokens|
|`iss`|It's Google|A token from the wrong issuer|
|`aud`|It's my client ID|A token minted for _another_ app|
|`exp`|Not expired|Stale tokens|
|`sub`, `email`|Both must be non-empty; `sub` becomes the identity|Incomplete tokens|
|`email_verified`|The user owns that email|Claiming someone else's address|
|`nonce`|Matches what I stored|Replay of a genuine token from another login|

The signature check is delegated to Google: the backend calls Google's `tokeninfo` endpoint with the ID token (an extra network hop per login; production would verify locally against cached JWKS).

**Step 8. The backend decides who this is** (`resolveUser`, section 9), then creates a **session code** (layer 2 begins). The app's challenge is copied from the state row onto the new code row, which is what binds the ticket to the app.

**Step 9. The result reaches the app.** Web: `302` to `/auth-callback?status=success&code=...` on the frontend. Native: the backend serves a small HTML page that opens `tripsquad://auth-callback?status=success&code=...`, and the OS launches the app.

**Step 10. The app exchanges the session code** (`POST /auth/google/exchange`, public) together with its PKCE verifier. The backend checks the verifier, atomically consumes the code, and returns the token pair (plus cookies on web). The callback screen uses a `useRef` flag so the exchange happens **once** even if React re-runs the effect, because the code is single-use.

Google's own access token is **thrown away**. I mint my own pair.

---

## 7. The three checks: state, PKCE, nonce

They sound similar and protect three different things. Learn them as a table of "what attack does this stop?":

||Protects|Checked where|Attack it stops|
|---|---|---|---|
|**state**|The callback _request_|My callback compares URL value to stored value|**Login CSRF**: an attacker makes your browser finish _their_ login, so you end up signed into their account|
|**PKCE**|The code _exchange_|Google hashes the verifier and compares to the challenge|**Code theft**: someone intercepts the `code` and redeems it|
|**nonce**|The ID _token_|The `nonce` claim inside the signed token vs my stored value|**Token replay**: a genuine ID token from one login reused in another|

Memory trick: **state guards the door (the request), nonce guards the package (the token), PKCE proves the person redeeming the voucher is the one who asked.**

**PKCE mechanics:**

```python
verifier  = secrets.token_urlsafe(32)        # secret, kept by whoever started the flow
challenge = b64url(sha256(verifier))         # sent on the START request
# the later exchange sends the verifier; the server hashes it and compares to the challenge
```

A thief holding only the code (or only the challenge) can't produce the verifier, because SHA-256 can't be reversed. I use **S256**, not `plain`.

Honest nuance: for the Google leg my backend is a _confidential_ client (it has a secret), so PKCE there is **defence in depth**. PKCE's classic job is for secret-less clients like mobile apps. PKCE only helps when a flow has two steps with a leaky channel between them; it's pointless for a single password POST.

**Other nuances worth knowing:**

- A _forged_ token fails the signature check. The nonce catches a _genuine_ token issued for a different login.
- Nonce matters most when tokens pass through the client (SPA, native SDK, implicit flow). In a pure backend code flow it's defence in depth, and state plus PKCE do the real work.
- Make checks **fail closed**. In my code the nonce check is technically conditional (it runs only when an expected nonce is set), but the login flow always generates and stores one, so a missing, empty or mismatched nonce in the ID token is rejected. Say it that precisely if asked.
- My state isn't bound to the browser (no cookie), so a login-CSRF using the attacker's own valid callback isn't fully stopped. Low impact, but I know the limit.

---

## 8. Layer 2: the session code (backend ↔ app)

**The problem.** After layer 1, the backend holds a verified user and must give the app a token pair. On mobile the browser tab and the app share nothing, and the only bridge is a deep link. Anything in a URL leaks: browser history, server logs, the `Referer` header, other apps registered for the scheme. Putting tokens in it would hand them out.

**The fix.** Same pattern as Google's own `code`: only a worthless ticket crosses the leaky channel.

- The session code is 256 bits of randomness (64 hex chars), valid **2 minutes**, **single-use**, stored in `app_session_codes`.
- It is **bound to the app's PKCE challenge**. The trail: the app sends its challenge with the `/auth/google/url` request → the backend stores it on the state row (`client_code_challenge`) → the callback copies it onto the session-code row (`code_challenge`). The verifier itself never leaves the app (`sessionStorage` on web, AsyncStorage on native).
- To redeem it, the app must present the code _and_ the verifier. The exchange runs in this order: lock the code row (`FOR UPDATE`) → reject if expired or already consumed → check `sha256(verifier)` against the stored challenge → only then the guarded `UPDATE` that consumes it. A wrong verifier returns before the consume, so the code is left unused.

**Why bind it at all?** Custom schemes like `tripsquad://` have no ownership proof: another Android app can register the same scheme and receive the link. Without the binding, that app could redeem the ticket. With it, the stolen ticket is useless without the verifier, which never left the real app.

**Single use under concurrency:** one atomic statement, so two parallel exchanges can't both win.

```sql
UPDATE app_session_codes SET consumed_at = now()
WHERE code = $1 AND consumed_at IS NULL AND expires_at > now()
RETURNING user_id;
```

**Not built:** verified **App Links / Universal Links**: HTTPS links the OS verifies against a file on my domain, which stop the hijack at the operating-system level.

**Housekeeping gaps:** `app_session_codes` has no purge job, so expired rows accumulate (they're rejected at consume time, just never deleted). OAuth states are purged every 15 minutes and expired refresh tokens every 24 hours; revoked refresh rows are deliberately kept until their expiry so replay detection keeps working. Legacy code rows from before the binding existed accept an empty verifier.

---

## 9. Who is this user? `resolveUser` and account takeover

After the ID token passes, the backend decides which account it belongs to:

```text
1. auth_accounts already has (google, sub)?   → that user
2. an account with the same email exists?
     it has a password_hash                   → REFUSE (no silent link)
     it is Google-only                        → link it, reuse
3. otherwise                                  → create a user (password_hash NULL),
                                                generate a unique username, link
```

- **Identity is keyed on `sub`, never email.** `sub` is permanent per Google account; emails change and get recycled.
- **Why refuse to auto-link a password account:** if I auto-linked by email, anyone who could present a Google identity claiming `alice@x.com` would walk into Alice's password account. Refusing is the secure default, and `email_verified` is required.
- `password_hash` is **nullable**, because Google users have none. Password login against such an account fails safely with the same generic 401.
- Known gap: the error message promises "link Google from Settings", but that endpoint isn't built.

---

## 10. Tokens on the device: storage, XSS and CSRF

||Native|Web|
|---|---|---|
|Access token|AsyncStorage (unencrypted)|HttpOnly cookie `tripsquad_token`, Path=/|
|Refresh token|`expo-secure-store` (Keychain/Keystore)|HttpOnly cookie `tripsquad_refresh`, Path=/auth|
|Sent how|`Authorization: Bearer`, attached by code|Cookie, attached by the browser (`credentials: 'include'`)|
|Main risk|Device compromise|CSRF (cookies are sent automatically)|

The refresh cookie is scoped to `/auth`, so it's only sent to auth endpoints. Web JavaScript never touches either token.

**XSS vs CSRF.** Think of a cookie as a key card the browser flashes automatically.

- **XSS:** attacker's JS runs on _your_ page and wants to **steal** the token. Defense: `HttpOnly`. It can't stop injected code from _using_ the session while the page is open, so prevent XSS at the source (CSP, never inject untrusted HTML).
- **CSRF:** the attacker's _own_ page tricks your browser into **sending** your cookie (a hidden form posting to your API). Defense: `SameSite=Lax`.
- Bearer-in-storage: no CSRF (not automatic) but XSS can steal it. Cookies: the reverse.

|Flag|Job|
|---|---|
|`HttpOnly`|JS can't read the cookie|
|`SameSite=Lax`|Not sent on cross-site requests|
|`Secure`|HTTPS only|

Set all three on auth cookies; browsers don't default to them for backward compatibility. In my code both cookies are `HttpOnly` + `SameSite=Lax`, with `Max-Age` mirroring the token lifetimes (900 s and 2,592,000 s). `Secure` comes from a heuristic: on when the request is TLS or `X-Forwarded-Proto: https`, off only for localhost/loopback hosts. So "HTTPS only, localhost exempt" is the right short answer, but know it's a heuristic.

**Gotchas worth knowing:**

- Lax still sends cookies on top-level **GET** navigations, so never make a state-changing GET endpoint.
- SameSite is about the _site_ (registrable domain). If frontend and API sit on different domains, Lax cookies aren't sent, and you'd need `SameSite=None` plus a CSRF token or Origin check.
- `credentials: 'include'` is required on `fetch`, and CORS can't use `*` with credentials, so mine uses an explicit origin allowlist.
- **WebSockets** ignore CORS and carry cookies: check the `Origin` header on the handshake.
- **Open redirect:** a redirect target taken from the request lets attackers bounce victims (and the code) elsewhere. `validateRedirectTo` allows only relative paths or hosts in `GOOGLE_AUTH_ALLOWED_ORIGINS`.

---

## 11. Frontend essentials (the three things worth remembering)

- **Single-flight refresh.** When several requests get 401 at once, only one refresh runs; every caller awaits the same shared Promise, then retries once. `/auth/*` calls never trigger a refresh. At boot, `getCurrentUser` fetches the profile; a 401 triggers one silent refresh and retry; a network error falls back to the cached user.
- **`useRef` on the callback screen.** Effects can fire more than once, the code is single-use, so a ref acts as a once-only flag without causing re-renders.
- **Route guards are UX, not security.** The root layout effect and `AuthGuard` redirect by login state, but anyone can bypass client code. The backend is the real gate.

Smaller notes: `EXPO_PUBLIC_*` variables are bundled into the client, so they must never hold secrets. `fetch` has no built-in timeout, so I use `AbortController` (10 s).

---

## 12. Design decisions: why this, not that

|Decision|Reason|Cost|
|---|---|---|
|Same token pair for both logins|Rest of the app is login-method agnostic|None|
|Backend does the code exchange|Client secret stays server-side|Needs a deep link back|
|Session code, not tokens in the URL|URLs leak; code lasts 2 min, single use|Extra round trip|
|Session code bound to client PKCE|Custom schemes can be intercepted|More moving parts|
|Short access JWT + rotating refresh|Real logout and theft detection without a per-request DB lookup|15-min logout gap|
|Refresh token opaque + hashed|Revocable; a DB leak gives no working tokens|DB hit on refresh|
|Dropped the `jti` blacklist|It cost a DB lookup on every request|No instant revoke|
|State in DB, not a cookie|Works for native and web; easy expiry and single use|Not browser-bound|
|Identity keyed on `sub`|Emails change or get recycled|None|
|HttpOnly cookies on web|JS and XSS can't read tokens|CSRF exposure, handled by SameSite|

---

## 13. Weaknesses: concede, give context, state the fix

**Rule:** acknowledge, give honest context, state the fix. Never claim a mitigation you haven't built.

1. **Hardcoded `JWT_SECRET` fallback** (confirmed still in the code). Dev convenience, but if the env var is missing in production anyone can forge tokens. _Fix:_ refuse to start if the secret is empty or short. **Do this before the interview**, so you can say "found it, fixed it".
2. **No rate limiting** (plan written, not built). bcrypt slows each guess, not volume. Attack surface: credential stuffing on `/auth/signin`, hammering `/auth/refresh`, and spamming `/auth/google/url` (writes a DB row per call). _Fix:_ per-IP and per-account limits with backoff.
3. **Access JWT valid up to 15 minutes after logout.** Validation is stateless. Refresh is dead immediately, so the attacker can't extend it. _Fix:_ a family-revocation check in the middleware, or `tokens_valid_after`.
4. **No password-change or reset endpoint.** A compromised password can't kill sessions. _Fix:_ change-password that revokes all refresh families, plus hashed single-use reset tokens and email verification.
5. **Zero tests.** The biggest process gap. _First tests:_ table tests for token validation (expired, tampered, wrong algorithm), refresh rotation and reuse, `resolveUser`, redirect validation, plus an integration test for the code race.
6. **Concurrent refresh from two tabs.** The loser presents a just-rotated token and trips reuse detection, killing the family. The client's single-flight and the row lock reduce it. _Fix:_ a short grace window that returns the already-issued successor.

**Others I know about (one line each):** native access token in AsyncStorage (move to SecureStore); WebSocket token in `?token=` lands in logs (use a short-lived single-use ticket); signup 409s allow email enumeration; `client_secret_encrypted` column is actually plaintext; `/proxy/image` is an open proxy; ID token verified via `tokeninfo` instead of cached JWKS; custom scheme still claimable (App Links not built).

> [!warning] Keep the story consistent The code audit confirms the pitch: the login redirect carries only the session code (`?status=success&code=...`), never a JWT. But the **native chat WebSocket does put the access JWT in the URL** (`?token=...`; the route is public for that reason, and the backend falls back to the cookie on web). Also, the Google ID token appears in the outbound `tokeninfo` query string (server to Google). So say "no access or refresh token in any _redirect_ URL", never "no token ever appears in a URL", or your own weakness list contradicts you.

---

## 14. Extras: rate limiting and 2FA

**Rate limiting** (your #2 weakness, so you should be able to sketch it):

- **Fixed window:** count per minute bucket. Simple, but allows 2x bursts at window edges.
- **Sliding window:** smoother, slightly more memory.
- **Token bucket:** tokens refill at a steady rate, each request spends one; allows controlled bursts. The common default.
- Limit by **IP** (stops floods) _and_ by **account** (stops stuffing across many IPs). Return `429` with `Retry-After`. Keep counters in Redis when there are multiple instances.

```python
tokens = min(cap, tokens + (now - last) * refill_rate)   # refill since last call
if tokens >= 1: tokens -= 1; allow()                      # spend one
else: reject_429()                                        # empty bucket
```

**2FA (TOTP):** a 6-digit code from `HMAC(secret, floor(time/30))`; server and phone share the secret and need no network. Store the secret encrypted, accept ±1 time step for clock drift, issue hashed one-time recovery codes, rate-limit attempts. Phishing-resistant upgrade: passkeys / WebAuthn.

---

## 15. Interview Q&A (the 15 that matter)

**Q1. How does logout work with JWT?** Logout revokes refresh-token families: all of the user's families if a valid access JWT is sent (every device), otherwise just the presented token's family. The access JWT itself stays valid until its 15-minute expiry because validation is stateless. I accept that gap, and I'd close it with a family-revocation check in the middleware.

**Q2. Walk me through refresh rotation and reuse detection.** Each refresh locks the row (`FOR UPDATE`), revokes it, inserts a successor in the same `family_id`, and mints a new access JWT. If an already-used or expired token shows up, I revoke every live token in that family and return 401, because a replay means someone copied it.

**Q3. Why an opaque, hashed refresh token and not a JWT?** It must be revocable, so it needs a DB row anyway, and a JWT would add nothing. Storing only the SHA-256 means a DB leak gives no working tokens. A fast hash is fine because the token is 256 bits of randomness, unlike a password.

**Q4. Why did you drop the `jti` blacklist?** It added a DB lookup to every request. With short access tokens plus revocable refresh tokens I get real logout at the cost of a 15-minute window. If that window mattered I'd add a family-revocation check or a short `jti` denylist.

**Q5. Why PKCE on your own session-code exchange?** The ticket crosses a custom-scheme deep link, which any Android app can claim. I bind the ticket to the app's `sha256(verifier)`, so a stolen ticket can't be redeemed without the verifier. Remaining gap: App Links would stop the hijack at the OS level.

**Q6. state vs nonce vs PKCE?** State prevents CSRF on the redirect, nonce prevents ID-token replay, PKCE prevents a stolen code from being redeemed. Three layers, three attacks.

**Q7. Why not put tokens in the redirect URL?** URLs leak through history, logs and the `Referer` header. A 2-minute single-use code is worthless after use, so only that crosses the leaky channel.

**Q8. A Google email matches an existing password account. What happens?** I refuse to link silently; otherwise anyone controlling a Google identity with that email could take over the account. Be ready to say the "link from Settings" recovery isn't built yet.

**Q9. XSS vs CSRF?** XSS steals the token (HttpOnly helps, CSP prevents). CSRF makes the browser send it (SameSite helps). Bearer-in-storage: no CSRF but XSS-stealable. Cookies: the reverse.

**Q10. The hardcoded JWT secret fallback?** "Real flaw. Dev convenience, but if the env var is missing in production anyone can forge tokens. I'd refuse to start without a strong secret." (Better still: fix it first and say you did.)

**Q11. Access token still works after logout?** "Yes, for up to 15 minutes, because validation is stateless. Refresh is dead immediately, so the attacker can't extend it. If it matters I'd add a family-revocation check in the middleware."

**Q12. No rate limiting, how would someone attack you?** "Credential stuffing on `/auth/signin`, hammering `/auth/refresh`, spamming `/auth/google/url` to fill `oauth_states`. bcrypt slows each guess, not volume. I wrote a limiter plan but haven't built it: per-IP and per-account limits with backoff."

**Q13. No tests on security code, why trust it?** "Biggest process gap. I verified flows manually. I'd write table tests for token validation, refresh rotation and reuse, `resolveUser`, redirect validation, plus an integration test for the code race."

**Q14. A user's password is compromised, how do they kick the attacker out?** "Today they can't: there's no password-change endpoint. I'd add one that revokes all refresh families, so the attacker's sessions die within 15 minutes."

**Q15. How would this scale to multiple services?** RS256 with JWKS so services verify with a public key, refresh tokens stay in one auth service, possibly a shared Redis for revocation.

---

## 16. Recall box (answer out loud, then check)

> [!question]- 1. Why does Google login need two layers, and what crosses each? Layer 1 (Google ↔ backend) proves identity with an authorization code swapped over the back channel. Layer 2 (backend ↔ app) exists because the browser and the app share nothing but a leaky deep link, so only a 2-minute single-use session code crosses it, never tokens.

> [!question]- 2. What attack does each of state, PKCE and nonce stop? State: login CSRF on the callback. PKCE: a stolen code being redeemed by someone else. Nonce: replay of a genuine ID token from another login.

> [!question]- 3. What happens if a refresh token is replayed? The row is already revoked, so reuse detection revokes the whole family and returns 401. Both the thief and the real user must log in again.

> [!question]- 4. Why is the session code bound to the app's PKCE verifier? Custom-scheme deep links can be claimed by other apps. Without the verifier, which never left the real app, a stolen ticket can't be redeemed.

> [!question]- 5. Why identity on `sub` and refuse to auto-link by email? Emails change and get recycled, and auto-linking lets someone with a Google identity claiming a victim's email enter their password account.