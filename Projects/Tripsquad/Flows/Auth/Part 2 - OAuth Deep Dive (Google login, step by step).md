# Auth Note 2 of 3: OAuth Deep Dive (Google login, step by step)

> [!abstract] What this note covers Everything about "Sign in with Google": what OAuth and OIDC are, every step of the flow, what state, PKCE and nonce each protect, and the session-code handoff to the app. It stands alone. If you haven't read Note 1, the only thing you need is this recap: every login ends with the same **token pair**, a 15-minute access JWT plus a rotating, hashed 30-day refresh token.

**Keywords:** authorization code · OIDC · ID token · PKCE · state · nonce · session code · front channel vs back channel

---

## 1. The big picture: two layers

Google login has two separate handoffs. Mixing them up is the most common confusion, so name them now:

||Between|Job|Mechanism|
|---|---|---|---|
|**Layer 1**|Google ↔ my backend|Prove who the user is|OAuth 2.0 / OIDC authorization code flow|
|**Layer 2**|My backend ↔ my app|Get the result into the app safely|A short-lived single-use "session code"|

Why two layers? On mobile, the user logs in inside the **system browser**, but the result is needed by the **native app**. The browser and the app share no cookies and no storage. The only bridge is a deep link (`tripsquad://...`), and a deep link is a leaky channel. So the backend can't just pass tokens across; it passes a throwaway ticket instead.

> [!tip] Analogy to hold onto Google is the passport office. My backend is the hotel front desk: it checks your passport (layer 1), then issues its own room key (the token pair). Getting that key up to your room across a lobby full of strangers is layer 2: the desk doesn't hand the key over loudly, it gives you a one-time claim slip that only works for you.

---

## 2. OAuth and OIDC from scratch

### 2.1 The problem OAuth solves

Before OAuth, a site that wanted your Google data asked for your Google _password_. That's absurd: it gets full access, forever, and you can only revoke it by changing the password. OAuth replaces it with a **limited key**: the user approves specific permissions on Google's own page, and the app receives a token that can do only that, and can be revoked.

### 2.2 OAuth vs OIDC

- **OAuth 2.0 = authorization** ("this key card opens the gym and the pool, but not the vault").
- **OIDC (OpenID Connect) = authentication on top of OAuth** ("here is an ID card saying who this person is"). It adds the **ID token**, a signed JWT with claims about the user. "Sign in with Google" is OIDC; the `openid` scope is what asks for it.
- TripSquad uses **OIDC for login** and **plain OAuth for the Drive connector**.
- Google's ID token is **not** my session token. I verify it once, extract the identity, then issue my _own_ token pair. Google's tokens never leave the backend.

### 2.3 The cast

|Actor|In TripSquad|OAuth name|
|---|---|---|
|The person|End user|Resource owner|
|The app|Expo app (mobile or web)|Not the OAuth client here, just the UI|
|**My backend**|Go server|**The OAuth client** (it holds the secret and talks to Google)|
|Google|accounts.google.com|Authorization server + identity provider|

A key design choice: the **backend** is the OAuth client, not the app. So the app never holds any OAuth secrets, and Google's tokens never touch the device.

### 2.4 Vocabulary you'll meet

|Term|What it is|
|---|---|
|`client_id`|Public ID of my app, registered with Google|
|`client_secret`|Private password of my backend, only used server-to-server|
|`redirect_uri`|Where Google sends the browser after login. Must exactly match what's registered|
|`scope`|What I'm asking for. For login: `openid email profile`|
|`code`|Short-lived, single-use voucher Google gives the browser. Worthless without the secret|
|`state`|Random value I generate, to tie the callback to the request I started|
|`nonce`|Random value I generate that Google embeds inside the ID token|
|`code_challenge` / `code_verifier`|The two halves of PKCE (section 4)|
|ID token|Signed JWT from Google: who the user is|

### 2.5 Front channel vs back channel

- **Front channel:** anything passing through the user's browser: URLs, redirects. Visible, loggable, interceptable. Treat as hostile.
- **Back channel:** server-to-server HTTPS. Safe.

The golden rule of the authorization code flow: **only a worthless, short-lived `code` goes through the front channel; the valuable tokens only travel over the back channel.** The old "implicit flow" put tokens in the URL, which is why it's deprecated.

---

## 3. Google login, step by step (layer 1, then layer 2)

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

**Step 8. The backend decides who this is, then creates a session code** (layer 2 begins). Deciding who this is, in one line: look up the Google `sub`; if the email belongs to an existing password account, **refuse** to link (anti-takeover); otherwise reuse or create a user. (The full logic is in Note 3.) The app's challenge is then copied from the state row onto the new code row, which is what binds the ticket to the app.

**Step 9. The result reaches the app.** Web: `302` to `/auth-callback?status=success&code=...` on the frontend. Native: the backend serves a small HTML page that opens `tripsquad://auth-callback?status=success&code=...`, and the OS launches the app.

**Step 10. The app exchanges the session code** (`POST /auth/google/exchange`, public) together with its PKCE verifier. The backend checks the verifier, atomically consumes the code, and returns the token pair (plus cookies on web). The callback screen uses a `useRef` flag so the exchange happens **once** even if React re-runs the effect, because the code is single-use.

Google's own access token is **thrown away**. I mint my own pair.

---

## 4. The three checks: state, PKCE, nonce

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

## 5. Layer 2: the session code (backend ↔ app)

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

**Housekeeping gaps:** `app_session_codes` has no purge job, so expired rows accumulate (they're rejected at consume time, just never deleted). OAuth states are purged every 15 minutes and expired refresh tokens every 24 hours. Legacy code rows from before the binding existed accept an empty verifier.

---

## 6. Questions you'll get on this part

**Why PKCE on your own session-code exchange?** The ticket crosses a custom-scheme deep link, which any Android app can claim. I bind the ticket to the app's `sha256(verifier)`, so a stolen ticket can't be redeemed without the verifier. Remaining gap: App Links would stop the hijack at the OS level.

**state vs nonce vs PKCE?** State prevents CSRF on the redirect, nonce prevents ID-token replay, PKCE prevents a stolen code from being redeemed. Three layers, three attacks.

**Why not put tokens in the redirect URL?** URLs leak through history, logs and the `Referer` header. A 2-minute single-use code is worthless after use, so only that crosses the leaky channel.

---

## 7. Recall box (answer out loud, then check)

> [!question]- 1. Why does Google login need two layers, and what crosses each? Layer 1 (Google ↔ backend) proves identity with an authorization code swapped over the back channel. Layer 2 (backend ↔ app) exists because the browser and the app share nothing but a leaky deep link, so only a 2-minute single-use session code crosses it, never tokens.

> [!question]- 2. What attack does each of state, PKCE and nonce stop? State: login CSRF on the callback. PKCE: a stolen code being redeemed by someone else. Nonce: replay of a genuine ID token from another login.

> [!question]- 3. Why is the backend, not the app, the OAuth client? The client secret and Google's tokens stay server-side; the app never holds OAuth secrets.

> [!question]- 4. Trace the app's PKCE challenge from start to finish. App sends it with `/auth/google/url` → stored on the state row → callback copies it onto the session-code row → at exchange the app sends its verifier, the backend checks `sha256(verifier)` against it before consuming the code.

> [!question]- 5. Why is the order "verify, then consume" in the exchange? A wrong verifier returns before the consume, so an attacker's failed attempt can't burn the real user's ticket.