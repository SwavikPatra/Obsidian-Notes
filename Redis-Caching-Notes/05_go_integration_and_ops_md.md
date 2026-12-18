# Go Integration & Production Operations

> Covers idiomatic Go + Gin struct-based dependency injection with `go-redis`, persistence/HA/disaster recovery, and cache hit-rate monitoring.
> Related: [[DSA/00-index]] | [[01-Caching-Patterns-and-Failures]] | [[02-Distributed-Locking]] | [[03-Internals-Memory-and-TTL]]

---

## 1. Go + Gin Struct-Based Dependency Injection

Avoid global Redis client variables. Inject `*redis.Client` (or a repository interface) into service/handler structs for clean testing (`miniredis` / mocks) and lifecycle control.

### Project Layout
```text
cmd/api/main.go
internal/
  cache/redis.go
  user/
    repository.go
    service.go
    handler.go
```

### Example Implementation
```go
package main

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/redis/go-redis/v9"
	"golang.org/x/sync/singleflight"
)

type User struct {
	ID    string `json:"id"`
	Email string `json:"email"`
}

// 1. Repository / Service holding dependencies via struct fields
type UserService struct {
	rdb *redis.Client
	sf  singleflight.Group
}

func NewUserService(rdb *redis.Client) *UserService {
	return &UserService{rdb: rdb}
}

func (s *UserService) GetUser(ctx context.Context, id string) (*User, error) {
	cacheKey := fmt.Sprintf("user:%s", id)

	// Fast path: check Redis
	cached, err := s.rdb.Get(ctx, cacheKey).Bytes()
	if err == nil {
		var u User
		if jsonErr := json.Unmarshal(cached, &u); jsonErr == nil {
			return &u, nil
		}
	} else if !errors.Is(err, redis.Nil) {
		// Log Redis error, degrade gracefully to DB
	}

	// Slow path: coalesce concurrent misses per pod
	val, err, _ := s.sf.Do(cacheKey, func() (any, error) {
		// Simulated DB fetch
		u := &User{ID: id, Email: "alice@example.com"}

		if payload, mErr := json.Marshal(u); mErr == nil {
			// Best-effort cache write with jitter
			ttl := 10*time.Minute + time.Duration(time.Now().UnixNano()%60)*time.Second
			_ = s.rdb.Set(ctx, cacheKey, payload, ttl).Err()
		}
		return u, nil
	})
	if err != nil {
		return nil, err
	}
	return val.(*User), nil
}

// 2. Gin Handler receiving UserService via DI
type UserHandler struct {
	svc *UserService
}

func NewUserHandler(svc *UserService) *UserHandler {
	return &UserHandler{svc: svc}
}

func (h *UserHandler) GetByID(c *gin.Context) {
	u, err := h.svc.GetUser(c.Request.Context(), c.Param("id"))
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
		return
	}
	c.JSON(http.StatusOK, u)
}

func main() {
	rdb := redis.NewClient(&redis.Options{
		Addr:         "localhost:6379",
		PoolSize:     50,
		MinIdleConns: 10,
		DialTimeout:  2 * time.Second,
		ReadTimeout:  500 * time.Millisecond,
		WriteTimeout: 500 * time.Millisecond,
	})
	defer rdb.Close()

	svc := NewUserService(rdb)
	handler := NewUserHandler(svc)

	r := gin.Default()
	r.GET("/users/:id", handler.GetByID)
	_ = r.Run(":8080")
}
```

### Key `go-redis` Production Best Practices
- Always pass `c.Request.Context()` so client disconnects cancel downstream Redis calls.
- Configure explicit `DialTimeout`, `ReadTimeout`, and `WriteTimeout` so a stalled Redis node never hangs Go goroutines indefinitely.
- Use **Pipelines** (`rdb.Pipeline()`) when executing multiple independent commands to save round-trips.

---

## 2. Backup, Persistence & Disaster Recovery

### Persistence Modes
1. **RDB (Point-in-Time Snapshots):**
   - Forks a child process (`BGSAVE`) using OS Copy-on-Write (`fork()`) and writes a compact binary `dump.rdb`.
   - **Pros:** Fast restarts, compact backups for S3/GCS.
   - **Cons:** Data written since the last snapshot is lost on crash; `fork()` can spike latency/RAM if dataset is huge and write-heavy.
2. **AOF (Append-Only File):**
   - Logs every write operation (`appendonly yes`).
   - `appendfsync`:
     - `always`: Fsync every write (slowest, safest).
     - `everysec`: Fsync once per second (**recommended default**—max 1s data loss).
     - `no`: OS decides when to flush.
   - Auto-compacts via `BGREWRITEAOF`.
3. **Hybrid Persistence (`aof-use-rdb-preamble yes`):**
   - Combines an RDB snapshot header with an AOF tail for both fast restarts and minimal data loss.

### High Availability Topologies
- **Redis Sentinel:** Primary + Replicas + Quorum of Sentinels ($\ge 3$). Handles monitoring, automatic failover, and service discovery. Best when dataset fits on a single node.
- **Redis Cluster:** Horizontal sharding across **16,384 hash slots** (`CRC16(key) % 16384`). Each shard has a primary + replicas. Use hash tags (`{user:123}:profile`, `{user:123}:orders`) to co-locate keys on the same shard for multi-key operations.

### Disaster Recovery Runbook
- **Cold Cache Recovery (Empty Redis Restart):** Never open full traffic onto an empty Redis cluster. Warm critical keys from DB first or ramp traffic gradually with rate limiters + `singleflight` enabled to avoid a cache avalanche.
- **Restoring from RDB/AOF:**
  1. Stop Redis instance.
  2. Disable AOF temporarily if restoring pure RDB (`appendonly no`), copy `dump.rdb` into `dir`, verify permissions.
  3. Start Redis, verify keys (`DBSIZE`), then re-enable AOF (`CONFIG SET appendonly yes`) so Redis generates a fresh AOF from memory.

---

## 3. Monitoring Cache Hit Rate

### Formula
$$\text{Cache Hit Rate} = \frac{\text{keyspace\_hits}}{\text{keyspace\_hits} + \text{keyspace\_misses}} \times 100\%$$

### Inspecting via `redis-cli`
```bash
redis-cli INFO stats | grep -E "keyspace_hits|keyspace_misses|evicted_keys|expired_keys"
```

### Target Benchmarks & Diagnostics
- **Healthy Hit Rate:** Typically **$90\% - 99\%$** for read-heavy caching workloads.
- **Drop in Hit Rate + High `evicted_keys`:** `maxmemory` is too small $\rightarrow$ scale RAM or lower TTLs.
- **Drop in Hit Rate + Low `evicted_keys`:** Keys are expiring too early (increase TTL), traffic shifted to uncached keys, or a cache penetration attack is underway.

### Key Metrics to Alert On (Prometheus / `redis_exporter`)
1. **Hit Rate:** `rate(redis_keyspace_hits_total[5m]) / (rate(redis_keyspace_hits_total[5m]) + rate(redis_keyspace_misses_total[5m]))`
2. **Memory Saturation:** `redis_memory_used_bytes / redis_memory_max_bytes > 0.85`
3. **Fragmentation Ratio:** `redis_memory_fragmentation_ratio > 1.5` or `< 1.0`
4. **Eviction Rate:** `rate(redis_evicted_keys_total[5m]) > 0`
5. **Latency / Connected Clients:** Slowlog spikes (`SLOWLOG GET 10`) or sudden connection surges.