---
tags:
  - topic/scaling
  - topic/replication
  - db/postgresql
---

# Scaling, Replication & Sharding (1.5 YOE Awareness)

## 1. One-Line Definition
Database scaling progresses from query/index tuning and vertical hardware upgrades to read replicas, table partitioning on one node, and horizontal sharding across multiple nodes.

## 2. Why It Matters
At 1.5 YOE, interviews test whether you know the **practical progression and trade-offs**—specifically how to handle replication lag and why you avoid sharding until a single primary is truly exhausted.

## 3. How It Works

### Scaling Progression Ladder
1. **Optimize First:** Fix missing indexes, N+1 queries, connection pooling, and Redis caching.
2. **Vertical Scaling:** Upgrade CPU, RAM, and NVMe IOPS on one primary node (preserves full single-node ACID and joins).
3. **Read Replicas:** Stream WAL from one Primary to N read-only Replicas to offload analytics and read-heavy traffic.
4. **Table Partitioning (Single Node):** Split one huge table (`events` with 2B rows) by range (`created_at` monthly) inside one database. Enables **partition pruning** and instant `DROP TABLE` archival instead of slow batch `DELETE`s.
5. **Sharding (Multi-Node):** Split rows across independent database servers by a shard key (e.g., `hash(user_id) % N`).
   - **Costs:** Cross-shard joins and multi-shard transactions (`2PC`/Sagas) become complex, non-shard-key queries require scatter-gather, and hot tenants overload single shards.

### Replication Lag & Read-Your-Own-Writes
- **Asynchronous Replication:** Primary commits without waiting for replicas (fast, default), creating a brief **replication lag** window where a replica returns stale data.
- **Synchronous Replication:** Primary waits for at least one replica to flush WAL before confirming `COMMIT` (zero data loss, higher write latency).
- **Fixing Stale Reads After Write:** Route a user's reads to the **Primary** for a few seconds after they perform a write (sticky session / primary-read window), or check replica WAL LSN position.

### CAP Theorem (10-Line Awareness)
During a network **Partition (P)**, a distributed store must choose between **Consistency (C)** (every read returns the latest write or errors) and **Availability (A)** (every request receives a non-error response, possibly stale). Single-node/sync-replicated PostgreSQL prioritizes **CP**; multi-master AP stores like Cassandra prioritize **AP** with eventual consistency.

## 4. Gotchas & Common Mistakes
- **Jumping to Sharding Too Early:** A well-tuned PostgreSQL instance with partitioning and read replicas easily handles tens of terabytes and thousands of writes/sec; sharding introduces massive operational complexity.
- **Querying Partitioned Tables Without the Partition Key:** Omitting `created_at` in `WHERE` forces PostgreSQL to scan all partitions instead of pruning.

## 5. 30-Second Interview Answer
> "Before sharding, I exhaust cheaper wins: indexing, query tuning, connection pooling, Redis caching, vertical scaling, and read replicas. When using async read replicas, replication lag can break read-your-own-writes, which I solve by routing a user's immediate post-write reads to the primary. I use single-node range partitioning for time-series archival, and only shard across nodes when write throughput or storage exceeds a single primary."

## 6. Related Notes
- [[02-Connection-Pooling-and-Redis-Caching]]
- [[03-SQL-vs-NoSQL-and-Storage-Engines]]
