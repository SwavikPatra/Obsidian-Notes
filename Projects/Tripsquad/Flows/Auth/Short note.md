# TripSquad Auth: Revision Sheet

> [!quote] Pitch Two logins (email/password and Google) end in the **same token pair**: a **15-min HS256 access JWT** and a **30-day rotating, opaque, hashed refresh token**. Reuse detection revokes the token family. Middleware is **default-deny**. Google login uses **code + PKCE + state + nonce**. The redirect carries only a **2-min single-use session code**, bound to the app's PKCE verifier. Web uses HttpOnly cookies; native keeps the refresh token in SecureStore. No silent linking of a Google email to a password account.

## 1. Passwords

- Hashing is one-way; encryption is reversible. **Salt** is per user; **pepper** is a secret kept outside the DB.
- **bcrypt** (cost 10, first 72 bytes only) is slow and adaptive; SHA-256 is too fast. **argon2id** is the modern default.
- Brute force = many guesses on one account. Credential stuffing = leaked pairs across many accounts.
- Same 401 and similar timing (dummy compare) for wrong email or password.
- Good reset: random single-use token, store its hash, 15-60 min expiry, revoke sessions, same response either way.
- Signup: username 3-20 chars `[a-z0-9_]`, 409 if email or username is taken.

## 2. Access token and middleware

- JWT = `header.payload.signature`. **Readable, not encrypted.** Stateless: fast, but hard to revoke.
- Claims: `user_id, email, exp, iat, nbf, iss, sub, jti`. Non-HMAC algorithms rejected (blocks `alg: none`).
- HS256 = one shared secret. RS256 = private key signs, public key (JWKS) verifies.
- Chain: `CORS → Logger → Auth → Activity → handler`
- Public allowlist is keyed `METHOD /route`; everything else needs a Bearer token or cookie.

## 3. Refresh tokens and logout

- 32 random bytes; only the SHA-256 is stored (fine, it is high-entropy).
- **Rotate:** lock row (`FOR UPDATE`) → revoke → insert successor (same `family_id`) → new JWT.
- **Reuse:** a used or expired token revokes the whole family → 401.
- **Logout:** always 200, clears cookies. Valid JWT → all families; else only that token's family.

> [!warning] The access JWT still works for up to 15 minutes after logout.

Revocation options: short JWT + DB refresh (**built**), `jti` denylist (dropped, DB lookup per request), `tokens_valid_after` (not built).

## 4. OAuth basics

- **OAuth** = authorization. **OIDC** = authentication on top (ID token). Drive connector is plain OAuth.
- The **backend** is the OAuth client, so the secret and Google's tokens never reach the device.
- **Front channel** (browser URLs) is hostile and carries only the code. **Back channel** carries tokens.
- **Layer 1** (Google ↔ backend) proves identity. **Layer 2** (backend ↔ app) delivers the result over a leaky deep link.

## 5. Google flow

```mermaid
sequenceDiagram
    participant A as App
    participant B as Backend
    participant G as Google
    A->>B: POST /auth/google/url (app challenge)
    B-->>A: auth_url (state, nonce, backend challenge)
    A->>G: open in browser, user consents
    G->>B: callback with code + state
    B->>G: code + secret + backend verifier
    G-->>B: id_token
    B-->>A: session code (redirect / deep link)
    A->>B: exchange(code, app verifier)
    B-->>A: access + refresh tokens
```

- State row in `oauth_states` (10 min) holds nonce, backend verifier and app challenge. Consumed with lock + delete.
- ID token checks: signature (`tokeninfo`), `iss`, `aud`, `exp`, `sub`, `email`, `email_verified`, `nonce`.
- Native: an HTML page opens `tripsquad://auth-callback`. A `useRef` stops a double exchange.

## 6. The three checks

|Check|Guards|Stops|
|---|---|---|
|**state**|the callback request|login CSRF|
|**PKCE** (S256)|the code exchange|stolen code redemption|
|**nonce**|the ID token|token replay|

> [!note] On the Google leg, PKCE and nonce are mostly defence in depth. The nonce check is conditional in code, but login always sets one, so it fails closed. State is not browser-bound.

## 7. Session code

- 256 bits, 2 min, single use, table `app_session_codes`.
- Lock row → check expiry/consumed → check `sha256(verifier)` → guarded `UPDATE`. A wrong verifier does not consume it.
- Binding matters because any app can claim a custom scheme. **App Links** (not built) would stop the hijack.
- Gaps: no purge job; legacy rows accept an empty verifier.

## 8. Who is the user (`resolveUser`)

1. Known `(google, sub)` → that user.
2. Same email **with** password → **refuse**. Same email, Google-only → link.
3. Otherwise create a user with `password_hash` NULL.

Key on `sub` because emails change. "Link from Settings" is **not built**.

## 9. Storage, XSS, CSRF

||Native|Web|
|---|---|---|
|Access|AsyncStorage|HttpOnly cookie, path `/`|
|Refresh|SecureStore|HttpOnly cookie, path `/auth`|
|Main risk|device compromise|CSRF|

- **XSS** steals or uses the session: HttpOnly only stops theft; CSP and safe HTML prevent XSS.
- **CSRF** makes the browser send cookies: `SameSite=Lax`. No state-changing GETs.
- `Secure` is heuristic (TLS or forwarded proto; off for localhost).
- Credentialed CORS needs an allowlist. Check `Origin` on WebSockets. `validateRedirectTo` blocks open redirects.
- Frontend: **single-flight refresh** then one retry. Route guards are UX, not security.

## 10. Weaknesses → fixes

|Weakness|Fix|
|---|---|
|Hardcoded `JWT_SECRET` fallback|refuse to start (**do before interview**)|
|No rate limiting|per-IP + per-account limits, 429|
|JWT valid 15 min after logout|family check or `tokens_valid_after`|
|No password change/reset|revoke all families; hashed reset tokens|
|Zero tests|tokens, rotation, `resolveUser`, redirects, code race|
|Two-tab refresh kills family|short grace window|

**Minor:** native access token in AsyncStorage, WebSocket `?token=` in logs, signup enumeration, plaintext `client_secret_encrypted`, open `/proxy/image`, `tokeninfo` instead of cached JWKS.

> [!tip] Say "no access or refresh token in any **redirect** URL", not "never in any URL".

## 11. Extras

- **Rate limits:** fixed window (edge bursts), sliding window (smoother), token bucket (controlled bursts).
- **TOTP:** `HMAC(secret, time/30)`, ±1 step, hashed recovery codes. Better: passkeys.
- **Scaling:** RS256 + JWKS, one auth service, shared Redis for revocation.

## 12. Self-test

> [!question]- Why two layers, and what crosses each? Layer 1 proves identity via a code swapped server-to-server. Layer 2 exists because browser and app share only a deep link, so only a session code crosses it.

> [!question]- What do state, PKCE and nonce stop? Login CSRF, stolen code redemption, ID token replay.

> [!question]- What happens on refresh token replay? The whole family is revoked and 401 returned.

> [!question]- Why is the refresh token opaque and hashed? It needs a DB row to be revocable anyway, and a DB leak then gives no usable tokens.

> [!question]- Why bind the session code to a verifier? Another app can claim the scheme, but it lacks the verifier.

> [!question]- Why key on `sub` and refuse auto-linking? Emails change, and auto-linking risks account takeover.

> [!question]- A password is compromised. What can the user do today? Nothing to change it: there is no password-change endpoint.