# 04 — Two Pointers & Sliding Window ⭐⭐

> The two most-asked array/string patterns. Master the **recognition clues** and you'll
> classify ~40% of array/string interview problems on sight. This file is about *when*
> to reach for each, and *why* they work.

---

## TL;DR — Which Pattern?

```
Is the input an array or string?
        │
        ├── Asked for a PAIR / TRIPLET / "in-place" / palindrome,
        │   and array is SORTED (or you can sort it) ............  TWO POINTERS (opposite ends)
        │
        ├── Asked to find a cycle / middle / detect meeting point,
        │   process in one pass with two speeds ................  TWO POINTERS (fast/slow)
        │
        ├── Asked for a CONTIGUOUS subarray / substring with some
        │   property ("longest", "shortest", "at most K", "sum=") .  SLIDING WINDOW
        │
        └── Asked for a fixed-length window ("size k", "every k") .  SLIDING WINDOW (fixed)
```

Key distinction:
- **Two pointers** = two indices that move toward each other or at different speeds. Usually O(1) extra space.
- **Sliding window** = a *special case* of two pointers where both move the **same direction** and the region *between* them (the window) is what you care about.

---

# PART 1 — TWO POINTERS

## The Idea

Instead of nested loops (O(n²)) that re-check the same elements, you keep **two indices**
and move them intelligently so each element is visited a constant number of times → **O(n)**.

The trick is having an **invariant** that tells you *which* pointer to move next.

---

## Variation A — Opposite Ends Converging ⭐

Pointers start at both ends and move toward the center.

```
  index:   0   1   2   3   4   5   6
  value:  [1,  3,  5,  6,  8, 11, 15]
           ↑                       ↑
          left                   right
```

You decide which pointer to move based on a comparison. They meet in the middle → O(n).

**WHY it works (sorted two-sum):** if `arr[left] + arr[right]` is too small, the only way to
*increase* the sum is to move `left` rightward (bigger number). If too big, move `right`
leftward. You never miss a valid pair because you only discard options that *can't* work.

### Recognition clues
- Array is **sorted** (or sorting first is allowed / cheap).
- "Find a **pair** / **triplet** / **4-sum** that sums to target."
- **Palindrome** check / valid palindrome.
- "Reverse **in place**", "move elements in place", partition.
- "Container with most water" / "trapping rain water" style area problems.

### Template — Sorted Two-Sum
```java
// Returns indices (1-based) of two numbers that add up to target. Array is sorted.
int[] twoSumSorted(int[] a, int target) {
    int left = 0, right = a.length - 1;
    while (left < right) {
        int sum = a[left] + a[right];
        if (sum == target)      return new int[]{left + 1, right + 1};
        else if (sum < target)  left++;   // need a bigger sum
        else                    right--;  // need a smaller sum
    }
    return new int[]{-1, -1};
}
```

### Template — Valid Palindrome
```java
boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) return false;
        left++;
        right--;
    }
    return true;
}
```

### Classic — 3-Sum (sort + fix one + two pointers) ⭐
```java
// All unique triplets that sum to 0.
List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);                       // O(n log n)
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;   // skip dup for the fixed element
        int left = i + 1, right = nums.length - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum < 0)       left++;
            else if (sum > 0)  right--;
            else {
                res.add(Arrays.asList(nums[i], nums[left], nums[right]));
                left++; right--;
                while (left < right && nums[left] == nums[left - 1])  left++;   // skip dups
                while (left < right && nums[right] == nums[right + 1]) right--;
            }
        }
    }
    return res;
}
```
> 🎤 **Why O(n²) and not O(n³)?** The outer loop fixes one number (n times); the inner two-pointer
> scan is O(n). So n × n = O(n²), beating the brute-force triple loop.

### Classic — Container With Most Water ⭐
```java
// Heights are vertical lines; find the pair that traps the most water.
int maxArea(int[] h) {
    int left = 0, right = h.length - 1, best = 0;
    while (left < right) {
        int area = Math.min(h[left], h[right]) * (right - left);
        best = Math.max(best, area);
        // Move the SHORTER wall: it's the bottleneck; moving the taller one
        // can only shrink width without raising the limiting height.
        if (h[left] < h[right]) left++;
        else                    right--;
    }
    return best;
}
```
> 🎤 **Why move the shorter line?** Area is bounded by `min(left,right) * width`. Moving the taller
> wall keeps the same `min` but reduces width → strictly worse. Moving the shorter wall is the only
> move that *might* improve the answer.

---

## Variation B — Same Direction (read/write, dedup) ⭐

Two pointers move the **same way**: a **slow** "write" pointer and a **fast** "read" pointer.
Great for **in-place** array compaction.

```
  remove duplicates from sorted [1,1,2,2,3]:

  read →  scans every element
  write → only advances when it finds a NEW value

  [1, 1, 2, 2, 3]
   ↑w
   ↑r
```

### Template — Remove Duplicates from Sorted Array (in place)
```java
int removeDuplicates(int[] a) {
    if (a.length == 0) return 0;
    int write = 1;                          // a[0] is always kept
    for (int read = 1; read < a.length; read++) {
        if (a[read] != a[write - 1]) {      // found a new value
            a[write] = a[read];
            write++;
        }
    }
    return write;                           // new length
}
```

### Template — Reverse an Array In Place
```java
void reverse(int[] a) {
    int left = 0, right = a.length - 1;
    while (left < right) {
        int tmp = a[left]; a[left] = a[right]; a[right] = tmp;
        left++; right--;
    }
}
```

---

## Variation C — Fast & Slow (cycle / midpoint)

Two pointers, **different speeds** (e.g., fast moves 2, slow moves 1). Used heavily on
**linked lists** (see file 06) but the *concept* is a two-pointer technique: cycle detection
(Floyd's), finding the middle, and detecting "they meet" conditions.

```
slow: •→•→•→•
fast: •→→•→→•   (laps the slow pointer if there's a cycle)
```
Detailed templates live in **06-Linked-List.md**.

---

## Two Pointers — Complexity Summary

| Problem                      | Time       | Space | Notes                         |
|------------------------------|------------|-------|-------------------------------|
| Sorted two-sum               | O(n)       | O(1)  | array must be sorted          |
| 3-sum                        | O(n²)      | O(1)* | *excludes output / sort space |
| Palindrome check             | O(n)       | O(1)  |                               |
| Remove duplicates (in place) | O(n)       | O(1)  | read/write pointers           |
| Container with most water    | O(n)       | O(1)  |                               |
| Reverse in place             | O(n)       | O(1)  |                               |

---

# PART 2 — SLIDING WINDOW

## The Idea

A **window** is a contiguous range `[left, right]`. You **expand** `right` to grow the window
and **shrink** `left` to satisfy a constraint. Each index enters and leaves the window at most
once → **O(n)** total, even though it *looks* like a nested loop.

> WHY it beats brute force: brute force re-examines every subarray (O(n²) or O(n³)). The window
> *reuses* the previous computation — when you slide, you only add the new element and remove the
> old one, instead of recomputing from scratch.

---

## Fixed-Size vs Variable-Size

| Type             | Window size      | When                                        |
|------------------|------------------|---------------------------------------------|
| **Fixed**        | constant `k`     | "subarray of size k", "every k elements"    |
| **Variable**     | grows/shrinks    | "longest/shortest ... such that <condition>"|

---

## Fixed-Size Window

```
k = 3, array = [2, 1, 5, 1, 3, 2]

window 1: [2 1 5] 1 3 2      sum = 8
window 2:  2[1 5 1]3 2       sum = 7   (subtract 2, add 1)
window 3:  2 1[5 1 3]2       sum = 9   (subtract 1, add 3)  ← max
window 4:  2 1 5[1 3 2]      sum = 6
```
You **slide** by subtracting the element leaving and adding the one entering — O(1) per slide.

### Template — Max Sum Subarray of Size K
```java
int maxSumK(int[] a, int k) {
    int sum = 0;
    for (int i = 0; i < k; i++) sum += a[i];     // first window
    int best = sum;
    for (int right = k; right < a.length; right++) {
        sum += a[right] - a[right - k];          // add new, drop old
        best = Math.max(best, sum);
    }
    return best;
}
```

---

## Variable-Size Window — The Expand/Shrink Template ⭐

This is the one to memorize cold.

```
expand right →                       shrink left ←
┌─────────────────────────────────────────────────┐
│  for each right:                                 │
│     add a[right] to the window state             │
│     while (window is INVALID / violates rule):   │
│         remove a[left] from the window state     │
│         left++                                   │
│     update answer using current window [left,right]│
└─────────────────────────────────────────────────┘
```

ASCII of the window moving (longest substring without repeat, "abcabcbb"):
```
a b c a b c b b
[a]                  set={a}            len 1
[a b]                set={a,b}          len 2
[a b c]              set={a,b,c}        len 3  ← best so far
[a b c a]   dup 'a'! → shrink from left
  [b c a]            set={b,c,a}        len 3
  [b c a b] dup 'b'! → shrink
    [c a b]          set={c,a,b}        len 3
...
```

### Template — Longest Substring Without Repeating Characters ⭐
```java
int lengthOfLongestSubstring(String s) {
    Set<Character> window = new HashSet<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        while (window.contains(c)) {          // window invalid → shrink
            window.remove(s.charAt(left));
            left++;
        }
        window.add(c);
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```
> Sliding window + **HashSet/HashMap** is the bread-and-butter combo: the map tracks *what's
> inside the window* (counts or last-seen index) so you can validate/shrink in O(1).

### Template — Minimum Window Substring ⭐⭐ (hard, classic)
```java
// Smallest substring of s containing all chars of t (with multiplicity).
String minWindow(String s, String t) {
    if (s.length() < t.length()) return "";
    Map<Character, Integer> need = new HashMap<>();
    for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);

    int required = need.size();   // distinct chars still to satisfy
    int formed = 0;               // distinct chars currently satisfied
    Map<Character, Integer> window = new HashMap<>();

    int left = 0, bestLen = Integer.MAX_VALUE, bestL = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        window.merge(c, 1, Integer::sum);
        if (need.containsKey(c) && window.get(c).intValue() == need.get(c).intValue())
            formed++;

        // window is VALID → try to shrink for a smaller answer
        while (formed == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestL = left;
            }
            char lc = s.charAt(left);
            window.merge(lc, -1, Integer::sum);
            if (need.containsKey(lc) && window.get(lc) < need.get(lc))
                formed--;        // lost a required char → window invalid again
            left++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestL, bestL + bestLen);
}
```

### Recognition clues for Sliding Window
- "**Contiguous** subarray / substring" (NOT subsequence — subsequence ≠ window).
- "**Longest** / **shortest** / **maximum** / **minimum**" subarray with some property.
- "At most **K** distinct", "exactly K", "no repeats", "sum ≥ / = target".
- The constraint is **monotonic**: growing the window only makes it "more invalid" in one
  direction (so shrinking is the cure). If it's not monotonic, plain sliding window may not apply.

### "At most K" → "exactly K" trick ⭐
`exactly(K) = atMost(K) - atMost(K-1)`. Many "exactly K distinct" problems are far easier
solved as two "at most" windows.

---

## Two Pointers vs Sliding Window — Decision Recap

| Ask yourself                                   | Likely pattern              |
|------------------------------------------------|-----------------------------|
| Sorted array + pair/triplet/sum?               | Two pointers (opposite ends)|
| In-place dedup / partition / reverse?          | Two pointers (same dir.)    |
| Cycle / middle / kth-from-end on a list?       | Fast & slow pointers        |
| Contiguous subarray/substring + min/max/atMostK? | Sliding window            |
| Fixed length k subarray?                       | Sliding window (fixed)      |
| Subsequence (non-contiguous)?                  | NOT a window — usually DP/greedy |

> ⚠️ Pitfall: **subsequence ≠ subarray**. Windows require *contiguous* elements. If order is kept
> but gaps are allowed, it's a subsequence problem (DP territory), not sliding window.

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Core requirement for the opposite-ends two-pointer two-sum?
   **A:** The array must be **sorted** — that's what makes "move left up / right down" valid.

2. **Q:** Time complexity of converging two pointers over n elements?
   **A:** O(n) — each pointer moves at most n times total.

3. **Q:** Why move the shorter wall in container-with-most-water?
   **A:** Height is bounded by the shorter wall; moving the taller one can't raise the limit and shrinks width.

4. **Q:** 3-sum complexity and why?
   **A:** O(n²): fix one element (n) × inner two-pointer scan (n). Sorting is O(n log n), dominated.

5. **Q:** How do you avoid duplicate triplets in 3-sum?
   **A:** Skip equal values for the fixed index, and skip equal values for left/right after recording a hit.

6. **Q:** What are the two pointers in in-place dedup called and what do they do?
   **A:** **read** (scans all) and **write** (advances only on a new value).

7. **Q:** Sliding window vs nested loops — why is it O(n)?
   **A:** Each index enters and leaves the window at most once; total work is amortized linear.

8. **Q:** Fixed vs variable window — keyword tell?
   **A:** "size k / every k" → fixed; "longest/shortest/at most K" → variable.

9. **Q:** The variable-window template skeleton?
   **A:** Expand `right`; `while` window invalid, shrink `left`; then update the answer.

10. **Q:** Most common data structure paired with sliding window?
    **A:** HashMap/HashSet — tracks what's currently inside the window (counts / last index).

11. **Q:** Longest-substring-without-repeats: what triggers the shrink?
    **A:** The new character already being in the window set (a duplicate).

12. **Q:** In min-window-substring, what do `required` and `formed` track?
    **A:** `required` = distinct chars needed; `formed` = distinct chars currently fully satisfied.

13. **Q:** When do you shrink in min-window-substring?
    **A:** While the window is **valid** (`formed == required`) — to find the smallest valid window.

14. **Q:** Subarray vs subsequence — which suits sliding window?
    **A:** Subarray (contiguous). Subsequence is usually DP.

15. **Q:** Trick for "exactly K distinct"?
    **A:** `atMost(K) - atMost(K-1)`.

16. **Q:** Space complexity of two-pointer reverse / dedup?
    **A:** O(1) — done in place.

17. **Q:** Fast/slow pointers solve which classic problems?
    **A:** Cycle detection (Floyd's), finding the middle, nth-from-end.

18. **Q:** Why can't plain sliding window handle every subarray-sum problem?
    **A:** It needs a monotonic constraint; with negatives, "sum = k" needs prefix-sum + hashmap instead.

19. **Q:** Recognition clue that screams "sliding window"?
    **A:** "Contiguous subarray/substring" + an optimization word (longest/shortest/max/min) or "at most K".

20. **Q:** Recognition clue that screams "two pointers (opposite ends)"?
    **A:** "Sorted" + "pair/triplet" or "palindrome" or "in-place".
