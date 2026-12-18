# Auth Note 3 of 3: Identity, Storage, Trade-offs and the Drill

> [!abstract] What this note covers Everything interview-facing around the flows: how a Google user maps to an account, where tokens live and the XSS/CSRF reasoning, the frontend essentials, the design trade-offs, the weaknesses (with the exact words to concede them), plus rate limiting, 2FA and the drill. It stands alone. Recap of the rest in four lines:
> 
> - Every login ends in the same **token pair**: 15-min access JWT + rotating, hashed 30-day refresh token (reuse detection revokes the whole family).
> - A global **default-deny** middleware protects every route not on a public allowlist.
> - Google login = authorization code + PKCE + state + nonce on the backend, then a 2-min single-use **session code** (bound to the app's PKCE verifier) carries the result to the app.
> - Web tokens live in HttpOnly cookies; native keeps the refresh token in SecureStore.

---

## 1. Who is this user? `resolveUser` and account takeover

After Google's ID token passes verification, the backend decides which account it belongs to:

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

## 2. Tokens on the device: storage, XSS and CSRF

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

## 3. Frontend essentials (the three things worth remembering)

- **Single-flight refresh.** When several requests get 401 at once, only one refresh runs; every caller awaits the same shared Promise, then retries once. `/auth/*` calls never trigger a refresh. At boot, `getCurrentUser` fetches the profile; a 401 triggers one silent refresh and retry; a network error falls back to the cached user.
- **`useRef` on the callback screen.** Effects can fire more than once, the code is single-use, so a ref acts as a once-only flag without causing re-renders.
- **Route guards are UX, not security.** The root layout effect and `AuthGuard` redirect by login state, but anyone can bypass client code. The backend is the real gate.

Smaller notes: `EXPO_PUBLIC_*` variables are bundled into the client, so they must never hold secrets. `fetch` has no built-in timeout, so I use `AbortController` (10 s).

---

## 4. The trade-offs worth defending

|Decision|Reason|Cost|
|---|---|---|
|Short access JWT + rotating refresh|Real logout and theft detection without a per-request DB lookup|15-min logout gap|
|Refresh token opaque + hashed|Revocable; a DB leak gives no working tokens|DB hit on refresh|
|Session code, not tokens in the URL|URLs leak; code lasts 2 min, single use|Extra round trip|
|State in DB, not a cookie|Works for native and web; easy expiry and single use|Not browser-bound|
|HttpOnly cookies on web|JS and XSS can't read tokens|CSRF exposure, handled by SameSite|
|Backend does the Google code exchange|Client secret stays server-side|Needs a deep link back|

---

## 5. Weaknesses: concede, give context, state the fix

**Rule:** acknowledge, give honest context, state the fix. Never claim a mitigation you haven't built. Each item below includes the sentence to say.

1. **Hardcoded `JWT_SECRET` fallback** (confirmed still in the code). _Say:_ "Real flaw. Dev convenience, but if the env var is missing in production anyone can forge tokens. I'd refuse to start without a strong secret." **Do this fix before the interview**, so you can say "found it, fixed it".
2. **No rate limiting** (plan written, not built). _Say:_ "Someone could do credential stuffing on `/auth/signin`, hammer `/auth/refresh`, or spam `/auth/google/url` to fill `oauth_states`. bcrypt slows each guess, not volume. The fix is per-IP and per-account limits with backoff."
3. **Access JWT valid up to 15 minutes after logout.** _Say:_ "Yes, because validation is stateless. Refresh is dead immediately, so the attacker can't extend it. If it matters I'd add a family-revocation check in the middleware, or `tokens_valid_after`."
4. **No password-change or reset endpoint.** _Say:_ "A compromised password can't kill sessions today. I'd add a change-password that revokes all refresh families, so the attacker's sessions die within 15 minutes, plus hashed single-use reset tokens and email verification."
5. **Zero tests.** _Say:_ "Biggest process gap. I verified flows manually. First tests: token validation (expired, tampered, wrong algorithm), refresh rotation and reuse, `resolveUser`, redirect validation, plus an integration test for the code race."
6. **Concurrent refresh from two tabs.** The loser presents a just-rotated token and trips reuse detection, killing the family. The client's single-flight and the row lock reduce it. _Fix:_ a short grace window that returns the already-issued successor.

**Others I know about (one line each):** native access token in AsyncStorage (move to SecureStore); WebSocket token in `?token=` lands in logs (use a short-lived single-use ticket); signup 409s allow email enumeration; `client_secret_encrypted` column is actually plaintext; `/proxy/image` is an open proxy; ID token verified via `tokeninfo` instead of cached JWKS; custom scheme still claimable (App Links not built).

> [!warning] Keep the story consistent The code audit confirms the pitch: the login redirect carries only the session code (`?status=success&code=...`), never a JWT. But the **native chat WebSocket does put the access JWT in the URL** (`?token=...`; the route is public for that reason, and the backend falls back to the cookie on web). Also, the Google ID token appears in the outbound `tokeninfo` query string (server to Google). So say "no access or refresh token in any _redirect_ URL", never "no token ever appears in a URL", or your own weakness list contradicts you.

**"You have one week to harden this. What first?"** In order: (1) strong `JWT_SECRET` or fail at startup, (2) rate limiting, (3) access-token revocation check plus a refresh grace window, (4) password change/reset plus email verification, (5) auth for `/proxy/image` and a WebSocket ticket, (6) tests, (7) App Links / Universal Links.

---

## 6. Extras: rate limiting and 2FA

**Rate limiting** (your #2 weakness, so you should be able to sketch it): fixed and sliding windows count requests per time bucket (sliding is smoother, fixed allows 2x bursts at the edges). The common default is the **token bucket**: tokens refill at a steady rate, each request spends one, so bursts are allowed but sustained floods are not. Limit by **IP** (stops floods) _and_ by **account** (stops stuffing across many IPs). Return `429` with `Retry-After`, and keep counters in Redis when there are multiple instances.

```python
tokens = min(cap, tokens + (now - last) * refill_rate)   # refill since last call
if tokens >= 1: tokens -= 1; allow()                      # spend one
else: reject_429()                                        # empty bucket
```

**2FA (TOTP):** a 6-digit code from `HMAC(secret, floor(time/30))`; server and phone share the secret and need no network. Store the secret encrypted, accept ±1 time step for clock drift, issue hashed one-time recovery codes, rate-limit attempts. Phishing-resistant upgrade: passkeys / WebAuthn.

---

## 7. Questions you'll get on this part

**A Google email matches an existing password account. What happens?** I refuse to link silently; otherwise anyone controlling a Google identity with that email could take over the account. Be ready to say the "link from Settings" recovery isn't built yet.

**XSS vs CSRF?** XSS steals the token (HttpOnly helps, CSP prevents). CSRF makes the browser send it (SameSite helps). Bearer-in-storage: no CSRF but XSS-stealable. Cookies: the reverse.

**How would this scale to multiple services?** RS256 with JWKS so services verify with a public key, refresh tokens stay in one auth service, possibly a shared Redis for revocation.

**Is "Login with Google" more secure than passwords?** Not automatically. Wins: no password storage, provider MFA and breach detection, less code to get wrong. Risks: provider-account dependence, flow mistakes (skipping state, loose `redirect_uri`), linking by unverified email.

---

## 8. Recall box (answer out loud, then check)

> [!question]- 1. Why identity on `sub`, and why refuse to auto-link by email? Emails change and get recycled, and auto-linking lets someone with a Google identity claiming a victim's email enter their password account.

> [!question]- 2. Why HttpOnly cookies on web, and what does that cost? JS (and XSS) can't read the tokens. The cost is CSRF exposure, handled with `SameSite=Lax` and a refresh cookie scoped to `/auth`.

> [!question]- 3. The user logs out but the access token still works. Why, for how long, and how do you close it? Validation is stateless, so up to 15 minutes. Refresh is dead immediately. Close it with a family-revocation check in the middleware or `tokens_valid_after`.

> [!question]- 4. What are your top three weaknesses and the fix for each? Hardcoded `JWT_SECRET` fallback (fail at startup), no rate limiting (per-IP and per-account token bucket), zero tests (rotation/reuse, `resolveUser`, code race).

> [!question]- 5. Why is "no token ever appears in a URL" the wrong thing to say? The native WebSocket puts the access JWT in `?token=`. Say "no access or refresh token in any redirect URL".