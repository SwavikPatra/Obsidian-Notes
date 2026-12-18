---

## tags: [security, interview, web] related: "[[Auth Revision Notes]]"

# Web Attacks Cheat Sheet

Lookup note: scan it, don't read it like a story. Format per attack: **what, tiny example, defense, one-liner**.

## 1. CSRF (Cross-Site Request Forgery)

Browsers attach cookies by **destination**, not by who triggered the request. Cookie proves _whose browser_, not that the user _meant it_.

**Classic CSRF:** forge an **action** using the victim's cookies.

```html
<!-- on evil.com: victim's browser sends cookies to bank.com automatically -->
<form action="https://bank.com/transfer" method="POST">...</form>
```

**Login CSRF:** forge the **login itself**. Victim is logged into the _attacker's_ account and fills it with their own data (cards, files).

```
yourapp.com/callback?code=ATTACKER_CODE&state=...
```

||Classic|Login|
|---|---|---|
|Forged request|`/transfer`|`/callback?code=...`|
|Attacker gains|Action done as victim|Victim's data in attacker's account|
|Defense|SameSite, CSRF token|`state` + PKCE-bound ticket|

- Header-based JWT (localStorage/memory) is **immune to classic CSRF**: the browser doesn't attach it automatically.
- `state` is basically a CSRF token for the OAuth callback.
- **One-liner:** CSRF abuses automatic cookies to make the victim's browser send a request they never intended.

## 2. Cookie flags (what they actually do)

|Flag|Job|
|---|---|
|`HttpOnly`|JS can't read the cookie (stops XSS token theft)|
|`Secure`|Sent over HTTPS only|
|`SameSite=Lax`|Not sent on cross-site POST / subrequests (img, fetch, iframe)|
|`SameSite=Strict`|Not sent on any cross-site request, even clicked links|
|`SameSite=None`|Always sent (needs `Secure`), for cross-domain setups|

**Lax gotcha:** cookies are **still sent on top-level GET navigations** (clicking a link). So never do state-changing actions on GET.

```python
# Set all three explicitly, don't rely on browser defaults
response.set_cookie("token", jwt, httponly=True, secure=True, samesite="Lax")
```

- SameSite is about the **site** (registrable domain). Frontend and API on different domains means Lax cookies aren't sent.
- **One-liner:** HttpOnly stops theft, SameSite stops forged sends, Secure stops sniffing.

## 3. XSS (Cross-Site Scripting)

Attacker's **JS runs inside your page**, so the browser treats it as your code.

```python
# Vulnerable: raw input dropped into HTML
html = f"<p>Hello {name}</p>"   # name = "<script>steal()</script>"
```

- Types: **Stored** (in DB, hits every viewer), **Reflected** (in URL), **DOM-based** (`innerHTML`).
- Can: read localStorage, call APIs as the user, modify the page.
- Defense: escape output (React does by default; avoid `dangerouslySetInnerHTML`), HttpOnly cookies, CSP, sanitize HTML (DOMPurify).
- HttpOnly stops _reading_ the token, but injected JS can still _use_ the session while the page is open.

||XSS|CSRF|
|---|---|---|
|Code runs in|**Your** page|Attacker's own page|
|Can read responses/tokens|Yes|No (blind request)|
|Main defense|Escaping, CSP, HttpOnly|SameSite, CSRF token|

- XSS can read CSRF tokens too, so it beats CSRF defenses.
- **One-liner:** XSS injects attacker JS into a trusted page; escape output, use HttpOnly and CSP.

## 4. SQL Injection

User input becomes part of the SQL, so the attacker rewrites the query.

```python
# Vulnerable
cur.execute(f"SELECT * FROM users WHERE email = '{email}'")
# email = "' OR '1'='1' --"  -> always true, `--` comments out the rest

# Fixed: parameterized, input is data, never SQL
cur.execute("SELECT * FROM users WHERE email = %s", (email,))
```

- Also: never compare raw passwords in SQL; fetch by email, verify with bcrypt/argon2 in code.
- Go equivalent: `db.Query("... WHERE id = $1", id)` instead of `fmt.Sprintf`.
- **One-liner:** concatenated input changes query logic; parameterized queries separate data from SQL.

## 5. IDOR / Broken Access Control

Change an ID in the request, see someone else's data: `/orders/101` becomes `/orders/102`.

```python
order = db.get_order(order_id)
if order.user_id != current_user.id:   # ownership check on EVERY request
    abort(403)
```

- "Logged in" is not "allowed". Always check ownership/role server-side.
- #1 on the OWASP Top 10 and the most common real-world bug.
- **One-liner:** authentication says who you are, authorization says what you may touch; check both.

## 6. Replay Attack

A captured **valid** request/token is sent again.

- Defenses: **nonce**, timestamp/expiry, **single-use** tokens.
- In OAuth: nonce ties an ID token to one login; signature checks only prove it's _genuine_, not _fresh for this login_.
- My project examples: single-use 2-min hand-off ticket, single-use state row (`SELECT ... FOR UPDATE` + `DELETE`), refresh token rotation.
- Attacker can only impersonate the token's own `sub`, repeatedly, until expiry.
- **One-liner:** replay reuses a genuine credential; binding it to one session and making it single-use kills it.

## 7. Brute Force / Credential Stuffing

- Brute force: guess many passwords. Stuffing: reuse leaked email/password pairs from other breaches.
- Defense: rate limit, lockout/backoff, MFA, bcrypt/argon2 (slow hashes, not plain SHA).

## 8. MITM (Man-in-the-Middle)

Attacker reads or alters traffic on the network.

- Defense: HTTPS/TLS everywhere, HSTS, cert validation, pinning for sensitive mobile apps.
- The Google <-> backend call is safe because it's server-to-server TLS, not through the browser.

## 9. SSRF (Server-Side Request Forgery)

You fetch a user-supplied URL; attacker points it at internal targets.

```python
requests.get(user_url)   # user_url = "http://169.254.169.254/" (cloud metadata) or localhost
```

- Defense: allowlist hosts, block internal/private IP ranges, don't follow redirects blindly.

## 10. Open Redirect

`/login?next=https://evil.com` sends the user to a malicious site after login.

- In OAuth, a loose `redirect_uri` can leak the `code`.
- Defense: strict **allowlist** of redirect targets (exact match, not prefix).

## 11. Clickjacking

Your site is loaded in an invisible `<iframe>`; the victim clicks your button thinking it's something else.

- Defense: `X-Frame-Options: DENY` or CSP `frame-ancestors 'none'`.

## 12. DoS / DDoS

Flood the service so real users can't use it.

- Defense: rate limiting, caching, CDN, autoscaling.

## 13. HMAC (quick recall)

Keyed hash: integrity + authenticity with a shared secret. Used in JWT HS256, webhook signatures.

```python
tag = hmac.new(key, msg, hashlib.sha256).hexdigest()
hmac.compare_digest(tag, expected)   # constant-time, never ==
```

- Don't use `sha256(key + msg)`: length extension attack.
- Symmetric (shared key). Need "anyone verifies, only I sign"? Use RS256/ES256.

## Quick lookup

|Attack|Core idea|Main defense|
|---|---|---|
|CSRF|Forged request via auto cookies|SameSite, CSRF token, `state`|
|XSS|Attacker JS in your page|Escape output, CSP, HttpOnly|
|SQLi|Input becomes SQL|Parameterized queries|
|IDOR|Change ID, see others' data|Server-side ownership check|
|Replay|Resend valid credential|Nonce, expiry, single-use|
|Credential stuffing|Reused leaked passwords|Rate limit, MFA, bcrypt|
|MITM|Intercept traffic|TLS, HSTS|
|SSRF|Server fetches internal URL|Host allowlist|
|Open redirect|Redirect to attacker site|Allowlist redirects|
|Clickjacking|Hidden iframe|`frame-ancestors`|

## Interview priority

SQLi, IDOR, XSS, CSRF, brute force cover most questions at 1.5 YOE. Skim the OWASP Top 10 headings once. If asked something deeper: "I haven't implemented that, but here's how I'd reason about it."