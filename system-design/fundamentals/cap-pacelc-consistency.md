---
tags: [system-design, interview, golang, consistency, distributed-systems]
status: learning
last-reviewed: 2026-11-05
---
# Distributed Systems Reference: CAP, PACELC & Consistency Models

## 1. CAP Theorem (Brewer's Theorem)
The CAP Theorem states that a distributed data store can simultaneously provide at most two out of three guarantees:
- **Consistency (C):** Every read receives the most recent write or an error.
- **Availability (A):** Every non-failing node returns a non-error response for every request, without guaranteeing it contains the most recent write.
- **Partition Tolerance (P):** The system continues to operate despite arbitrary message loss or delays across the network.

### The real-world trade-off: CP vs. AP
In physical networks, partitions (P) are inevitable. Therefore, CAP is fundamentally a choice between Consistency and Availability when a network split occurs:

```
                   Network Partition Occurs
                               |
        +----------------------+----------------------+
        |                                             |
    Choose CP                                     Choose AP
(Block / Error)                               (Return stale data)
        |                                             |
Data consistency preserved                  System stays responsive
at the cost of availability.                 at the cost of consistency.
```

- **CP (Consistency + Partition Tolerance):** Refuses writes/reads on isolated nodes to prevent serving stale or conflicting data (e.g., HBase, MongoDB primary reads).
- **AP (Availability + Partition Tolerance):** Keeps nodes responsive during network splits, accepting local writes and resolving conflicts later via eventual consistency (e.g., Cassandra, DynamoDB).
- **The "CA" myth:** Single-instance databases (like PostgreSQL on one machine) are consistent and available, but they are not distributed. Distributed "CA" systems do not exist because network partitions cannot be ignored.

## 2. PACELC Theorem
Formulated by Daniel Abadi, the PACELC Theorem extends CAP to describe system behavior during normal operations (the 99.99% of uptime when no network partition exists).

**Formula:** If **P**artition: choose **A** vs **C**. **E**lse: choose **L**atency vs **C**onsistency.

| State | Question Asked | Trade-Off |
|---|---|---|
| If Partition (P) | How does the system handle a network split? | Availability vs. Consistency |
| Else (E) | How does the system behave during normal state? | Latency vs. Consistency |

### System classifications
- **PC/EC** (e.g., Spanner, HBase): Prioritizes consistency during partitions and during normal state (uses synchronous replication, increasing write latency).
- **PA/EL** (e.g., Cassandra, DynamoDB): Prioritizes availability during splits and ultra-low latency during normal state (uses asynchronous replication).
- **PC/EL** (e.g., PostgreSQL with async replicas): Preserves consistency during network splits, but chooses low latency over strict consistency in normal operations.

## 3. Consistency Models Compared

| Model | Core Guarantee | Trade-Offs | Common Use Cases |
|---|---|---|---|
| Strong Consistency | Instant global visibility. Every read gets the latest write across all nodes. | High write latency; lower availability during network partitions. | Financial ledgers, banking, inventory booking. |
| Eventual Consistency | Convergence over time. Reads may return stale data until background replication completes. | Maximum availability and fast writes; application logic must handle stale reads. | Social media feeds, product reviews, analytics. |
| Read-Your-Own-Writes (RYOW) | Session-level consistency. A client always reads its own updates immediately. | Medium complexity; requires tracking user session state or log sequence numbers. | User profile updates, comment sections, shopping carts. |

## Related
[[replication-and-lag]], [[sharding-consistent-hashing]], [[monolith-vs-microservices]]
