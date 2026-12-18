---
tags: [dsa, heap, priority-queue, python]
status: learning
last-reviewed: 2026-11-05
---
# Heap & Top-K

## Idea
A heap gives the smallest (or largest) item in O(1) and removes it in O(log n). Python's `heapq` is a **min-heap**. For a max-heap, push negative values.

## Template: k largest elements with a size-k min-heap
```python
import heapq
heap = []
for x in nums:
    heapq.heappush(heap, x)
    if len(heap) > k:
        heapq.heappop(heap)        # drop the smallest, so the k largest remain
# heap[0] is the k-th largest element
```
Time O(n log k), better than sorting (O(n log n)) when k is small.

## Template: top-k frequent
```python
from collections import Counter
import heapq
counts = Counter(nums)                         # value -> frequency
return heapq.nlargest(k, counts, key=counts.get)   # k most frequent values
```

## Key points
- Use a heap when you repeatedly need the current min or max while data changes: top-k, merge k sorted lists, task scheduling, running median (two heaps).
- Tuples compare element by element, so push `(priority, item)`.
- `heapq.heapify(list)` builds a heap in O(n).
- The same structure powers delayed-job schedulers: see [[priority-queues-and-scheduling]] in System Design.

## Gotchas
- `heapq` has no max-heap: negate numbers (`-x`).
- `heap[0]` is the smallest, but the list is not fully sorted.
- If priorities tie and items aren't comparable, add a counter as a tie-breaker: `(priority, counter, item)`.

## Problems
- [ ] Kth Largest Element in an Array
- [ ] Top K Frequent Elements
- [ ] Merge k Sorted Lists

## Related
[[arrays-hashing-prefix-sum]], [[linked-list]], [[priority-queues-and-scheduling]]
