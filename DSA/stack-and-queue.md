---
tags: [dsa, stack, queue, python]
status: learning
last-reviewed: 2026-11-05
---
# Stack & Queue

## Idea
- **Stack (LIFO):** last in, first out. Use a Python `list` (`append` / `pop`).
- **Queue (FIFO):** first in, first out. Use `collections.deque` (`append` / `popleft`), never `list.pop(0)` (O(n)).

## Template: matching brackets
```python
pairs = {")": "(", "]": "[", "}": "{"}
st = []
for ch in s:
    if ch in pairs:
        if not st or st.pop() != pairs[ch]:   # closer must match the latest opener
            return False
    else:
        st.append(ch)
return not st                                 # nothing left open
```

## Template: monotonic stack (next greater element)
```python
res = [0] * len(t)
st = []                                       # indices whose answer is still unknown
for i, x in enumerate(t):
    while st and t[st[-1]] < x:               # x is warmer than the top: resolve it
        j = st.pop()
        res[j] = i - j                        # days waited
    st.append(i)
```

## Key points
- "Next greater / smaller element" almost always means a monotonic stack: O(n) because each index is pushed and popped once.
- A stack mimics recursion, so you can turn a recursive DFS into an iterative one.
- A queue is the backbone of BFS (see [[trees-and-graphs]]).

## Gotchas
- Check the stack is not empty before `st[-1]` or `pop()`.
- Store indexes, not values, when you need distances.

## Problems
- [ ] Valid Parentheses
- [ ] Daily Temperatures
- [ ] Min Stack

## Related
[[trees-and-graphs]], [[how-to-approach]]
