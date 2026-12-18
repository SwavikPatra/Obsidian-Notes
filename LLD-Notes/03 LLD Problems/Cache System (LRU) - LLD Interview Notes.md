# Cache System (LRU) - LLD Interview Notes

Nov 14, 2026 · @Swavik Patra

## Interview roadmap

An LLD round on "Design an LRU cache" is judged on process, not just final code. Follow these six steps in order and say each one out loud.

1. Clarify requirements (functional + non-functional)
2. Define the API
3. Pick data structures and justify them
4. Design classes and responsibilities
5. Handle edge cases and concurrency
6. Discuss extensions (other eviction policies, TTL)

Most candidates jump straight to step 3 or 4 and start coding. Interviewers want to see step 1 first.

## Step 1: Clarify requirements

The prompt is only "Design an LRU cache." Ask these before naming any data structure.

| Question | Locked-in answer |
| --- | --- |
| Which operations? | `get(key)` and `put(key, value)`; `delete` is an optional extension |
| Time complexity? | O(1) for both. This is the real constraint of the problem |
| Capacity? | Fixed at construction, no resizing |
| Eviction policy? | LRU now, but keep it swappable (LFU, FIFO later) |
| Miss on `get`? | Return `None` (or `-1` in the LeetCode version) |
| Put on an existing key? | Update the value and mark it most recently used |
| Key/value types? | Any hashable key, any value |
| Thread safety? | Single-threaded first, thread-safe as a follow-up |

Key point to say out loud: a `get` counts as a use, so a read also changes the recency order.

## Steps 2 and 3: API and data structures

The API is two methods, and the O(1) requirement forces the data structure choice. Show the reasoning chain, because interviewers grade it.

```python
# API
# get(key) -> value or None   (hit also marks key most recent)
# put(key, value) -> None     (evicts least recent if over capacity)
```

**The thought chain (propose, find the flaw, fix):**

1. Need O(1) lookup by key: a **hashmap**.
2. Need to track recency order. Idea: store `(value, timestamp)` in the map. Finding the oldest is O(n), so rejected.
3. Idea: a Python list for order. Moving an item to the front is O(n), so rejected.
4. Need O(1) removal from the middle and O(1) insert at an end: a **linked list**.
5. Singly linked list can't unlink a node without its `prev`, which costs O(n). So use a **doubly linked list**.
6. To reach any node in O(1), the hashmap stores `key -> node` (a pointer, not a copy).

**Final answer:** hashmap for lookup + doubly linked list for order, with the map pointing into the list.

```python
# Convention (declare it out loud):
# head side = most recently used, tail side = least recently used
# map: key -> Node;  Node: key, value, prev, next
```

## Core mechanics: dummy nodes and helpers

Every cache operation is a combination of two helpers plus a dict lookup, so get these two right first.

**Dummy head and tail** remove all special cases (empty list, one node, removing the first or last node). Real nodes always have a non-None `prev` and `next`.

```python
# head <-> [real nodes ...] <-> tail
# head.next = most recent, tail.prev = least recent
self._head, self._tail = Node(), Node()   # dummies, never hold real data
self._head.next = self._tail
self._tail.prev = self._head
```

**The two helpers:**

```python
def _remove(self, node):
    # unlink from anywhere in O(1), thanks to the prev pointer
    node.prev.next = node.next
    node.next.prev = node.prev

def _add_to_head(self, node):
    # 4 pointer assignments: count them every time
    node.next = self._head.next
    node.prev = self._head
    self._head.next.prev = node
    self._head.next = node      # the one people forget or mistype
```

**Why the node stores `key`:** at eviction you only hold the tail node, and the map is keyed by `key`. Without `node.key` you would have to scan the map (O(n)) to delete the entry.

**Trace to verify:** insert A, insert B, access A, then evict. The order is `head <-> A <-> B <-> tail`, so evict returns B.

## Step 4: Class design

There are two valid designs. Pick based on the requirement, and say why.

|  | Single class | Cache + EvictionPolicy split |
| --- | --- | --- |
| Structure | One `LRUCache`, map of `key -> Node(key, value, prev, next)` | `Cache` stores values; `LRUPolicy` tracks order |
| Maps | One | Two (`key -> value` and `key -> node`) |
| Use when | LRU only, never changes | Policy must be swappable (LFU, FIFO) |
| Cost | Hard to swap policy | Extra memory, two lookups, two structures to keep in sync |

Interview line: *"I'd start single-class for LRU-only. I split only because you asked for swappable eviction, and I accept the second map as the cost."*

**Split along what varies.** Only the decision of who to evict changes between LRU, LFU and FIFO. Storage, capacity, locking and miss handling stay the same, so they live in `Cache`.

**1. The interface (abstract class).** Mark every method with its own `@abstractmethod`, otherwise subclasses can skip it silently. The policy only knows keys, never values.

```python
from abc import ABC, abstractmethod

class EvictionPolicy(ABC):
    @abstractmethod
    def on_insert(self, key): ...   # new key added
    @abstractmethod
    def on_access(self, key): ...   # get hit, or put on existing key
    @abstractmethod
    def evict(self): ...            # no args; returns the victim key or None
```

**2. The concrete policy.** Holds the linked list and the `key -> node` map from the previous section.

```python
class LRUPolicy(EvictionPolicy):
    def __init__(self):
        self._map = {}   # key -> Node; plus dummy head/tail as before
    def evict(self):
        # pop tail.prev, delete it from self._map, return its key
        ...
```

**3. The Cache depends on the abstraction.** This is dependency injection: do not create the collaborator inside the class, receive it from outside.

```python
class Cache:
    def __init__(self, capacity, policy: EvictionPolicy):  # type hint is the ABC, not LRUPolicy
        self._data = {}          # key -> value only
        self._policy = policy    # injected: swap LRU for LFU with zero Cache changes
```

Name both patterns in the interview: **dependency injection** and **Strategy**.

**Go to Python mapping:** a Go `interface` becomes an `ABC`; Go's implicit satisfaction becomes explicit inheritance; a missing method is a compile error in Go but a `TypeError` at instantiation in Python.

## get and put flows

Explain these as structured cases, not one long stream. Interviewers follow "Case 1, Case 2, Case 3" much more easily.

**get(key)**

- Hit: call `on_access(key)`, return the value.
- Miss: return `None`, no reordering.

**put(key, value)**

- Case 1, key exists: update the value, call `on_access(key)`, **return**.
- Case 2, new key and cache full: call `evict()`, delete the victim from the data map, then insert.
- Case 3, new key with space: insert and call `on_insert(key)`.

```python
def put(self, key, val):
    with self._lock:
        if key in self._data:            # case 1
            self._data[key] = val
            self._policy.on_access(key)  # access, NOT insert
            return                       # without this, code falls through to on_insert
        if len(self._data) >= self._capacity:   # case 2: evict FIRST
            victim = self._policy.evict()
            if victim is not None:       # not `if victim:`, keys like 0 are falsy
                del self._data[victim]
        self._data[key] = val            # case 3
        self._policy.on_insert(key)
```

**Evict first, then insert.** Inserting first makes the cache briefly hold capacity + 1 items, and with a tiny capacity the new key itself can be evicted.

## Step 5a: Edge cases to test

Name these before you are asked, and state the expected result before running each. Use a fresh cache per test and `assert`, not eyeballed prints.

| Case | Expected result |
| --- | --- |
| `get` on an empty cache | `None`, no crash |
| Capacity 1: `put(a)`, `put(b)`, `get(a)` | `a` evicted, `get(a)` is `None`, `get(b)` hits |
| `put` existing key when full | Value updated, **nothing evicted** |
| Falsy value: `put('x', 0)`, `get('x')` | Returns `0`, not treated as a miss |
| Falsy key (`0`, `""`) evicted | Removed from both structures |
| `get` changes order: cap 2, `put(A)`, `put(B)`, `get(A)`, `put(C)` | `B` evicted, `A` and `C` remain |
| Capacity 0 or negative | Decide up front: raise `ValueError` in `__init__` (usual choice) or make `put` a no-op |

```python
cache = Cache(2, LRUPolicy())
cache.put('a', 1); cache.put('b', 2)
cache.put('a', 9)               # existing key while full
assert cache.get('b') == 2      # nothing was evicted
```

## Step 5b: Concurrency

Use **one plain mutex** around both `get` and `put`. A read-write lock is the common wrong answer here.

**Why not a read-write lock:** it only helps when reads are truly read-only. In an LRU cache, `get` reorders the list (remove node, add to head), so it is also a write. Two parallel `get` calls would rewrite the same `prev`/`next` pointers and can lose a node or create a cycle.

**What actually goes wrong without a lock:** not just "last write wins" (that is harmless), but corrupted internal state: broken pointers, map and list out of sync, size above capacity.

```python
import threading

self._lock = threading.Lock()   # one lock guards ALL shared state

def get(self, key):
    with self._lock:            # released automatically, even on exception
        ...
```

**Where the lock belongs: `Cache` only.**

- `put` is a compound operation (check key, maybe evict, update the map, update the policy) that must be atomic. Only `Cache` owns the whole operation.
- A lock inside the policy protects one call at a time, so two threads can still interleave between calls and see a stale "is it full?" decision.
- A second lock in the policy is redundant (`Cache` is its only caller), risks deadlock (`threading.Lock` is not reentrant), and wrongly suggests the policy is safe alone.

```python
class LRUPolicy(EvictionPolicy):
    # NOT thread-safe by itself. Cache holds the lock around every call.
```

**Scaling follow-up:** if one lock becomes a bottleneck, shard the cache into N segments by `hash(key) % N`, each with its own lock and its own LRU order.

## Step 6: Extensions

The swappable-policy design pays off here. A new policy means a new class, with no change to `Cache`.

| Extension | How often asked | Core idea |
| --- | --- | --- |
| LRU | Very common | Hashmap + doubly linked list |
| LFU | Occasional, usually a harder follow-up | Frequency per key; ties broken by least recent within a frequency |
| FIFO | Rare on its own, appears as "swap the policy" | Queue of insertion order; reads do not reorder |
| TTL expiry | Common follow-up | Store an expiry time per entry; check it on `get` (lazy) or sweep periodically |

Frequencies are a general pattern from campus and early-career rounds, not a rule, and vary by company.

**FIFO is the easiest warm-up.** The only difference from LRU is that `on_access` does nothing.

```python
from collections import deque

class FIFOPolicy(EvictionPolicy):
    def __init__(self):
        self._queue = deque()      # oldest key on the left
    def on_insert(self, key):
        self._queue.append(key)
    def on_access(self, key):
        pass                       # FIFO ignores reads
    def evict(self):
        return self._queue.popleft() if self._queue else None
```

**LFU in one paragraph.** O(1) LFU keeps a map `freq -> ordered group of keys` plus a `min_freq` variable. Each group is itself LRU-ordered, so it is a natural step after LRU. Attempt it only once you can write LRU from a blank file.

**Where cross-cutting features go (TTL, stats, loader on miss):** in `Cache`, written once, not inside each policy.

## Common mistakes and build order

**Mistakes to check for before saying "done":**

| Mistake | Fix |
| --- | --- |
| `self._map[key]` before checking membership raises `KeyError` | Test `if key in self._map` first |
| Truthiness checks: `if victim:`, `if self._map[key]:` fail on `0`, `""` | Use `is not None` and `in` |
| Go habits: `!x`, `delete(m, k)`, camelCase | Python: `not x`, `del m[k]`, `snake_case` |
| Branch falls through to shared code (existing-key `put` runs `on_insert` again) | Early `return`; trace what runs after each branch |
| Typo in the 4th pointer (`head.node = n` instead of `head.next = n`) | Count 4 assignments, then trace a 2-node example |
| Abstract method names differ from the subclass | Keep names identical; instantiate once to see the `TypeError` |
| Type hint `policy: LRUPolicy` | Use the abstraction: `policy: EvictionPolicy` |
| `evict()` forgets to return the key | The cache needs it to delete from its own map |

**Build order when writing under time pressure.** Each step is tiny and testable, and steps 5 and 6 are just assembly of 3 and 4:

```python
# 1. Node               -> key, prev, next
# 2. dummy head/tail    -> link them to each other
# 3. _remove(node)      -> 2 lines
# 4. _add_to_head(node) -> 4 lines (count them)
# 5. get = lookup + _remove + _add_to_head
# 6. put = existing? update+move | full? evict tail.prev | insert
```

**Practice plan for writing fluency:**

1. Retype `Node` + `LRUPolicy` from a blank file on 3 separate days; peek only when stuck.
2. Drill `_remove` and `_add_to_head` until automatic.
3. Trace on paper before running.
4. Redo the full problem in 25 minutes, speaking your reasoning aloud.

## One-minute interview script

Use this as the spine of your spoken answer, then fill in code.

1. **Requirements:** "I'll support `get` and `put`, both O(1), fixed capacity, LRU eviction, `None` on a miss. A `get` counts as a use. Single-threaded first, thread-safe after. Should eviction be swappable?"
2. **Data structures:** "A hashmap gives O(1) lookup. For order I need O(1) move-to-front and O(1) removal from the middle, so a doubly linked list. The map stores `key -> node`, and the node stores the key so eviction can delete the map entry."
3. **Conventions:** "Head is most recent, tail is least recent. I'll use dummy head and tail nodes to avoid edge cases."
4. **Classes:** "`Cache` owns storage, capacity and the lock. `EvictionPolicy` is an abstract class with `on_insert`, `on_access`, `evict`. `LRUPolicy` implements it. This is Strategy plus dependency injection. For LRU-only I'd merge them into one class."
5. **Flows:** "On `put` I handle three cases: existing key, new key when full (evict first), new key with space."
6. **Edge cases:** "Capacity 1, empty `get`, existing key when full, falsy values, capacity 0."
7. **Concurrency:** "One mutex in `Cache`, not a read-write lock, because `get` mutates order. Shard by key hash if contention grows."
8. **Extensions:** "FIFO needs only a queue, LFU adds frequency groups, TTL lives in `Cache`."
