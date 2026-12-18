---
tags: [dsa, arrays, hashing, python]
status: learning
last-reviewed: 2026-11-05
---
# Arrays, Hashing & Prefix Sum

## Idea
Trade memory for time: store what you have seen in a dict or set so each lookup is O(1) instead of scanning again.

## Template: "have I seen the complement?"
```python
seen = {}                              # value -> index
for i, x in enumerate(nums):
    if target - x in seen:             # complement appeared earlier
        return [seen[target - x], i]
    seen[x] = i                        # store after checking, so we don't reuse x
```

## Template: prefix sum (subarray sums)
```python
count = {0: 1}                         # prefix sum 0 seen once (empty prefix)
total = ans = 0
for x in nums:
    total += x                         # running sum up to here
    ans += count.get(total - k, 0)     # earlier prefix with sum total-k => subarray sums to k
    count[total] = count.get(total, 0) + 1
```

## Key points
- Group by a signature: `defaultdict(list)` keyed by `tuple(sorted(word))` groups anagrams.
- A `set` answers "any duplicate?" in O(n).
- Prefix sum turns "sum of a range" into subtraction: `sum(i..j) = prefix[j+1] - prefix[i]`.

## Gotchas
- Dict keys must be hashable: use tuples, not lists.
- Check the complement **before** inserting the current value.
- Initialize the prefix map with `{0: 1}`, or you miss subarrays starting at index 0.

## Problems
- [ ] Two Sum
- [ ] Group Anagrams
- [ ] Subarray Sum Equals K

## Related
[[how-to-approach]], [[two-pointers-sliding-window]], [[python-core]]
