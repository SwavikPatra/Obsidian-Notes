# Redis & Caching Engineering Notes

> Consolidated study & interview reference covering caching architectures, distributed locking, Redis internals, data structures, Go integration, and operations.

---

## Vault Map

- [[01-Caching-Patterns-and-Failures]] — Read/write patterns (Cache-Aside, Read/Write-Through, Write-Behind), cache failures (stampede, penetration, avalanche), mitigations (`singleflight`, mutex, Bloom filter, XFetch, TTL jitter), guarantees comparison, layered defense, and interview one-liners.
- [[02-Distributed-Locking]] — `SET NX PX` + atomic Lua release, when locks are required vs. DB atomics, Redlock, HA/Sentinel failover risks, ZooKeeper (`CP` alternative), lock key granularity, lock expiry trap + DB safety nets, PostgreSQL advisory locks, and watchdog timer.
- [[03-Internals-Memory-and-TTL]] — Single-threaded command event loop & network I/O threads, memory allocators (`jemalloc`), fragmentation, `maxmemory` eviction policies, lazy/active expiration, `UNLINK` lazy freeing, and TTL strategies.
- [[04-Data-Structures]] — Overview, Strings, Hashes, Lists, Sets, Sorted Sets (`ZSET`), internal encodings, use cases, and time complexity summary.
- [[05-Go-Integration-and-Ops]] — Go + Gin struct-based dependency injection (`go-redis`), common Go/Redis patterns, RDB/AOF persistence, HA & disaster recovery runbook, and cache hit-rate monitoring (`INFO stats` & Prometheus).
- [[06-Interview-QA-and-Corrections]] — Practice interview questions & answers alongside technical accuracy corrections and clarifications.