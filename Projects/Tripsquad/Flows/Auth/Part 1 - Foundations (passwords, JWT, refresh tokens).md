# Auth Note 1 of 3: Foundations (passwords, JWT, refresh tokens)

> [!abstract] What this note covers The base layer everything else sits on: how a password login works, what the access token is, and how logout really works with refresh tokens. It stands alone. Note 2 covers the Google/OAuth flow and Note 3 covers identity, storage, trade-offs and the drill, but you don't need either to follow this one.

> [!quote] Pitch (say this first) "Two login methods, email/password and Google, both ending in the **same token pair**: a **15-minute HS256 access JWT** and a **rotating, opaque refresh token** (hashed in the DB, 30 days, reuse detection revokes the whole token family). A global **default-deny middleware** protects every route that isn't on a public allowlist.
> 
> Logout revokes the refresh-token families, so a stolen session can't be renewed. Google login uses **authorization code + PKCE + state + nonce** and validates the ID token claims. **No auth token travels in the login redirect URL**: the backend hands the app a 2-minute, single-use session code, **bound to the app's own PKCE verifier**, which the app exchanges for the token pair.
> 
> On web the tokens live in **HttpOnly cookies**; on native the refresh token is in SecureStore. I also block an **account-takeover** case: if a Google email matches an existing password account, I refuse to auto-link."

**Keywords:** token pair · default-deny · refresh rotation · reuse detection · HttpOnly

---

## 1. The big picture

Whichever way you log in (password or Google), you end up holding the same two things, the **token pair**:

- **Access token**: a signed JWT, valid 15 minutes. You attach it to every API request.
- **Refresh token**: a random string, valid 30 days, stored hashed in my database. You use it only to get a new access token when the old one expires.

The rest of the app never knows which login method you used. That's deliberate: many doors in, one door out.

> [!tip] Analogy to hold onto The access token is a day pass that expires quickly, so a stolen one isn't worth much. The refresh token is the membership card kept at the front desk: the desk can cancel it at any time, which is what makes logout real.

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

**Logout:** always returns 200 and always clears cookies. If a valid access JWT is present, it revokes **all** of the user's refresh families (every device). Otherwise, if a refresh token is given, it revokes just that family (this device). Either way, an access JWT already issued stays valid until its 15 minutes run out. A purge job deletes expired refresh rows (every 24 hours); revoked rows are kept until they expire so replay detection keeps working.

---

## 5. Questions you'll get on this part

**How does logout work with JWT?** Logout revokes refresh-token families: all of the user's families if a valid access JWT is sent (every device), otherwise just the presented token's family. The access JWT itself stays valid until its 15-minute expiry because validation is stateless. I accept that gap, and I'd close it with a family-revocation check in the middleware.

**Why an opaque, hashed refresh token and not a JWT?** It must be revocable, so it needs a DB row anyway, and a JWT would add nothing. Storing only the SHA-256 means a DB leak gives no working tokens. A fast hash is fine because the token is 256 bits of randomness, unlike a password.

**Why did you drop the `jti` blacklist?** It added a DB lookup to every request. With short access tokens plus revocable refresh tokens I get real logout at the cost of a 15-minute window. If that window mattered I'd add a family-revocation check or a short `jti` denylist.

---

## 6. Recall box (answer out loud, then check)

> [!question]- 1. Why can't a plain JWT be revoked, and what did I build to get real logout? It's verified by signature alone, so the server keeps no record to cancel. I use a short 15-minute access JWT plus a DB-backed refresh token; logout revokes the refresh token(s), so no new access tokens can be minted.

> [!question]- 2. Walk through refresh rotation and what a replayed token triggers. Each refresh locks the row, revokes it, inserts a successor in the same family, and mints a new access JWT. Presenting an already-used or expired token revokes the whole family and returns 401, because a replay means someone copied it.

> [!question]- 3. Why bcrypt and not SHA-256 for passwords, but SHA-256 for refresh tokens? Passwords are low-entropy, so the hash must be slow to make guessing expensive. Refresh tokens are 256 bits of randomness, so there's nothing to guess and a fast hash is fine.

> [!question]- 4. What does default-deny mean, and why is it safer? Every route needs a valid token unless it's on a public allowlist. Forgetting to protect a route is impossible; forgetting to unprotect one shows up as a visible 401.