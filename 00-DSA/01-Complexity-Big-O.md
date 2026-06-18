# 01 — Complexity & Big-O

> Theory + recognition prep. Goal: look at a problem, estimate the budget, and pick the right technique **before** writing code.

---

## Why complexity matters

You can't run every input on your laptop. Big-O lets you reason about **how an algorithm scales** as input `n` grows, independent of hardware, language, or constant factors.

In interviews, complexity is the *first* thing you discuss after understanding the problem. It also tells you what technique is even allowed (see the constraints table below).

```
time
 ^
 |                                        O(2^n)
 |                               O(n^2)  /
 |                          .          /
 |                     .             /
 |                .   O(n log n)   _/
 |            .      ____________ /  O(n)
 |        .   ______/
 |    .__/______________________________ O(log n)
 |__/__________________________________  O(1)
 +-------------------------------------> n
```

---

## Big-O vs Big-Θ vs Big-Ω (kept simple)

| Notation | Bounds | Plain meaning |
|---|---|---|
| **Big-O** `O(f)` | Upper bound | "Grows **no faster** than f" → worst case |
| **Big-Ω** `Ω(f)` | Lower bound | "Grows **at least** as fast as f" → best case floor |
| **Big-Θ** `Θ(f)` | Tight bound | "Grows **exactly** like f" (O and Ω match) |

- In practice, interviewers say "Big-O" but usually **mean Θ of the worst case**.
- Example: linear search is `O(n)` worst, `Ω(1)` best (found at index 0), `Θ(n)` if you describe the worst case.

**Rules of thumb when simplifying:**
- Drop constants: `O(2n)` → `O(n)`, `O(n/2)` → `O(n)`.
- Drop lower-order terms: `O(n² + n)` → `O(n²)`.
- Different inputs = different variables: two loops over arrays of size `a` and `b` → `O(a + b)`, **not** `O(n)`.

---

## How to calculate time complexity

### Single loop → O(n)
```java
for (int i = 0; i < n; i++) {   // runs n times
    sum += arr[i];              // O(1) work
}                               // total O(n)
```

### Nested loops → multiply
```java
for (int i = 0; i < n; i++)        // n
    for (int j = 0; j < n; j++)    //   * n
        doWork();                  // => O(n^2)
```

### Loops that shrink/grow non-linearly
```java
for (int i = 1; i < n; i *= 2)   // i doubles: 1,2,4,8...  => O(log n)
    doWork();
```
Index multiplied/divided by a constant each step ⇒ logarithmic.

### Triangular loops → still O(n²)
```java
for (int i = 0; i < n; i++)
    for (int j = i; j < n; j++)   // n + (n-1) + ... + 1 = n(n+1)/2
        doWork();                 // => O(n^2)  (constant 1/2 dropped)
```

### Sequential blocks → add, then keep the max
```
O(n) block  +  O(n^2) block  =  O(n + n^2)  =  O(n^2)
```

### Recursion → recurrence relations

Write the cost as `T(n) = (recursive calls) + (work per call)`.

```java
int fib(int n) {                 // T(n) = T(n-1) + T(n-2) + O(1)
    if (n < 2) return n;         // => roughly O(2^n)  (exponential)
    return fib(n-1) + fib(n-2);
}
```

```java
// Binary search: one call on half the data
T(n) = T(n/2) + O(1)   =>   O(log n)
```

```java
// Merge sort: two halves + linear merge
T(n) = 2T(n/2) + O(n)  =>   O(n log n)
```

### Master Theorem (the simple version)

For `T(n) = a·T(n/b) + O(n^d)` where `a ≥ 1`, `b > 1`:

```
Compare d  vs  log_b(a):

  d  >  log_b a   ->  T(n) = O(n^d)            (work dominated by top level)
  d  == log_b a   ->  T(n) = O(n^d · log n)
  d  <  log_b a   ->  T(n) = O(n^(log_b a))    (work dominated by leaves)
```

| Algorithm | a | b | d | log_b a | Result |
|---|---|---|---|---|---|
| Binary search | 1 | 2 | 0 | 0 | `O(log n)` (d==log) |
| Merge sort | 2 | 2 | 1 | 1 | `O(n log n)` (d==log) |
| Binary tree traversal | 2 | 2 | 0 | 1 | `O(n)` (d<log) |
| Karatsuba mult | 3 | 2 | 1 | ~1.58 | `O(n^1.58)` (d<log) |

---

## Common complexity classes

| Class | Name | Example | Feel |
|---|---|---|---|
| `O(1)` | Constant | HashMap.get, array index | Instant |
| `O(log n)` | Logarithmic | Binary search, balanced BST op | Halving the search space |
| `O(n)` | Linear | Single pass / scan | Touch each element once |
| `O(n log n)` | Linearithmic | Merge/heap sort, sort-then-scan | The "good sort" wall |
| `O(n²)` | Quadratic | Nested loops, naive pair check | All pairs |
| `O(n³)` | Cubic | Floyd-Warshall, naive matrix mult | All triples |
| `O(2ⁿ)` | Exponential | Subsets, naive recursion | Try every yes/no choice |
| `O(n!)` | Factorial | Permutations, brute-force TSP | Try every ordering |

```
Growth at n = 20:
 O(1)        = 1
 O(log n)    ~ 4
 O(n)        = 20
 O(n log n)  ~ 86
 O(n^2)      = 400
 O(2^n)      = 1,048,576
 O(n!)       = 2,432,902,008,176,640,000   (!)
```

⭐ **Sorting is the default upgrade**: if a brute force is `O(n²)`, ask "would sorting first (`O(n log n)`) unlock a linear pass?"

---

## Space complexity

Counts **extra** memory beyond the input (auxiliary space).

| Pattern | Space |
|---|---|
| Few variables / in-place swaps | `O(1)` |
| Copy of the array, a hashmap of all elements | `O(n)` |
| 2D DP table `n×m` | `O(n·m)` |
| **Recursion stack** depth `d` | `O(d)` |

### Recursion stack space (easy to forget) ⭐
Each unfinished recursive call sits on the call stack.

```java
int sum(int[] a, int i) {            // depth = n  => O(n) stack space
    if (i == a.length) return 0;
    return a[i] + sum(a, i + 1);
}
```
- Linear recursion (factorial, list traversal): `O(n)` stack.
- Balanced binary recursion (merge sort, tree of height log n): `O(log n)` stack.
- Skewed tree / fib-style: up to `O(n)` stack.

> A loop using `O(1)` data is `O(1)` space; the same logic written recursively may be `O(n)` space. Mention this trade-off.

---

## Best / Worst / Average case

| Case | Question it answers |
|---|---|
| **Best** (Ω) | Luckiest input |
| **Worst** (O) | Adversarial input — what you usually quote |
| **Average** | Expected over random inputs |

Classic example — **QuickSort**:

| Case | Time | Why |
|---|---|---|
| Best/Average | `O(n log n)` | Pivots split roughly in half |
| Worst | `O(n²)` | Already-sorted + bad pivot ⇒ partitions of size 1 and n-1 |

**HashMap** lookup: average `O(1)`, worst `O(n)` (all keys collide into one bucket; Java mitigates with treeified buckets → `O(log n)`).

---

## Amortized analysis

When **most** operations are cheap and a **rare** one is expensive, amortized cost = average per operation over a sequence.

### Dynamic array / ArrayList resizing ⭐
`ArrayList.add` is usually `O(1)`. When full, it allocates a bigger array (Java grows ~1.5×) and copies everything — that single add is `O(n)`.

```
add ... add ... add (FULL) -> allocate 1.5x, copy n -> add ...
 O(1)     O(1)    O(1)         O(n) (rare)            O(1)
```

Over `n` adds the total copy work is `n + 1.5n + 2.25n... ≈ 2n` ⇒ **amortized O(1) per add**.

> Don't confuse amortized `O(1)` (true average) with average-case `O(1)` (probabilistic). ArrayList.add is *amortized*; HashMap.get is *average-case*.

---

## ⭐ Input constraints → required complexity → likely technique

The single most useful interview table. Given `n`, what fits in ~1 second (~10⁸ simple ops)?

| `n` (input size) | Allowed complexity | Likely technique |
|---|---|---|
| `n ≤ 10–12` | `O(n!)` / `O(2ⁿ · n)` | Permutations, brute-force backtracking, bitmask DP |
| `n ≤ 20–25` | `O(2ⁿ)` | Subsets, meet-in-the-middle, bitmask |
| `n ≤ 100` | `O(n³)` | Floyd-Warshall, 3 nested loops, interval DP |
| `n ≤ 1,000` | `O(n²)` | Nested loops, basic DP, all-pairs |
| `n ≤ 10⁵` | `O(n log n)` | Sorting, heap, binary search, divide & conquer |
| `n ≤ 10⁶–10⁷` | `O(n)` or `O(n log n)` | Single pass, two-pointer, sliding window, prefix sum, hashing |
| `n ≥ 10⁸` or huge range | `O(log n)` / `O(1)` | Binary search on answer, math/closed form |

> Reverse-engineer from constraints: `n = 10⁵` basically rules out `O(n²)` (10¹⁰ ops) ⇒ the intended answer is `O(n log n)` or better. **Read the constraints first.**

---

## ⭐ Java Collections — complexity cheat sheet

(Average case unless noted. n = number of elements.)

| Structure | Access/Get | Search/Contains | Insert | Delete | Notes |
|---|---|---|---|---|---|
| **`ArrayList`** | `O(1)` index | `O(n)` | `O(1)` amort. (end), `O(n)` mid | `O(n)` | Resizes ~1.5×; cache-friendly |
| **`LinkedList`** | `O(n)` | `O(n)` | `O(1)` at ends, `O(n)` by index | `O(1)` w/ iterator, `O(n)` by index | Doubly-linked; Deque |
| **`HashMap`** | — | `O(1)` avg, `O(n)`→`O(log n)` worst | `O(1)` avg | `O(1)` avg | Unordered; treeifies buckets |
| **`LinkedHashMap`** | — | `O(1)` avg | `O(1)` avg | `O(1)` avg | Maintains insertion order |
| **`TreeMap`** | — | `O(log n)` | `O(log n)` | `O(log n)` | Sorted (Red-Black tree); range queries |
| **`HashSet`** | — | `O(1)` avg | `O(1)` avg | `O(1)` avg | Backed by HashMap |
| **`TreeSet`** | — | `O(log n)` | `O(log n)` | `O(log n)` | Sorted; floor/ceiling/higher/lower |
| **`PriorityQueue`** | `O(1)` peek | `O(n)` contains | `O(log n)` offer | `O(log n)` poll | Binary heap; **not** sorted iteration |
| **`ArrayDeque`** | — | `O(n)` | `O(1)` push/pop ends | `O(1)` ends | Best stack/queue; no nulls |

**Recognition shortcuts:**
- Need **fast lookup by key** → `HashMap`.
- Need **sorted keys / range / floor-ceiling** → `TreeMap`/`TreeSet`.
- Need **insertion order preserved** → `LinkedHashMap`.
- Need **min/max repeatedly** → `PriorityQueue`.
- Need **stack or queue** → `ArrayDeque` (faster than `Stack`/`LinkedList`).

---

## 🎤 Worked example: estimate before coding

> "Given an array of `n ≤ 2·10⁵` integers, count pairs that sum to a target."

- `n = 2·10⁵` ⇒ `O(n²)` = 4·10¹⁰ → **too slow**.
- Allowed budget points to `O(n log n)` or `O(n)`.
- `O(n)` with a HashMap (complement lookup) ⇒ that's the intended solution.

The constraint *told you* hashing was the move before you wrote a line.

---

## ⚡ Rapid-Fire Q&A

1. **Q:** What does Big-O describe? **A:** An upper bound on growth — the worst-case scaling.
2. **Q:** Difference between O and Θ? **A:** O is an upper bound; Θ is a tight (matching upper+lower) bound.
3. **Q:** Simplify `O(3n² + 5n + 100)`. **A:** `O(n²)` — drop constants and lower-order terms.
4. **Q:** Two separate loops, sizes a and b — complexity? **A:** `O(a + b)`, not `O(n)`.
5. **Q:** Loop with `i *= 2` — complexity? **A:** `O(log n)`.
6. **Q:** Recurrence for merge sort? **A:** `T(n) = 2T(n/2) + O(n)` ⇒ `O(n log n)`.
7. **Q:** Master Theorem for `T(n)=2T(n/2)+O(1)`? **A:** d=0 < log₂2=1 ⇒ `O(n)`.
8. **Q:** Time of naive recursive Fibonacci? **A:** `O(2ⁿ)`.
9. **Q:** Why is `O(n log n)` significant? **A:** It's the lower bound for comparison-based sorting; the practical "fast" wall.
10. **Q:** Amortized vs average-case? **A:** Amortized = guaranteed average over a sequence (ArrayList.add); average = probabilistic over random inputs (HashMap.get).
11. **Q:** Why is ArrayList.add amortized O(1)? **A:** Doubling/1.5× growth makes total copy work ~2n over n adds.
12. **Q:** Space of balanced binary recursion? **A:** `O(log n)` stack (depth = tree height).
13. **Q:** Does an in-place loop add space? **A:** No — `O(1)` auxiliary; the recursive version might be `O(n)`.
14. **Q:** QuickSort worst case and trigger? **A:** `O(n²)`, on sorted input with poor pivot choice.
15. **Q:** HashMap worst-case lookup in Java? **A:** `O(log n)` due to treeified buckets (was `O(n)`).
16. **Q:** `n ≤ 20` hints at what? **A:** `O(2ⁿ)` — subsets/bitmask.
17. **Q:** `n ≤ 1000` allows what? **A:** `O(n²)`.
18. **Q:** `n = 10⁵` rules out what? **A:** `O(n²)` (≈10¹⁰ ops); aim for `O(n log n)`.
19. **Q:** Get by index: ArrayList vs LinkedList? **A:** ArrayList `O(1)`, LinkedList `O(n)`.
20. **Q:** Which collection for sorted keys + range queries? **A:** `TreeMap`/`TreeSet` (`O(log n)`).
21. **Q:** Best structure for repeated min/max? **A:** `PriorityQueue` (heap), `O(log n)` push/pop.
22. **Q:** PriorityQueue.contains complexity? **A:** `O(n)` — it's a heap, not a search tree.
23. **Q:** Fastest stack/queue in Java? **A:** `ArrayDeque`.
24. **Q:** Triangular nested loop `for j=i..n` — complexity? **A:** `O(n²)` (sum = n(n+1)/2).
