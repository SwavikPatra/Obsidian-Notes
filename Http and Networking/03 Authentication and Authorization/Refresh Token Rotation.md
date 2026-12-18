# Refresh Token Rotation

Part of [[00 Index]] · Previous: [[JWT Anatomy and Algorithms]] · Next: [[JWT Security Risks]]

## 3. Token Rotation (Refresh Token Rotation)

Token Rotation is a security mechanism applied to long-lived Refresh Tokens to prevent replay attacks and token theft.

### The Problem

If a Refresh Token is stolen, the attacker can indefinitely generate valid Access Tokens.

### The Solution: Rotation + Reuse Detection

- **Single-Use Refresh Tokens:** Every time a client uses a Refresh Token to fetch a new Access Token, the server invalidates that Refresh Token and returns a new Access Token + new Refresh Token.
- **Reuse Detection (Breach Protection):** The server tracks parent-child relationships between issued Refresh Tokens (a *token family*).
- **Automatic Revocation:** If an invalidated Refresh Token is presented to the server again (e.g., an attacker tries to reuse a token already exchanged by the legitimate user), the server flags a breach, immediately revokes the entire token family, and logs all sessions out.

See also: [[JWT Revocation Strategies]]
