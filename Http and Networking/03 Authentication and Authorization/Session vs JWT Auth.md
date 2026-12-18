# Session vs JWT Auth

Part of [[00 Index]] · Next: [[JWT Revocation Strategies]]

*From: Authentication & Authorization Notes*

## 1. Session-Based vs. Token-Based (JWT) Auth

The primary distinction comes down to where state is stored.

| Feature | Session-Based Auth | JWT / Token-Based Auth |
|---|---|---|
| State Location | **Stateful:** Server stores session data in DB or memory/Redis. | **Stateless:** Server stores no session state. State is baked into the token payload. |
| Verification | Server performs a database/cache lookup using the client's Session ID. | Server validates signature mathematically using a secret key: `HMAC(header + payload, secret)`. |
| Revocation | **Instant:** Deleting the session record on the server immediately invalidates access. | **Complex:** Tokens remain valid until TTL expires, unless server state (e.g., blacklist or token version) is introduced. |
| Scalability | Requires shared session storage (e.g., Redis cluster) across multiple server instances. | Scalable out-of-the-box; any server instance holding the secret key can validate incoming tokens. |

See also: [[JWT Revocation Strategies]], [[JWT Anatomy and Algorithms]]
