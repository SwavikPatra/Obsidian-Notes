---
tags: [system-design, interview, databases, ids, python]
status: learning
last-reviewed: 2026-11-05
---
---

## tags: [system-design, interview, databases, ids, python] status: learning last-reviewed: 2026-12-14

# Unique ID Generation at Scale (Time-Ordered, High Throughput)

## Requirements

- Unique across all machines/shards
- Time-ordered (k-sortable): newer IDs are roughly larger
- High throughput: no central bottleneck
- Decentralized: each node generates IDs without a coordinator
- Compact: ideally 64-bit (fits BIGINT, small indexes)

**Why time-ordering matters:** DB indexes are B-trees. Random IDs cause inserts at random positions (page splits, cache misses). Increasing IDs append at the right edge, which is fast. Also enables `ORDER BY id` and easy cursor pagination.

**Where the cost actually is:**

- Reads by exact ID are fine for any key type (B-tree lookup is O(log n)).
- The pain is on the write side (random insert positions, page splits, bloated index) and cache side (hot pages scattered across the whole tree instead of clustered at the recent end, so more of the index must stay in memory).
- **Page split:** a full index page is cut in two to fit a new entry, which costs extra I/O.
- **InnoDB (MySQL):** the primary key is the clustered index (the table is stored in PK order), and every secondary index also carries a copy of the PK. A random or fat PK hurts the most here.
- **Postgres:** table is a separate heap, so the damage is milder, but the PK index still suffers.
- Barely noticeable at small scale. Matters at millions of rows with heavy writes.

## 1. DB Auto-Increment

One DB counter hands out 1, 2, 3...

**Pros**

- Simple, built in
- Strictly ordered, compact (64-bit or 32-bit)

**Cons**

- Single point of failure / write bottleneck
- Hard with multiple shards or multi-region
- Predictable IDs (easy to enumerate, leaks row count)

**Variant:** Ticket server / multiple DBs with step (DB1 gives odd, DB2 gives even). Scales a bit, but adding nodes is painful and ordering across DBs is lost.

## 2. UUIDv4 (random)

128-bit random value.

**Pros**

- No coordination, collision chance is negligible
- Not guessable

**Cons**

- Not time-ordered, so bad for B-tree inserts
- 128-bit: larger storage and indexes
- Not human friendly

**Bit layout:** 128 bits total, 6 are fixed (4 version + 2 variant), so **122 bits are random**.

**Size and storage**

- Binary: 128 bits = 16 bytes. Text form: 36 chars (32 hex + 4 hyphens), e.g. `550e8400-e29b-41d4-a716-446655440000`.
- Store as native `UUID` (Postgres) or `BINARY(16)` (MySQL), never `VARCHAR(36)` (more than double the size).
- A BIGINT is 8 bytes, so a UUID index is about twice as big.

**Version and variant bits:** labels stamped into the UUID so software knows what kind it is.

- Version (4 bits): which UUID type (4 for v4, 7 for v7). Visible as the first hex digit of the 3rd group (the `4` in `41d4`).
- Variant (2 bits): which layout family. Nearly always the standard one, so the first hex digit of the 4th group is `8`, `9`, `a`, or `b`.
- Reserved. Do not overwrite them (parsers will misread or reject the ID). Also too small to hold a machine ID (only 64 values, and the bits are not contiguous).

**How it is generated:** each node asks the OS for cryptographically secure random bytes. No clock, no shared state.

```python
import uuid
uuid.uuid4()  # fully random, no ordering
```

## 3. UUIDv7 / ULID

Timestamp prefix + random bits (128-bit).

**Pros**

- Time-ordered, decentralized, no machine ID management
- Standardized (UUIDv7, RFC 9562), wide library support
- Same 16-byte size as v4, but inserts stay roughly append-friendly

**Cons**

- 128-bit (twice the size of a BIGINT)
- Ordering within the same millisecond is random (unless monotonic variant is used)
- Timestamp is visible in the ID

```python
# Conceptual layout: [48-bit unix ms timestamp][random bits]
# Sorting by ID ~ sorting by creation time
```

**Exact bit layout (128 bits)**

```
| 48 bits unix ms timestamp | 4 bits version (7) | 12 bits rand_a | 2 bits variant | 62 bits rand_b |
```

- 6 bits are fixed (version + variant), so **74 bits are flexible** (rand_a + rand_b = 12 + 62).
- Only 74 random bits vs 122 in v4, still enough to make collisions practically impossible.

**What goes in the 74 flexible bits (implementation choice)**

- **Plain random:** IDs from different ms sort correctly, but IDs from the same ms sort in random order.
- **Counter + random ("monotonic"):** first chunk works as a counter (like Snowflake's sequence), rest stays random. IDs from one node are strictly increasing even within one ms.
- You could even put a machine ID in there (spec allows it), but then you are hand-rolling Snowflake inside a bigger container. Just use Snowflake at that point.

**Limits vs Snowflake**

- Counter only orders IDs within one node. Across nodes, uniqueness still relies on the random bits, so it is probabilistic, not guaranteed.
- Trusts each machine's clock. With drift, IDs are only roughly ordered across nodes: fine for index locality, not for "A definitely happened before B".

**Privacy / security**

- Embeds creation time at ms precision (leaks when a record was made, growth rate, signup time).
- Fewer random bits than v4, so for unguessable tokens (reset links, sessions) use a proper cryptographic random token. Of the two UUIDs, v4 is the safer one.

**v7 vs v4 rule of thumb:** v7 for primary keys on big, write-heavy tables. v4 when randomness or hiding timestamps matters, or when the ID is not a hot key.

**How it is generated**

- Each node takes its own clock (ms) for the first 48 bits, then fills the rest with random bits or a counter.
- Python: `uuid.uuid7()` is in the stdlib from 3.14. Older versions need a library.

## 4. Snowflake-style (Twitter Snowflake)

64-bit ID packed from three parts:

```
| 1 bit unused | 41 bits timestamp (ms) | 10 bits machine ID | 12 bits sequence |
```

```python
# Timestamp in the high bits, so it dominates sorting
id = (timestamp_ms << 22) | (machine_id << 12) | sequence
```

- 41 bits gives about 69 years (from a custom epoch)
- 10 bits gives up to 1024 nodes
- 12 bits gives 4096 IDs per ms per node (about 4M/sec per node)

**Sequence is a plain counter, not random.** It starts at 0 each millisecond and increments for every ID that node makes within that ms. If all 4096 are used up in one ms, the generator waits for the next ms.

**Uniqueness is guaranteed by construction, not by odds:** different machine IDs rule out cross-node collisions, and the per-ms counter rules out collisions within one node. (UUIDs rely on "astronomically unlikely".)

**Pros**

- 64-bit (8 bytes), time-ordered, very high throughput
- No coordination at generation time
- Fast (just bit operations)
- Decodable: you can extract timestamp and machine ID back out of an ID for debugging
- Guaranteed uniqueness (see above)

**Cons**

- Needs unique machine ID assignment (ZooKeeper/etcd/config/pod ordinal)
- Depends on clocks: clock going backwards can cause duplicates
- Sequence must be thread-safe
- Only roughly ordered across machines
- Leaks timestamp and machine ID
- Capped at 4096 IDs per ms per node (plenty for almost everyone)

**Analogy:** car number plate = region code (machine ID) + date (timestamp) + running number (sequence). Unique by construction, nobody rolls dice.

## 5. Other options (brief)

|Option|Idea|Note|
|---|---|---|
|Redis INCR|Central atomic counter|Fast, but still a central dependency|
|Segment / range allocation|Node reserves a block (e.g. 1000 IDs) from DB, then hands out locally|Fewer DB calls, IDs not strictly time-ordered, gaps on crash|
|MongoDB ObjectId|4B timestamp (seconds) + 5B random + 3B counter (12 bytes)|Time-ordered to the second, no coordination|

## Comparison

|Approach|Size|Time-ordered|Throughput|Coordination|Main weakness|
|---|---|---|---|---|---|
|Auto-increment|32/64-bit|Strict|Low|Central DB|Bottleneck, SPOF|
|UUIDv4|128-bit|No|High|None|Bad index locality|
|UUIDv7 / ULID|128-bit|Yes (ms)|High|None|Larger size|
|Snowflake|64-bit|Roughly (ms)|Very high|Machine ID only|Clock skew, ID assignment|
|Redis INCR|64-bit|Strict|Medium|Central Redis|Central dependency|
|Range allocation|64-bit|Loosely|High|Occasional|Gaps, weak ordering|
|ObjectId|96-bit|Roughly (sec)|High|None|Coarse ordering|

## Who generates the ID: DB or app?

- **Postgres:** `gen_random_uuid()` gives v4 (long available). Native `uuidv7()` exists in newer versions (18+, as far as I know). Older versions need an extension or app-side generation.
- **MySQL:** `UUID()` produces v1 (time-based but with scrambled byte order), not v7. Generate v7 in the app.

```sql
-- DB generates the ID on insert
CREATE TABLE trips (
  id UUID PRIMARY KEY DEFAULT uuidv7(),  -- or gen_random_uuid() for v4
  name TEXT
);
```

**Why people still generate in the app:** the ID is often needed _before_ the insert (idempotency keys, events to other services, sagas). It also allows batch inserts and safe retries (a retried insert reuses the same ID instead of creating a duplicate).

**Rule of thumb:** ID matters outside the DB (events, sagas, idempotency) -> generate in app. Purely internal to one table -> let the DB do it.

## Common gotchas (mainly for Snowflake-style)

- **Clock backwards (NTP):** refuse or wait until the clock catches up
- **Duplicate machine IDs:** causes collisions, so assign via coordinator or pod ordinal
- **Thread safety:** lock or atomic sequence counter
- **Custom epoch:** count from project launch, not 1970, to get the full 69 years
- **Not strictly ordered:** don't rely on ID order for causality across machines
- **Info leak:** don't use as secrets or public tokens
- **Sequence overflow:** more than 4096 IDs in one ms on one node means wait for the next ms
- **v7 clock drift:** same clock trust issue, so ordering across nodes is only approximate

## When to pick what

- Small app, single DB: auto-increment
- Need 64-bit + very high writes + time order: Snowflake-style
- Want simple, no machine ID management, 128-bit OK: UUIDv7 / ULID
- Need unguessable, order does not matter: UUIDv4

## One-line interview answer

Snowflake-style ID: timestamp in high bits for ordering, machine ID for cross-node uniqueness, per-ms sequence for throughput. No coordination, 64-bit, append-friendly B-tree inserts. Handle clock skew by waiting or rejecting.

## Related

[[sharding-consistent-hashing]], [[url-shortener]]