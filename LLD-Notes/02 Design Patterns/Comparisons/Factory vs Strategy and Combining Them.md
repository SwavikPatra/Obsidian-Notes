---
tags: [design-pattern, factory, strategy, go, interview]
---
# Factory vs. Strategy (Comparison)

| Dimension | Factory Pattern | Strategy Pattern |
|---|---|---|
| Category | Creational | Behavioral |
| Primary Question | "Which object struct should I construct?" | "How should this algorithm execute?" |
| Primary Action | Returns a new object pointer (`return &LRUEviction{}`). | Performs a business action or computation (`Evict()`). |
| Execution Point | Runs once during setup/initialization. | Runs continuously during runtime operations. |

See: [[Factory Pattern]], [[Strategy Pattern]]

# Combining Factory + Strategy (Real-World Architecture)
In production software, these two patterns work hand-in-hand:
1. The **Factory** evaluates runtime configuration (e.g., .env) and instantiates the requested Strategy.
2. **Dependency Injection** passes that Strategy instance into the execution engine.
3. The **Strategy** executes its business logic whenever invoked by the engine.

## Combined Production Flow
```text
  [ config.yaml / ENV ] 
            │
            ▼
 1. FACTORY PATTERN (Creates Object)
    strategy := NewEvictionStrategy("LRU")
            │
            ▼
 2. DEPENDENCY INJECTION (Wires Interface)
    cache := NewCache(capacity, strategy)
            │
            ▼
 3. STRATEGY PATTERN (Executes Behavior)
    cache.eviction.Evict()
```

## Complete Combined Implementation
```go
package main


import "fmt"


// --- STRATEGY PATTERN: Interfaces & Algorithms ---


type EvictionStrategy interface {
	Evict() string
}


type LRUEviction struct{}
func (l *LRUEviction) Evict() string { return "Evicted via LRU logic" }


type LFUEviction struct{}
func (f *LFUEviction) Evict() string { return "Evicted via LFU logic" }


// --- FACTORY PATTERN: Construction Logic ---


func NewEvictionStrategy(policyType string) EvictionStrategy {
	switch policyType {
	case "LRU":
		return &LRUEviction{}
	case "LFU":
		return &LFUEviction{}
	default:
		return &LRUEviction{}
	}
}


// --- CONTEXT & SETUP ---


type Cache struct {
	eviction EvictionStrategy
}


func main() {
	// 1. Read config
	configPolicy := "LFU" // Read from config or ENV


	// 2. FACTORY creates the Strategy instance
	strategy := NewEvictionStrategy(configPolicy)


	// 3. INJECT Strategy into Cache
	cache := &Cache{eviction: strategy}


	// 4. STRATEGY executes behavior during operations
	fmt.Println(cache.eviction.Evict()) // Output: Evicted via LFU logic
}
```

## One-Line Summary for Interviews
"The Factory uses a switch/case constructor to build and return the right struct instance based on config, while the Strategy defines the actual algorithmic behavior executed by that struct."

Related: [[Dependency Injection vs Dependency Inversion]], [[In-Memory Cache with TTL & LRU]]
