---
tags: [dsa, trees, graphs, bfs, dfs, python]
status: learning
last-reviewed: 2026-11-05
---
# Trees & Graphs (DFS / BFS)

## Idea
- **DFS** (recursion or a stack): go deep first. Good for "explore everything", paths, depth.
- **BFS** (queue): go level by level. Good for **shortest path with equal edge costs** and level-order output.
- A tree is a graph with no cycles, so a tree needs no `visited` set; a general graph does.

## Template: tree DFS
```python
def depth(node):
    if not node:
        return 0                               # base case
    return 1 + max(depth(node.left), depth(node.right))   # combine child answers
```

## Template: BFS level by level
```python
from collections import deque
q = deque([root])
while q:
    for _ in range(len(q)):                    # exactly one level per outer loop
        node = q.popleft()
        # visit node; add children:
        if node.left:  q.append(node.left)
        if node.right: q.append(node.right)
```

## Template: graph / grid DFS with visited (number of islands)
```python
def dfs(r, c):
    if not (0 <= r < R and 0 <= c < C) or grid[r][c] != "1":
        return                                 # out of bounds or water
    grid[r][c] = "0"                           # mark visited by sinking the cell
    for dr, dc in ((1,0), (-1,0), (0,1), (0,-1)):
        dfs(r + dr, c + dc)
```

## Template: topological sort (Kahn's algorithm, e.g. course order)
```python
q = deque(n for n in range(N) if indeg[n] == 0)   # nodes with no prerequisites
order = []
while q:
    n = q.popleft()
    order.append(n)
    for m in adj[n]:
        indeg[m] -= 1                          # one prerequisite done
        if indeg[m] == 0:
            q.append(m)
# if len(order) < N, the graph has a cycle (no valid order)
```

## Key points
- Build the graph as an adjacency list: `defaultdict(list)`.
- Mark nodes visited when you **add** them to the queue (BFS), or you add duplicates.
- Binary search tree: in-order traversal gives sorted values.
- Complexity: O(V + E) for graphs; O(n) for trees.

## Gotchas
- Forgetting `visited` in a graph causes infinite loops.
- Deep recursion on a skewed tree can hit Python's recursion limit.
- Grid problems: check bounds before indexing.

## Problems
- [ ] Maximum Depth of Binary Tree
- [ ] Binary Tree Level Order Traversal
- [ ] Number of Islands
- [ ] Course Schedule (topological sort)

## Related
[[stack-and-queue]], [[backtracking-and-dp]], [[sharding-consistent-hashing]] (graph-like ring in System Design)
