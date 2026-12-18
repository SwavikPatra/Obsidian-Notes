---
tags:
  - topic/sql-vs-nosql
  - topic/storage-engines
  - db/postgresql
---

# SQL vs NoSQL, Storage Engines & Backups

## 1. One-Line Definition
Relational databases optimize for structured schemas, joins, and multi-row ACID integrity, whereas NoSQL stores trade relational constraints and joins for flexible schemas and horizontal write scale.

## 2. Why It Matters
Interviewers want to see that you choose PostgreSQL vs MongoDB/Redis/Cassandra based on **access patterns and consistency guarantees**, not hype.

## 3. How It Works

### SQL vs NoSQL Decision Matrix
| Dimension | Relational (PostgreSQL / MySQL) | NoSQL (Document / KV / Wide-Column) |
| --- | --- | --- |
| **Schema** | Fixed, database-enforced | Flexible, enforced in app code |
| **Joins & Relations** | First-class normalized joins | Limited; data denormalized/embedded |
| **Transactions** | Full multi-row/multi-table ACID | Single-document or limited scope |
| **Scaling** | Vertical + replicas + partitioning | Built-in horizontal partitioning |
| **Best Fit** | Orders, ledgers, user accounts, complex reporting | Caches/sessions (Redis), event logs (Cassandra), unstructured catalogs |

### B-Tree vs LSM-Tree Storage Engines (10-Line Awareness)
- **B-Trees (PostgreSQL, InnoDB):** Update fixed 8–16 KB pages in place. Optimized for **fast, predictable $O(\log N)$ reads** and range scans; higher random-I/O write amplification.
- **LSM-Trees (RocksDB, Cassandra, ScyllaDB):** Buffer writes in an in-memory **MemTable** (+ sequential WAL) and flush immutable sorted **SSTables** to disk, merging them via background compaction. Optimized for **ultra-high write throughput**, with slightly slower point reads (mitigated by Bloom Filters).

### Backups, RPO & RTO
- **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time (e.g., 5 minutes → achieved via continuous **WAL archiving / Point-in-Time Recovery**).
- **RTO (Recovery Time Objective):** Maximum acceptable downtime during an outage (e.g., < 1 minute → achieved via **hot standby replica with automatic failover**).
- **Golden Rule:** Automated nightly full backups + continuous WAL archiving + periodic restore drills.

## 4. Gotchas & Common Mistakes
- **Picking NoSQL for Relational Data:** Storing orders, payments, or ledgers in a document store forces you to re-implement joins, foreign keys, and multi-entity transactions in brittle application code.

## 5. 30-Second Interview Answer
> "I default to PostgreSQL when data has clear relationships, needs multi-row ACID transactions, or requires flexible reporting. I reach for NoSQL like Redis for sub-millisecond caching and rate limiting, or LSM-backed stores for massive append-only telemetry where horizontal write throughput matters more than relational joins."

## 6. Related Notes
- [[01-BTree-and-Composite-Indexes]]
- [[01-ACID-and-WAL-Internals]]
