# 05 — Stack & Queue

> Two simple linear structures that unlock a surprising number of patterns. The interview
> payoff isn't the basic API — it's recognizing **monotonic stack** ("next greater/smaller")
> and **deque** ("sliding window maximum") on sight, and knowing why `ArrayDeque` beats the
> legacy classes.

---

## TL;DR — Which structure?

```
Need the MOST RECENTLY added item next?  → STACK   (LIFO)
Need the OLDEST added item next?         → QUEUE   (FIFO)
Need both ends?                          → DEQUE
Need the smallest/largest by priority?   → PRIORITY QUEUE (heap — see heaps file)

Pattern triggers:
  "next greater / next smaller element"  → MONOTONIC STACK
  "largest rectangle in histogram"       → MONOTONIC STACK
  "sliding window maximum/minimum"       → MONOTONIC DEQUE
  "balanced parentheses / valid brackets"→ STACK
  "BFS / level order"                    → QUEUE
  "DFS (iterative)"                      → STACK
```

---

# PART 1 — STACK

## LIFO — Last In, First Out

```
push(3) push(7) push(1)        pop() → 1

   top → │ 1 │            top → │ 7 │
         │ 7 │                  │ 3 │
         │ 3 │                  └───┘
         └───┘
```

You only ever touch the **top**. Think: a stack of plates.

## Operations & Complexity

| Operation | Meaning                | Time |
|-----------|------------------------|------|
| `push`    | add to top             | O(1) |
| `pop`     | remove & return top    | O(1) |
| `peek`    | look at top, no remove | O(1) |
| `isEmpty` | empty check            | O(1) |

## Java — use `Deque` / `ArrayDeque`, NOT legacy `Stack` ⭐

```java
Deque<Integer> stack = new ArrayDeque<>();   // preferred
stack.push(3);          // add to head
stack.push(7);
int top  = stack.peek();   // 7, no removal
int x    = stack.pop();    // 7, removed
boolean e = stack.isEmpty();
```

> 🎤 **Why not `java.util.Stack`?** `Stack` extends `Vector`, so every method is **synchronized**
> (slower, no need single-threaded) and it exposes index-based access that breaks LIFO semantics.
> `ArrayDeque` is faster, non-synchronized, and the official recommendation. Also avoid using
> `LinkedList` as a stack unless you specifically need its other properties.

> ⚠️ `ArrayDeque` does **not** allow `null` elements. If you must store nulls, use `LinkedList`.

## Where stacks show up

- **Function call stack** — recursion is a stack; converting recursion → iteration uses an explicit stack.
- **Undo/redo**, browser back button.
- **Expression evaluation** — infix→postfix, evaluating postfix/RPN.
- **Balanced parentheses / syntax matching**.
- **Iterative DFS** on trees/graphs.

### Classic — Valid Parentheses ⭐
```java
boolean isValid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    Map<Character, Character> pairs = Map.of(')', '(', ']', '[', '}', '{');
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') {
            st.push(c);
        } else {
            if (st.isEmpty() || st.pop() != pairs.get(c)) return false;
        }
    }
    return st.isEmpty();   // leftover opens = invalid
}
```
> WHY a stack: the **most recent** unmatched open bracket must match the next close — pure LIFO.

### Classic — Evaluate Reverse Polish Notation (postfix)
```java
int evalRPN(String[] tokens) {
    Deque<Integer> st = new ArrayDeque<>();
    for (String t : tokens) {
        switch (t) {
            case "+": st.push(st.pop() + st.pop()); break;
            case "*": st.push(st.pop() * st.pop()); break;
            case "-": { int b = st.pop(), a = st.pop(); st.push(a - b); } break;
            case "/": { int b = st.pop(), a = st.pop(); st.push(a / b); } break;
            default:  st.push(Integer.parseInt(t));
        }
    }
    return st.pop();
}
```

---

## Monotonic Stack ⭐⭐ (high-frequency)

A stack whose elements are kept in **sorted order** (always increasing or always decreasing
from bottom to top). Before pushing a new element, you **pop** everything that violates the
order. Each element is pushed and popped **at most once → O(n)** overall.

### Recognition clues
- "**Next greater element**" / "next smaller element" / "previous greater/smaller".
- "**Largest rectangle in histogram**", "trapping rain water", "stock span", "daily temperatures".
- You want, for each element, the **nearest** element on one side that is bigger/smaller.

### Diagram — Next Greater Element for [2, 1, 2, 4]
```
We keep a DECREASING stack of *indices waiting for their next-greater*.

i=0 val=2  stack empty           push 0        stack(vals): [2]
i=1 val=1  1 < 2, don't pop      push 1        stack(vals): [2,1]
i=2 val=2  2 > 1 → pop 1, ans[1]=2
           2 == 2, not >, stop   push 2        stack(vals): [2,2]
i=3 val=4  4 > 2 → pop, ans[2]=4
           4 > 2 → pop, ans[0]=4 push 3        stack(vals): [4]
leftovers (0 remaining) → -1
result: [4, 2, 4, -1]
```

### Template — Next Greater Element (to the right)
```java
int[] nextGreater(int[] a) {
    int n = a.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> stack = new ArrayDeque<>();   // holds INDICES, values decreasing
    for (int i = 0; i < n; i++) {
        // current element is the "next greater" for everything smaller on top
        while (!stack.isEmpty() && a[stack.peek()] < a[i]) {
            res[stack.pop()] = a[i];
        }
        stack.push(i);
    }
    return res;
}
```
> WHY O(n): every index is pushed once and popped at most once. The inner `while` is amortized.

### Template — Largest Rectangle in Histogram
```java
int largestRectangleArea(int[] h) {
    Deque<Integer> stack = new ArrayDeque<>();   // increasing heights (indices)
    int best = 0, n = h.length;
    for (int i = 0; i <= n; i++) {
        int cur = (i == n) ? 0 : h[i];           // sentinel 0 flushes the stack
        while (!stack.isEmpty() && h[stack.peek()] >= cur) {
            int height = h[stack.pop()];
            int width  = stack.isEmpty() ? i : i - stack.peek() - 1;
            best = Math.max(best, height * width);
        }
        stack.push(i);
    }
    return best;
}
```

> **Increasing vs decreasing stack — quick rule:**
> - Want **next greater** → maintain a **decreasing** stack (pop when current is bigger).
> - Want **next smaller** → maintain an **increasing** stack (pop when current is smaller).

---

# PART 2 — QUEUE

## FIFO — First In, First Out

```
enqueue 3,7,1     →   front [3, 7, 1] back
dequeue()         →   returns 3, now [7, 1]
```
Think: a line at a checkout. First to arrive is first served.

## Operations & Complexity

| Operation        | `ArrayDeque` method | Time |
|------------------|---------------------|------|
| enqueue (add)    | `offer` / `addLast` | O(1) |
| dequeue (remove) | `poll` / `pollFirst`| O(1) |
| peek front       | `peek` / `peekFirst`| O(1) |

## Java
```java
Queue<Integer> q = new ArrayDeque<>();   // preferred FIFO queue
q.offer(3);              // enqueue at tail
q.offer(7);
int front = q.peek();    // 3, no removal
int x     = q.poll();    // 3, removed
```
> `LinkedList` also implements `Queue`, but `ArrayDeque` is generally faster (no per-node
> allocation, better cache locality). Use `LinkedList` only if you need `null`s or list ops.

> ⚠️ Know the throwing vs returning pairs:
> - `add`/`remove`/`element` **throw** on failure (full / empty).
> - `offer`/`poll`/`peek` **return** `false`/`null` on failure. Prefer the latter in algorithms.

### Circular Queue (ring buffer)
A fixed-size array where indices wrap around with `%`, so you don't shift elements.
```
capacity 5:   [_, a, b, c, _]
                  ↑head     ↑tail
enqueue past the end wraps to index 0 → constant-time enqueue/dequeue, no shifting.
```
Used in bounded buffers, streaming, OS scheduling.

## Where queues show up
- **BFS** (breadth-first search) / level-order traversal ⭐.
- **Scheduling** (round-robin), task/job queues, producer-consumer buffers.
- Rate limiting, caching (combined with maps for LRU).

### Classic — BFS Level Order
```java
List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();              // freeze this level's count
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left  != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        res.add(level);
    }
    return res;
}
```

---

# PART 3 — DEQUE (Double-Ended Queue) ⭐

Add/remove from **both** ends in O(1). `ArrayDeque` is the go-to implementation — it can act
as a stack *or* a queue *or* both.

```
addFirst →  [ x  a  b  c  y ]  ← addLast
pollFirst ↗                  ↖ pollLast
```

| Method        | End    | Action  |
|---------------|--------|---------|
| `addFirst`    | front  | insert  |
| `addLast`     | back   | insert  |
| `pollFirst`   | front  | remove  |
| `pollLast`    | back   | remove  |
| `peekFirst/Last` | both | inspect |

## Killer use — Sliding Window Maximum ⭐⭐ (monotonic deque)

Find the max of every window of size k in O(n). Keep a **decreasing** deque of **indices**;
the front is always the current window's max.

```
nums = [1,3,-1,-3,5,3,6,7], k=3   (deque stores indices; show values)

i=0 v=1  push          dq=[1]
i=1 v=3  3>1 popLast 1, push 3      dq=[3]
i=2 v=-1 push          dq=[3,-1]    window done → max = front = 3
i=3 v=-3 push          dq=[3,-1,-3] front idx 0 still in window? expire if <i-k+1 → max=3
i=4 v=5  pop -3,-1,3 (all <5), push dq=[5]                        max=5
i=5 v=3  push          dq=[5,3]                                   max=5
i=6 v=6  pop 3,5, push dq=[6]                                     max=6
i=7 v=7  pop 6, push   dq=[7]                                     max=7
result: [3,3,5,5,6,7]
```

```java
int[] maxSlidingWindow(int[] nums, int k) {
    Deque<Integer> dq = new ArrayDeque<>();   // indices, values decreasing
    int n = nums.length;
    int[] res = new int[n - k + 1];
    for (int i = 0; i < n; i++) {
        // 1. drop indices that fell out of the window on the left
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();
        // 2. drop smaller values from the back — they can never be the max again
        while (!dq.isEmpty() && nums[dq.peekLast()] < nums[i]) dq.pollLast();
        dq.offerLast(i);
        // 3. record once the first window is complete
        if (i >= k - 1) res[i - k + 1] = nums[dq.peekFirst()];
    }
    return res;
}
```
> WHY a deque: the max can leave the window from the **front**, and new bigger elements make
> old smaller ones useless from the **back** — you need O(1) at both ends.

---

# PART 4 — PRIORITY QUEUE (brief)

A queue ordered by **priority**, not arrival. Backed by a **heap** → `offer`/`poll` are
O(log n), `peek` is O(1). In Java: `PriorityQueue<>` (min-heap by default).

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
```
Used for: Dijkstra, top-K, merge-k-lists, scheduling by priority.
**Full coverage → see the Heaps / Priority Queue file.**

---

# PART 5 — Classic "implement one with the other"

## Stack using two Queues
Make `push` costly: enqueue then rotate so the newest is at the front.
```java
class MyStack {
    Queue<Integer> q = new ArrayDeque<>();
    void push(int x) {
        q.offer(x);
        for (int i = 0; i < q.size() - 1; i++) q.offer(q.poll()); // rotate newest to front
    }
    int pop()  { return q.poll(); }
    int top()  { return q.peek(); }
    boolean empty() { return q.isEmpty(); }
}
```

## Queue using two Stacks
`in` stack for pushes; move to `out` stack (which reverses order) only when needed.
```java
class MyQueue {
    Deque<Integer> in = new ArrayDeque<>(), out = new ArrayDeque<>();
    void push(int x) { in.push(x); }
    int pop() { shift(); return out.pop(); }
    int peek() { shift(); return out.peek(); }
    boolean empty() { return in.isEmpty() && out.isEmpty(); }
    private void shift() {
        if (out.isEmpty())
            while (!in.isEmpty()) out.push(in.pop());   // reverse once, amortized O(1)
    }
}
```
> 🎤 **Amortized analysis:** each element is moved from `in` to `out` exactly once, so even though
> a single `pop` can be O(n), the average over many ops is O(1).

---

## Recognition Cheat Sheet

| Clue in the prompt                         | Reach for…              |
|--------------------------------------------|-------------------------|
| "valid parentheses", "matching brackets"   | Stack                   |
| "evaluate expression", "postfix/RPN"       | Stack                   |
| "next greater/smaller element"             | Monotonic stack         |
| "largest rectangle", "trapping rain water" | Monotonic stack         |
| "daily temperatures", "stock span"         | Monotonic stack         |
| "level order", "shortest path (unweighted)"| Queue (BFS)             |
| "sliding window maximum/minimum"           | Monotonic deque         |
| "first/last both", "palindrome via ends"   | Deque                   |
| "top-K", "kth largest", "scheduling by priority" | Priority queue (heap) |

---

## ⚡ Rapid-Fire Q&A

1. **Q:** LIFO vs FIFO — which is which?
   **A:** Stack = LIFO (last in, first out); Queue = FIFO (first in, first out).

2. **Q:** Preferred Java class for a stack and why?
   **A:** `ArrayDeque` — faster and non-synchronized, unlike legacy `Stack` (which extends `Vector`).

3. **Q:** Why avoid `java.util.Stack`?
   **A:** It's synchronized (overhead) and exposes index access that breaks LIFO semantics.

4. **Q:** Can `ArrayDeque` hold `null`?
   **A:** No. Use `LinkedList` if you need null elements.

5. **Q:** Complexity of push/pop/peek?
   **A:** All O(1).

6. **Q:** What is a monotonic stack?
   **A:** A stack kept in increasing or decreasing order by popping violators before each push.

7. **Q:** Monotonic stack overall complexity and why?
   **A:** O(n) — each element is pushed and popped at most once (amortized).

8. **Q:** Increasing or decreasing stack for "next greater element"?
   **A:** Decreasing — pop while the current element is bigger.

9. **Q:** Which problems scream "monotonic stack"?
   **A:** Next greater/smaller, largest rectangle in histogram, daily temperatures, stock span, trapping rain water.

10. **Q:** Why store indices (not values) in a monotonic stack?
    **A:** To compute distances/widths and to know which position to fill in the result.

11. **Q:** Throwing vs returning queue methods?
    **A:** `add/remove/element` throw; `offer/poll/peek` return false/null. Prefer the latter.

12. **Q:** Why a circular queue?
    **A:** Reuse a fixed array with wraparound (`% capacity`) — O(1) enqueue/dequeue, no shifting.

13. **Q:** Main use of a queue in algorithms?
    **A:** BFS / level-order traversal and shortest path in unweighted graphs.

14. **Q:** Why freeze `q.size()` at the start of each BFS level?
    **A:** Children get added during the loop; the frozen size marks the current level's boundary.

15. **Q:** What is a deque?
    **A:** Double-ended queue — O(1) insert/remove at both front and back.

16. **Q:** Data structure for sliding window maximum and why?
    **A:** Monotonic (decreasing) deque — max can leave from the front; smaller new-comers evict from the back.

17. **Q:** Sliding window maximum complexity?
    **A:** O(n); each index enters and leaves the deque once.

18. **Q:** What backs a `PriorityQueue` and its op complexity?
    **A:** A binary heap; `offer`/`poll` O(log n), `peek` O(1).

19. **Q:** Default order of Java's `PriorityQueue`?
    **A:** Min-heap (smallest first). Use `Collections.reverseOrder()` for max-heap.

20. **Q:** Queue-from-two-stacks: why amortized O(1) despite an O(n) pop?
    **A:** Each element transfers from `in` to `out` exactly once across its lifetime.

21. **Q:** Iterative DFS uses which structure; BFS uses which?
    **A:** DFS → stack; BFS → queue.

22. **Q:** Why does the histogram template push a sentinel 0 at the end?
    **A:** To flush all remaining bars from the stack and compute their areas.
