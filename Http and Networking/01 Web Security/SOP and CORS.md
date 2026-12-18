# SOP and CORS

Part of [[00 Index]] · Next: [[CSRF]]

## The threat model

The user's machine is fine, but the web pages they visit are not trustworthy. A user logged into bank.com may open evilsite.com in another tab (via a phished link, an ad, etc.). The attacker is not at the laptop. The attacker only controls a web page.

**Key fact:** the browser attaches cookies automatically to every request going to a domain, regardless of which page triggered the request. All three topics ([[SOP and CORS]], [[CSRF]], [[XSS]]) follow from that.

## 1. Same-Origin Policy (SOP) and CORS

- **Origin = scheme + host + port.** `https://bank.com`, `http://bank.com` and `https://bank.com:8443` are three different origins.
- **SOP** is the browser's default rule: JS on one origin cannot read responses from another origin.
- **CORS** is a controlled relaxation of SOP. The server declares which origins may read its responses (`Access-Control-Allow-Origin`), and the browser enforces it.

### Why the browser enforces it, not the server

- Only the browser knows which page triggered the request.
- The browser sets the `Origin` header itself and page JS cannot forge it.
- A server sees only cookies and headers, so it can't tell a user's click from a hidden script. `curl` can send any `Origin` it likes, so the header only means something when a real browser sets it.
- CORS therefore never replaces server-side authentication and authorization.

### Simple vs non-simple requests

| Type | Examples | Preflight? | What happens |
|---|---|---|---|
| Simple | Plain GET, form POST | No | Request reaches the server and runs. Browser only hides the response from the evil page. |
| Non-simple | DELETE, PUT, JSON POST, custom headers | Yes (OPTIONS first) | If the server doesn't allow the origin, the browser never sends the real request. |

Preflight details:

- OPTIONS carries the `Origin` header but no cookies and no CSRF token.
- Blocking non-simple requests is a side effect of preflight, not its main purpose.

### Misconfigurations that break it

- Reflecting any `Origin` back with `Allow-Credentials: true`.
- `*` combined carelessly with credentials.
- Either one lets evilsite.com read authenticated responses (including CSRF tokens).

**CORS protects:** reading data cross-origin.
**CORS does not protect:** simple requests from executing (a form POST still runs).

See also: [[Web Security Summary]]
