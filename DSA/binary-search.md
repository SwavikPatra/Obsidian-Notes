---
tags: [dsa, binary-search, python]
status: learning
last-reviewed: 2026-11-05
---
# Binary Search

## Idea
Halve the search space each step: O(log n). Works on sorted data, or on any yes/no question that flips from "no" to "yes" once.

## Template: find a value
```python
lo, hi = 0, len(a) - 1
while lo <= hi:
    mid = (lo + hi) // 2
    if a[mid] == target:
        return mid
    if a[mid] < target:
        lo = mid + 1            # target is in the right half
    else:
        hi = mid - 1            # target is in the left half
return -1
```

## Template: search on the answer (smallest value that works)
```python
lo, hi = 1, max(piles)          # range of possible answers
while lo < hi:
    mid = (lo + hi) // 2
    if feasible(mid):           # can we do it with this value?
        hi = mid                # yes: try smaller (mid might be the answer)
    else:
        lo = mid + 1            # no: need larger
return lo
```

## Key points
- "Search on the answer" is the big trick: if `feasible(x)` is monotonic (false...false, true...true), binary search the answer. Example: Koko eating bananas, capacity to ship packages.
- Python already has it: `bisect.bisect_left(a, x)` gives the insertion point.

## Gotchas
- Loop condition: `lo <= hi` when you return inside; `lo < hi` when you converge on an answer.
- Always move past `mid` (`mid + 1` / `mid - 1`) or you can loop forever.
- Rotated sorted array: one half is always sorted, so decide which half to keep.

## Problems
- [ ] Binary Search
- [ ] Search in Rotated Sorted Array
- [ ] Koko Eating Bananas

## Related
[[two-pointers-sliding-window]], [[how-to-approach]]
