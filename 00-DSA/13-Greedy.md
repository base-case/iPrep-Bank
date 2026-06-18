# 13 — Greedy Algorithms

> Greedy = make the choice that looks best **right now**, never reconsider.
> Fast and simple — but only correct when the local choice is *provably*
> the global best. The hard part is knowing **when** greedy works.

---

## 1. What is Greedy?

A greedy algorithm builds a solution piece by piece, always taking the option
that gives the most immediate benefit, **and never undoing** a past choice.

```
   Goal -----> step 1: pick locally best
           |-> step 2: pick locally best  (never look back)
           |-> step 3: pick locally best
           v
        final answer  (hopefully globally optimal)
```

Contrast with DP, which **explores all** choices and keeps the best. Greedy
commits immediately. That makes greedy faster (usually O(n log n) thanks to a
sort) but risky.

---

## 2. When Greedy WORKS vs FAILS (the key insight)

> ⭐ Greedy ≠ always correct. The same problem can be greedy-solvable with one
> coin system and require DP with another.

### Fails — Coin Change counterexample
Coins {1, 3, 4}, make amount **6**.

```
 Greedy (always take biggest coin <= remaining):
    6 -> take 4 -> remaining 2 -> take 1 -> take 1   = 3 coins  {4,1,1}
 Optimal (DP):
    6 = 3 + 3                                        = 2 coins  {3,3}
 Greedy is WRONG here.
```

With "canonical" coin systems (like US {1,5,10,25}) greedy *happens* to be
correct, but in general coin change you **must** use DP.

### Works — Activity Selection
Choosing the most non-overlapping meetings: greedily always pick the meeting
that **finishes earliest**. This is provably optimal (see exchange argument).

> **Rule of thumb:** Greedy works when you can prove that a locally optimal
> choice never blocks reaching a global optimum. If you can construct a
> counterexample in 30 seconds → it's not greedy, reach for DP.

---

## 3. How to Prove Greedy (Exchange Argument — conceptual)

You don't usually write a formal proof in an interview, but you should be able
to *reason* about why greedy is safe. The standard tool is the **exchange
argument**:

```
 1. Assume there is an OPTIMAL solution O that differs from the GREEDY one G.
 2. Find the first place they differ.
 3. Show you can SWAP O's choice for G's choice WITHOUT making O worse.
 4. Repeat -> O can be transformed into G with no loss -> G is also optimal.
```

Example (activity selection): if the optimal schedule's first meeting ends
later than the greedy's earliest-finishing meeting, swap it in. The swap
frees up at least as much time, so the schedule is no worse. Therefore picking
earliest-finish is safe.

> The other proof style is the **"greedy stays ahead"** argument: show that
> after each step greedy's partial solution is at least as good as any other's.

---

## 4. Greedy vs DP ⭐ (when to use which)

| | Greedy | Dynamic Programming |
|---|---|---|
| Strategy | One locally-best choice, no revisit | Try all choices, keep best |
| Correctness | Only if greedy-choice property holds | Always (given correct recurrence) |
| Speed | Usually O(n log n) (sort + sweep) | Usually O(n·something), bigger |
| Memory | O(1)–O(n) | Often O(n) or O(n²) table |
| Risk | Can be silently wrong | Safe but slower |
| Proof needed | Yes (exchange argument) | No, just correct recurrence |

> ⭐ **Decision:** Try to find a greedy choice and a *counterexample*. If no
> counterexample exists and you can argue the exchange, use greedy. If a
> counterexample exists, the problem has conflicting choices → use DP. When
> truly unsure under time pressure, DP is the safe default (always correct).

```
                    Can ONE local choice
                    be proven globally optimal?
                          /        \
                       YES          NO
                        |            |
                      GREEDY        DP
                   (sort + sweep)  (table of choices)
```

---

## 5. Classic Greedy Problems (with Java)

### 5.1 — Activity Selection / Interval Scheduling ⭐
Pick the max number of non-overlapping activities. **Sort by finish time**,
greedily take each activity that starts after the last one taken ended.

```java
int maxActivities(int[][] intervals) {     // intervals[i] = {start, end}
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]);   // sort by END
    int count = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] iv : intervals) {
        if (iv[0] >= lastEnd) {            // starts after last finished
            count++;
            lastEnd = iv[1];               // take it
        }
    }
    return count;
}
```

```
 Intervals (sorted by end):  [1,3] [2,4] [3,5] [5,7]
   take [1,3]  (lastEnd=3)
   skip [2,4]  (2 < 3, overlaps)
   take [3,5]  (3 >= 3)
   take [5,7]  (5 >= 5)        -> answer 3
```

> Why earliest-finish? It leaves the **most room** for future activities.

### 5.2 — Fractional Knapsack
Unlike 0/1 knapsack (which is DP), you can take **fractions** of items, so
greedy IS optimal: take items by **highest value/weight ratio** first.

```java
double fractionalKnapsack(int[] w, int[] v, int W) {
    int n = w.length;
    Integer[] idx = new Integer[n];
    for (int i = 0; i < n; i++) idx[i] = i;
    Arrays.sort(idx, (a, b) -> Double.compare((double) v[b] / w[b],
                                              (double) v[a] / w[a]));
    double total = 0;
    for (int i : idx) {
        if (W >= w[i]) { total += v[i]; W -= w[i]; }   // take whole
        else { total += (double) v[i] * W / w[i]; break; } // take fraction
    }
    return total;
}
```

> ⭐ Fractional knapsack = greedy; 0/1 knapsack = DP. The difference is whether
> you can split an item. Splitting removes the "all-or-nothing" conflict that
> forces DP.

### 5.3 — Huffman Coding (idea)
Build an optimal prefix-free binary code: repeatedly **merge the two
lowest-frequency** nodes into a parent until one tree remains. Use a min-heap.

```
 freqs: a:5  b:9  c:12  d:13  e:16  f:45
   merge a+b -> 14
   merge c+d -> 25
   merge 14+e -> 30
   merge 25+30 -> 55
   merge 45+55 -> 100   (root)
 -> rarer symbols get longer codes -> minimal total bits.
```

```java
// Sketch
PriorityQueue<Node> pq = new PriorityQueue<>((a, b) -> a.freq - b.freq);
for (Node leaf : leaves) pq.add(leaf);
while (pq.size() > 1) {
    Node x = pq.poll(), y = pq.poll();
    pq.add(new Node(x.freq + y.freq, x, y));   // merge two smallest
}
Node root = pq.poll();
```

Greedy is optimal because merging the two rarest symbols last (deepest) gives
them the longest codes — which is exactly what minimizes total encoded length.

### 5.4 — Jump Game
Can you reach the last index? Each `nums[i]` is the max jump length from `i`.
Greedily track the **farthest reachable** index.

```java
boolean canJump(int[] nums) {
    int farthest = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > farthest) return false;          // stuck, can't reach i
        farthest = Math.max(farthest, i + nums[i]);
    }
    return true;
}
```

```
 nums:  2 3 1 1 4
 i=0 farthest=2
 i=1 farthest=max(2,1+3)=4  >= last  -> reachable
```

Min-jumps variant: greedily count jumps each time you exhaust the current
reachable window (BFS-by-level idea), O(n).

### 5.5 — Gas Station
Circular route; `gas[i]` available, `cost[i]` to reach next. Find a start index
to complete the loop, or -1.

```java
int canCompleteCircuit(int[] gas, int[] cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.length; i++) {
        int diff = gas[i] - cost[i];
        total += diff;
        tank += diff;
        if (tank < 0) { start = i + 1; tank = 0; } // can't reach i+1; restart
    }
    return total < 0 ? -1 : start;
}
```

> Greedy insight: if total gas ≥ total cost a solution exists, and the correct
> start is the index **right after** the last point where the tank went negative.

### 5.6 — Minimum Platforms (Train Scheduling)
Min platforms so no train waits. Sort arrivals and departures separately, then
sweep with two pointers counting concurrent trains.

```java
int minPlatforms(int[] arr, int[] dep) {
    Arrays.sort(arr); Arrays.sort(dep);
    int platforms = 0, maxP = 0, i = 0, j = 0;
    while (i < arr.length) {
        if (arr[i] <= dep[j]) { platforms++; i++; maxP = Math.max(maxP, platforms); }
        else { platforms--; j++; }       // a train departed, free a platform
    }
    return maxP;
}
```

This is the classic **max overlapping intervals** trick (a sweep line).

### 5.7 — Merge Intervals
Merge all overlapping intervals. **Sort by start**, then extend the current
interval while the next one overlaps.

```java
int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);   // sort by START
    List<int[]> res = new ArrayList<>();
    int[] cur = intervals[0];
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] <= cur[1])                       // overlap
            cur[1] = Math.max(cur[1], intervals[i][1]);      // extend
        else { res.add(cur); cur = intervals[i]; }           // gap -> push
    }
    res.add(cur);
    return res.toArray(new int[0][]);
}
```

```
 [1,3] [2,6] [8,10] [15,18]   (sorted by start)
   cur=[1,3], next[2,6] overlaps -> cur=[1,6]
   next[8,10] gap -> push [1,6], cur=[8,10]
   next[15,18] gap -> push [8,10], cur=[15,18]
 -> [[1,6],[8,10],[15,18]]
```

---

## 6. Interval Problems Pattern ⭐

Almost every interval problem follows the same skeleton:

```
 1. SORT the intervals
      - by END   -> scheduling / max non-overlap / min removals
      - by START -> merging / inserting
 2. SWEEP left to right, keeping ONE running value:
      - lastEnd        (activity selection)
      - current merged interval (merge intervals)
      - a min-heap of end times  (meeting rooms count)
 3. At each interval, decide: take / merge / skip / open a new room.
```

> ⭐ "Minimum number of X to remove/cover/schedule" + intervals → sort by end
> + greedy sweep. "Merge / insert / overlap union" → sort by start.
> "How many concurrent / rooms needed" → sweep events or min-heap of ends.

```java
// Meeting Rooms II — min rooms needed (heap of end times)
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
PriorityQueue<Integer> ends = new PriorityQueue<>();   // min-heap of end times
for (int[] iv : intervals) {
    if (!ends.isEmpty() && ends.peek() <= iv[0]) ends.poll(); // room freed
    ends.add(iv[1]);
}
int rooms = ends.size();   // peak concurrency
```

---

## 7. Recognition Clues 🎤

| Clue in the prompt | Think |
|---|---|
| "**Maximize / minimize** with a sequence of choices" | Greedy candidate (test for counterexample) |
| "**Intervals**, meetings, ranges, schedule" | Sort + sweep |
| "**Non-overlapping** / fewest removals" | Sort by end, activity selection |
| "**Merge** overlapping ranges" | Sort by start, extend |
| "**Fewest / largest** number of ..." with a clear local rule | Greedy |
| Fractions/ratios allowed (knapsack) | Greedy by ratio |
| "Optimal code / merge cost" | Huffman / min-heap merging |
| Coin change with **arbitrary** coins | NOT greedy → DP |

> 🎤 **"How do you decide greedy vs DP?"** → "I look for the greedy-choice
> property: can one locally optimal choice always lead to a global optimum?
> I try to break it with a small counterexample. If I can't and I can argue an
> exchange, greedy. If choices conflict (a good choice now can be bad later),
> it's DP."

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Define greedy in one line.
   **A:** Repeatedly take the locally best choice and never reconsider.
2. **Q:** When is greedy correct?
   **A:** When the problem has the greedy-choice property — a local optimum leads to a global optimum.
3. **Q:** A problem where greedy fails?
   **A:** Coin change with non-canonical coins (e.g. {1,3,4} for 6).
4. **Q:** Why does greedy fail for {1,3,4} amount 6?
   **A:** Greedy gives 4+1+1 (3 coins); optimal is 3+3 (2 coins).
5. **Q:** Fractional knapsack — greedy or DP?
   **A:** Greedy, by value/weight ratio.
6. **Q:** 0/1 knapsack — greedy or DP?
   **A:** DP — you can't split items, so the all-or-nothing choice creates conflicts.
7. **Q:** Activity selection greedy rule?
   **A:** Sort by finish time, take each activity that starts after the last taken ends.
8. **Q:** Why earliest-finish-first?
   **A:** It leaves the most room for remaining activities.
9. **Q:** Standard greedy proof technique?
   **A:** Exchange argument — swap the optimal's differing choice for greedy's without making it worse.
10. **Q:** Other proof style?
    **A:** "Greedy stays ahead" — greedy's partial solution is always at least as good.
11. **Q:** Sort by start or end for merging intervals?
    **A:** By start, then extend the current interval while overlapping.
12. **Q:** Sort by start or end for max non-overlapping?
    **A:** By end (activity selection).
13. **Q:** Min platforms / meeting rooms idea?
    **A:** Sweep sorted arrivals/departures, or a min-heap of end times; answer is peak concurrency.
14. **Q:** Jump game greedy state?
    **A:** Track the farthest reachable index; fail if current index exceeds it.
15. **Q:** Gas station: when does a solution exist?
    **A:** When total gas ≥ total cost; start right after the last negative-tank point.
16. **Q:** Huffman greedy step?
    **A:** Repeatedly merge the two lowest-frequency nodes via a min-heap.
17. **Q:** Why is Huffman optimal?
    **A:** Rarest symbols end deepest → longest codes → minimal total bits.
18. **Q:** Greedy vs DP on speed?
    **A:** Greedy usually O(n log n); DP usually larger (table fill).
19. **Q:** Greedy vs DP on correctness?
    **A:** DP always correct with a right recurrence; greedy only with the greedy-choice property.
20. **Q:** Safe default when unsure?
    **A:** DP — always correct, just slower.
21. **Q:** Interval pattern skeleton?
    **A:** Sort, then sweep maintaining one running value (lastEnd / merged interval / heap).
22. **Q:** Java structure for "min rooms needed"?
    **A:** PriorityQueue (min-heap) of end times.
23. **Q:** Quick test for greedy validity?
    **A:** Try to build a 30-second counterexample; if you can, it's not greedy.
