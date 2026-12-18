# Itinerary Activities: Interview Revision Notes

*Revision note for TripSquad's per-group trip itinerary feature (Go + Gin + Postgres).*

## 1. The 30-second pitch

The itinerary feature is simple CRUD on one table, `itinerary_activities`. Each row is a flat activity belonging to a group and a date (`YYYY-MM-DD`), with a title, optional time, location, notes, coordinates, and documents. There is no parent "day" or "itinerary" object, so the **client groups activities by date**. Edit rights are computed per row: you can edit or delete an activity if you are **its author or an admin/super\_admin** of the group, and the API returns this as a `can_edit` flag. Updates are **partial**: an empty field means "leave unchanged". A second, older "itineraries + days" stack exists in the codebase but is **dead code**.

One line to remember: **"Flat activities keyed by group and date, author-or-admin edit rights returned as can\_edit, partial updates by sentinel, and a dead parallel stack I know about."**

## 2. How the flow works

**Create**

1. Client posts to the group's activities endpoint with title, date, and optional fields.
2. Service parses the date strictly as `YYYY-MM-DD`, sets the author to the caller, and inserts.
3. Returns 201 with `can_edit: true`. The global activity middleware logs it and notifies group members.

**List**

1. Client loads the group and its activities in parallel.
2. Repository returns rows ordered by date, then time, and never returns null (an empty list instead).
3. Service computes `can_edit` for each row.
4. The client buckets rows by date and sorts by the time string.

**Update (partial)**

1. Load the activity, then check `canEdit`. If not allowed, return 403.
2. Walk through fields one by one: empty string (or nil pointer or slice) means "keep the old value"; otherwise overwrite. A new date is re-parsed strictly.
3. The repository then writes **all columns** unconditionally, so the partial logic lives in the service.

**Delete**

1. Load, check `canEdit`, then hard delete.

**canEdit rule**

- Author of the row: yes.
- Otherwise look up the caller's role in the group: `admin` or `super_admin` is yes, anyone else is no.

## 3. Where things live (for reference only)

- **Routes:** `GET|POST /groups/:id/activities` and `GET|PUT|DELETE /groups/:id/activities/:activityId`.
- **Handler:** parses IDs and the JWT user, maps errors to status codes.
- **Service:** all rules (`canEdit`, date parsing, partial update).
- **Repository:** SQL only.
- **Migration:** 012 creates the live table.
- **Frontend:** the itinerary screen (groups by date) and a setup screen that handles both create and edit.
- **Dead stack:** a separate itineraries/days routes, handler, service, and repository that are never constructed in `main.go`, plus three orphaned migrations.

## 4. Tech and libraries (important ones)

- **Gin:** routing and path parameters.
- **PostgreSQL** via **lib/pq:** `DATE`, `DECIMAL(10,7)` for coordinates, `JSONB` for documents.
- **google/uuid:** IDs and parsing.
- **Go `time` package:** strict date parsing with the layout `"2006-01-02"`.
- **JWT** with default-deny middleware for auth.
- **Frontend:** React Native / Expo with `fetch`. *(Confirm the exact framework before the interview.)*

## 5. Database design

**itinerary\_activities**

- `id` UUID primary key, `group_id` and `user_id` (author), both with CASCADE.
- `title` (required), `date` as a real `DATE`, `time` as free-form text like "HH:MM".
- Optional `location`, `notes`, `icon`, `original_url`.
- `lat` and `lng` as `DECIMAL(10,7)`, about 1 cm of precision.
- `documents` as JSONB defaulting to an empty array.
- `created_at` and `updated_at`, with no trigger, so `updated_at` is only right because the update code sets it.
- Indexes on `group_id` and `date`. There is no uniqueness rule, so duplicates are allowed.

**Key idea:** the table is deliberately flat. Grouping by day is a presentation concern handled in the client, which avoids needing separate day rows.

## 6. Core concepts to be able to explain

- **CRUD with ownership-based authorization.** The creator and the group admins can modify an item. Others can only view.
- **Computed permission flag (`can_edit`).** The server decides what the client may show, so the UI never guesses permissions. It still must be enforced on the server, because the flag is only a hint.
- **Partial update with sentinel values.** Empty string or nil means "unchanged". Easy for the client, but it cannot express "clear this field".
- **Pointers for optionality in Go.** `*float64` lets you tell "not provided" from "zero". Plain strings cannot.
- **PATCH semantics.** A true partial update is PATCH. This API uses PUT with PATCH-like behavior.
- **Strict date parsing.** Go's reference layout `2006-01-02` rejects bad formats early.
- **JSONB with lib/pq.** Pass the value as a string, not `[]byte`.
- **N+1 query problem.** Doing one role lookup per row in a list.
- **Error mapping.** Turning service errors into HTTP codes. Sentinel errors with `errors.Is` are better than comparing error strings.
- **Dead code and liveness.** The test for "is this used?" in Go is whether `main.go` ever constructs it.

## 7. Why this, not that (design decisions)

**Why flat activities instead of itinerary → days → activities?** It is far simpler: one table, one set of endpoints, and no day management. For a group trip planner, "activities on a date" is enough. The client groups by date. The trade-off is no day-level data (like a day title or notes).

**Why a `DATE` column for date but `TEXT` for time?** Date needs sorting and filtering, so a real type pays off. Time is just display and ordering within a day, and the client sends free-form "HH:MM". The cost is no validation of the time value.

**Why author-or-admin for editing?** People should be able to fix their own entries, and admins need to moderate the shared plan. It is the usual "owner or moderator" model.

**Why return `can_edit` in every response?** The client can show or hide edit and delete buttons without duplicating the permission logic.

**Why check permission in the service, not the handler?** The rule needs data (the row's author and the caller's role), and it is business logic. Handlers stay thin.

**Why partial updates with empty-means-skip?** The edit form sends only changed fields, and this keeps the client simple. The trade-off is that you cannot clear a field. Pointers or JSON Merge Patch would fix it.

**Why hard delete instead of soft delete?** Activities are simple plan items with no audit need, and the activity log already records that something was deleted.

**Why JSONB for documents?** Documents are a small list attached to one activity and are always read with it. A separate table would add joins for little benefit.

**Why `DECIMAL(10,7)` for coordinates?** Exact decimal storage with about 7 decimal places, which is centimetre-level precision, with no float rounding surprises.

**Why no unique constraint on (group, date, title)?** Two activities with the same name on the same day are legitimate (for example, two "Lunch" entries). The cost is that accidental duplicates are possible.

## 8. Bugs and gaps, each with a fix

| Issue | Why it matters | Fix |
| --- | --- | --- |
| **No membership check on create, list, and get.** Only update and delete check `canEdit`. | Any logged-in user who knows a group ID can read the whole itinerary and add rows. This is the most serious bug. | Call a `CheckUserIsMember` check at the start of every method, or enforce it in a group-scoped middleware. |
| **Invalid date returns 500, not 400.** The handler only special-cases the authorization error. | Wrong status code for a client mistake. | Use a typed validation error, or validate the date in the handler or DTO binding. |
| **`canEdit` N+1 on list.** One role query per row. | Slower for big itineraries. | Fetch the caller's role once per request, then compare to each row's author in memory. |
| **Cannot clear a field.** Empty string means skip, so notes or location cannot be blanked, and `documents` behaves differently for `nil` and `[]`. | Users cannot remove data they added. | Use pointer fields (`*string`) or JSON Merge Patch, where an explicit null means clear. |
| **Authorization by error-string comparison.** The handler checks `err.Error() == "not authorized..."`. | Any wording change silently turns 403 into 500. | Sentinel errors with `errors.Is`, as the splits code already does. |
| **`updated_at` has no trigger.** | Only correct because the update code writes it. | Add a trigger like the other tables. |
| **No pagination or date-range filter.** The GET returns the whole history. | Grows without bound. | Add `from` and `to` query parameters and a limit. |
| **No validation on documents or `original_url`.** | Oversized or invalid data can be stored. | Validate size, type, and URL format. |
| **Dead itineraries stack and three orphaned migrations.** | Confusing for new developers, and it creates tables nothing uses. | Delete the files and the stale activity-map entry, or finish wiring it. |

Fix priority: membership checks first (security), then the error mapping, then clear-field support.

## 9. Most important interview questions

**Q1. Walk me through updating an activity.** Handler parses the IDs and the user. The service loads the row and checks `canEdit` (author or admin). It then applies each non-empty field to the loaded row, re-parsing the date if given, and the repository saves all columns. Not authorized returns 403.

**Q2. How does the `can_edit` flag work, and can the client be trusted with it?** The server computes it per row so the UI can show or hide buttons. The client cannot be trusted, so the server enforces the same check on every update and delete.

**Q3. What is the biggest flaw in this feature?** Missing membership checks on create, list, and get. Any authenticated user with a group UUID can read or add itinerary items. I would check membership at the start of each method or in a group-level middleware.

**Q4. How do you do partial updates, and what is the problem with it?** Empty string or nil means "leave unchanged". The problem is it cannot tell "not provided" from "set to empty", so users cannot clear a field. Pointers or JSON Merge Patch solve it.

**Q5. PUT or PATCH?** Semantically this should be PATCH, since it is a partial update. PUT implies replacing the whole resource. I kept PUT because the client already used it, but I would change it.

**Q6. Why not model itinerary, days, and activities separately?** It was the original design, and I abandoned it (the dead code). The flat model is simpler and covers the actual need. If I needed day-level data like day titles or budgets, I would add a `days` table back.

**Q7. What is the N+1 problem here and how would you fix it?** For each activity in the list I call `GetMemberRole` to compute `can_edit`. Instead, look up the caller's role once and compare each row's author to the caller in memory.

**Q8. How do you handle errors between layers?** Currently the handler compares error strings, which is fragile. The better pattern, which the splits code already uses, is sentinel errors (`ErrNotAuthorized`, `ErrNotFound`) checked with `errors.Is`.

**Q9. Why does an invalid date give a 500?** The handler only maps the authorization error to 403, so every other service error becomes 500. Validation errors need their own type that maps to 400.

**Q10. How would you add pagination or filtering?** Accept `from` and `to` dates plus a `limit`, and use the date index. For large histories, use cursor pagination on `(date, time, id)`.

**Q11. How did you find the dead code?** By checking whether `main.go` constructs and registers it. The itinerary routes function is never called, so the handler, service, and repository behind it are unreachable, and I found three migrations and one activity-map entry tied to it.

**Q12. Should dead code and orphaned migrations be deleted?** Code, yes, since git remembers it. Migrations already applied should not be edited, so I would add a new migration that drops the unused tables.

**Q13. How would you test this?** Table-driven unit tests on `canEdit` (author, admin, member, outsider), tests for partial update behavior including the cannot-clear case, and integration tests for each endpoint with a non-member user to prove the membership bug and its fix.

**Q14. How does this feature interact with the activity log?** The global middleware records create, update, and delete automatically, and only create notifies group members. The feature code does nothing special.

**Q15. What would you fix first?** The missing membership checks, because it is a data exposure. Then sentinel errors and a 400 for bad dates, then proper clear-field support.

## 10. Quick-recall cheat sheet

- **Model:** one flat table, `group_id` + `date`, with the author in `user_id`. The client groups by date.
- **Edit rule:** author OR admin/super\_admin (`canEdit`), returned as `can_edit`.
- **Date format:** strict `YYYY-MM-DD`. Time is free-form text.
- **Status codes:** create 201, not authorized 403, not found 404, bad UUID or payload 400, bad date wrongly 500.
- **Partial update:** empty string / nil means skip, so fields cannot be cleared.
- **Repository** always writes all columns. The partial logic is in the service.
- **Dead code:** the itineraries/days stack, three orphaned migrations, and one stale activity-map entry.
- **Top flaws to volunteer:** no membership check on create/list/get, string-compared errors, no way to clear fields, N+1 on `can_edit`.
- **Closing line:** *"I kept the model flat and the rules in the service layer. The weak spot is that authorization is checked per method, and I missed it on three of them. I would move membership checks to one place, and fix error mapping with sentinel errors."*
