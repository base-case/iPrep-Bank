# 10 — Graphs ⭐

> Graphs model **relationships**. The moment a problem talks about "networks", "connections",
> "dependencies", "shortest path", a "grid/maze", or "groups/clusters" — think graph.
> This is one of the highest-yield interview topics. Master the templates below and you can
> adapt them to ~80% of graph questions.

---

## 1. Terminology (know the vocabulary)

```
        A───B          A ──► B          A ──5── B
        │   │          │     ▲          │       │
        C───D          ▼     │          3       2
                       C ──► D          │       │
                                        C ──4── D
     undirected      directed          weighted
```

| Term | Meaning |
|------|---------|
| **Vertex / Node** | A point in the graph (A, B, C...). |
| **Edge** | A connection between two vertices. |
| **Directed** | Edges have direction (A→B ≠ B→A). Think: Twitter "follows". |
| **Undirected** | Edges go both ways (A—B). Think: Facebook "friends". |
| **Weighted** | Edges carry a cost/distance (road length, latency). |
| **Degree** | Number of edges touching a node. (in-degree / out-degree for directed.) |
| **Path** | Sequence of nodes connected by edges. |
| **Cycle** | A path that starts and ends at the same node. |
| **Acyclic** | No cycles. |
| **DAG** | **D**irected **A**cyclic **G**raph — directed + no cycles. Basis of topo-sort, scheduling. |
| **Connected** | Every node reachable from every other (undirected). |
| **Connected component** | A maximal group of mutually reachable nodes. |
| **Tree** | A connected, acyclic graph with N nodes and N-1 edges. |

🎤 **"Is a tree a graph?"** → Yes. A tree is a special graph: connected, undirected, acyclic, N-1 edges.

🎤 **"What's a DAG and why does it matter?"** → Directed Acyclic Graph. It guarantees a valid
ordering exists (topological sort), so it models dependencies: build systems, course
prerequisites, task scheduling.

---

## 2. Representations ⭐

The two everyday choices. Pick based on **density** and what operations you need.

### Adjacency Matrix
`matrix[i][j] = 1` (or weight) if edge i→j exists.

```
     A  B  C  D
  A [ 0  1  1  0 ]
  B [ 0  0  0  1 ]
  C [ 0  0  0  1 ]
  D [ 0  0  0  0 ]   (directed: A→B, A→C, B→D, C→D)
```

### Adjacency List
Each node stores a list of its neighbors. **This is the default for most interviews.**

```
  A -> [B, C]
  B -> [D]
  C -> [D]
  D -> []
```

### Comparison ⭐

| | Adjacency Matrix | Adjacency List |
|---|---|---|
| **Space** | O(V²) | O(V + E) |
| **Add edge** | O(1) | O(1) |
| **Check edge (u,v)?** | O(1) | O(degree) |
| **Iterate neighbors of u** | O(V) | O(degree) |
| **Best for** | Dense graphs, fast edge lookup | Sparse graphs (most real graphs) |

> **Rule of thumb:** Use the **adjacency list** unless the graph is dense (E ≈ V²) or you
> constantly ask "is there an edge between u and v?".

### Java — both representations

```java
// Adjacency matrix
int V = 4;
int[][] adjMatrix = new int[V][V];
adjMatrix[0][1] = 1;          // edge 0 -> 1
adjMatrix[0][2] = 1;          // edge 0 -> 2

// Adjacency list (unweighted)
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < V; i++) adj.add(new ArrayList<>());
adj.get(0).add(1);            // edge 0 -> 1
adj.get(0).add(2);
// For undirected, also add the reverse:
//   adj.get(1).add(0);

// Adjacency list (weighted) — store {neighbor, weight}
List<int[]>[] wadj = new List[V];
for (int i = 0; i < V; i++) wadj[i] = new ArrayList<>();
wadj[0].add(new int[]{1, 5});  // edge 0 -> 1 with weight 5
```

🎤 **"Why O(V+E) for an adjacency list?"** → V for the array of lists, plus one entry per edge
(E for directed, 2E for undirected) across all lists.

---

## 3. BFS — Breadth-First Search ⭐

Explore **level by level** using a **queue**. Visits all neighbors before going deeper.
**Use BFS when you need the shortest path in an UNWEIGHTED graph** (fewest edges).

```
   Start at A. Frontier expands outward in rings:

   Level 0:        A
                  / \
   Level 1:      B   C
                /     \
   Level 2:    D       E

   Visit order: A, B, C, D, E
   Queue evolution: [A] -> [B,C] -> [C,D] -> [D,E] -> [E] -> []
```

### Java template (BFS + shortest distance)

```java
int[] bfs(List<List<Integer>> adj, int start, int V) {
    int[] dist = new int[V];
    Arrays.fill(dist, -1);           // -1 = unvisited
    Queue<Integer> q = new ArrayDeque<>();
    q.offer(start);
    dist[start] = 0;
    while (!q.isEmpty()) {
        int node = q.poll();
        for (int next : adj.get(node)) {
            if (dist[next] == -1) {   // not visited
                dist[next] = dist[node] + 1;
                q.offer(next);
            }
        }
    }
    return dist;                       // dist[x] = fewest edges from start to x
}
```

> **Key:** mark a node visited **when you enqueue it**, not when you dequeue — otherwise the
> same node gets added multiple times.

**Complexity:** Time O(V + E), Space O(V).

🎤 **"Why does BFS give the shortest path in an unweighted graph?"** → Because it explores nodes
in increasing distance order. The first time you reach a node, it's via the fewest edges.

---

## 4. DFS — Depth-First Search ⭐

Go **as deep as possible** down one path, then backtrack. Uses **recursion** (implicit stack)
or an explicit **stack**.

```
   A
   ├── B
   │   └── D       DFS dives deep: A -> B -> D (backtrack) -> ...
   └── C
       └── E       Visit order (one valid): A, B, D, C, E
```

### Java — recursive

```java
void dfs(List<List<Integer>> adj, int node, boolean[] visited) {
    visited[node] = true;
    // process(node);
    for (int next : adj.get(node)) {
        if (!visited[next]) dfs(adj, next, visited);
    }
}
```

### Java — iterative (explicit stack)

```java
void dfsIterative(List<List<Integer>> adj, int start, int V) {
    boolean[] visited = new boolean[V];
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int node = stack.pop();
        if (visited[node]) continue;
        visited[node] = true;
        // process(node);
        for (int next : adj.get(node)) {
            if (!visited[next]) stack.push(next);
        }
    }
}
```

**Complexity:** Time O(V + E), Space O(V) (recursion stack / explicit stack).

### When BFS vs DFS?

| Use **BFS** when... | Use **DFS** when... |
|---|---|
| Shortest path / fewest steps (unweighted) | Just need to visit everything / detect cycles |
| Level-order, "nearest" something | Topological sort, path existence |
| Spreading/flood that grows in rings | Backtracking, connected components |
| Graph is wide and shallow | Graph is deep; recursion is natural |

⚠️ DFS recursion can **stack-overflow** on very deep graphs — use the iterative version when
depth could be huge.

---

## 5. Cycle Detection

### Undirected graph — track parent (DFS)
A back-edge to a visited node that **isn't your parent** means a cycle.

```java
boolean hasCycleUndirected(List<List<Integer>> adj, int node, int parent, boolean[] visited) {
    visited[node] = true;
    for (int next : adj.get(node)) {
        if (!visited[next]) {
            if (hasCycleUndirected(adj, next, node, visited)) return true;
        } else if (next != parent) {
            return true;               // visited & not parent => cycle
        }
    }
    return false;
}
```
*(Union-Find, section 8, is the other clean way for undirected cycle detection.)*

### Directed graph — 3-color / recursion stack
A node revisited **while still on the current DFS path** = cycle.

```
   WHITE = unvisited, GRAY = in current path, BLACK = fully done
   Hitting a GRAY node => back-edge => cycle!
```

```java
// 0 = white, 1 = gray (on stack), 2 = black (done)
boolean hasCycleDirected(List<List<Integer>> adj, int node, int[] color) {
    color[node] = 1;                    // gray
    for (int next : adj.get(node)) {
        if (color[next] == 1) return true;          // back-edge to GRAY => cycle
        if (color[next] == 0 && hasCycleDirected(adj, next, color)) return true;
    }
    color[node] = 2;                    // black
    return false;
}
```

🎤 **"How is directed cycle detection different from undirected?"** → Undirected only needs a
parent check; directed needs to know if a node is on the *current recursion path* (GRAY),
because reaching an already-finished (BLACK) node is fine.

---

## 6. Topological Sort ⭐

A linear ordering of a **DAG** where every edge u→v puts u **before** v.
Models **dependencies**: "do A before B". Course schedule, build order, task pipelines.

```
   Prereqs:  C++ needs C,    Web needs HTML & JS
   C ──► C++          HTML ──► Web
                       JS  ──►

   Valid topo order: C, HTML, JS, C++, Web
```

### Kahn's algorithm (BFS, using in-degrees) — also detects cycles

```java
List<Integer> topoSortKahn(List<List<Integer>> adj, int V) {
    int[] indegree = new int[V];
    for (int u = 0; u < V; u++)
        for (int v : adj.get(u)) indegree[v]++;

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < V; i++) if (indegree[i] == 0) q.offer(i);

    List<Integer> order = new ArrayList<>();
    while (!q.isEmpty()) {
        int node = q.poll();
        order.add(node);
        for (int next : adj.get(node)) {
            if (--indegree[next] == 0) q.offer(next);
        }
    }
    // If order.size() < V, a cycle exists (can't fully order).
    return order.size() == V ? order : new ArrayList<>();
}
```

### DFS approach
DFS each node; **push to a stack after** exploring all its descendants. The reversed stack is
the topo order.

```java
void topoDFS(List<List<Integer>> adj, int node, boolean[] visited, Deque<Integer> stack) {
    visited[node] = true;
    for (int next : adj.get(node))
        if (!visited[next]) topoDFS(adj, next, visited, stack);
    stack.push(node);                    // post-order
}
// After visiting all nodes, pop the stack for the ordering.
```

🎤 **"How do you detect a cycle with topological sort?"** → With Kahn's: if the produced order
has fewer than V nodes, there's a cycle (some nodes never reached in-degree 0).

---

## 7. Shortest Path in Weighted Graphs

### Dijkstra ⭐ (non-negative weights)
Greedy + **min-heap (PriorityQueue)**. Always expand the closest unfinished node.

```
        (A)
       2/  \5
      (B)   (C)
       1\   /2
        (D)
   Shortest A->D = A->B->D = 2+1 = 3 (not A->C->D = 7)
```

```java
int[] dijkstra(List<int[]>[] adj, int start, int V) {   // adj[u] = list of {v, weight}
    int[] dist = new int[V];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;
    // PQ ordered by distance: {node, dist}
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    pq.offer(new int[]{start, 0});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int u = cur[0], d = cur[1];
        if (d > dist[u]) continue;        // stale entry, skip
        for (int[] e : adj[u]) {
            int v = e[0], w = e[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.offer(new int[]{v, dist[v]});
            }
        }
    }
    return dist;
}
```
**Complexity:** O((V + E) log V) with a binary heap.

⚠️ **Dijkstra fails with negative edges** — once a node is finalized, a later negative edge could
have made it cheaper, but Dijkstra never revisits it.

### Bellman-Ford (brief)
Handles **negative weights**; **detects negative cycles**. Relax all E edges V-1 times.
**O(V·E)** — slower than Dijkstra. Use when negative edges are possible.

### Floyd-Warshall (brief)
**All-pairs** shortest paths via DP. **O(V³)**, O(V²) space. Use for small dense graphs when you
need distances between *every* pair.

| Algorithm | Handles negative? | Scope | Time |
|-----------|-------------------|-------|------|
| BFS | n/a (unweighted) | single source | O(V+E) |
| Dijkstra | ❌ | single source | O((V+E) log V) |
| Bellman-Ford | ✅ (+ detect neg cycle) | single source | O(V·E) |
| Floyd-Warshall | ✅ | all pairs | O(V³) |

---

## 8. Union-Find / DSU ⭐

**Disjoint Set Union.** Tracks which group each element belongs to. Near-O(1) per operation with
**path compression + union by rank**. The go-to for **connected components**, **undirected cycle
detection**, and **Kruskal's MST**.

```
   find(x):  which group is x in? (returns the group's root)
   union(a,b): merge a's group and b's group

   Before union(C,D):    {A,B,C}   {D,E}
   After:                {A,B,C,D,E}
```

```java
class DSU {
    int[] parent, rank;
    DSU(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;   // each its own root
    }
    int find(int x) {                                 // path compression
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    boolean union(int a, int b) {                     // union by rank
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;                   // already same set (=> cycle!)
        if (rank[ra] < rank[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        if (rank[ra] == rank[rb]) rank[ra]++;
        return true;
    }
}
```

**Uses:**
- **Connected components:** after all unions, count distinct roots.
- **Cycle detection (undirected):** if `union(u,v)` returns false, u and v were already
  connected → adding this edge makes a cycle.
- **Kruskal's MST:** sort edges, union them in order, skip any that would form a cycle.

🎤 **"What's the time complexity of Union-Find?"** → Effectively O(α(n)) per op (inverse
Ackermann — practically constant) with both path compression and union by rank.

---

## 9. Minimum Spanning Tree (brief)

A subset of edges connecting all nodes with **minimum total weight** and no cycles (N-1 edges).

- **Kruskal:** sort all edges by weight; add the cheapest edge that doesn't form a cycle
  (uses Union-Find). Great for sparse graphs. O(E log E).
- **Prim:** grow the tree from one node, repeatedly adding the cheapest edge leaving the tree
  (uses a min-heap). Great for dense graphs. O(E log V).

```
   Edges sorted: (A-B,1)(B-D,1)(C-D,2)(A-C,5)
   Kruskal picks A-B, B-D, C-D  (skips A-C: would cycle) => total 4
```

---

## 10. Grid Problems as Graphs ⭐

A 2D grid IS a graph: each cell is a node, edges connect to its 4 (or 8) neighbors. Very common
interview framing. **The 4-direction trick:**

```java
int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};   // down, up, right, left
```

### Number of Islands (DFS flood)
Count connected groups of `'1'` (land) in a grid.

```java
int numIslands(char[][] grid) {
    int count = 0, rows = grid.length, cols = grid[0].length;
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            if (grid[r][c] == '1') { count++; sink(grid, r, c); }
    return count;
}
void sink(char[][] grid, int r, int c) {
    if (r < 0 || c < 0 || r >= grid.length || c >= grid[0].length || grid[r][c] != '1')
        return;
    grid[r][c] = '0';                          // mark visited
    for (int[] d : new int[][]{{1,0},{-1,0},{0,1},{0,-1}})
        sink(grid, r + d[0], c + d[1]);
}
```

### Flood Fill
Same idea — replace a region of one color with another, spreading to same-colored neighbors.

```java
void floodFill(int[][] image, int r, int c, int oldColor, int newColor) {
    if (r < 0 || c < 0 || r >= image.length || c >= image[0].length
        || image[r][c] != oldColor || oldColor == newColor) return;
    image[r][c] = newColor;
    for (int[] d : new int[][]{{1,0},{-1,0},{0,1},{0,-1}})
        floodFill(image, r + d[0], c + d[1], oldColor, newColor);
}
```

> **Multi-source BFS** on grids: push *all* starting cells into the queue at once (e.g. "rotting
> oranges", "walls and gates"). Distances expand in rings from every source simultaneously.

---

## 11. Recognition Clues — what graph technique?

| Problem says... | Reach for... |
|-----------------|--------------|
| "network", "connections", "friends/followers" | Build a graph; BFS/DFS |
| "shortest path", "fewest steps", **unweighted** | **BFS** |
| "shortest path" with **weights/costs** | **Dijkstra** (Bellman-Ford if negatives) |
| "dependencies", "order to do tasks", "prerequisites" | **Topological sort** (DAG) |
| "grid", "matrix", "maze", "islands", "regions" | **Grid DFS/BFS** |
| "groups", "clusters", "components", "are X and Y connected?" | **Union-Find** / DFS |
| "is there a cycle?", "can this schedule complete?" | **Cycle detection** / Kahn's |
| "minimum cost to connect everything" | **MST** (Kruskal/Prim) |
| "spread", "infect", "rot", "nearest from many sources" | **Multi-source BFS** |

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Adjacency list space? **A:** O(V + E).
2. **Q:** Adjacency matrix space? **A:** O(V²).
3. **Q:** When prefer matrix over list? **A:** Dense graph or frequent O(1) edge lookups.
4. **Q:** BFS data structure? **A:** Queue.
5. **Q:** DFS data structure? **A:** Stack (or recursion).
6. **Q:** BFS/DFS time complexity? **A:** O(V + E).
7. **Q:** Shortest path in unweighted graph? **A:** BFS.
8. **Q:** When mark a node visited in BFS? **A:** When enqueuing, not dequeuing.
9. **Q:** DFS risk on deep graphs? **A:** Stack overflow — use iterative.
10. **Q:** What is a DAG? **A:** Directed Acyclic Graph.
11. **Q:** Algorithm for dependency ordering? **A:** Topological sort.
12. **Q:** Two ways to topo-sort? **A:** Kahn's (BFS/in-degree) and DFS post-order.
13. **Q:** How does Kahn detect a cycle? **A:** Output size < V means a cycle.
14. **Q:** Directed cycle detection method? **A:** 3-color / recursion stack (GRAY = on path).
15. **Q:** Undirected cycle detection? **A:** DFS with parent check, or Union-Find.
16. **Q:** Dijkstra data structure? **A:** Min-heap (PriorityQueue).
17. **Q:** Dijkstra complexity? **A:** O((V+E) log V).
18. **Q:** Why can't Dijkstra handle negative edges? **A:** It finalizes nodes and never revisits.
19. **Q:** Which handles negative weights? **A:** Bellman-Ford.
20. **Q:** All-pairs shortest path? **A:** Floyd-Warshall, O(V³).
21. **Q:** Union-Find optimizations? **A:** Path compression + union by rank.
22. **Q:** Union-Find amortized complexity? **A:** ~O(α(n)), near constant.
23. **Q:** MST algorithm using Union-Find? **A:** Kruskal's.
24. **Q:** Number of islands — technique? **A:** DFS/BFS flood fill on a grid.
25. **Q:** Edges in a tree with N nodes? **A:** N − 1.
26. **Q:** Multi-source BFS use case? **A:** Rotting oranges / nearest-from-many-sources.
