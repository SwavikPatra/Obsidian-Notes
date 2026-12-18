# Search: Interview Revision Notes

*Revision note for TripSquad's user and group search (Go + Gin + Postgres).*

## 1. The 30-second pitch

Search is a single endpoint, `GET /search?q=`, that returns up to **10 users and 10 groups** whose fields contain the query. It uses `ILIKE '%query%'` in raw SQL. The SQL is parameterized, so it is safe from SQL injection, but it has **no membership filter**, no escaping of `%` and `_`, and no trigram index. In practice, any logged-in user can search every user's email and username and every group's name. The feature works, but it is the clearest **privacy and performance** example in the codebase.

One line to remember: **"Parameterized so injection-safe, but no access scoping, unescaped LIKE patterns, and no index that can serve a leading wildcard."**

## 2. How the flow works

1. The client sends `GET /search?q=...` after a debounce (the effect cleanup cancels earlier keystrokes).
2. The handler checks that `q` is not empty (400 if empty) and that the caller is logged in (401 if not).
3. The service runs **two queries**:
   - Users: match on `email` or `username` using `ILIKE`, ordered by username then email, `LIMIT 10`.
   - Groups: match on group `name` using `ILIKE`, ordered by name, `LIMIT 10`.
4. For each group in the results, the service makes **two more queries**: the caller's role in it, and its member count.
5. The response contains `users`, `groups`, and `total` (which is just the number returned, at most 20).
6. The client shows the rows. Tapping a user opens their profile, and tapping a group opens the group screen.

**What the caller's ID is used for:** only to label each group with the caller's role (empty if they are not a member). It never restricts results.

## 3. Where things live (for reference only)

- **Route and handler:** one `GET` route under `/search`, JWT-protected by default.
- **Service:** orchestrates both searches, builds the response, and contains the **raw user SQL** itself.
- **Group repository:** `SearchGroupsByName`, which holds the group SQL.
- **DTOs:** a combined result type (type, ID, name, username, email, member count, role) and a response wrapper.
- **Dead code:** an alternative group search in the service that is never called.
- **Frontend:** a search screen with a text input, debounced fetch, and result rows.

## 4. Tech and libraries (important ones)

- **Gin:** routing and query parameters.
- **database/sql with lib/pq:** parameterized queries (`$1`), `sql.NullString` for nullable columns.
- **PostgreSQL:** `ILIKE`, `COALESCE`, and (not yet used) `pg_trgm` and full-text search.
- **Frontend:** React Native / Expo, with `encodeURIComponent` and an effect-based debounce. *(Confirm the exact framework before the interview.)*

## 5. SQL details

**Users query:** select from `users` where `email ILIKE $1 OR username ILIKE $1`, with the parameter set to `"%" + query + "%"`.

**Groups query:** select from `groups` where `name ILIKE $1`, with the same pattern style.

**Why it is slow at scale:** a pattern with a **leading wildcard** (`%abc%`) cannot use a normal btree index, so Postgres does a **sequential scan** of the whole table on every search.

**Why it is injection-safe but not pattern-safe:** the `$1` parameter means the query text is never concatenated with user input, so SQL injection is not possible. But `%` and `_` inside the user's input are still LIKE wildcards, so they change what matches.

## 6. Core concepts to be able to explain

- **Parameterized queries.** The database receives the SQL and the values separately, so input can never become SQL code.
- **SQL injection vs pattern injection.** Parameters stop the first, but not the second. `%` and `_` are LIKE metacharacters and must be escaped.
- **LIKE vs ILIKE.** `ILIKE` is Postgres's case-insensitive version of `LIKE`.
- **Leading wildcard and indexes.** A btree index works for prefix matches (`abc%`), not for contains matches (`%abc%`).
- **`pg_trgm` and GIN indexes.** The trigram extension breaks text into 3-character pieces, and a GIN index on them makes contains-style searches fast.
- **Full-text search (`tsvector`).** Word-based search with stemming and ranking, better for relevance, less suited to partial matching.
- **Access scoping.** Every read path should answer "may this user see this row?". Search was written without that question.
- **Principle of least data.** Return only the fields the screen needs, so no email in search results.
- **N+1 queries.** Two extra queries per group result.
- **Layering.** SQL belongs in the repository. The service should not reach through to the raw database handle.
- **Debounce vs throttle vs rate limit.** Debounce is client-side and cosmetic. A server-side rate limit and minimum query length are the real protections.

## 7. Why this, not that (design decisions)

**Why `ILIKE '%q%'` instead of full-text search?** It is the simplest thing that supports partial matches, such as typing the middle of a username. For a small app it is acceptable. At scale it needs `pg_trgm`.

**Why one endpoint returning users and groups together?** One round trip fills a single search screen, and each side is capped at 10 so the response stays small.

**Why `LIMIT 10` on each side?** Bounded response size and bounded query cost, and a search screen does not need more. The trade-off is that there is no "load more".

**Why order alphabetically?** It is deterministic and cheap. The trade-off is no relevance ranking, so the best match may not come first.

**Why pass the caller's ID if it is not used to filter?** Only to annotate each group with the caller's role. It was meant for display, not authorization, and that is the gap.

**Why debounce on the client?** It avoids sending a request on every keystroke. It is not a security or load control, because anyone can call the API directly.

**Why parameterize with `$1` and build the `%...%` pattern in Go?** The pattern is part of the value, not the SQL text, so the query stays safe from injection.

**Why a separate users query in the service instead of the repository?** There is no good reason. It was written quickly and is a layering exception, which I would move into the user repository.

## 8. Bugs and gaps, each with a fix

| Issue | Why it matters | Fix |
| --- | --- | --- |
| **No access scoping.** Any logged-in user can find any user (email, username, bio) and any group, up to 10 each. | Privacy leak: the app works like an email directory. The most serious issue. | Return only username and display name for users. For groups, return only groups the caller belongs to, or add a visibility flag for public groups. |
| **Unescaped `%` and `_` in the query.** | A lone `%` matches everything, and `_` lets people probe one character at a time. | Escape the input and use `ILIKE $1 ESCAPE '\\'`. |
| **No trigram index.** | Every search is a sequential scan, which gets slower as tables grow. | `CREATE EXTENSION pg_trgm` and add GIN trigram indexes on username, email, and group name. |
| **N+1 queries on group results.** Role and member count per group. | About 20 extra queries for a full page. | One query that joins `group_members` and aggregates the count and the caller's role. |
| **Raw SQL in the service layer.** | Schema knowledge is split across layers, it is harder to test, and it duplicates the display-name rule. | Move it to the user repository. |
| **Dead alternative implementation** left in the service. | Misleading: it hints that the live path is scoped when it is not. | Delete it. |
| **No minimum query length or rate limit.** | One-character searches scan and return rows, and it can be used to enumerate users. | Require at least 2 or 3 characters, and add server-side rate limiting. |
| **No relevance ranking, fuzzy matching, or pagination.** | Poor results on larger data, and no way to see more. | Rank by similarity (`pg_trgm` `similarity()`), add a cursor or offset, or move to full-text search. |
| **`total` is not a real count.** It is the number returned, at most 20. | Misleading for the UI. | Rename it, or do a separate count query. |
| **Group visibility does not exist.** The "public discovery" toggle in settings is not backed by data. | Cannot hide a group from search even if the owner wants to. | Add an `is_discoverable` column and filter on it. |

Fix priority: access scoping first (security), then escaping, then the trigram index, then the N+1.

## 9. Most important interview questions

**Q1. How does your search work?** One endpoint takes a query string and runs two `ILIKE` queries, one on users (email or username) and one on groups (name), each limited to 10. The service then adds the caller's role and the member count to each group result.

**Q2. Is your search vulnerable to SQL injection?** No. The query uses a bound parameter, so user input is never part of the SQL text. But it is open to pattern injection, because `%` and `_` are still treated as wildcards.

**Q3. How do you fix the wildcard problem?** Escape `%`, `_`, and the escape character in the input, then use `ILIKE $1 ESCAPE '\\'`, so they are matched literally.

**Q4. What is the biggest problem with this feature?** Privacy. There is no scoping, so any logged-in user can find any other user's email and any group, whether or not they are a member. I would return only non-sensitive fields and filter groups by membership or a visibility flag.

**Q5. Why is `ILIKE '%abc%'` slow?** The leading wildcard means the database cannot use a btree index, so it scans every row. It gets slower as the tables grow.

**Q6. How would you make it fast?** Enable the `pg_trgm` extension and create GIN indexes on the searched columns. That makes contains-style matching use an index. For relevance ranking, use trigram similarity or full-text search.

**Q7. When would you use full-text search instead of trigram?** When you search over longer text and want word-based matching, stemming, and relevance ranking. For short fields like usernames and group names, trigram is a better fit because it handles partial and slightly misspelled input.

**Q8. What is the N+1 issue here?** For each group result I run one query for the caller's role and another for the member count. I would replace it with one query that joins and aggregates.

**Q9. Is client-side debounce enough?** No. It only reduces needless requests from the app. Anyone can call the API directly, so I need a minimum query length and server-side rate limiting.

**Q10. Why is raw SQL in the service a problem?** It breaks the repository pattern. The SQL, and rules like the display-name `COALESCE`, are now in two places. It is also harder to unit test without a real database.

**Q11. What does the unused code tell you?** There was an alternative group search that filters only the caller's own groups. It was never wired up, so the live version is the unscoped one. Dead code like that hides the real behavior and should be removed.

**Q12. How would you design search for much larger scale?** Start with trigram indexes and pagination. Beyond that, use a dedicated search engine (Elasticsearch, OpenSearch, or Meilisearch), sync data to it asynchronously, and rank results by relevance and relationship, like friends and shared groups.

**Q13. How would you test search?** Integration tests with a real database: seed users and groups, assert that results are scoped correctly, that `%` and `_` are treated literally, that the limit is respected, and that private data is not returned.

**Q14. What should the user results contain?** Only what the screen needs: ID, username, and display name, and maybe an avatar. Not email or bio, unless the user opted in.

**Q15. What would you fix first?** Access scoping and removing the email field, then escaping the pattern, then the trigram indexes and the N+1.

## 10. Quick-recall cheat sheet

- **Endpoint:** `GET /search?q=`. Empty `q` returns 400. JWT required.
- **Results:** up to 10 users (match on email or username) and 10 groups (match on name).
- **Matching:** `ILIKE '%q%'`, ordered alphabetically, no ranking.
- **Safe from:** SQL injection (parameterized). **Not safe from:** pattern injection (`%` and `_`).
- **Performance:** sequential scans, with no `pg_trgm` index.
- **Privacy:** no membership filter, and email is returned in user results.
- **N+1:** role and member count queried per group.
- **Layering issue:** raw user SQL lives in the service, and an unused alternative implementation is left in.
- **Top flaws to volunteer:** no scoping or privacy filter, unescaped wildcards, no trigram index, N+1.
- **Closing line:** *"Search is functional but was built without asking who is allowed to see what. I would scope the results first, then escape the pattern, then add trigram indexes and fix the N+1."*
