# Profile, Username & Avatar: Interview Revision Notes

*Revision note for TripSquad's user profile, unique usernames, avatars, and image proxy (Go + Gin + Postgres + S3).*

## 1. The 30-second pitch

Every place in the app that shows a person's name uses one SQL rule: **`COALESCE(username, name, email)`**. Usernames are unique at two levels: the app checks first for a friendly error, and a database `UNIQUE` constraint is the real guarantee. A live availability endpoint powers the signup and edit forms. Avatars come in two kinds: a **DiceBear-generated PNG URL** or a photo **uploaded to S3**. Because the app's image components cannot send an auth header, images are loaded through an **image proxy**, and that proxy is public and unvalidated, which makes it a standing **SSRF hole**.

One line to remember: **"Names resolved at read time with COALESCE, uniqueness enforced by the database, two avatar sources, and a public image proxy that is the biggest security flaw."**

## 2. How the flow works

**Signup with username**

1. The client trims and lowercases the handle and checks it is 3 to 20 characters of `a-z`, `0-9`, and `_`.
2. A debounced call to `check-username` shows live availability.
3. The server normalizes and validates again, checks existence, and inserts. If two people race, the DB constraint rejects the second one.

**Check username**

- Empty input returns 400. A bad format returns `available: false`.
- If the caller is logged in, their own ID is excluded, so checking your current handle does not say "taken".

**Update profile**

1. Bind name, username, and bio.
2. Validate the username (length, format) and check it is unique excluding yourself. A clash returns 409.
3. Save, then re-fetch and return the user.

**Upload a profile picture**

1. The client sends a `data:` base64 image.
2. The server decodes it, uploads it to S3 under `profile-pictures/` as public-read, and stores the public URL.
3. A plain URL (not `data:`) is stored as-is with no validation.

**Pick a generated avatar**

1. Client sends a seed and style.
2. Server builds a DiceBear URL and saves the seed, the style, and the URL into `profile_picture`. This overwrites any uploaded photo.

**Show an image through the proxy**

1. The client rewrites the image URL to `/proxy/image?url=...` (except DiceBear and local URLs).
2. The server fetches that URL and streams the bytes back with a one-day cache header.

## 3. Where things live (for reference only)

- **Routes and handler:** a user routes file registers the endpoints and also contains the proxy as an inline closure. One handler file holds profile, username, avatar, and picture logic.
- **Repository:** `UsernameExists`, `UpdateUser`, `UpdateUserAvatar`, `UpdateProfilePicture`.
- **Storage:** S3 client setup and upload helpers.
- **Migrations:** `004` bio, `007` profile picture, `013` avatar columns, `015` name, `016` username with a unique constraint.
- **Frontend:** signup screen (live check), profile screen (edit modal and avatar picker), and a `proxyImageUrl` helper.

## 4. Tech and libraries (important ones)

- **Gin:** routing, query params, JSON binding.
- **PostgreSQL:** `UNIQUE` constraints, indexes, `COALESCE`, `NULLIF`.
- **AWS SDK for Go (S3):** `PutObject` with a public-read ACL, and URL building for path-style or virtual-hosted buckets.
- **DiceBear HTTP API:** generated avatars from a seed and style, with no SDK.
- **Go standard library:** `net/http` (proxy), `regexp` (validation), `encoding/base64`.
- **Frontend:** React Native / Expo. *(Confirm the exact framework before the interview.)*

## 5. Database design

- **users** gained columns over several migrations: `bio`, `profile_picture` (a URL), `avatar_seed`, `avatar_style`, `name`, and `username`.
- **username** is `VARCHAR(255) UNIQUE` with an index, stored **without the @**. The @ is added only in the UI.
- `password_hash` became nullable later (for social login), and `email` is unique.

**Key idea:** the display name is never stored on other rows. Messages, polls, splits, and activities store only the user ID, and the name is computed when read.

## 6. Display-name rule: COALESCE

- The order is **username, then name, then email**.
- It appears in about 14 queries: activity feeds, chat authors, poll creators and voters, split payers, and location names.
- **Why it works:** if a user changes their username, every old message, poll, and activity shows the new name automatically.
- **Cost:** each query needs a join to `users` and pays the `COALESCE`. The user lookup endpoint uses a slightly different rule (`COALESCE(name, email)`), which is an inconsistency.

## 7. Core concepts to be able to explain

- **COALESCE.** Returns the first non-null argument. Used here for fallback display names.
- **Resolve at read time vs denormalize.** Computing names when reading keeps data consistent after renames. Copying the name onto each row is faster but goes stale.
- **Two-layer uniqueness.** The app check gives a friendly message. The database constraint is the guarantee that survives race conditions.
- **Check-then-insert race.** Two signups can both pass the existence check, so the constraint must catch the second one.
- **Normalization.** Trim and lowercase before storing and comparing.
- **NULLIF.** Turns an empty string into NULL, used here to clear optional fields.
- **SSRF (server-side request forgery).** An attacker makes your server send requests to places they cannot reach, such as internal services or cloud metadata endpoints.
- **Open proxy.** A public endpoint that fetches arbitrary URLs on behalf of anyone.
- **Presigned vs public-read S3.** Public-read makes every object world-readable by URL. Presigned URLs give temporary, scoped access.
- **Base64 image upload.** Simple for the client, but the whole image is held in memory and the payload is about a third bigger.
- **Username enumeration.** An availability endpoint lets someone test which usernames exist.
- **Partial update semantics.** How an API treats missing, empty, and null fields.

## 8. Why this, not that (design decisions)

**Why `COALESCE(username, name, email)` instead of storing a display name?** No duplication, and renames show up everywhere instantly. The cost is a join and a fallback rule in every query.

**Why check uniqueness in the app and in the database?** The app check gives a clear 409 and a good user experience. The database constraint is the only thing that is truly safe under concurrency.

**Why store the username without the `@`?** The @ is presentation. Storing only the handle keeps validation, search, and uniqueness simple.

**Why restrict to lowercase letters, digits, and underscore, 3 to 20 characters?** It avoids look-alike characters, case duplicates, and awkward punctuation, and it makes URLs and mentions safe.

**Why a live availability endpoint?** Users find out immediately instead of after submitting the form. The trade-off is that it can be abused to enumerate usernames.

**Why DiceBear generated avatars?** Every user gets a decent avatar with zero storage or upload work, and the seed and style are enough to recreate it.

**Why S3 for uploaded photos?** Cheap, durable object storage that keeps large files out of the database and the app server.

**Why an image proxy at all?** The app's image components cannot send an Authorization header, and some image sources have CORS or access problems, so the server fetches them. That is why the route is public, and why it needs strict controls that it currently lacks.

**Why skip the proxy for DiceBear URLs?** They are public, reliable, and already image-friendly, so proxying would only add load.

**Why `NULLIF($1, '')` in the update?** It lets a user clear a field by sending an empty string. The side effect is that omitted fields also get cleared.

## 9. Bugs and gaps, each with a fix

| Issue | Why it matters | Fix |
| --- | --- | --- |
| **Open SSRF in the image proxy.** The route is public, takes any URL, uses plain `http.Get`, follows redirects, and has no size cap or timeout. | Attackers can reach internal services or cloud metadata (like `169.254.169.254`), and use your server as a free relay. The most serious bug. | Allow-list hosts (your bucket and DiceBear), block private and loopback IP ranges, disable or re-validate redirects, add timeouts and a size limit, check the content type is an image. |
| **Profile update clears fields.** It always writes all three columns using `NULLIF`, so sending only `bio` wipes `name` and `username`. | Silent data loss, and it is inconsistent with the itinerary API. | Use pointer fields or PATCH semantics, and update only the provided fields. |
| **User lookup by ID returns the email** of any user to any logged-in caller. | Leaks private data. | Return the email only for the caller's own profile. |
| **Duplicate route:** `/api/profile` and `/users/profile` are the same handler. | Two ways to do one thing, which drifts over time. | Remove the unused one. |
| **Picking an avatar overwrites the uploaded photo**, with no way to clear it. | Users lose their photo. | Store the DiceBear choice separately, or add an explicit "use photo / use avatar" mode. |
| **A non-`data:` picture URL is stored unvalidated.** | Junk, `javascript:` values, or internal URLs end up stored and later fed to clients and the proxy. | Accept only `https` URLs on your bucket, or only uploads. |
| **S3 setup failure is non-fatal.** The server starts, then every upload fails. | A "healthy" server that cannot do uploads. | Fail fast at boot, or expose it in a readiness check. |
| **No allow-list on avatar style.** Any string goes into the DiceBear URL. | Broken images or path tricks. | Check against a fixed list of styles. |
| **No size or type limit on base64 uploads**, and the whole image is held in memory. | Memory pressure and abuse. | Limit request size, validate the MIME type, and consider presigned direct-to-S3 uploads. |
| **No rate limit on `check-username`.** | Username enumeration. | Rate-limit per IP or user. |
| **Public-read ACL on all uploads.** | Every uploaded photo is world-readable by URL. | Use presigned URLs or CloudFront with restricted access if privacy matters. |

Fix priority: the SSRF proxy, then the email leak, then the profile update semantics, then upload validation.

## 10. Most important interview questions

**Q1. How do you decide which name to display?** A SQL `COALESCE(username, name, email)` on every query that renders a person. Names are never copied onto messages or activities, so renames show up everywhere.

**Q2. What are the pros and cons of that approach?** Pros: always consistent, no extra writes on rename. Cons: every query needs a join to `users`, and the rule is repeated in about 14 places, so it can drift. A view or helper could centralize it.

**Q3. How do you guarantee unique usernames?** A `UNIQUE` constraint in the database is the real guarantee. The app does an existence check first to return a friendly 409 and to power the live availability check.

**Q4. Why is the app-level check not enough?** It is check-then-insert. Two simultaneous signups can both see "available" and both try to insert. The constraint makes the second one fail, and I translate that error into a normal "taken" response.

**Q5. What is SSRF, and where does your app have it?** Server-side request forgery: tricking the server into making requests for the attacker. My public `/proxy/image` endpoint fetches any URL passed to it, so someone could target internal addresses or the cloud metadata service.

**Q6. How would you fix the proxy?** Allow-list only trusted hosts, resolve the hostname and reject private, loopback, and link-local IPs, handle DNS rebinding by validating the connected IP, limit redirects, set a timeout and a maximum size, and only return responses with an image content type. Better still, avoid the proxy by serving images from a public bucket or CDN.

**Q7. Why is the proxy route public?** Image tags in the app cannot send an Authorization header. That is a legitimate constraint, but it means the endpoint needs much stricter input validation, or the images should be served some other way, such as signed URLs.

**Q8. How does profile picture upload work?** The client sends a base64 `data:` URL. The server decodes it, uploads the bytes to S3 with a unique key, and stores the public URL in the user row.

**Q9. What are the downsides of base64 uploads?** About 33% larger payloads and the whole image is held in memory on the server. Better: presigned S3 URLs so the client uploads directly, with the server only recording the final key.

**Q10. What is wrong with the profile update endpoint?** It writes all three fields every time, turning empty strings into NULL. A request with only `bio` clears `name` and `username`. It should be a PATCH that only updates provided fields.

**Q11. Why does that inconsistency matter?** The itinerary API treats empty as "skip", and the profile API treats empty as "clear". Different conventions for similar endpoints confuse clients and cause bugs. The codebase should use one convention.

**Q12. Is there any privacy problem?** Yes. The user lookup endpoint returns the email to any logged-in user, and search also exposes it. Emails should be returned only to the owner.

**Q13. How would you prevent username enumeration?** Rate-limit the availability endpoint, and accept that a signup form must reveal availability to some extent. Never reveal whether an email exists at login or reset.

**Q14. What happens if S3 is misconfigured?** The server logs a warning and keeps running, so every picture upload fails at request time. I would make it fail fast on startup or include it in a readiness check.

**Q15. What would you fix first?** The image proxy, because it is an unauthenticated SSRF. Then stop returning emails, then fix the update semantics, then validate uploads and picture URLs.

## 11. Quick-recall cheat sheet

- **Display name:** `COALESCE(username, name, email)`, computed at read time, in about 14 queries.
- **Username rules:** lowercase, 3 to 20 characters, `^[a-z0-9_]+$`, stored without `@`, unique at DB level.
- **Taken username:** 409 on update. Availability endpoint returns `{available: bool}`.
- **Avatars:** a DiceBear URL (`seed` + `style`) or an S3 upload. Picking one overwrites the other in `profile_picture`.
- **S3:** keys like `profile-pictures/<unixnano>.jpg`, public-read ACL.
- **Proxy:** public `GET /proxy/image?url=`, 1-day cache header, no allow-list, no size cap, no timeout.
- **Endpoints:** check-username, get and update profile, get user by ID, profile-picture, avatar, proxy, plus a duplicate `/api/profile`.
- **Top flaws to volunteer:** SSRF proxy, email leak, update wipes fields, no upload validation, public-read ACL.
- **Closing line:** *"The data design is sound: names resolved at read time and uniqueness enforced by the database. The serious problem is the public image proxy, which I would lock down with an allow-list and IP checks first, then fix the email exposure and the update semantics."*
