# JWT Anatomy and Algorithms

Part of [[00 Index]] · Previous: [[RBAC and Design Patterns]] · Next: [[Refresh Token Rotation]]

## 1. Anatomy of a JWT

A JSON Web Token consists of three base64url-encoded string segments separated by dots (`.`): `Header.Payload.Signature`

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

### A. Header

Contains metadata about the token and the cryptographic algorithm used to sign it.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### B. Payload (Claims)

Contains the statements/claims about the user or entity, along with contextual data. Claims fall into three categories:

**Registered Claims (Standardized):**

- `sub` (Subject): The unique user ID (e.g., `"usr_9876"`).
- `iss` (Issuer): Who issued the token (e.g., `"https://auth.myapi.com"`).
- `exp` (Expiration Time): Unix timestamp after which the token is invalid.
- `iat` (Issued At): Unix timestamp when the token was created.
- `jti` (JWT ID): Unique identifier for the token (used for revocation/blacklisting).

**Public Claims:** Custom key-value pairs defined by collision-resistant names (e.g., `"https://example.com/is_admin"`).

**Private Claims:** Custom key-value pairs created for sharing information between parties (e.g., `"role": "editor"`, `"permissions": ["post:read", "post:create"]`).

> **Critical Note:** The payload is *encoded*, not *encrypted*. Anyone who intercepts the token can base64-decode the payload and read its contents. Never put sensitive data (like passwords, credit cards, or SSNs) inside a JWT payload.

### C. Signature

Used to verify that the sender is who it says it is and to ensure the message wasn't tampered with along the way.

$$\text{Signature} = \text{Algorithm}\Big(\text{base64UrlEncode}(\text{Header}) + "." + \text{base64UrlEncode}(\text{Payload}), \text{Secret/Private Key}\Big)$$

## 2. Signing Algorithms

JWTs rely on cryptographic algorithms to generate signatures:

| Category | Algorithm Type | How It Works | Use Cases |
|---|---|---|---|
| Symmetric | HMAC (HS256, HS384, HS512) | Uses a single shared secret key for both signing and verifying the token. | Single monolithic backends or microservices sharing a secure key vault. |
| Asymmetric | RSA / ECDSA (RS256, ES256) | Uses a Private Key to sign the token and a Public Key to verify it. | Microservice architectures, OAuth2/OIDC providers (e.g., Auth0, Firebase), where third-party or isolated services need to verify tokens without access to the secret key. |

See also: [[JWT Security Risks]], [[Session vs JWT Auth]]
