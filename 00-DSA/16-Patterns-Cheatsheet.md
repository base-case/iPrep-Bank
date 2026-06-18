# 16 — Patterns Cheatsheet ⭐⭐ (The Decoder Ring)

> The ONE page to revise right before an interview. See a clue → know the
> pattern. Don't read prose — scan the tables.

---

## 1. Clue → Pattern Master Table

| Clue / Keyword in the problem | Pattern / Technique | Typical Complexity | Example Problem |
|---|---|---|---|
| Sorted array, find pair/triple summing to X | **Two Pointers** | O(n) / O(n²) | 2Sum (sorted), 3Sum, container with most water |
| Contiguous subarray/substring "longest/shortest/max sum of size k" | **Sliding Window** | O(n) | Longest substring no repeat, max sum subarray size k |
| Cycle in linked list / find middle / happy number | **Fast & Slow Pointers** | O(n) | Linked list cycle, find middle node |
| Sorted array, "find target / position" | **Binary Search** | O(log n) | Search in rotated sorted array |
| "Minimize the max" / "max the min" / smallest feasible value | **Binary Search on Answer** | O(n log range) | Koko eating bananas, split array largest sum, ship packages |
| "Have I seen this?" / count occurrences / dedupe | **Hashing / Frequency Map** | O(n) | Two sum, group anagrams, top-k by count |
| Range sum / subarray sum = k / equal 0s-1s | **Prefix Sum (+ hashmap)** | O(n) | Subarray sum equals k, range sum query |
| "Next greater/smaller element", spans, histogram | **Monotonic Stack** | O(n) | Daily temperatures, largest rectangle in histogram |
| "Top K / K largest / K closest / median of stream" | **Heap (PriorityQueue)** | O(n log k) | Kth largest, merge k sorted lists |
| Shortest path in **unweighted** graph / level order | **BFS (queue)** | O(V+E) | Word ladder, rotten oranges, level-order traversal |
| Connectivity / all reachable / path exists / flood fill | **DFS (recursion/stack)** | O(V+E) | Number of islands, clone graph |
| "All combinations / permutations / subsets / valid arrangements" | **Backtracking** | O(branch^depth) | Subsets, permutations, N-Queens, combination sum |
| Ordering with dependencies / "course schedule" / build order | **Topological Sort** | O(V+E) | Course schedule, alien dictionary |
| "Are these connected?" / merge groups / count components dynamically | **Union-Find (DSU)** | ~O(α(n)) | Number of connected components, redundant connection |
| "Count ways / min-max cost / longest-shortest / reach" + overlapping | **Dynamic Programming** | O(states·transition) | Knapsack, LCS, edit distance, coin change |
| Locally-best choice provably global, intervals, scheduling | **Greedy / Intervals** | O(n log n) | Activity selection, merge intervals, jump game |
| Prefix queries / autocomplete / many-pattern search | **Trie** | O(L) per op | Word search II, autocomplete |
| Pairs/sets via XOR, "single number", bit counting, subsets via mask | **Bit Manipulation** | O(n) / O(2^n) | Single number, subsets, counting bits |
| kth element without full sort | **Quickselect** | O(n) avg | Kth largest element |
| Range query + update | **Segment Tree / BIT** | O(log n) | Range sum query mutable |

---

## 2. "What Pattern Should I Use?" Decision Flowchart

```
 START: read input type + question type
   │
   ├─ Input is a SORTED array/string?
   │     ├─ find pair/triplet/condition ........... TWO POINTERS
   │     ├─ search for a value/boundary ........... BINARY SEARCH
   │     └─ "minimize max / maximize min" ......... BINARY SEARCH ON ANSWER
   │
   ├─ Contiguous subarray / substring window?
   │     ├─ fixed/variable window size ............ SLIDING WINDOW
   │     └─ subarray SUM = k / count .............. PREFIX SUM + HASHMAP
   │
   ├─ Linked list (cycle / middle / nth)? ......... FAST & SLOW POINTERS
   │
   ├─ "next greater/smaller", histogram, spans? ... MONOTONIC STACK
   │
   ├─ Need top-K / k-th / streaming median? ....... HEAP  (or QUICKSELECT one-shot)
   │
   ├─ Input is a TREE?
   │     ├─ level by level ........................ BFS
   │     └─ path / depth / recursion .............. DFS
   │
   ├─ Input is a GRAPH / grid?
   │     ├─ shortest steps, unweighted ........... BFS
   │     ├─ explore / components / flood fill .... DFS
   │     ├─ weighted shortest path ............... DIJKSTRA (heap)
   │     ├─ dependencies / ordering ............. TOPOLOGICAL SORT
   │     └─ "are X and Y connected" dynamic ..... UNION-FIND
   │
   ├─ "ALL combinations / permutations / subsets"? . BACKTRACKING
   │
   ├─ "COUNT ways" / "MIN-MAX cost" / "longest" with overlapping subproblems?
   │     ├─ one local choice provably optimal .... GREEDY
   │     └─ else (choices conflict) .............. DYNAMIC PROGRAMMING
   │
   ├─ Prefix / autocomplete / dictionary? ......... TRIE
   │
   └─ XOR / bit tricks / pairs cancel? ............ BIT MANIPULATION
```

---

## 3. Constraint → Complexity → Likely Technique

> The input size `n` in the constraints LEAKS the intended complexity.

| n (constraint) | Allowed complexity | Likely technique |
|---|---|---|
| n ≤ 10–12 | O(n!) / O(2^n · n) | Backtracking, permutations, bitmask DP |
| n ≤ 20 | O(2^n) | Subset enumeration, bitmask DP (TSP) |
| n ≤ 100 | O(n³) | Interval DP, Floyd–Warshall, 3 nested loops |
| n ≤ 1,000–2,000 | O(n²) | 2D DP, LIS O(n²), pairwise checks |
| n ≤ 10^5 | O(n log n) | Sort, heap, binary search, segment tree |
| n ≤ 10^6 | O(n) or O(n log n) | Two pointers, sliding window, hashing, prefix sum |
| n ≥ 10^8 / huge / "very large k" | O(log n) / O(1) | Binary search, math/formula, fast exponentiation |

> Rule: if `n = 10^5` and your idea is O(n²) = 10^10 ops → too slow, find the
> O(n log n). If `n ≤ 20`, exponential is EXPECTED — think subsets/bitmask.

---

## 4. One-Line Java Idiom per Pattern (template starter)

```java
// Two Pointers
int l = 0, r = a.length - 1; while (l < r) { /* move l++ or r-- */ }

// Sliding Window (variable)
int l = 0; for (int r = 0; r < n; r++) { /* add a[r]; while(bad) l++; */ }

// Fast & Slow
ListNode slow = head, fast = head; while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }

// Binary Search
int lo = 0, hi = n - 1; while (lo <= hi) { int mid = lo + (hi - lo) / 2; /* ... */ }

// Binary Search on Answer
int lo = minAns, hi = maxAns; while (lo < hi) { int mid = lo + (hi - lo) / 2; if (feasible(mid)) hi = mid; else lo = mid + 1; }

// Hashing / Frequency
Map<Integer,Integer> freq = new HashMap<>(); freq.merge(x, 1, Integer::sum);

// Prefix Sum + HashMap (subarray sum = k)
Map<Integer,Integer> seen = new HashMap<>(); seen.put(0, 1); /* sum += x; cnt += seen.getOrDefault(sum-k,0); */

// Monotonic Stack
Deque<Integer> st = new ArrayDeque<>(); for (int i=0;i<n;i++){ while(!st.isEmpty() && a[st.peek()] < a[i]) st.pop(); st.push(i);}

// Heap / Top-K (min-heap of size k)
PriorityQueue<Integer> pq = new PriorityQueue<>(); pq.add(x); if (pq.size() > k) pq.poll();

// BFS
Queue<Integer> q = new ArrayDeque<>(); q.add(start); boolean[] vis = new boolean[n]; while(!q.isEmpty()){ int u=q.poll(); /* for nb: if(!vis) q.add */ }

// DFS (recursive)
void dfs(int u, boolean[] vis){ vis[u]=true; for(int v: adj[u]) if(!vis[v]) dfs(v, vis); }

// Backtracking
void bt(int start, List<Integer> path){ res.add(new ArrayList<>(path)); for(int i=start;i<n;i++){ path.add(a[i]); bt(i+1, path); path.remove(path.size()-1);} }

// Topological Sort (Kahn)
Queue<Integer> q = new ArrayDeque<>(); for(int i=0;i<n;i++) if(indeg[i]==0) q.add(i); /* pop, decrement neighbors */

// Union-Find
int find(int x){ return parent[x]==x ? x : (parent[x]=find(parent[x])); } // path compression

// DP (bottom-up)
int[] dp = new int[n + 1]; dp[0] = base; for (int i = 1; i <= n; i++) dp[i] = /* recurrence */;

// Greedy intervals
Arrays.sort(intervals, (a,b) -> a[1] - b[1]); int end = MIN; for (int[] iv: intervals) if (iv[0] >= end) { /* take */ end = iv[1]; }

// Trie
TrieNode node = root; for (char c : word.toCharArray()) { int i=c-'a'; if(node.children[i]==null) node.children[i]=new TrieNode(); node=node.children[i]; }

// Bit Manipulation
int x = 0; for (int v : a) x ^= v;            // XOR cancels pairs -> the single one
int lowbit = i & -i;                          // lowest set bit
boolean isSet = (mask & (1 << k)) != 0;       // test bit k
```

---

## 5. Java Collections per Pattern

| Pattern | Use this Java structure |
|---|---|
| Two pointers / sliding window | plain array + int indices |
| Hashing / frequency | `HashMap` / `HashSet`, `map.merge(k,1,Integer::sum)` |
| Ordered keys / floor-ceil / range | `TreeMap` / `TreeSet` (red-black tree, O(log n)) |
| Stack / monotonic stack | `ArrayDeque` (as stack — faster than `Stack`) |
| Queue / BFS | `ArrayDeque` (as queue) or `LinkedList` |
| Deque (sliding window max) | `ArrayDeque<Integer>` of indices |
| Heap / top-K / Dijkstra | `PriorityQueue` (min-heap default; reverse comparator for max) |
| Adjacency list (graph) | `List<List<Integer>>` or `Map<Integer,List<Integer>>` |
| Union-Find | `int[] parent`, `int[] rank` |
| Trie | custom `TrieNode[]`/`Map<Character,TrieNode>` |
| LRU cache | `LinkedHashMap(accessOrder=true)` or `HashMap` + DLL |
| DP table | `int[]`, `int[][]`, `boolean[][]`, `long[]` for counts |

> Reminders:
> - Use `ArrayDeque`, **not** `Stack` or `LinkedList`, for stacks/queues (faster, no sync).
> - Max-heap: `new PriorityQueue<>(Collections.reverseOrder())` or `(a,b)->b-a`.
> - Avoid `a - b` comparators on values that can overflow → use `Integer.compare`.
> - `TreeMap.floorKey / ceilingKey` for "closest below/above".
> - `map.getOrDefault(k, 0)` and `map.merge(k, 1, Integer::sum)` for counting.

---

## 6. 60-Second Pre-Interview Reminders

- **State the brute force first**, then optimize — interviewers want your thought process.
- **Sorted input?** → two pointers or binary search almost always.
- **"Subarray/substring contiguous"?** → sliding window or prefix sum.
- **"Top/kth"?** → heap (or quickselect for one-shot).
- **"All / every combination"?** → backtracking, and check `n` is small.
- **"Count ways / min-max / longest"?** → DP; define the **state in English first**.
- **Intervals?** → sort (by end for scheduling, by start for merging), then sweep.
- **Graph + shortest unweighted?** → BFS. **Weighted?** → Dijkstra. **Dependencies?** → topo sort.
- **Check the constraints** — `n` tells you the target complexity before you code.
- **Always**: handle empty input, single element, and overflow (`long`).
