---
tags:
  - topic/constraints
  - topic/data-types
  - db/postgresql
---

# Keys, Constraints & Data Types

## 1. One-Line Definition
Database constraints enforce data integrity invariants inside the storage engine so application bugs or concurrent writes can never persist corrupt state.

## 2. Why It Matters
Relying solely on application validation leaves race-condition holes; interviewers expect you to pick exact types (`NUMERIC`, `TIMESTAMPTZ`) and the right `ON DELETE` rules.

## 3. How It Works

### Key Taxonomy
For `users(id, email, phone, name)` where `id`, `email`, and `phone` are each unique:
- **Super Key:** Any column set uniquely identifying a row (`{id}`, `{id, name}`).
- **Candidate Key:** Minimal super key (`{id}`, `{email}`, `{phone}`).
- **Primary Key:** Chosen candidate key (`id`); implies `UNIQUE` + `NOT NULL` (one per table).
- **Alternate Key:** Unchosen candidate keys (`email`, `phone`), enforced with `UNIQUE`.
- **Composite Key:** Key spanning 2+ columns (`enrollments(student_id, course_id)`).

### Foreign Key Referential Actions
- **`ON DELETE RESTRICT` (or `NO ACTION`):** Blocks deleting a parent that has children (use for `users -> orders` so financial history is never wiped).
- **`ON DELETE CASCADE`:** Deletes children automatically when parent is deleted (use for `orders -> order_items`).
- **`ON DELETE SET NULL`:** Nulls out the FK column on deletion (requires nullable FK).

### Production Data Type Rules
| Domain | Recommended Type | Never Use | Why |
| --- | --- | --- | --- |
| **Money / Currency** | `NUMERIC(12, 2)` or `BIGINT` (cents) | `FLOAT` / `DOUBLE` | Binary floating point causes `0.1 + 0.2 != 0.3` rounding drift |
| **Timestamps** | `TIMESTAMPTZ` (stored in UTC) | `TIMESTAMP` (without TZ) | `TIMESTAMPTZ` avoids daylight-saving and server-timezone bugs |
| **Strings** | `TEXT` or `VARCHAR(n)` | `CHAR(n)` (except fixed codes) | In PostgreSQL `TEXT` and `VARCHAR` have identical performance |
| **Primary Keys** | `BIGINT GENERATED ALWAYS AS IDENTITY` or `UUIDv7` | Random `UUIDv4` on huge tables | Random v4 UUIDs scatter B-Tree inserts, causing page splits & cache misses |

> [!note] MySQL Differences
> - **Auto-Increment:** MySQL uses `BIGINT AUTO_INCREMENT PRIMARY KEY`; PostgreSQL prefers `BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY`.
> - **`UNIQUE` + `NULL`:** Both PostgreSQL (by default) and MySQL allow multiple `NULL` values in a `UNIQUE` column; SQL Server allows only one.
> - **Timestamps:** MySQL `TIMESTAMP` has a year-2038 limit on older versions, whereas `DATETIME` has no timezone conversion.

## 4. Gotchas & Common Mistakes
- **Random UUIDv4 Fragmentation:** Inserting millions of random v4 UUIDs into a B-Tree causes continuous random page splits and poor buffer cache hit rates. Use `BIGINT` identity keys or time-ordered **UUIDv7 / ULID**.
- **Forgetting `CHECK` Constraints:** Always enforce domain bounds in DDL (`CHECK (amount >= 0)`, `CHECK (follower_id <> following_id)`).

## 5. 30-Second Interview Answer
> "I push core invariants into the database using `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, and `CHECK` constraints so concurrent bugs can't corrupt state. For types, I always use `NUMERIC` or integer cents for money rather than `FLOAT`, `TIMESTAMPTZ` in UTC for timestamps, and sequential `BIGINT` or time-ordered UUIDv7 keys to avoid B-Tree page-split fragmentation."

## 6. Related Notes
- [[01-Normalization-and-ER-Modeling]]
- [[03-Views-Procedures-Triggers-and-Migrations]]
