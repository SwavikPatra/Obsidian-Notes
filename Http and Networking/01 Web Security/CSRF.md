# CSRF (Cross-Site Request Forgery)

Part of [[00 Index]] · Previous: [[SOP and CORS]] · Next: [[XSS]]

## 2. CSRF

**Attack:** evilsite.com makes your browser send a request to bank.com (hidden form, `<img>` tag, fetch). The cookie rides along automatically, the server sees a valid session and runs the action. The attacker doesn't need to read the response, they want the action.

```html
<form action="https://bank.com/delete-account" method="POST" id="f"></form>
<script>document.getElementById("f").submit()</script>
```

**Why it works:** the server only checks "is there a valid cookie?", not "did the user intend this, from my own site?"

## Defenses

1. **CSRF token.** A secret random value required on every state-changing request.
   - The cookie is attached automatically (attacker can ride it).
   - The token must be attached deliberately by code, and only code on bank.com's origin can read it.
2. **SameSite cookies.** `Lax` (browser default) or `Strict` stops the cookie being sent on most cross-site requests.
3. **Origin / Referer check.** The server rejects requests whose `Origin` isn't its own site. This is a separate mechanism from the token.

## Token patterns

| Pattern | Server stores | Browser side |
|---|---|---|
| Synchronizer token | Token in the session | Embedded in HTML (hidden input / meta tag) on each page load |
| Double-submit cookie | Nothing | Token in a cookie; JS copies it into a header; server checks they match |
| localStorage token | Stored or derived | JS reads it and adds it to a header |

### Legitimate flow

1. Page loads, server issues the token (and remembers it).
2. User acts, bank.com's own form or JS includes the token.
3. Server compares with its stored copy. Match: run. Missing or wrong: 403.

## Why the evil site fails

| Attempt | Result |
|---|---|
| Forged form POST | Cookie attached, no token, server returns 403 |
| `fetch` with DELETE or JSON | Preflight blocked, or no token so 403 |
| Fetch bank.com HTML to extract the token | SOP/CORS blocks the response |
| iframe bank.com and read its DOM | Cross-origin, blocked |
| Read `document.cookie` / `localStorage` | Shows only evilsite.com's own data (storage is per-origin or per-domain) |
| Guess a token | Long and random, tied to the user's session |

## Which methods are checked

- POST, PUT, PATCH, DELETE: token required.
- GET, HEAD, OPTIONS: usually skipped, because they should be read-only.

### Never change state with GET

`GET /delete?id=5` can be triggered by an `<img>` tag, a link, a prefetch or a crawler. It sits outside CSRF checks, and `SameSite=Lax` still sends cookies on top-level GET navigations. Reads use GET; every state change uses POST/PUT/PATCH/DELETE with CSRF protection.

## Two separate gates (don't mix them up)

- **Gate 1, CORS preflight:** browser decides, before the real request. Only for non-simple requests.
- **Gate 2, CSRF check:** server decides, on the real request. This is where a bad token is rejected.

See also: [[SOP and CORS]], [[Cookies and Storage]], [[Web Security Summary]]
