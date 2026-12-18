# JWT Revocation Strategies

Part of [[00 Index]] · Previous: [[Session vs JWT Auth]] · Next: [[RBAC and Design Patterns]]

*From: Authentication & Authorization Notes*

## 2. JWT Revocation Strategies

Because standard JWTs are stateless, instant server-side revocation requires trade-offs:

### Short TTL + Refresh Tokens (Standard Pattern)

- Access tokens have short lifespans (e.g., 5–15 min) and are verified statelessly.
- Long-lived Refresh Tokens (e.g., 7–30 days) are stored statefully in Redis/DB.
- Revoking a session deletes its Refresh Token, causing access to expire when its short TTL runs out.

### Token Versioning (`token_version`)

- An integer `token_version` is stored in the database per user and included inside the JWT payload.
- On incoming requests, the server checks if `JWT.token_version == DB.token_version`.
- Incrementing `token_version` instantly invalidates all active JWTs across all devices for that specific user.

### Blacklisting (with Redis / Bloom Filters)

- Stores revoked token IDs (`jti`) in Redis matching the remaining TTL.
- Bloom filters can be placed in memory for O(1) pre-checks to avoid unnecessary Redis hits.

See also: [[Refresh Token Rotation]], [[Session vs JWT Auth]]
