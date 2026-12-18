---
tags: [system-design, interview, golang, redis, scheduling]
status: learning
last-reviewed: 2026-11-05
---
# Priority Queues & Scheduling Architecture

## 1. Priority Queue & Min-Heap Role in System Design
Priority queues implemented via min-heaps provide logarithmic dynamic insertion and O(1) retrieval of the highest-priority element. In system design, they are critical for managing delayed jobs, deadline-driven task execution, and token-bucket/leaky-bucket rate limiting.

Relying on naive in-memory min-heaps across distributed microservices leads to severe operational vulnerabilities:
- **Lock Contention & Scalability Bottlenecks:** A single shared in-memory heap requires global mutex synchronization across concurrently running threads. Multi-node synchronization over memory-mapped states introduces heavy lock contention and performance degradation.
- **RAM Volatility & Data Loss:** In-memory heaps reside entirely within the host process space. Application crashes, deployments, or node restarts result in unrecoverable job loss unless backed by persistent write-ahead logs.

## 2. Production-Grade Alternative: Redis ZSETs
Redis Sorted Sets (ZSETs) serve as a distributed, persistent priority queue alternative. Elements are ordered by scores (such as Unix timestamps for delayed execution). Distributed workers leverage atomicity guarantees via Lua scripting or `ZADD`, `ZRANGEBYSCORE`, and `ZREM` commands to poll and execute tasks safely without concurrency race conditions.

## 3. Go's container/heap Package
Go provides the standard `container/heap` package, requiring custom types to implement five methods: `Len()`, `Less(i, j int) bool`, `Swap(i, j int)`, `Push(x any)`, and `Pop() any`.

```go
type Job struct {
	Priority int64
	TaskID   string
}
type JobQueue []*Job
func (jq JobQueue) Len() int           { return len(jq) }
func (jq JobQueue) Less(i, j int) bool { return jq[i].Priority < jq[j].Priority }
func (jq JobQueue) Swap(i, j int)      { jq[i], jq[j] = jq[j], jq[i] }
func (jq *JobQueue) Push(x any)        { *jq = append(*jq, x.(*Job)) }
func (jq *JobQueue) Pop() any {
	old := *jq; n := len(old); item := old[n-1]
	*jq = old[0 : n-1]; return item
}
```

## 4. Scheduling Engine Components

### Job Execution Loops
Continuous background ticker loops that evaluate scheduled task availability, pull ready tasks from the priority queue, and dispatch them downstream.
- The loop checks the head of the priority queue against the current system time.
- When a task becomes eligible, the loop pulls it from the queue and dispatches it downstream.
- To maximize efficiency and prevent CPU starvation, backoff strategies or timer-based sleeping mechanisms are used when no immediate tasks are due.

### Cron Expression Parsing
Translates cron string schedules into deterministic future timestamps, placing calculated execution times back onto the queue after each run.
- Upon completing an execution run for a recurring task, the scheduling engine calculates the next execution timestamp based on the defined schedule.
- It re-inserts the task into the priority queue with its new score.

### Bounded Worker Pool Allocation
Limits concurrent worker goroutines or threads via worker channels/semaphores to prevent resource starvation under sudden job spikes.
- Uses semaphores or bounded channels so the system does not exceed resource limits under sudden spikes in scheduled jobs.
- Maintains stability and avoids out-of-memory errors or thread exhaustion.

## Related
[[messaging-queues-and-streams]], [[rate-limiting]], [[notification-system]]
