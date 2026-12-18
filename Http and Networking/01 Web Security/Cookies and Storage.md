# Cookies and Storage

Part of [[00 Index]] · Previous: [[XSS]] · Next: [[Web Security Summary]]

Attack details live in [[XSS]], [[CSRF]] and [[Clickjacking]]. This note only covers _what each storage option is_ and _which flag or property defends against what_.

## Origin vs Site (needed for everything below)

- **Origin** = protocol + domain + port. `https://bank.com` and `http://bank.com` are different origins. localStorage, sessionStorage and IndexedDB are scoped by origin.
- **Site** = the registrable domain (e.g. `bank.com`), looser than origin. `SameSite` cookies are judged by site, not origin.
- **Top-level navigation** = the address bar changes (click a link, type a URL, redirect). A request made from inside a page you stay on (`fetch`, `<img>`, `<iframe>`, hidden form) is _not_ top-level.

## Storage options at a glance

||Cookie|localStorage|sessionStorage|IndexedDB|
|---|---|---|---|---|
|Scoped by|Domain (+ path)|Origin|Origin + **tab**|Origin|
|Sent to server|**Automatically** on every request to that domain|Never (JS must attach)|Never|Never|
|Size|~4 KB|~5-10 MB|~5 MB|Hundreds of MB+|
|Lifetime|Until expiry, or session|Until cleared manually|Until the tab closes|Until cleared manually|
|Sync / async|n/a|**Sync** (blocks main thread)|Sync|**Async**|
|Data type|Strings|Strings only (`JSON.stringify`)|Strings only|Objects, blobs, files, indexed queries|
|JS can read|Same domain, **not if HttpOnly**|Same origin|Same origin|Same origin|
|Shared with subdomains|Yes, if `Domain` is set|No|No|No|
|Typical use|Session / auth, server-visible state|Theme, UI prefs, small cache|Multi-step form state, one-time flow data|Offline-first apps, PWAs, big caches, files|

## localStorage

- **Who can read it:** _any_ JS running on the same origin. That includes your own code, third-party scripts (analytics, CDN scripts, npm packages) and any injected script via XSS.
- **Who can't:** other origins. `evil.com` can't touch `bank.com`'s localStorage, and `http://` vs `https://` are separate.
- **Never sent to the server automatically**, so it has no CSRF exposure. A forged cross-site request can't attach it.
- **Synchronous:** every read/write blocks the main thread. Big values + `JSON.parse` / `JSON.stringify` can freeze the UI. This is the reason to move heavy data to IndexedDB.
- **No expiry:** stays until the user clears it or your code removes it.

**Attacks relevant to it**

|Attack|Applies?|Note|
|---|---|---|
|XSS|**Yes, main threat**|Any script on the page can do `localStorage.getItem(...)`. See [[XSS]]|
|Malicious dependency / third-party script|**Yes**|Same effect as XSS: it runs as your origin|
|CSRF|No|Not auto-sent, and CSRF is blind (can't read anything). See [[CSRF]]|
|Clickjacking|Not directly|Not about storage. See [[Clickjacking]]|

**Good for:** theme, language, UI state, non-sensitive cache.  
**Bad for:** long-lived auth tokens, anything an attacker gains from by reading.

## sessionStorage

- Same API and same security properties as localStorage (same-origin JS can read it, XSS-readable, never sent to server).
- Scoped to a **single tab**: survives refresh, wiped when the tab closes. A second tab on the same site gets its own empty copy.
- Use for temporary flow state, not for secrets.

## IndexedDB

- Browser's built-in async database: structured data, indexes, large capacity.
- Same-origin rules as localStorage, so it is **equally exposed to XSS**. It is a bigger drawer, not a safer one.
- Raw API is clunky (callbacks/events), so wrappers like `idb` or Dexie are common.

## Cookies

```
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Max-Age=3600; Path=/
```

### Attributes

|Attribute|What it does|Defends against / purpose|
|---|---|---|
|`HttpOnly`|JS can't read or modify it (`document.cookie` hides it)|**Cookie theft via XSS.** Does _not_ stop XSS itself, and doesn't stop CSRF|
|`Secure`|Only sent over HTTPS|**Sniffing on plain HTTP** (e.g. shared Wi-Fi)|
|`SameSite`|Controls whether the cookie is sent on cross-site requests (see below)|**CSRF** (and makes cross-site iframes load logged-out)|
|`Domain`|Which domain(s) receive the cookie. If set (`Domain=bank.com`), subdomains get it too. If omitted, only the exact host|Scoping. Setting it widens exposure to every subdomain|
|`Path`|Only sent for URLs under this path|**Convenience, not security** (same-origin JS can get around it)|
|`Expires` / `Max-Age`|Lifetime. If neither is set, it's a **session cookie** (dies when the browser closes)|Limits the window a stolen cookie is useful|
|`__Host-` prefix|Name prefix that forces `Secure`, `Path=/`, and no `Domain`|Stops a sibling subdomain from overriding or planting the cookie|

### SameSite values

|Value|Cookie sent on cross-site requests?|
|---|---|
|`Strict`|Never. Even clicking a link from another site arrives logged-out|
|`Lax`|Only on **top-level navigation + safe method (GET)**. Blocks cross-site POST, `fetch`, `<img>`, `<iframe>`|
|`None`|Always. **Requires `Secure`.** The old, risky behavior|

Details worth remembering:

- Lax checks two things: did the user actually navigate (address bar changed)? is the method safe? Cookie is sent only if **both** are yes.
- A redirect always lands as a **GET**. A POST only happens when a click or JS triggers it, and `evil.com` can't click buttons on `bank.com`'s page.
- Lax leaves one gap: apps that change state on GET. Rule: **never change state on GET.**
- Chrome has a "Lax + POST" grace window (~2 minutes) for cookies with **no explicit `SameSite`**. Setting `SameSite=Lax` explicitly removes it.
- Redirect codes 307/308 preserve the method, 301/302 usually flip to GET. A side fact, since Lax blocks cross-site POST either way.
- `SameSite` is about **site**, not origin, so it does not protect between subdomains of the same site.

## What protects against what

|Threat|Defense|Note|
|---|---|---|
|Cookie stolen by XSS|`HttpOnly`|XSS can still _use_ the cookie by sending same-origin requests, so `HttpOnly` is damage limiting, not a fix. See [[XSS]]|
|Token stolen from localStorage|Don't store tokens there; prevent XSS (output escaping, CSP)|Short-lived access tokens limit the damage|
|CSRF|`SameSite=Lax/Strict` + CSRF token|Layered. Older browsers and `SameSite=None` still need tokens. See [[CSRF]]|
|Sniffing on HTTP|`Secure` (+ HTTPS everywhere)||
|Cookie planted/overridden from a subdomain|`__Host-` prefix, avoid broad `Domain`||
|Clickjacking|`frame-ancestors` / `X-Frame-Options`|`SameSite=Lax` helps (framed page loads logged-out) but isn't the real fix. See [[Clickjacking]]|
|Sensitive data over-sent|Keep cookies small, scope with `Domain`/`Path`|Cookies ride along on _every_ request|

## Where to store auth tokens

|Option|Pros|Cons|
|---|---|---|
|`HttpOnly` + `Secure` + `SameSite` cookie|JS can't steal the token|CSRF becomes a concern (handled by SameSite / CSRF token); awkward across domains|
|localStorage + `Authorization: Bearer` header|Simple, works cross-domain, no CSRF|Any XSS or malicious script reads it|
|Access token in **memory** + refresh token in `HttpOnly` cookie|Best of both: nothing persistent for XSS to grab, refresh survives reloads|More moving parts (interview-relevant)|

Rules of thumb:

- Session/auth cookie: `HttpOnly; Secure; SameSite=Lax`.
- A CSRF token read by the page (cookie or meta tag) must be **JS-readable**, so it can't be `HttpOnly`.
- Preferences and UI state: localStorage. Big or structured data: IndexedDB.

## Interview one-liners

- **Cookie vs localStorage:** cookies are auto-sent to the server and can be hidden from JS (`HttpOnly`); localStorage is JS-only, bigger, never sent. Cookies face CSRF, localStorage faces XSS.
- **Where do you store a JWT?** `HttpOnly + Secure + SameSite` cookie is safer against theft but brings CSRF concerns; localStorage is easier but exposes the token to XSS. Name both sides of the trade-off.
- **Why is localStorage slow for big data?** It is synchronous and blocks the **main thread**; IndexedDB is async.
- **What does `Secure` do?** HTTPS only. **What does `HttpOnly` do?** Hides from JS. **What does `SameSite` do?** Restricts cross-site sending.

## To revise later

- `__Host-` / `__Secure-` cookie prefixes
- Refresh token rotation
- CSP (Content Security Policy) and `frame-ancestors`
- CORS vs SameSite (different mechanisms, often confused)
- Event loop / main thread (why sync storage blocks)