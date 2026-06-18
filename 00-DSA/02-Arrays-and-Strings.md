# 02 — Arrays & Strings

> Pattern recognition: arrays/strings are the substrate for most other patterns. Learn to spot *which* technique a problem is begging for.

---

## Array basics & memory layout

An array is a **contiguous block** of memory holding fixed-size elements. Element `i` lives at `base + i * elementSize`, so indexing is `O(1)` arithmetic.

```
int[] a = {10, 20, 30, 40};

index:     0     1     2     3
        +-----+-----+-----+-----+
value:  | 10  | 20  | 30  | 40  |
        +-----+-----+-----+-----+
addr:   1000  1004  1008  1012     (4 bytes each)
        ^base
   a[2] -> 1000 + 2*4 = 1008  (O(1))
```

**Consequences:**
- Random access is `O(1)` (great).
- Insert/delete in the middle shifts everything after it → `O(n)`.
- Contiguity = **cache-friendly** → arrays beat linked lists in practice.

---

## Static vs dynamic arrays

| | Static array (`int[]`) | Dynamic array (`ArrayList`) |
|---|---|---|
| Size | Fixed at creation | Grows automatically |
| Resize | Manual (new array + copy) | Automatic |
| Element type | Primitives or objects | Objects only (autoboxing) |
| Overhead | None | Capacity slack + boxing |

### How ArrayList grows (amortized O(1)) ⭐
When the backing array is full, Java allocates a new array (~1.5× in OpenJDK) and copies elements over.

```
size==cap (FULL)            grow                 copy
[a,b,c]      ->   [_,_,_,_,_(cap=4or5)]   ->   [a,b,c,_,_]   then add d
   O(1) usually          rare O(n) reallocation+copy
```
Total copy work over n adds ≈ 2n ⇒ **amortized O(1) per add**. (See file 01 for the math.)

> Tip: if you know the final size, `new ArrayList<>(expectedSize)` avoids reallocations.

---

## 1D vs 2D arrays

```
2D array int[3][4] (row-major in Java = array of arrays):

         col0 col1 col2 col3
row0  [   1    2    3    4  ]
row1  [   5    6    7    8  ]
row2  [   9   10   11   12  ]

grid[r][c]   neighbors: up(r-1,c) down(r+1,c) left(r,c-1) right(r,c+1)
```

```java
int[][] grid = new int[rows][cols];
int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};   // 4-directional movement
for (int[] d : dirs) {
    int nr = r + d[0], nc = c + d[1];
    if (nr>=0 && nr<rows && nc>=0 && nc<cols) { /* visit */ }
}
```

> In Java a 2D array is an **array of row references**, so rows can have different lengths (jagged) and aren't guaranteed contiguous with each other.

---

## Common operations & complexity

| Operation | Array / ArrayList | Notes |
|---|---|---|
| Access by index | `O(1)` | |
| Update by index | `O(1)` | |
| Search (unsorted) | `O(n)` | Linear scan |
| Search (sorted) | `O(log n)` | Binary search |
| Insert/delete at end | `O(1)` amort. | |
| Insert/delete at middle/front | `O(n)` | Shift elements |
| Iterate | `O(n)` | |

---

## In-place operations

Modify the input using `O(1)` extra space. Big interview points (memory-efficient) and a common follow-up ("can you do it in place?").

```java
// Reverse in place with two pointers
void reverse(int[] a) {
    int i = 0, j = a.length - 1;
    while (i < j) {
        int t = a[i]; a[i] = a[j]; a[j] = t;   // swap
        i++; j--;
    }
}
```
Common in-place patterns: reverse, rotate, partition (Dutch-flag), remove-duplicates with a write pointer, cyclic sort.

---

## ⭐ Prefix Sum

**Idea:** precompute cumulative sums so any **range sum** is answered in `O(1)`.

```
arr:        [ 3,  1,  4,  1,  5,  9 ]
prefix:  [0, 3,  4,  8,  9, 14, 23 ]
            ^P[0]=0 (sentinel)

sum(arr[l..r]) = prefix[r+1] - prefix[l]

e.g. sum of indices 2..4 = P[5] - P[2] = 14 - 4 = 10  (4+1+5) ✓
```

```java
int[] prefix = new int[n + 1];            // build: O(n)
for (int i = 0; i < n; i++)
    prefix[i + 1] = prefix[i] + arr[i];

int rangeSum(int l, int r) {              // query: O(1)
    return prefix[r + 1] - prefix[l];
}
```

**When to reach for prefix sum (recognition clues):**
- "Sum of a subarray", "range sum", **many** range queries on a static array.
- Counting things up to index i (prefix counts).
- Combined with a **HashMap** for "subarray summing to k" (see file 03 ⭐).
- 2D version (integral image) for submatrix sums.

| | Time | Space |
|---|---|---|
| Build | `O(n)` | `O(n)` |
| Each query | `O(1)` | — |

---

## Difference Array (the inverse trick)

For **many range updates** then one final read. To add `val` to all of `arr[l..r]`:

```
diff[l]   += val
diff[r+1] -= val
... apply all updates ...
final[i] = running prefix sum of diff
```

```java
int[] diff = new int[n + 1];
void rangeAdd(int l, int r, int val) {     // O(1) per update
    diff[l] += val;
    if (r + 1 < diff.length) diff[r + 1] -= val;
}
int[] build() {                            // O(n) once at the end
    int[] res = new int[n];
    res[0] = diff[0];
    for (int i = 1; i < n; i++) res[i] = res[i-1] + diff[i];
    return res;
}
```
Clue: "apply Q range increments, then report the array" → difference array (`O(n+Q)` vs naive `O(n·Q)`).

---

## Kadane's Algorithm — maximum subarray (teaching example)

**Problem:** largest sum of a contiguous subarray.

**Key insight:** at each index, either *extend* the previous best subarray or *start fresh* here.

```
nums:     [-2, 1, -3, 4, -1, 2, 1, -5, 4]
cur:       -2  1  -2  4   3  5  6   1  5
best:      -2  1   1  4   4  5  6   6  6   -> answer 6  (subarray [4,-1,2,1])
                                    ^
       cur = max(num, cur + num)  -> "restart vs extend"
```

```java
int maxSubArray(int[] nums) {
    int cur = nums[0], best = nums[0];
    for (int i = 1; i < nums.length; i++) {
        cur = Math.max(nums[i], cur + nums[i]);  // extend or restart
        best = Math.max(best, cur);
    }
    return best;                                  // O(n) time, O(1) space
}
```

> Kadane is the canonical "local optimum → global optimum" DP. Recognition clue: **"maximum/minimum contiguous subarray"**.

---

## String fundamentals in Java

### Immutability ⭐
`String` is **immutable** — every "modification" creates a new object.

```java
String s = "ab";
s += "c";   // allocates a NEW string "abc"; old "ab" is garbage
```
Building a string in a loop with `+` is `O(n²)` (each concat copies the whole prefix). **Use `StringBuilder`.**

```java
StringBuilder sb = new StringBuilder();
for (char c : chars) sb.append(c);    // amortized O(1) per append
String result = sb.toString();        // O(n) total
```

### `char[]` for in-place string work
Strings can't be edited in place; convert to `char[]`.
```java
char[] arr = s.toCharArray();
// ... mutate arr in place (reverse, swap) ...
String back = new String(arr);
```

| Type | Mutable? | Use when |
|---|---|---|
| `String` | No | Fixed text, keys, returns |
| `StringBuilder` | Yes | Building/modifying repeatedly (single-thread) |
| `char[]` | Yes | In-place index-level manipulation |

---

## Common string techniques

### Frequency counting
For lowercase letters, an `int[26]` is faster and lighter than a HashMap.
```java
int[] freq = new int[26];
for (char c : s.toCharArray()) freq[c - 'a']++;
```
Use a `HashMap<Character,Integer>` for unicode / arbitrary characters.

### Anagram check
Two strings are anagrams iff they have the **same character counts**.
```java
boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    int[] f = new int[26];
    for (char c : a.toCharArray()) f[c - 'a']++;
    for (char c : b.toCharArray()) if (--f[c - 'a'] < 0) return false;
    return true;                                    // O(n)
}
```
Sorting both (`O(n log n)`) also works but is slower. Grouping anagrams → use a **sorted string or count-string as a HashMap key** (file 03).

### Palindrome check (two pointers)
```java
boolean isPalindrome(String s) {
    int i = 0, j = s.length() - 1;
    while (i < j)
        if (s.charAt(i++) != s.charAt(j--)) return false;
    return true;                                    // O(n) time, O(1) space
}
```

---

## ⭐ Subarray vs Subsequence vs Substring

A frequent point of confusion — define it crisply in interviews.

```
Array: [a, b, c, d]

SUBARRAY    = contiguous slice            -> [b, c]          ✓   [b, d] ✗
SUBSEQUENCE = keep order, may skip        -> [a, c, d]       ✓   [c, a] ✗
SUBSTRING   = contiguous slice of STRING  -> "bc"  (= subarray for strings)
```

| Term | Contiguous? | Order kept? | Count for size n |
|---|---|---|---|
| Subarray / Substring | **Yes** | Yes | `O(n²)` |
| Subsequence | No (can skip) | Yes | `2ⁿ` |

> Word choice signals the technique: **"subarray/substring"** → sliding window / prefix sum / two-pointer. **"subsequence"** → usually DP (LIS, LCS) or greedy.

---

## ⭐ When an array/string problem signals another pattern

Train your eye on these cues:

| Clue in the problem | Reach for |
|---|---|
| Sorted array, find pair/triplet, move toward middle | **Two pointers** |
| "Contiguous subarray/substring with property X", window grows/shrinks | **Sliding window** |
| "Sum of subarray = k", "count subarrays", range sums | **Prefix sum (+ HashMap)** |
| "Has duplicate", "seen before", "frequency", "complement (Two Sum)" | **Hashing** (file 03) |
| Many range updates, then read | **Difference array** |
| "Max/min contiguous subarray sum" | **Kadane** |
| "Next greater/smaller element", "nearest" | **Monotonic stack** |
| "k-th largest", "top k" | **Heap / PriorityQueue** |
| Sorted + "find/insert position" / "minimize the max" | **Binary search (incl. on answer)** |
| In-place, O(1) space requested | Two pointers / cyclic sort / write-pointer |

### Two-pointer vs sliding window (quick distinction)
- **Two pointers:** often start at both ends moving inward (sorted-pair, palindrome, partition).
- **Sliding window:** both pointers move forward; you maintain a contiguous window and expand/shrink based on a condition (longest substring without repeats, min window, subarray sum ≥ target).

```
Two pointers (converging):   L ->        <- R
Sliding window (same dir):   [ L .... R ]  grow R, shrink L when invalid
```

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Why is array indexing O(1)? **A:** Address = base + i·elementSize, pure arithmetic.
2. **Q:** Why insert in the middle of an array is O(n)? **A:** All later elements shift by one.
3. **Q:** Why are arrays faster than linked lists in practice? **A:** Contiguous memory → cache locality.
4. **Q:** How does ArrayList grow and what's add's cost? **A:** ~1.5× reallocation + copy; amortized `O(1)`.
5. **Q:** Is a Java 2D array contiguous? **A:** No — it's an array of row references (can be jagged).
6. **Q:** Prefix sum build vs query cost? **A:** Build `O(n)`, each range query `O(1)`.
7. **Q:** Range sum formula with prefix array? **A:** `prefix[r+1] - prefix[l]`.
8. **Q:** When use a difference array? **A:** Many range updates, single final read → `O(n+Q)`.
9. **Q:** What does Kadane's solve and how? **A:** Max contiguous subarray; `cur = max(num, cur+num)`.
10. **Q:** Kadane's complexity? **A:** `O(n)` time, `O(1)` space.
11. **Q:** Why is String immutable a perf concern? **A:** `+` in a loop is `O(n²)`; use StringBuilder.
12. **Q:** Cost of StringBuilder.append over n chars? **A:** Amortized `O(1)` each, `O(n)` total.
13. **Q:** How to edit a string in place? **A:** Convert to `char[]`, mutate, `new String(arr)`.
14. **Q:** Fastest anagram check? **A:** Count chars in `int[26]`, `O(n)`; beats sorting `O(n log n)`.
15. **Q:** int[26] vs HashMap for frequency? **A:** int[26] for lowercase letters; HashMap for arbitrary/unicode chars.
16. **Q:** Palindrome check space? **A:** `O(1)` with two pointers.
17. **Q:** Subarray vs subsequence? **A:** Subarray is contiguous; subsequence keeps order but may skip.
18. **Q:** Subarray vs substring? **A:** Same idea — substring is a contiguous slice of a string.
19. **Q:** How many subarrays of size n? **A:** `O(n²)`. Subsequences? `2ⁿ`.
20. **Q:** "Subsequence" usually signals what technique? **A:** Dynamic programming (LIS/LCS).
21. **Q:** Sorted array + find a pair → technique? **A:** Two pointers.
22. **Q:** "Longest substring without repeats" → technique? **A:** Sliding window (+ set/map).
23. **Q:** "Count subarrays summing to k" → technique? **A:** Prefix sum + HashMap.
24. **Q:** Two pointers vs sliding window? **A:** Two pointers often converge from ends; sliding window grows/shrinks a same-direction window.
25. **Q:** In-place reverse technique? **A:** Two pointers swapping inward, `O(1)` space.
