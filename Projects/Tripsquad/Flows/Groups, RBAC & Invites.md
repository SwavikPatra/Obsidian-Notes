# Groups, RBAC & Invites: Interview Revision Notes

_TripSquad's groups, roles, join requests and invite links (Go + Gin + Postgres, React Native / Expo frontend with deep links for invites. Confirm the exact framework before the interview)._

## 1. The 30-second pitch

A user creates a group and instantly becomes its only `super_admin`. There are three roles: `super_admin`, `admin`, and `member`. People join in four ways: an admin adds them directly, an admin sends an invite, the user sends a join request, or the user opens an invite link. Invites and join requests live in **one table** (`group_join_requests`), and every pending row expires after 24 hours. All permission checks live in the **service layer**, and the database backs up one critical rule: a group can have **at most one super_admin**. Public invite links show a safe preview with no login, but accepting needs a JWT.

**Closing line:** _"I kept authorization in one layer with a database backstop for the critical invariant. The weak spot is the shared requests table, where the implicit direction made the checks order-sensitive. I would add an explicit type column and fix the unique constraint."_

## 2. How the flow works

**Create and manage a group**

1. Any logged-in user creates a group and becomes `super_admin` in the same step.
2. Members can read the group and its member list. Admins and above can edit info, add members, and remove members. Only the super_admin can delete the group.

**Invite flow (admin → user)**

1. Admin sends an invite. A row is stored with `from_user_id = admin` and `to_user_id = target`.
2. The target sees it in their inbox and accepts or declines.
3. On accept, the target is added as a `member` and the row becomes `accepted`.

**Join request flow (user → group)**

1. User sends a join request. A row is stored with `from_user_id = to_user_id = the user`.
2. Admins see it in the group's request list and accept or decline.
3. On accept, the requester is added.

**Invite link flow**

1. Anyone with the link can open a public preview: group name, member count, avatar. No emails or private data.
2. To join, they log in and call accept. Existing members are rejected, and everyone else is added as `member`.

**Expiry and renewal**

- Every insert sets `expires_at = now + 24h`.
- Re-sending first looks for a live pending row and just extends its expiry. Otherwise it inserts a new row.
- All reads filter on `status = 'pending' AND expires_at > now`. Expired rows are hidden but never deleted.

## 3. Code layout and auth (for reference only)

- **Layers:** handlers only parse input, **services hold all the rules**, repositories hold the SQL. Separate files for groups, requests, and invite links.
- **Migrations:** 003 (groups, members, role enum), 005 (join requests), 011 (expiry column and index).
- **Auth:** a global default-deny JWT middleware. Only the two invite-preview GETs are public.
- **Frontend:** group screen (requests inbox), settings screen (role toggle, permission toggles), invite screens (link share, preview, accept), home tab and profile (request inbox).
- **Libraries:** Gin (routing, path params, binding), PostgreSQL (enums `member_role` and `request_status`, partial unique indexes, `ON CONFLICT DO NOTHING`), google/uuid (ID parsing and validation in handlers).

## 4. Database design

**groups and group_members**

- `group_members` has `UNIQUE(group_id, user_id)` and a `role` enum: `member`, `admin`, `super_admin`.
- A **partial unique index** on `group_id WHERE role = 'super_admin'` means the database itself guarantees at most one super_admin per group.
- Foreign keys use CASCADE, so deleting a group or user cleans up members.

**group_join_requests**

- `group_id`, `from_user_id`, `to_user_id`, `status` enum (`pending`, `accepted`, `declined`, `cancelled`), and `expires_at`.
- A partial index on `expires_at WHERE status = 'pending'` was added for cleanup, but **no cleanup job exists**.
- The original `UNIQUE(group_id, to_user_id, status)` constraint causes problems (see section 7).

## 5. Permission rules (RBAC)

|Operation|Who can do it|
|---|---|
|Create group|Any logged-in user (becomes super_admin)|
|View group / members|Members|
|Edit group info|Admin and above|
|Add or remove member|Admin and above (cannot remove a super_admin)|
|Change a role|See below|
|Leave group|Any member (super_admin blocked while others remain)|
|Delete group|Super_admin only|
|Send invites / view group requests|Admin and above|

**Role-change rules**

- Super_admin can change anyone's role, but cannot demote themselves, cannot promote someone _to_ super_admin, and cannot demote the last super_admin.
- Admin can only promote `member → admin`, and cannot touch other admins, the super_admin, or their own role.
- Members cannot change roles.

## 6. Concepts and design decisions (the "why")

- **RBAC.** Permissions are attached to roles, not individual users. Users get a role per group. Only three roles because that covers owner, helpers and regular members without a permission matrix. The next step would be a permissions table (role → permissions) so groups can customize things like "members can invite". The fake settings toggles hint at this need.
- **Authorization in the service layer.** Rules like "admin can only promote members" depend on data (the target's current role), so they belong with the business logic. Handlers stay thin, and the rules are reusable and testable in one place.
- **Defense in depth + partial unique index.** The service checks "cannot remove the only super_admin" for friendly errors. The partial unique index (a uniqueness rule that applies only to rows matching a condition) makes two super_admins impossible even if a new code path has a bug.
- **Default-deny auth.** Every route needs a JWT unless explicitly listed as public, so new routes are safe by default.
- **One table for invites and join requests.** Both are "a pending request to join a group with an expiry and a status", so one table gives one set of queries, one inbox, one expiry mechanism. Direction is encoded in data: `from == to` means join request, `from != to` means invite. The trade-off is that the authorization branches become order-sensitive (see the self-accept bug).
- **Filter-based expiry, 24 hours.** Old invites should not live forever, and a day is long enough to respond. Rows never move to an `expired` status, every query re-checks `expires_at > now`, so no background job is needed. The cost: expired rows pile up, there is no clean `expired` state for reporting, and the status-keyed unique constraint can block re-inserts.
- **Hand-rolled upsert.** For re-sends: SELECT a live row, update it if found, otherwise insert. It works but does not use a database constraint to express the intent.
- **Public preview vs authenticated accept.** Preview is read-only and returns only name, member count and avatar, so people can see the group before signing up. Accepting is an action that needs a known identity and the member check, so it requires JWT.
- **`ON CONFLICT DO NOTHING` on add-member.** Makes the add idempotent: clicking accept twice does not error or create duplicates.
- **`:memberId` is the user ID, not the membership row ID.** The frontend already has `user_id` on every member, and permission checks look up the role by `(group, user)`. Simpler, but the naming is confusing.
- **Invite links are just the group ID.** Safe enough for a preview, but they cannot be revoked or limited. Better: random unguessable tokens per link, with optional expiry, max uses and revocation.
- **N+1 query problem.** One extra query per item in a loop. Here: the role is fetched per group when listing a user's groups.

## 7. Bugs and gaps, each with a fix

|Issue|Why it matters|Fix|
|---|---|---|
|**User-side accept/decline/cancel always returns 400.** Routes use `:id` but the shared handler reads `:requestId`, so UUID parsing fails with "Invalid request ID".|The inbox cannot accept invites at all.|Make the param names match, and add a route test (this is the kind of bug route-level tests catch).|
|**Self-acceptance of join requests.** For a join request, `to == from == requester`, so the "caller is the target" branch matches first and adds the requester with no admin approval.|Authorization hole. Anyone can join any group.|Check the join-request case (`from == to`) first, or store an explicit `type` column.|
|**Unique constraint on `(group, to_user, status)`.** Expired pending rows stay `pending`, so re-sending collides. A second `accepted` row collides too.|Raw database errors, and users cannot be invited again.|Replace it with a partial unique index on `WHERE status = 'pending'`, and purge or mark expired rows.|
|**Last member can leave.** The block only applies when more than one member exists.|A group with zero members that nobody can manage.|Delete the group when the last member leaves, or require transferring ownership first.|
|**Avatar and profile-picture endpoints have no role check.**|Any logged-in user who knows a group ID can change its picture.|Require admin and above.|
|**Permission toggles are UI-only.** The app sends the fields, but the request struct only binds name and description.|Settings look saved but are not.|Add the fields to the DTO and the database, or remove the toggles.|
|**`is_incoming` means different things** in different queries.|Confusing and bug-prone.|Return an explicit `direction` field.|
|**N+1 role lookups** when listing a user's groups.|Slower as the number of groups grows.|Join the role into the main query.|
|**No cleanup job, no pagination, no request history.**|Table growth, and nothing can be audited.|Scheduled purge, cursor pagination, and keep terminal rows.|
|**No rate limiting on the public preview**, and admins can add any user by email without consent.|Group enumeration, and unwanted additions.|Rate-limit the endpoint, and send invites instead of direct adds.|

**Fix priority:** broken inbox routes (a feature that does not work), then the self-accept hole (security), then the unique constraint (data model), then the avatar RBAC, then the fake toggles.

## 8. Most important interview questions

**Q1. How is authorization structured in your app?** JWT middleware authenticates every route by default. Then the service layer checks the caller's role in the specific group before each operation. Handlers only parse and validate input.

**Q2. Explain your role model and the rules for changing roles.** Three roles. Super_admin can change anyone except demoting themselves, promoting to super_admin, or demoting the last super_admin. Admin can only promote members to admin. Members cannot change roles.

**Q3. How do you guarantee a group never has two super_admins?** A partial unique index on `group_id WHERE role = 'super_admin'`. The service also checks, so users get a friendly error instead of a database error.

**Q4. How do invites and join requests share one table?** Direction is encoded by `from_user_id` and `to_user_id`. For an invite they differ (admin → target). For a join request they are the same user. The service branches on that.

**Q5. Is there any security flaw in that design?** Yes. The service checks "caller is the target" before the join-request branch, and for a join request the requester matches that first check, so they can approve their own request. The fix is to check the `from == to` case first, or add an explicit `type` column.

**Q6. How does invite expiry work?** Every pending row gets `expires_at = now + 24h`. Reads filter out expired rows and re-sending extends the live one. Nothing is deleted, so expired rows pile up.

**Q7. What are the downsides of filter-based expiry?** Table growth, no clean `expired` state for reporting, and the unique constraint on status can block re-inserts. A cleanup job or a proper status transition fixes it.

**Q8. How do public invite links work securely?** The preview endpoint is public but returns only safe data. Accepting requires JWT, rejects existing members, and inserts with `ON CONFLICT DO NOTHING`. The weakness is that the link is just the group ID, so it cannot be revoked or limited.

**Q9. How would you improve invite links?** Generate random, unguessable tokens per link, with optional expiry, max uses, and revocation, instead of using the group ID directly.

**Q10. Why would the inbox accept button fail?** The route is registered with `:id` but the handler reads `:requestId`, so the UUID parse fails and returns "Invalid request ID". It shows why route-level tests matter.

**Q11. What happens when the only super_admin wants to leave?** If other members exist, they are blocked and must transfer ownership first. If they are the last member, they can leave, and the group is orphaned. That is a bug I would fix by deleting the group.

**Q12. How would you make RBAC more flexible?** Move from fixed roles to a permissions table (role → permissions), so groups can enable things like "members can invite" or "members can edit". The fake toggles in the settings screen hint at this need.

**Q13. What is the N+1 problem in your code and how do you fix it?** When listing a user's groups, I fetch the role with one query per group. A single query joining `group_members` returns everything at once.

**Q14. How would you test this feature?** Table-driven unit tests on the role-change rules (every actor/target/new-role combination), integration tests for the invite and join-request flows including expiry, and route tests to catch param mismatches.

**Q15. What would you fix first?** The broken inbox routes (a feature that does not work), then the self-accept hole (a security issue), then the unique constraint (a data-model problem), then the missing role check on avatars.