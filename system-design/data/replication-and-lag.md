---
tags: [system-design, interview, databases, replication]
status: learning
last-reviewed: 2026-11-05
---
# Read Replicas & Replication Lag

## Core concepts
- **Primary (Leader) Node:** Handles all write operations (INSERT, UPDATE, DELETE) and executes Write-Ahead Logging (WAL) / Binary Logging.
- **Read Replicas (Follower Nodes):** Offload SELECT query traffic from the primary instance to scale read throughput horizontally.
- **Replication modes:**
  - **Synchronous:** Primary waits for at least one replica to acknowledge the log write before returning success to the client. Guarantees zero data loss (Strong Consistency), but increases write latency and reduces availability.
  - **Asynchronous:** Primary commits writes locally and streams WAL changes in the background. Low write latency, but introduces **Replication Lag** where replicas serve stale data.

## Root causes of replication lag
- **Network Congestion:** Latency or throughput bottlenecks between primary and replica instances (especially across cross-region setups).
- **Single-Threaded Log Execution:** Older database engines process concurrent writes on a multi-core primary, but replay WAL logs sequentially on replicas.
- **Long-Running Read Queries:** Heavy analytical queries on replicas lock tables or saturate disk IO, delaying incoming WAL apply processes.
- **Hardware Asymmetry:** Provisioning underpowered, cheaper instances for read replicas compared to the primary node.

## Application & system-level mitigations
- **Read-Your-Own-Writes Consistency (Session Sticky Routing):** Route a user's reads to the Primary DB for a short TTL (e.g., 3-5 seconds) immediately after they perform a write action. Route other users to Replicas.
- **Primary Pinning for Sensitive Paths:** Bypass replicas entirely for critical flows (authentication, payment status, account settings updates).
- **LSN / GTID Tracking:** Include the Log Sequence Number (LSN in Postgres) or Global Transaction ID (GTID in MySQL) in the session context. Only query replicas that have caught up to that specific sequence; otherwise, fall back to Primary.
- **Lag-Aware Proxies:** Dynamic proxy layers (e.g., ProxySQL, HAProxy) monitor replica lag using health checks and automatically drop lagging nodes (>100ms) from the read pool.

## Related
[[cap-pacelc-consistency]] (RYOW, strong vs eventual), [[sharding-consistent-hashing]]
