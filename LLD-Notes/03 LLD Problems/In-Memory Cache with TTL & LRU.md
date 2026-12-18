---
tags: [lld, cache, go, interview]
---
# LLD Cheatsheet: In-Memory Cache with TTL & LRU

## 1. Quick Pitch (How to open in an interview)
"I'll design an in-memory thread-safe cache using a Hash Map for O(1) lookups, paired with a decoupled EvictionPolicy interface (e.g., Doubly-Linked List for LRU). For TTL, I'll use a Hybrid Strategy: Passive eviction on Get calls to keep reads fast, plus an Active background worker using probabilistic sampling to clear cold expired keys."

## 2. Core Architecture & Layout
```text
                 ┌──────────────────────────────┐
                  │          CacheApp            │
                  └──────────────┬───────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              ▼                                     ▼
   ┌────────────────────┐                ┌─────────────────────┐
   │  Thread-Safe Store │                │   EvictionPolicy    │
   │ map[string]*Node   │                │     (Interface)     │
   │  sync.RWMutex      │                └──────────┬──────────┘
   └──────────┬─────────┘                           │
              │                                     ▼
              ▼                          ┌─────────────────────┐
   ┌────────────────────┐                │    LRUEviction      │
   │  Active Worker     │                │ container/list + map│
   │ (Ticker Goroutine) │                └─────────────────────┘
   └────────────────────┘
```

## 3. Data Structures & Eviction Interface
```go
package cache

import (
	"container/list"
	"sync"
	"time"
)

type Node struct {
	key       string
	value     any
	expiresAt time.Time
}

func (n *Node) IsExpired() bool {
	if n.expiresAt.IsZero() {
		return false
	}
	return time.Now().After(n.expiresAt)
}

// Strategy Pattern: Decouples capacity eviction from storage/concurrency
type EvictionPolicy interface {
	KeyAccessed(key string)
	KeyAdded(key string)
	Evict() string // Returns key to be removed from the main map
	Remove(key string)
}

type Cache struct {
	mu        sync.RWMutex
	items     map[string]*Node
	capacity  int
	eviction  EvictionPolicy
	stopEvict chan struct{}
}
```

## 4. Concrete LRUEviction Implementation
Note: Separate from Cache to adhere to Single Responsibility and Open/Closed Principles.

```go
// LRUEviction implements EvictionPolicy using Go's standard container/list
type LRUEviction struct {
	ll    *list.List
	nodes map[string]*list.Element
}

func NewLRUEviction() *LRUEviction {
	return &LRUEviction{
		ll:    list.New(),
		nodes: make(map[string]*list.Element),
	}
}

func (l *LRUEviction) KeyAccessed(key string) {
	if elem, exists := l.nodes[key]; exists {
		l.ll.MoveToFront(elem)
	}
}

func (l *LRUEviction) KeyAdded(key string) {
	elem := l.ll.PushFront(key)
	l.nodes[key] = elem
}

func (l *LRUEviction) Evict() string {
	tail := l.ll.Back()
	if tail == nil {
		return ""
	}
	l.ll.Remove(tail)
	key := tail.Value.(string)
	delete(l.nodes, key)
	return key
}

func (l *LRUEviction) Remove(key string) {
	if elem, exists := l.nodes[key]; exists {
		l.ll.Remove(elem)
		delete(l.nodes, key)
	}
}
```

## 5. Core Cache API & Constructor
```go
func NewCache(capacity int, policy EvictionPolicy, cleanupInterval time.Duration) *Cache {
	c := &Cache{
		items:     make(map[string]*Node),
		capacity:  capacity,
		eviction:  policy, // Concrete LRUEviction injected here
		stopEvict: make(chan struct{}),
	}

	if cleanupInterval > 0 {
		go c.startActiveEviction(cleanupInterval)
	}

	return c
}

// Read (Get) – Lazy Eviction & Race Condition Double-Checking
func (c *Cache) Get(key string) (any, bool) {
	c.mu.RLock()
	node, exists := c.items[key]
	c.mu.RUnlock()

	if !exists {
		return nil, false
	}

	// 1. Check expiration (Lazy Eviction)
	if node.IsExpired() {
		c.mu.Lock()
		// Double-check under Write Lock to prevent race condition with concurrent Put
		if n, ok := c.items[key]; ok && n.IsExpired() {
			delete(c.items, key)
			c.eviction.Remove(key)
		}
		c.mu.Unlock()
		return nil, false
	}

	// 2. Notify eviction strategy of key access
	c.mu.Lock()
	c.eviction.KeyAccessed(key)
	c.mu.Unlock()

	return node.value, true
}

// Write (Put) – Capacity Check & TTL Handling
func (c *Cache) Put(key string, val any, ttl time.Duration) {
	c.mu.Lock()
	defer c.mu.Unlock()

	var expiresAt time.Time
	if ttl > 0 {
		expiresAt = time.Now().Add(ttl)
	}

	// Update existing key
	if node, exists := c.items[key]; exists {
		node.value = val
		node.expiresAt = expiresAt
		c.eviction.KeyAccessed(key)
		return
	}

	// Evict LRU item if full
	if len(c.items) >= c.capacity {
		evictedKey := c.eviction.Evict()
		if evictedKey != "" {
			delete(c.items, evictedKey)
		}
	}

	// Insert new item
	c.items[key] = &Node{key: key, value: val, expiresAt: expiresAt}
	c.eviction.KeyAdded(key)
}
```

## 6. Active TTL Cleanup (Background Goroutine)
```go
func (c *Cache) startActiveEviction(interval time.Duration) {
	ticker := time.NewTicker(interval)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			c.evictExpiredSample(20) // Redis-style probabilistic sampling
		case <-c.stopEvict:
			return
		}
	}
}

func (c *Cache) evictExpiredSample(sampleSize int) {
	c.mu.Lock()
	defer c.mu.Unlock()

	count := 0
	for key, node := range c.items {
		if count >= sampleSize {
			break
		}
		if node.IsExpired() {
			delete(c.items, key)
			c.eviction.Remove(key)
		}
		count++
	}
}

func (c *Cache) Close() {
	close(c.stopEvict)
}
```

## 7. SDE-1 Interview Talking Points (Key Checklist)
- **SOLID Architecture:** "By pulling pointer management into an EvictionPolicy interface, Cache handles thread safety and storage while LRUEviction manages capacity ordering. We can swap to LFUEviction without altering the main cache engine."
- **Double-Check Locking:** "Inside Get(), when an item is expired, I release the RLock and acquire the Lock. I double-check IsExpired() under the write lock before deleting to prevent race conditions."
- **High-Throughput Scaling:** "A single global RWMutex can cause lock contention under heavy write traffic. For high-throughput systems, we can shard the map into N segments using hash(key) % N, each with its own mutex."

## Related
- [[Strategy Pattern]] (EvictionPolicy is the Strategy)
- [[Factory vs Strategy and Combining Them]]
- [[Observer Pattern]] (OnEvict listeners)
- [[SOLID]]
