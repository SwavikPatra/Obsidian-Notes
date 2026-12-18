# Web Security Summary

Part of [[00 Index]] · Previous: [[Cookies and Storage]]

## Summary

| | CORS / SOP | CSRF protection | XSS prevention |
|---|---|---|---|
| Threat | Evil origin reading your responses | Evil origin triggering actions with your cookies | Attacker code running as your site |
| Enforced by | Browser (server declares policy) | Server (token, Origin check) plus browser (SameSite) | Developer (escaping) plus browser (CSP) |
| Stops | Cross-origin reads; non-simple requests via preflight | Forged POST/PUT/PATCH/DELETE | Script injection |
| Fails when | Origins reflected / `*` with credentials | XSS, CORS misconfig, subdomain cookie planting, state-changing GETs | Unescaped output, `innerHTML`, no CSP |

**Priority order:** prevent XSS first, then CSRF protection (SameSite cookies plus tokens), then a strict CORS config. Add HttpOnly, CSP and re-authentication as extra layers.

## One-line memory aids

- **CORS:** stops other sites from reading.
- **CSRF:** stops other sites from doing.
- **XSS:** the attacker becomes the site.

See: [[SOP and CORS]], [[CSRF]], [[XSS]], [[Cookies and Storage]]
