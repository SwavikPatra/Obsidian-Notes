---
tags: [dsa, linked-list, python]
status: learning
last-reviewed: 2026-11-05
---
# Linked List

## Idea
Nodes point to the next node; you only move forward. Most problems use pointer tricks, not extra memory.

## Template: reverse a list
```python
prev = None
while head:
    nxt = head.next            # save the rest before breaking the link
    head.next = prev           # flip the pointer
    prev = head                # advance prev
    head = nxt                 # advance head
return prev                    # new head
```

## Template: fast and slow pointers (middle / cycle)
```python
slow = fast = head
while fast and fast.next:
    slow = slow.next           # 1 step
    fast = fast.next.next      # 2 steps
    if slow is fast:           # they meet only if there is a cycle
        return True
# without a cycle, slow ends at the middle when fast reaches the end
```

## Key points
- **Dummy head node** (`dummy = ListNode(0, head)`) removes special cases when the head may change (merge lists, remove a node).
- Fast/slow finds the middle, detects cycles, and finds the n-th node from the end (move fast n steps first).

## Gotchas
- Save `head.next` before overwriting it.
- Check `fast` and `fast.next` before using `fast.next.next`.
- Use `is` (identity) to compare nodes, not `==`.

## Problems
- [ ] Reverse Linked List
- [ ] Linked List Cycle
- [ ] Merge Two Sorted Lists

## Related
[[stack-and-queue]], [[two-pointers-sliding-window]]
