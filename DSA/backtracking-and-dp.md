---
tags: [dsa, backtracking, dynamic-programming, python]
status: learning
last-reviewed: 2026-11-05
---
# Backtracking & Dynamic Programming

## Backtracking
Build a solution step by step; if a choice leads nowhere, undo it and try the next. Use it for "all subsets / permutations / combinations".

```python
def backtrack(path, start):
    res.append(path[:])                # record a COPY of the current path
    for i in range(start, len(nums)):
        path.append(nums[i])           # choose
        backtrack(path, i + 1)         # explore (i + 1 = don't reuse an element)
        path.pop()                     # un-choose, then try the next option
```

- Append `path[:]`, not `path`, or every result points to the same list.
- Prune early: stop a branch as soon as it can't work (e.g. sum already too big).
- Cost is exponential, so it only suits small inputs.

## Dynamic programming
Use it when the problem has **overlapping subproblems**: the same smaller question gets asked again and again. Store each answer once.

**Four questions to fill in:**
1. **State:** what does `dp[i]` mean?
2. **Transition:** how does `dp[i]` come from smaller states?
3. **Base case:** what is known directly?
4. **Order:** which direction to fill so dependencies are ready?

```python
# Climbing stairs: dp[i] = ways to reach step i
dp = [1, 1] + [0] * (n - 1)
for i in range(2, n + 1):
    dp[i] = dp[i - 1] + dp[i - 2]      # arrive from one step or two steps below

# Coin change: dp[a] = fewest coins to make amount a
dp = [0] + [float("inf")] * amount
for a in range(1, amount + 1):
    for c in coins:
        if c <= a:
            dp[a] = min(dp[a], dp[a - c] + 1)   # use coin c, plus best for the rest
# answer: dp[amount] if it is not inf, else -1
```

**Memoization (top-down)** is the same idea with recursion plus a cache:
```python
from functools import lru_cache
@lru_cache(maxsize=None)               # remembers results per argument
def f(i):
    if i <= 1: return 1
    return f(i - 1) + f(i - 2)
```

## How to recognize DP
"Minimum / maximum / number of ways / is it possible", where a choice now affects what is left. First write the brute-force recursion, then add a cache, then convert to a table if needed.

## Gotchas
- Wrong base case is the most common DP bug.
- If the state only needs the last one or two values, you can shrink the table to a few variables.
- Don't reach for DP when a greedy or a hash map works.

## Problems
- [ ] Subsets (backtracking)
- [ ] Permutations (backtracking)
- [ ] Climbing Stairs
- [ ] Coin Change
- [ ] Longest Increasing Subsequence (stretch)

## Related
[[trees-and-graphs]], [[python-core]] (`lru_cache`), [[how-to-approach]]
