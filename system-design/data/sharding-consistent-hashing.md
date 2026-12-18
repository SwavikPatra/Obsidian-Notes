---
tags: [system-design, interview, databases, sharding, hashing]
status: learning
last-reviewed: 2026-11-05
---
# Database Sharding, Hotspots & Consistent Hashing

## 1. Database sharding (horizontal partitioning)

### Fundamentals
- **Sharding:** Partitioning table rows horizontally across multiple independent database instances. Used when single-node storage capacity or write IOPS limits are reached.
- **Shard Key:** The column chosen to determine row placement across shard nodes (e.g., `user_id`, `tenant_id`, `order_id`).

### Partitioning strategies
- **Range-Based Partitioning:** Maps contiguous ranges of keys to specific shards (e.g., user_id 1-1,000,000 on Shard 1).
  - *Drawback:* Monotonically increasing keys (auto-increment IDs, timestamps) cause 100% of current writes to hit the newest shard.
- **Hash-Based Partitioning:** Applies a hash function to the key: `Shard = Hash(Key) % N`.
  - *Advantage:* Uniformly distributes reads and writes across all nodes.
  - *Drawback:* Adding or removing nodes (N -> N+1) reshuffles almost all keys across physical nodes.

### Shard key selection & query types
- **Single-Shard Query (Fast Path):** Query contains the shard key in the WHERE clause. Routes directly to 1 physical DB instance with O(1) routing overhead.
- **Scatter-Gather Query (Slow Path):** Query lacks the shard key. Must fan out concurrently to every shard node; the app or proxy merges and sorts the partial datasets in memory.

### Hotspot causes & mitigation strategies
- **Key Splitting (Salting):** For viral/celebrity entities that cause single-node overload, append a random salt suffix to the key (`Key = user_id + "_" + Random(0, K-1)`). Distributes write load across K shards, but requires querying K shards to aggregate.
- **Dedicated Tenant Hardware:** For multi-tenant SaaS applications, maintain a metadata routing table in Redis/Postgres. Assign enterprise clients to dedicated isolated database nodes, while routing smaller clients to shared shards.
- **Caching Layer:** Place Redis or Memcached in front of the sharded database to intercept high-frequency read keys before hitting disk storage.

## 2. Consistent hashing mechanics & virtual nodes

### Why standard modulo hashing fails at scale
Standard modulo routing (`Hash(Key) % N`) relies on the fixed cluster size N. If N changes due to node failure or expansion (N -> N+1), up to 80-90% of all keys map to new nodes, triggering a catastrophic data migration storm.

### Consistent hashing ring concept
- **Virtual Ring Space:** Maps both physical nodes and data keys onto a continuous circular space (0 to 2^32 - 1).
- **Clockwise Routing:** A key's location on the ring is determined by hashing its value. The key belongs to the first node encountered moving clockwise along the ring.
- **Node Addition/Removal Impact:** Modifying cluster membership only affects keys located between the target node and its immediate counter-clockwise predecessor. Only ~1/N of total cluster data moves during rebalancing.

### Virtual nodes (vnodes)
- **The problem without vnodes:** Randomly hashing physical nodes onto the ring leaves unequal contiguous ranges, leading to data imbalance and cascading failures if a neighboring node dies.
- **How vnodes work:** Each physical server is assigned 100-250+ virtual positions scattered randomly across the ring (e.g., `node-A#vnode-0`, `node-A#vnode-1`).
- **Key benefits:**
  - **Uniform Distribution:** Interleaving hundreds of micro-ranges reduces data variance across physical servers.
  - **Cascading Failure Protection:** If a physical host dies, its load disperses evenly across all remaining nodes in the cluster, rather than crushing a single neighbor.
  - **Parallel Streaming:** Adding a new server allows it to pull small chunks of data simultaneously from all existing nodes in parallel.

### Rebalancing workflows
- **Node Removal:** Identify all vnode positions on the ring -> determine the next clockwise nodes for each affected segment -> stream physical data blocks to destination nodes -> remove vnode positions from ring metadata.
- **Node Addition:** Generate V random vnode hash positions -> determine predecessor/successor nodes for each position -> request required data ranges from target nodes -> register new vnodes on the ring.

## Related
[[replication-and-lag]], [[unique-id-generation]] (range keys and auto-increment hotspots), [[cap-pacelc-consistency]]
