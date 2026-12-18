# RBAC and Design Patterns

Part of [[00 Index]] · Previous: [[JWT Revocation Strategies]] · Next: [[JWT Anatomy and Algorithms]]

*From: Authentication & Authorization Notes*

## 3. Role-Based Access Control (RBAC)

RBAC handles **Authorization** ("What can you do?") on top of **Authentication** ("Who are you?").

- **Permissions (Scopes):** Granular action titles assigned to API routes (e.g., `post:read`, `post:create`, `post:delete`).
- **Roles:** Groups of permissions assigned to users (e.g., `Editor` gets `post:read` and `post:create`).

### Architecture & Implementation Flow (in Go / Gin)

- **JWT Payload:** User permissions/roles are embedded directly inside the JWT claims at login.
- **AuthMiddleware:** Decodes the token, verifies the signature, and attaches the permissions slice to the request context using `c.Set("userPermissions", permissions)`.
- **`RequirePermission(required string)` Middleware Factory:** Parameterized middleware placed directly on route definitions (e.g., `r.POST("/posts", RequirePermission("post:create"), Handler)`).
- **Validation:** Checks if the required permission string exists in the context array. If found, calls `c.Next()`; otherwise, aborts execution with `c.AbortWithStatusJSON(403, ...)`.

## 4. Software Design Patterns Mentioned

- **Chain of Responsibility Pattern:** Used by web middleware pipelines (e.g., Gin, Express). Requests pass sequentially down an ordered chain of independent handlers (Logger → Auth → RBAC → Handler), where any step can process, pass (`c.Next()`), or halt (`c.Abort()`) execution.
- **Factory Pattern:** Used when creating parameterized middleware functions like `RequirePermission("post:create")`, which return customized middleware handlers based on the input argument.

See also: [[Load Balancing and Gateways]] (section 8) and [[API Gateway]]
