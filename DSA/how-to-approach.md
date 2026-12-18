---
tags: [dsa, interview, python]
status: learning
last-reviewed: 2026-11-05
---
# How to Approach a Problem (+ Python Toolbox)

## The 6 steps (say them out loud)
1. **Clarify:** input size, duplicates, negatives, empty input, sorted or not?
2. **Example:** work a small case by hand.
3. **Brute force:** state it and its complexity, even if slow.
4. **Optimize:** spot the pattern (table below), explain why it is faster.
5. **Code:** clean, with meaningful names.
6. **Test:** empty input, one item, duplicates, the example. State time and space complexity.

## Clue -> pattern

| Clue in the problem | Try |
|---|---|
| "Find a pair / seen before / count items" | Hash map or set |
| Sorted array, pair or triplet | Two pointers |
| Longest / shortest subarray or substring | Sliding window |
| Sorted input, or "minimum value that works" | Binary search |
| Matching brackets, "next greater element" | Stack |
| Cycle, middle, or reversing a list | Linked list pointers |
| Tree, grid, shortest steps, connected parts | DFS / BFS |
| "Top K", "k-th largest", running median | Heap |
| "All combinations / permutations" | Backtracking |
| "Minimum / maximum / count ways", overlapping subproblems | Dynamic programming |

## Complexity cheat sheet

| Operation | Cost |
|---|---|
| `list` index / append | O(1) |
| `list.insert(0, x)` / `pop(0)` / `x in list` | O(n) |
| `dict` / `set` get, add, `in` | O(1) average |
| `sorted(a)` / `a.sort()` | O(n log n) |
| `heapq.heappush` / `heappop` | O(log n) |
| `deque.append` / `popleft` | O(1) |
| `bisect.bisect_left` | O(log n) |
| `s += c` in a loop (strings) | O(n^2) total, so build a list and `"".join` |

Rule of thumb for input size n: 10^5 needs about O(n log n) or better; around 20 allows exponential; 1000 allows O(n^2).

## Python toolbox
```python
from collections import Counter, defaultdict, deque
import heapq, bisect

Counter("banana")            # frequency map: {'a': 3, 'n': 2, 'b': 1}
graph = defaultdict(list)    # missing key starts as []: graph[u].append(v)
q = deque([1, 2])            # O(1) at both ends (use for BFS queues)
heapq.heappush(h, x)         # min-heap; push -x to simulate a max-heap
bisect.bisect_left(a, x)     # binary search insertion point in a sorted list
```
- Recursion limit is about 1000 by default, so deep recursion may need an iterative version.
- `a[::-1]` reverses a copy; `a[:]` copies a list.
- `float("inf")` for "infinity" in min/max problems.

## Related
[[python-core]], [[DSA/00-index]]
