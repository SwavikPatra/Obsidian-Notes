# JWT Security Risks

Part of [[00 Index]] · Previous: [[Refresh Token Rotation]]

## 4. Key Security Risks & Mitigations

### 1. Token Theft via XSS (Cross-Site Scripting)

- **Risk:** Storing JWTs in `localStorage` or `sessionStorage` leaves them vulnerable to malicious JavaScript running on the page.
- **Mitigation:** Store short-lived Access Tokens in app memory (JS variables) and long-lived Refresh Tokens in `HttpOnly`, `Secure`, `SameSite=Strict` cookies, which JavaScript cannot read.

### 2. Algorithm Downgrade Attacks (`"alg": "none"`)

- **Risk:** Attackers modify the header to `{"alg": "none"}` and remove the signature. Vulnerable backend libraries may accept the unsigned token as valid.
- **Mitigation:** Explicitly configure your backend JWT parser to allow only trusted algorithms (e.g., strictly `HS256` or `RS256`) and reject `"none"`.

### 3. Key Confusion Attack (HMAC vs. RSA)

- **Risk:** An attacker takes an asymmetric public key (RS256), changes the token header to symmetric HS256, and signs the token using the public key as the secret. If the server uses HS256 verification naively, it succeeds using the public key it already stores.
- **Mitigation:** Force strict algorithm matching per endpoint/verifier and never dynamically rely on the `alg` header supplied by the client.

### 4. CSRF (Cross-Site Request Forgery)

- **Risk:** If Refresh Tokens or Access Tokens are sent via cookies automatically by the browser, cross-origin requests might trigger unauthorized state changes.
- **Mitigation:** Use `SameSite=Lax` or `SameSite=Strict` cookie flags, alongside Anti-CSRF tokens or custom request headers (`X-Requested-With`).

### 5. Stale Claims & Delayed Revocation

- **Risk:** Claims stored in the JWT (like user roles) become out-of-date if a user is demoted or banned while their Access Token is still valid.
- **Mitigation:** Keep Access Token TTLs very short (e.g., 5–15 minutes) or combine with lightweight server-side checks like `token_version`.

See also: [[XSS]], [[CSRF]], [[Cookies and Storage]], [[JWT Revocation Strategies]]
