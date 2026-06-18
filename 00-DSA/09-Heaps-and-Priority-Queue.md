# 09 — Heaps & Priority Queue

> **Goal:** Understand the heap structure and its array math, use Java's `PriorityQueue` fluently, and instantly recognize the **Top-K / kth-element / merge-k / running-median** family of problems that heaps were born to solve.

---

## 1. What Is a Heap?

A **heap** is a **complete binary tree** (all levels full except possibly the last, filled left→right) that satisfies the **heap property**:

- **Min-heap:** every parent ≤ its children → **smallest element at the root**.
- **Max-heap:** every parent ≥ its children → **largest element at the root**.

```
        MIN-HEAP                       MAX-HEAP
          (1)                            (9)
         /   \                          /   \
       (3)    (2)                     (7)    (8)
      /  \    /                      /  \    /
    (5)  (4)(6)                    (3) (5) (6)
  root = minimum                  root = maximum
```

A heap is **partially ordered** — only the parent-child relationship is guaranteed. Siblings have **no** order, so a heap is NOT sorted. That partial order is exactly enough to get the min/max in O(1) while keeping insert/remove cheap.

**Heap vs BST:** a BST is fully ordered (supports search/range), a heap only tracks the extreme (min or max) — cheaper to maintain, perfect when you only ever need the top element.

---

## 2. Array Representation ⭐

Because a heap is a *complete* tree, it packs perfectly into an array with **no gaps and no pointers**. Index math (0-based):

```
parent(i)     = (i - 1) / 2
leftChild(i)  = 2*i + 1
rightChild(i) = 2*i + 2
```

```
Tree:            (1)
                /   \
             (3)     (2)
            /  \     /
         (5)  (4)  (6)

Array:  index:  0   1   2   3   4   5
        value: [1] [3] [2] [5] [4] [6]

Check: node at index 1 (value 3)
   leftChild  = 2*1+1 = 3 -> value 5  ✓
   rightChild = 2*1+2 = 4 -> value 4  ✓
   parent     = (1-1)/2 = 0 -> value 1 ✓
```

This is why heaps are memory-efficient and cache-friendly — contiguous array, simple arithmetic, no node allocation.

---

## 3. Operations

### Peek — O(1)
Return `array[0]` (the min or max). No restructuring.

### Insert (sift-up / bubble-up) — O(log n)
Add at the **end** of the array (keeps it complete), then swap upward while it violates the heap property with its parent.

```
Insert 0 into min-heap [1,3,2,5,4,6]:
  append -> [1,3,2,5,4,6,0]
  0 < parent(2)=2 ? yes -> swap -> [1,3,0,5,4,6,2]
  0 < parent(1)=1 ? yes -> swap -> [0,3,1,5,4,6,2]
  0 at root -> done   (traveled up the height = O(log n))
```

### Extract-min/max (sift-down / bubble-down) — O(log n)
Save root, move the **last element** to root, shrink size, then swap downward with the *smaller* child (min-heap) until the property holds.

```
Extract from [0,3,1,5,4,6,2]:
  save 0; move last (2) to root -> [2,3,1,5,4,6]
  2 vs children {3,1}: swap with 1 -> [1,3,2,5,4,6]
  2 vs children {6}:   ok -> done   (O(log n))
```

| Operation | Complexity |
|-----------|-----------|
| peek (find min/max) | **O(1)** |
| insert (sift-up) | **O(log n)** |
| extract (sift-down) | **O(log n)** |
| search arbitrary element | O(n) (heaps don't index by value) |
| build-heap (heapify) | **O(n)** |

---

## 4. Heapify (Build-Heap) — O(n)

To turn an unordered array into a heap, **sift-down every non-leaf node**, starting from the last parent down to the root.

```java
void buildHeap(int[] a) {
    for (int i = a.length / 2 - 1; i >= 0; i--)  // last parent -> root
        siftDown(a, i, a.length);
}
```
Counterintuitive result: this is **O(n)**, not O(n log n). Most nodes are near the bottom and sift down only a little; the cost is dominated by the many cheap leaves, summing to O(n).

---

## 5. Java PriorityQueue ⭐

`java.util.PriorityQueue` is a binary heap. **Default = min-heap** (smallest polls first).

```java
// MIN-HEAP (default): smallest comes out first
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// MAX-HEAP: reverse comparator
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
// or: new PriorityQueue<>((a, b) -> b - a);  // beware int overflow

// Custom objects — order by a field
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]); // by 2nd element
```

| Method | Does | Cost |
|--------|------|------|
| `offer(x)` / `add(x)` | insert | O(log n) |
| `poll()` | remove & return head (min/max) | O(log n) |
| `peek()` | view head, don't remove | O(1) |
| `size()` | count | O(1) |

**Gotchas:**
- Iterating a `PriorityQueue` does **NOT** give sorted order — only `poll()` does.
- `remove(Object)` is O(n) (linear scan).
- Prefer `(a,b) -> Integer.compare(a,b)` over `a - b` to avoid integer overflow.

---

## 6. The Top-K Pattern ⭐⭐

**The single most important heap pattern.** "Find the k largest / k smallest / kth largest / k closest."

**Key trick — counterintuitive but essential:** to find the **k LARGEST**, use a **MIN-heap of size k**.

Keep the heap capped at k. The root is the *smallest of your current top-k*; if a new element beats it, evict the root. After processing everything, the heap holds the k largest, and its root is the **kth largest**.

```java
// kth LARGEST element  -> MIN-heap of size k
int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    for (int n : nums) {
        minHeap.offer(n);
        if (minHeap.size() > k) minHeap.poll();  // drop smallest, keep top-k
    }
    return minHeap.peek();  // root = kth largest
}
```

**Why min-heap for largest?** The heap holds candidates; the weakest candidate (smallest) sits at the root where it's cheapest to throw away. Symmetrically: **k smallest → MAX-heap of size k** (evict the largest).

### Complexity — and why O(n log k) beats sorting

| Approach | Time | When better |
|----------|------|-------------|
| Sort then take k | O(n log n) | small n, need full order |
| **Heap of size k** | **O(n log k)** | k ≪ n, or **streaming** data |
| Quickselect | O(n) average | one-shot kth, in-memory array |

Because the heap is capped at **k** (not n), each push/pop is O(log **k**). With k much smaller than n this is a big win — and it works on a **stream** where you can't sort because you never hold all data at once.

**Recognition:** "top k", "k largest/smallest", "kth largest", "k closest points/elements", "k most frequent" → heap of size k.

---

## 7. Merge K Sorted Lists/Arrays ⭐

Push the **head of each** list into a min-heap; repeatedly poll the smallest and push that node's next. The heap always holds at most k items (one per list).

```java
ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
    for (ListNode l : lists) if (l != null) pq.offer(l);
    ListNode dummy = new ListNode(0), tail = dummy;
    while (!pq.isEmpty()) {
        ListNode node = pq.poll();
        tail.next = node; tail = node;
        if (node.next != null) pq.offer(node.next); // pull next from that list
    }
    return dummy.next;
}
```
**Complexity:** O(N log k) for N total elements across k lists (heap size ≤ k). Far better than O(N·k) of repeated linear scans.

---

## 8. Median of a Data Stream (Two Heaps) ⭐

Maintain a **running median** as numbers arrive, using two heaps that split the data at the middle:

```
   MAX-HEAP (lower half)        MIN-HEAP (upper half)
   keeps the smaller values     keeps the larger values
        [.. 4]  <- top = 4      6 -> [6 ..]   top
                 \              /
                  median lives at the two tops
```

- **Max-heap `lo`** holds the smaller half (its top = largest of the small half).
- **Min-heap `hi`** holds the larger half (its top = smallest of the large half).
- Keep sizes balanced (differ by ≤ 1).
- **Median:** if sizes equal → average of the two tops; else → top of the bigger heap.

```java
PriorityQueue<Integer> lo = new PriorityQueue<>(Collections.reverseOrder()); // max-heap
PriorityQueue<Integer> hi = new PriorityQueue<>();                            // min-heap

void add(int num) {
    lo.offer(num);
    hi.offer(lo.poll());                 // shuffle largest of lo into hi
    if (hi.size() > lo.size()) lo.offer(hi.poll()); // rebalance
}
double median() {
    return lo.size() > hi.size() ? lo.peek() : (lo.peek() + hi.peek()) / 2.0;
}
```
`add` is O(log n); `median` is O(1). **Recognition:** "running / continuous median", "median of a stream".

---

## 9. Heap Sort (Brief)

1. Build a **max-heap** from the array — O(n).
2. Repeatedly swap root (max) with the last element, shrink the heap by one, sift-down the new root — n × O(log n).

**O(n log n)** time, **O(1)** extra space (in-place), but **not stable** and poor cache locality vs quicksort. Mostly of theoretical/interest value; rarely the production default.

---

## 10. Recognition Clues ⭐

| Clue in the prompt | Reach for |
|--------------------|-----------|
| "top k", "k largest / smallest", "kth largest" | heap of **size k** (min-heap for largest) |
| "k most frequent" | count map + heap of size k |
| "k closest points / elements" | max-heap of size k by distance |
| "merge k sorted lists/arrays" | min-heap of the k heads |
| "running / continuous median" | two heaps (max-heap + min-heap) |
| "schedule by priority", "process most urgent first" | PriorityQueue as a task queue |
| "always need the current min/max while inserting" | heap (O(1) peek, O(log n) update) |
| "next smallest repeatedly" (e.g. Dijkstra, ugly numbers) | min-heap |

**Heuristic:** if you only ever need the **extreme** element repeatedly (and the data changes), a heap beats re-sorting. If you need the **kth** or **k of them**, cap a heap at size k.

---

## ⚡ Rapid-Fire Q&A

1. **Q:** What tree shape is a heap? **A:** A complete binary tree.
2. **Q:** Min-heap vs max-heap root? **A:** Smallest at root vs largest at root.
3. **Q:** Is a heap fully sorted? **A:** No — only partially ordered (parent vs children); siblings unordered.
4. **Q:** Child indices of node i (0-based)? **A:** 2i+1 and 2i+2.
5. **Q:** Parent index of node i? **A:** (i−1)/2.
6. **Q:** peek() complexity? **A:** O(1).
7. **Q:** insert and extract complexity? **A:** O(log n) each (sift-up / sift-down).
8. **Q:** Build-heap complexity? **A:** O(n) — surprisingly, not O(n log n).
9. **Q:** Java PriorityQueue default order? **A:** Min-heap (smallest polls first).
10. **Q:** How to make a max-heap in Java? **A:** `new PriorityQueue<>(Collections.reverseOrder())`.
11. **Q:** Does iterating a PriorityQueue give sorted order? **A:** No — only repeated poll() does.
12. **Q:** To find the k LARGEST, which heap? **A:** A min-heap of size k.
13. **Q:** Why min-heap for k largest? **A:** Root holds the weakest candidate, cheap to evict when a bigger one arrives.
14. **Q:** kth largest with heap — what's the answer at the end? **A:** The root (peek) of the size-k min-heap.
15. **Q:** Complexity of top-k via heap? **A:** O(n log k).
16. **Q:** Why is O(n log k) better than sorting? **A:** Heap size capped at k (≪ n), and it works on streams.
17. **Q:** Merge k sorted lists complexity? **A:** O(N log k), N total elements.
18. **Q:** Running median structure? **A:** Two heaps — a max-heap (lower half) and a min-heap (upper half).
19. **Q:** Median when the two heaps are equal size? **A:** Average of their two tops.
20. **Q:** Heap sort time and space? **A:** O(n log n) time, O(1) space, in-place, not stable.
21. **Q:** Why is searching an arbitrary value in a heap O(n)? **A:** Heaps order only by extreme; no value-based index path.
22. **Q:** Comparator pitfall to avoid? **A:** `a - b` can overflow; use `Integer.compare(a,b)`.
23. **Q:** Heap vs BST when you only need the min repeatedly? **A:** Heap — O(1) peek and cheaper maintenance than a fully ordered BST.
24. **Q:** Real algorithm using a min-heap? **A:** Dijkstra's shortest path (poll nearest unvisited node).
25. **Q:** Clue words for "use a heap"? **A:** top/kth largest/smallest, k closest, merge k, running median, by priority.
