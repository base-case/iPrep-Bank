# 11 — Searching & Sorting

> Searching and sorting are the "verbs" of DSA. Binary search is one of the **highest-frequency**
> interview topics, and many hard problems become easy once you realize **"sort it first"**.
> Focus on WHEN to reach for each, and the boundary details that trip people up.

---

# PART A — SEARCHING

## 1. Linear vs Binary Search

| | Linear Search | Binary Search |
|---|---|---|
| **Requires sorted?** | No | **Yes** (sorted / monotonic) |
| **Time** | O(n) | O(log n) |
| **Idea** | Check every element | Halve the search space each step |

```
Linear:  scan left to right until found.
Binary:  look at middle, throw away half, repeat.

  sorted: [1, 3, 5, 7, 9, 11]   find 9
           lo        mid    hi
  mid=5 < 9 -> go right; mid=9 -> found. ~log2(6)≈3 steps.
```

---

## 2. Binary Search Deep-Dive ⭐⭐

The single most useful searching skill. **Recognition:** the data is **sorted** OR the answer is
**monotonic** (if X works, everything bigger/smaller also works).

### The canonical template (closed interval `[lo, hi]`)

```java
int binarySearch(int[] a, int target) {
    int lo = 0, hi = a.length - 1;          // inclusive bounds
    while (lo <= hi) {                       // <= because hi is inclusive
        int mid = lo + (hi - lo) / 2;        // avoids int overflow
        if (a[mid] == target) return mid;
        else if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;                               // not found
}
```

⚠️ **Off-by-one rules that matter:**
- `mid = lo + (hi - lo) / 2` — NOT `(lo + hi) / 2` (can overflow for large indices).
- With inclusive `hi`: loop is `lo <= hi`, and you move past mid (`mid+1` / `mid-1`).
- Infinite loops come from moving a bound *to* `mid` instead of `mid ± 1` — be deliberate.

### Lower bound / Upper bound (first/last position)
The "half-open" style is cleaner for these. It finds the **boundary** where a condition flips.

```java
// Lower bound: first index where a[i] >= target  (insertion point)
int lowerBound(int[] a, int target) {
    int lo = 0, hi = a.length;               // hi is EXCLUSIVE here
    while (lo < hi) {                        // < (not <=) for half-open
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;                       // keep mid as a candidate
    }
    return lo;                                // 0..n
}

// Upper bound: first index where a[i] > target
int upperBound(int[] a, int target) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] <= target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

### First & last occurrence
`first = lowerBound(target)`; `last = upperBound(target) - 1`. Count of target = `upper - lower`.

### Search in Rotated Sorted Array
One half is always sorted. Decide which half is sorted, then check if target lies in it.

```java
int searchRotated(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                       // left half sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                     // right half sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

### Binary Search on the Answer Space ⭐
The powerful, often-missed pattern. **You don't binary-search an array — you binary-search a range
of possible answers.** Use it when the problem says **"minimize the maximum"**, **"maximize the
minimum"**, or **"smallest/largest feasible value"**, AND feasibility is monotonic.

```
Pattern:
  define isFeasible(x) -> boolean   (monotonic: false...false true...true)
  binary-search x over [minPossible, maxPossible]
  find the boundary where isFeasible flips.
```

```java
// e.g. Koko eating bananas: smallest speed to finish in H hours
int minSpeed(int[] piles, int H) {
    int lo = 1, hi = Arrays.stream(piles).max().getAsInt();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(piles, mid, H)) hi = mid;   // feasible -> try smaller
        else lo = mid + 1;                         // too slow -> go bigger
    }
    return lo;
}
boolean canFinish(int[] piles, int speed, int H) {
    long hours = 0;
    for (int p : piles) hours += (p + speed - 1) / speed;   // ceil division
    return hours <= H;
}
```

🎤 **"How do you spot a binary-search-on-answer problem?"** → Keywords "minimize the maximum /
maximize the minimum / smallest valid X", a clear value range, and a monotonic feasibility check
you can write in O(n).

**Complexity:** classic search O(log n); answer-space search O(n · log(range)).

---

# PART B — SORTING

## 3. The Big Comparison Table ⭐

| Algorithm | Best | Average | Worst | Space | Stable? | Notes |
|-----------|------|---------|-------|-------|---------|-------|
| **Bubble** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Teaching only; never use in practice. |
| **Selection** | O(n²) | O(n²) | O(n²) | O(1) | ❌ | Few swaps (O(n)); still O(n²) compares. |
| **Insertion** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Great for small / nearly-sorted data. |
| **Merge** | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | Predictable; needs extra memory. |
| **Quick** | O(n log n) | O(n log n) | **O(n²)** | O(log n) | ❌ | Fast in practice; worst case on bad pivots. |
| **Heap** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | In-place, guaranteed; poor cache locality. |
| **Counting** | O(n + k) | O(n + k) | O(n + k) | O(k) | ✅ | Non-comparison; small integer range k. |
| **Radix** | O(d(n + k)) | — | O(d(n + k)) | O(n + k) | ✅ | Non-comparison; d digits. |
| **Bucket** | O(n + k) | O(n + k) | O(n²) | O(n) | ✅* | Uniformly distributed data. |

> **Comparison-based sorts cannot beat O(n log n)** in the worst case — that's a proven lower
> bound. Counting/radix/bucket beat it only by *not comparing* (they exploit integer structure).

---

## 4. Merge Sort (divide & conquer)

Split in half, sort each half, **merge** the two sorted halves. Stable, predictable O(n log n),
but needs O(n) extra space. The natural choice when **stability matters** or worst-case guarantees
are required.

```
            [5 2 8 1 9 3]
           /             \
      [5 2 8]           [1 9 3]
      /    \             /    \
   [5]  [2 8]         [1]   [9 3]
         /  \                /  \
       [2]  [8]            [9]  [3]
   merge up, always combining two sorted lists:
   [2 8] [1 3 9] -> [1 2 3 8 9] ...
```

```java
void mergeSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(a, lo, mid);
    mergeSort(a, mid + 1, hi);
    merge(a, lo, mid, hi);
}
void merge(int[] a, int lo, int mid, int hi) {
    int[] tmp = new int[hi - lo + 1];
    int i = lo, j = mid + 1, k = 0;
    while (i <= mid && j <= hi)
        tmp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];   // <= keeps it STABLE
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= hi) tmp[k++] = a[j++];
    System.arraycopy(tmp, 0, a, lo, tmp.length);
}
```

---

## 5. Quick Sort (partition around a pivot)

Pick a **pivot**, **partition** so smaller elements go left and larger go right, then recurse on
each side. Fast in practice (good cache locality, in-place), but **O(n²) worst case** when pivots
are consistently bad (e.g. already-sorted data with a first/last pivot).

```
pivot = 6:
  [3 8 6 2 7 1]  -> partition -> [3 2 1 | 6 | 8 7]
                                  <6        >6
  recurse left [3 2 1] and right [8 7].
```

```java
void quickSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    quickSort(a, lo, p - 1);
    quickSort(a, p + 1, hi);
}
int partition(int[] a, int lo, int hi) {
    int pivot = a[hi];                    // pivot = last element (Lomuto)
    int i = lo - 1;
    for (int j = lo; j < hi; j++) {
        if (a[j] < pivot) { i++; swap(a, i, j); }
    }
    swap(a, i + 1, hi);
    return i + 1;                          // pivot's final position
}
void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

> **Avoiding the O(n²) worst case:** randomize the pivot, or use median-of-three. The recursion
> depth is O(log n) on average (O(n) worst).

🎤 **"When does quicksort hit O(n²)?"** → When partitions are maximally unbalanced (one side empty
every time) — e.g. an already-sorted array with a fixed end pivot.

---

## 6. Non-Comparison Sorts (when O(n) is possible)

- **Counting sort:** count occurrences of each value, then emit in order. O(n + k) where k = value
  range. Use when integers and **k is small** relative to n.
- **Radix sort:** sort by digit, least-significant to most, using a stable sub-sort (counting).
  O(d(n + k)) for d digits. Great for fixed-width integers/strings.
- **Bucket sort:** distribute into buckets, sort each, concatenate. O(n) when data is **uniformly
  distributed**; degrades to O(n²) if everything lands in one bucket.

🎤 **"How can sorting be O(n)?"** → Only by not comparing elements — counting/radix/bucket exploit
the integer/key structure. The O(n log n) bound only applies to comparison sorts.

---

## 7. Stability & When It Matters

A **stable** sort keeps equal elements in their original relative order.

```
   Input:  (Bob,25) (Amy,25) (Cal,30)   sort by age
   Stable: (Bob,25) (Amy,25) (Cal,30)   <- Bob still before Amy
   Unstable might give: (Amy,25) (Bob,25) (Cal,30)
```

**Why it matters:** multi-key sorting (sort by age, then *within* same age keep the previous
name order). Stability lets you sort by secondary key first, then primary key.

---

## 8. What Java's Sorts Use ⭐

| Call | Algorithm | Stable? |
|------|-----------|---------|
| `Arrays.sort(int[])` (primitives) | **Dual-pivot Quicksort** | n/a (no equal-distinct elements) |
| `Arrays.sort(Object[])` | **Timsort** (merge + insertion hybrid) | ✅ Stable |
| `Collections.sort(List)` | **Timsort** | ✅ Stable |
| `list.sort(cmp)` / `stream.sorted()` | **Timsort** | ✅ Stable |

🎤 **"Why does Java use quicksort for primitives but Timsort for objects?"** → Primitives have no
identity, so stability is irrelevant — dual-pivot quicksort is fast and in-place. Objects often
need stable, predictable sorting, and Timsort excels on real-world (partially ordered) data.

⚠️ For objects you provide a `Comparator` (or `Comparable`). Common gotcha: never write
`(a, b) -> a - b` for ints that can be large/negative — it can **overflow**. Use
`Integer.compare(a, b)`.

---

## 9. Sorting as the Hidden First Step

Many problems aren't "sorting problems" but become trivial after sorting:

| Problem | Why sort helps |
|---------|----------------|
| Find duplicates / kth largest | Equal elements become adjacent; or kth = a[n-k]. |
| Merge intervals | Sort by start, then sweep and merge overlaps. |
| Two-sum / 3-sum | Sort, then use two pointers from both ends. |
| Meeting rooms / scheduling | Sort by start or end time, then greedy. |
| "Closest" / "minimum difference" pairs | Sort, compare adjacent elements. |
| Anagram grouping | Sort each word's chars to form a key. |

> If you're stuck and the input order doesn't matter, **try sorting first** — it often exposes the
> structure (adjacency, two-pointer opportunity, greedy order).

---

## 10. Recognition Clues

| Problem says... | Reach for... |
|-----------------|--------------|
| "sorted array", "find X" | **Binary search** |
| "first/last occurrence", "count of X" | **lower/upper bound** binary search |
| "rotated sorted array" | Modified binary search (find sorted half) |
| "minimize the max / maximize the min / smallest feasible" | **Binary search on answer space** |
| "kth largest/smallest" | Sort, or heap, or quickselect |
| "merge overlapping/intervals" | **Sort by start**, then sweep |
| "group / find pairs / closest" | **Sort first**, then two pointers |
| "need stable / multi-key order" | Stable sort (merge / Timsort) |
| "integers in small range, O(n)" | **Counting / radix sort** |

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Binary search prerequisite? **A:** Sorted (or monotonic) data.
2. **Q:** Binary search time complexity? **A:** O(log n).
3. **Q:** Why `lo + (hi-lo)/2`? **A:** Avoids integer overflow vs `(lo+hi)/2`.
4. **Q:** Lower bound returns? **A:** First index where `a[i] >= target` (insertion point).
5. **Q:** Count of a target via bounds? **A:** `upperBound - lowerBound`.
6. **Q:** Rotated array search idea? **A:** One half is sorted — check if target is in it.
7. **Q:** Clue for binary-search-on-answer? **A:** "minimize max / maximize min / smallest valid".
8. **Q:** Lower bound for comparison sorts? **A:** O(n log n) worst case.
9. **Q:** Merge sort time/space? **A:** O(n log n) time, O(n) space.
10. **Q:** Is merge sort stable? **A:** Yes.
11. **Q:** Quicksort average vs worst? **A:** O(n log n) avg, O(n²) worst.
12. **Q:** When quicksort hits O(n²)? **A:** Consistently unbalanced partitions (bad pivots).
13. **Q:** Fix quicksort worst case? **A:** Randomized / median-of-three pivot.
14. **Q:** Is quicksort stable? **A:** No.
15. **Q:** Heap sort space & guarantee? **A:** O(1) in-place, O(n log n) guaranteed.
16. **Q:** Best sort for nearly-sorted small data? **A:** Insertion sort.
17. **Q:** How can a sort be O(n)? **A:** Non-comparison (counting/radix/bucket).
18. **Q:** Counting sort complexity? **A:** O(n + k), k = value range.
19. **Q:** What does "stable" mean? **A:** Equal elements keep original relative order.
20. **Q:** Arrays.sort for primitives uses? **A:** Dual-pivot quicksort.
21. **Q:** Arrays.sort for objects uses? **A:** Timsort (stable).
22. **Q:** Collections.sort uses? **A:** Timsort.
23. **Q:** Why quicksort for primitives, Timsort for objects? **A:** Primitives need no stability; objects often do.
24. **Q:** Comparator overflow gotcha? **A:** Use `Integer.compare`, not `a - b`.
25. **Q:** Sorting helps merge intervals how? **A:** Sort by start, sweep and merge overlaps.
26. **Q:** Two-sum on sorted array? **A:** Two pointers from both ends, O(n).
