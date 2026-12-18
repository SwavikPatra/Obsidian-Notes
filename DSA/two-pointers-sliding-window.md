---
tags: [dsa, two-pointers, sliding-window, python]
status: learning
last-reviewed: 2026-11-05
---
# Two Pointers & Sliding Window

## Idea
Use two indexes that move in a controlled way so one pass replaces a nested loop (O(n^2) becomes O(n)).

## Template: two pointers on sorted input
```python
l, r = 0, len(a) - 1
while l < r:
    s = a[l] + a[r]
    if s == target:
        return [l, r]
    if s < target:
        l += 1                  # need a bigger sum: move the left pointer up
    else:
        r -= 1                  # need a smaller sum: move the right pointer down
```

## Template: sliding window (longest substring without repeats)
```python
seen = {}                       # char -> last index
l = best = 0
for r, ch in enumerate(s):      # r expands the window
    if ch in seen and seen[ch] >= l:
        l = seen[ch] + 1        # shrink: jump past the earlier duplicate
    seen[ch] = r
    best = max(best, r - l + 1) # window is s[l..r]
```

## Key points
- **Two pointers** needs sorted input (or a structure like a palindrome check from both ends).
- **Sliding window:** expand `r` every step; shrink `l` while the window is invalid. Each index moves at most once, so it is O(n).
- **Fixed-size window:** add the new element, remove the one leaving, keep a running value.

## Gotchas
- Moving the wrong pointer; reason about which move can only help.
- Off-by-one in window length: it is `r - l + 1`.
- For "longest" keep the best seen; for "shortest" update when the window is valid.

## Problems
- [ ] Two Sum II (sorted array)
- [ ] Container With Most Water
- [ ] Longest Substring Without Repeating Characters

## Related
[[arrays-hashing-prefix-sum]], [[binary-search]], [[how-to-approach]]
