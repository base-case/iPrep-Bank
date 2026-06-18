# 12 — Dynamic Programming ⭐⭐

> The scariest topic — but it's a *recipe*, not magic. Once you internalize the
> 5-step framework below, 80% of DP problems become mechanical.

---

## 1. What is Dynamic Programming?

DP = **recursion + remembering answers you already computed**.

It applies when a problem has **two** properties at the same time:

### A. Optimal Substructure
> The optimal answer to the big problem is built from optimal answers to
> smaller sub-problems.

```
            Best(n)
           /   |   \
     Best(a) Best(b) Best(c)     <- the best of the whole
                                    depends on the best of its parts
```

Example: shortest path A→C through B = shortest(A→B) + shortest(B→C).
If you knew the best sub-paths, you can combine them into the best full path.

### B. Overlapping Subproblems
> The recursion solves the **same** sub-problem many times.

```
                       fib(5)
                 /                \
             fib(4)              fib(3)
            /     \             /     \
        fib(3)   fib(2)     fib(2)   fib(1)
        /   \     /  \       /  \
    fib(2) fib(1)...           ...

   fib(3) computed 2x, fib(2) computed 3x  <- WASTE
```

DP kills the waste by **caching** each sub-answer the first time and reusing it.

> ⭐ Mnemonic: **Optimal substructure + Overlapping subproblems → DP.**
> If subproblems *don't* overlap (each is unique) → it's just plain
> divide-and-conquer (e.g. merge sort), not DP.

---

## 2. Memoization vs Tabulation ⭐ (same problem, both ways)

There are exactly two ways to implement DP.

| | Memoization (Top-Down) | Tabulation (Bottom-Up) |
|---|---|---|
| Direction | Big → small (recursion) | Small → big (loop) |
| Structure | Recursion + cache | Iterative fill of array |
| Computes | Only needed states (lazy) | Usually all states |
| Risk | Stack overflow (deep recursion) | None |
| Space-opt | Harder | Easy (rolling array) |
| Writing it | Closest to brute force → easy | Needs correct fill order |
| When to use | Sparse states / complex transitions / quick to write | When you want speed + space optimization |

### Fibonacci — Top-Down (Memoization)

```java
// f(n) = f(n-1) + f(n-2)
int[] memo;
int fib(int n) {
    if (n <= 1) return n;            // base case
    if (memo[n] != -1) return memo[n]; // already solved? reuse
    return memo[n] = fib(n - 1) + fib(n - 2);
}
int solve(int n) {
    memo = new int[n + 1];
    Arrays.fill(memo, -1);
    return fib(n);
}
```

Recursion tree AFTER memoization — each node computed once:

```
   fib(5) ---> fib(4) ---> fib(3) ---> fib(2) ---> fib(1)=1
                  |           |           `------> fib(0)=0
                  |           `--(cached fib(1))
                  `--(cached fib(2))
   Calls: O(n) instead of O(2^n)
```

### Fibonacci — Bottom-Up (Tabulation)

```java
int fib(int n) {
    if (n <= 1) return n;
    int[] dp = new int[n + 1];
    dp[0] = 0; dp[1] = 1;              // base cases
    for (int i = 2; i <= n; i++)       // small -> big
        dp[i] = dp[i - 1] + dp[i - 2]; // recurrence
    return dp[n];                      // answer location
}
```

The dp table being filled left to right:

```
 index:  0   1   2   3   4   5
 dp[]:   0   1   1   2   3   5
         ^   ^   ^---computed from the two cells on its left
        base base
```

### Fibonacci — Space-Optimized (Rolling Variables)

We only ever look back 2 cells, so we don't need the whole array:

```java
int fib(int n) {
    if (n <= 1) return n;
    int prev2 = 0, prev1 = 1, cur = 0;
    for (int i = 2; i <= n; i++) {
        cur = prev1 + prev2;
        prev2 = prev1;
        prev1 = cur;
    }
    return cur; // O(n) time, O(1) space
}
```

---

## 3. The 5-Step DP Framework ⭐ (THE CENTERPIECE — memorize this)

This is the repeatable recipe. Apply it to **every** DP problem in order.

```
 ┌──────────────────────────────────────────────────────────────┐
 │  STEP 1: DEFINE THE STATE                                     │
 │     "dp[i] (or dp[i][j]) = the answer to WHAT subproblem?"    │
 │     Write it in ONE precise English sentence.                 │
 ├──────────────────────────────────────────────────────────────┤
 │  STEP 2: RECURRENCE / TRANSITION                              │
 │     "How do I build dp[i] from smaller dp[...] states?"       │
 │     This is the choice: take it / skip it / min / max / sum.  │
 ├──────────────────────────────────────────────────────────────┤
 │  STEP 3: BASE CASES                                           │
 │     "Smallest inputs whose answer I know directly."           │
 ├──────────────────────────────────────────────────────────────┤
 │  STEP 4: ORDER OF COMPUTATION                                 │
 │     "In what order do I fill so a cell's deps exist already?" │
 │     (top-down recursion figures this out for you)             │
 ├──────────────────────────────────────────────────────────────┤
 │  STEP 5: WHERE'S THE ANSWER?                                  │
 │     "Which cell holds the final answer? dp[n]? dp[n][m]?      │
 │      max over all cells?"                                     │
 └──────────────────────────────────────────────────────────────┘
```

> 90% of "I'm stuck on DP" = you skipped Step 1. **Define the state in
> precise English first.** Everything else follows.

Worked example — Climbing Stairs (you can take 1 or 2 steps; how many ways to reach step n?):

1. **State:** `dp[i]` = number of distinct ways to reach step `i`.
2. **Recurrence:** `dp[i] = dp[i-1] + dp[i-2]` (last move was a 1-step or a 2-step).
3. **Base:** `dp[0] = 1` (one way: stand still), `dp[1] = 1`.
4. **Order:** increasing `i` from 2 to n.
5. **Answer:** `dp[n]`.

```java
int climbStairs(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 1; dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}
```

(Yes — it's literally Fibonacci. Most DP problems are Fibonacci wearing a costume.)

---

## 4. How to RECOGNIZE a DP Problem 🎤

Look for these keyword clues in the prompt:

| Clue in the problem | Likely DP |
|---|---|
| "**Count the number of ways** to ..." | Counting DP (sum transitions) |
| "**Minimum / maximum cost / value** to ..." | Optimization DP (min/max transitions) |
| "**Can you reach** / is it possible to ..." | Boolean DP (subset sum, jump) |
| "**Longest / shortest** subsequence/substring/path" | LIS, LCS, edit distance |
| "At each step you **choose** (take/skip, +/-, this/that)" | DP over choices |
| "Given an array/string, find optimal **partition / split**" | Interval/partition DP |
| Brute force is **exponential** (2^n / n!) and choices repeat | Memoize it |

> 🎤 **"How do you know a problem is DP?"** → "Two signals: (1) I can describe
> the answer as a combination of answers to smaller versions of the same
> problem (optimal substructure), and (2) a naive recursion would recompute
> the same subproblems (overlap). The keywords 'count ways', 'min/max', and
> 'longest/shortest' are strong hints."

---

## 5. Classic DP Patterns

Each pattern: **state → recurrence → Java → small table.**

### 5.1 — 0/1 Knapsack ⭐
You have items with weight `w[i]` and value `v[i]`, and a capacity `W`. Each
item is taken **at most once**. Maximize value.

- **State:** `dp[i][c]` = max value using first `i` items with capacity `c`.
- **Recurrence:**
  ```
  dp[i][c] = max( dp[i-1][c],                    // skip item i
                  dp[i-1][c - w[i]] + v[i] )     // take item i (if w[i] <= c)
  ```
- **Base:** `dp[0][*] = 0` (no items → 0 value).

```java
int knapsack(int[] w, int[] v, int W) {
    int n = w.length;
    int[][] dp = new int[n + 1][W + 1];
    for (int i = 1; i <= n; i++)
        for (int c = 0; c <= W; c++) {
            dp[i][c] = dp[i - 1][c];                       // skip
            if (w[i - 1] <= c)
                dp[i][c] = Math.max(dp[i][c],
                           dp[i - 1][c - w[i - 1]] + v[i - 1]); // take
        }
    return dp[n][W];
}
```

Table — items {(w2,v3),(w3,v4),(w4,v5),(w5,v6)}, W=5:

```
 capacity c ->   0   1   2   3   4   5
 i=0 (none)      0   0   0   0   0   0
 i=1 (w2,v3)     0   0   3   3   3   3
 i=2 (w3,v4)     0   0   3   4   4   7
 i=3 (w4,v5)     0   0   3   4   5   7
 i=4 (w5,v6)     0   0   3   4   5   7   <- answer dp[4][5] = 7
```

**Space-opt (1D):** iterate capacity **backwards** so each item is used once:

```java
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++)
    for (int c = W; c >= w[i]; c--)            // BACKWARD = 0/1
        dp[c] = Math.max(dp[c], dp[c - w[i]] + v[i]);
return dp[W];
```

### 5.2 — Unbounded Knapsack / Coin Change ⭐
Items can be used **unlimited** times. Coin change: fewest coins to make `amount`.

- **State:** `dp[a]` = min coins to make amount `a`.
- **Recurrence:** `dp[a] = min over coins c of (dp[a - c] + 1)`.
- **Base:** `dp[0] = 0`; everything else = ∞ (unreachable).

```java
int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);          // "infinity"
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins)
            if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
```

Table — coins {1,2,5}, amount 5:

```
 amount a ->  0   1   2   3   4   5
 dp[a]:       0   1   1   2   2   1
              ^               ^   ^-- one 5-coin
             base            two 2s
```

> Key difference from 0/1: **forward** capacity loop = item reusable (unbounded);
> **backward** loop = item once (0/1). Count-of-ways variant: swap `min/+1`
> for `sum`, and loop coins **outer** to avoid counting permutations.

### 5.3 — Longest Common Subsequence (LCS) ⭐
Longest subsequence common to strings `s` and `t` (chars in order, not contiguous).

- **State:** `dp[i][j]` = LCS length of `s[0..i)` and `t[0..j)`.
- **Recurrence:**
  ```
  if s[i-1] == t[j-1]:  dp[i][j] = dp[i-1][j-1] + 1     // match -> extend diagonal
  else:                 dp[i][j] = max(dp[i-1][j], dp[i][j-1])
  ```
- **Base:** `dp[0][*] = dp[*][0] = 0` (empty string).

```java
int lcs(String s, String t) {
    int n = s.length(), m = t.length();
    int[][] dp = new int[n + 1][m + 1];
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            dp[i][j] = (s.charAt(i - 1) == t.charAt(j - 1))
                     ? dp[i - 1][j - 1] + 1
                     : Math.max(dp[i - 1][j], dp[i][j - 1]);
    return dp[n][m];
}
```

Table — s="ABCBDAB", t="BDCAB" → LCS=4 ("BCAB"):

```
         ""  B   D   C   A   B
    ""    0  0   0   0   0   0
    A     0  0   0   0   1   1
    B     0  1   1   1   1   2
    C     0  1   1   2   2   2
    B     0  1   1   2   2   3
    D     0  1   2   2   2   3
    A     0  1   2   2   3   3
    B     0  1   2   2   3   4  <- answer dp[7][5] = 4
 (diagonal +1 on match, else max of up/left)
```

> LCS is the parent of edit distance, longest palindromic subsequence
> (LCS of s and reverse(s)), and shortest common supersequence.

### 5.4 — Longest Increasing Subsequence (LIS)
Longest strictly increasing subsequence of an array.

- **State:** `dp[i]` = length of LIS **ending at** index `i`.
- **Recurrence:** `dp[i] = 1 + max(dp[j])` for all `j < i` with `nums[j] < nums[i]`.
- **Answer:** `max(dp[i])`.

```java
int lis(int[] nums) {                       // O(n^2)
    int n = nums.length, best = 1;
    int[] dp = new int[n];
    Arrays.fill(dp, 1);
    for (int i = 0; i < n; i++)
        for (int j = 0; j < i; j++)
            if (nums[j] < nums[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
    for (int x : dp) best = Math.max(best, x);
    return best;
}
```

```
 nums:  10  9   2   5   3   7  101 18
 dp:     1  1   1   2   2   3   4   4   -> answer 4 ([2,3,7,101])
```

> ⭐ There's an **O(n log n)** version using a "tails" array + binary search
> (patience sorting). Worth knowing the name; the O(n^2) is fine to derive live.

### 5.5 — Edit Distance (Levenshtein)
Min insert/delete/replace operations to turn `s` into `t`.

- **State:** `dp[i][j]` = min ops to convert `s[0..i)` → `t[0..j)`.
- **Recurrence:**
  ```
  if s[i-1]==t[j-1]: dp[i][j] = dp[i-1][j-1]              // no op
  else: dp[i][j] = 1 + min( dp[i-1][j],     // delete from s
                            dp[i][j-1],     // insert into s
                            dp[i-1][j-1] )  // replace
  ```
- **Base:** `dp[i][0] = i` (delete all), `dp[0][j] = j` (insert all).

```java
int editDistance(String s, String t) {
    int n = s.length(), m = t.length();
    int[][] dp = new int[n + 1][m + 1];
    for (int i = 0; i <= n; i++) dp[i][0] = i;
    for (int j = 0; j <= m; j++) dp[0][j] = j;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            dp[i][j] = (s.charAt(i - 1) == t.charAt(j - 1))
                ? dp[i - 1][j - 1]
                : 1 + Math.min(dp[i - 1][j - 1],
                      Math.min(dp[i - 1][j], dp[i][j - 1]));
    return dp[n][m];
}
```

```
 s="horse", t="ros" -> 3
         ""  r   o   s
    ""    0  1   2   3
    h     1  1   2   3
    o     2  2   1   2
    r     3  2   2   2
    s     4  3   3   2
    e     5  4   4   3   <- answer 3
```

### 5.6 — House Robber
Max sum of non-adjacent elements (can't rob two adjacent houses).

- **State:** `dp[i]` = max loot considering houses `0..i`.
- **Recurrence:** `dp[i] = max(dp[i-1], dp[i-2] + nums[i])` (skip vs rob).

```java
int rob(int[] nums) {
    int prev2 = 0, prev1 = 0;            // rolling, O(1) space
    for (int x : nums) {
        int cur = Math.max(prev1, prev2 + x);
        prev2 = prev1; prev1 = cur;
    }
    return prev1;
}
```

```
 nums:  2   7   9   3   1
 dp:    2   7  11  11  12   -> answer 12 (2+9+1)
```

### 5.7 — Subset Sum (Boolean DP)
Can any subset sum to exactly `target`?

- **State:** `dp[c]` = true if some subset sums to `c`.
- **Recurrence:** for each num, `dp[c] |= dp[c - num]`, iterate `c` **backward**.

```java
boolean subsetSum(int[] nums, int target) {
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;                              // empty subset = sum 0
    for (int num : nums)
        for (int c = target; c >= num; c--)    // backward = use once
            dp[c] = dp[c] || dp[c - num];
    return dp[target];
}
```

> "Partition equal subset sum" = subset sum with target = total/2.
> Note this is structurally **0/1 knapsack** with boolean cells.

### 5.8 — Grid / Unique Paths
Robot at top-left, moves only right/down, count paths to bottom-right.

- **State:** `dp[i][j]` = number of paths to cell (i,j).
- **Recurrence:** `dp[i][j] = dp[i-1][j] + dp[i][j-1]`.
- **Base:** first row & first column = 1.

```java
int uniquePaths(int rows, int cols) {
    int[][] dp = new int[rows][cols];
    for (int[] r : dp) r[0] = 1;
    Arrays.fill(dp[0], 1);
    for (int i = 1; i < rows; i++)
        for (int j = 1; j < cols; j++)
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
    return dp[rows - 1][cols - 1];
}
```

```
 3x3 grid:
    1   1   1
    1   2   3
    1   3   6   <- 6 paths
```

### 5.9 — Matrix DP (Min Path Sum)
Min cost path top-left → bottom-right, moving right/down, summing cell costs.

- **State:** `dp[i][j]` = min cost to reach (i,j).
- **Recurrence:** `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])`.

```java
int minPathSum(int[][] g) {
    int R = g.length, C = g[0].length;
    int[][] dp = new int[R][C];
    dp[0][0] = g[0][0];
    for (int j = 1; j < C; j++) dp[0][j] = dp[0][j - 1] + g[0][j];
    for (int i = 1; i < R; i++) dp[i][0] = dp[i - 1][0] + g[i][0];
    for (int i = 1; i < R; i++)
        for (int j = 1; j < C; j++)
            dp[i][j] = g[i][j] + Math.min(dp[i - 1][j], dp[i][j - 1]);
    return dp[R - 1][C - 1];
}
```

### 5.10 — Palindrome DP (Longest Palindromic Substring)
- **State:** `dp[i][j]` = true if `s[i..j]` is a palindrome.
- **Recurrence:** `dp[i][j] = (s[i]==s[j]) && (j-i < 2 || dp[i+1][j-1])`.
- **Order:** by increasing length, so the inner `dp[i+1][j-1]` is ready.

```java
String longestPalindrome(String s) {
    int n = s.length(), start = 0, max = 1;
    boolean[][] dp = new boolean[n][n];
    for (int i = 0; i < n; i++) dp[i][i] = true;      // length 1
    for (int len = 2; len <= n; len++)
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            if (s.charAt(i) == s.charAt(j) && (len == 2 || dp[i + 1][j - 1])) {
                dp[i][j] = true;
                if (len > max) { max = len; start = i; }
            }
        }
    return s.substring(start, start + max);
}
```

> Note the **fill order is by length**, not by row — because `dp[i][j]`
> depends on the *shorter* inner substring `dp[i+1][j-1]`.

### 5.11 — DP on Intervals (brief)
Pattern: `dp[i][j]` = best answer for the subarray/substring from `i..j`,
combined by trying every split point `k`.

```
 dp[i][j] = best over k in (i..j) of  ( dp[i][k] + dp[k][j] + costOfMerge )
```
Examples: **Matrix Chain Multiplication**, **Burst Balloons**, **Palindrome
Partitioning**. Fill by **increasing interval length**. Typically O(n^3).

### 5.12 — Bitmask DP (brief)
When `n` is tiny (≈ ≤ 20) and the state is a **subset** of items, encode the
subset as bits of an integer mask.

```
 dp[mask] = best answer where 'mask' = set of items already used/visited
```
Classic: **Travelling Salesman Problem** (`dp[mask][i]` = min cost visiting
set `mask`, currently at city `i`), assignment problems. Size 2^n × n.
Recognize it by: "n ≤ 20" + "subset / visited-set / assignment".

---

## 6. Space Optimization (Rolling Array)

If `dp[i][*]` only depends on `dp[i-1][*]`, you don't need the whole 2D grid —
keep just the previous row (or even one row updated in place).

```
 Full 2D table:                Rolling (2 rows):       In-place (1 row):
   row i-1  [................]    prev [..........]       dp [..........]
   row i    [................]    cur  [..........]      (update carefully,
   row i+1  [................]   swap prev<-cur            backward for 0/1)
```

```java
// LCS reduced to 2 rows
int[] prev = new int[m + 1], cur = new int[m + 1];
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++)
        cur[j] = (s.charAt(i-1) == t.charAt(j-1))
               ? prev[j-1] + 1
               : Math.max(prev[j], cur[j-1]);
    int[] tmp = prev; prev = cur; cur = tmp; // swap
}
return prev[m];
```

> Mention space optimization in interviews **after** you have a correct O(n·m)
> solution — never optimize space before correctness.

---

## 7. DP vs Recursion+Memo vs Greedy

| Approach | What it does | Use when |
|---|---|---|
| **Plain recursion / brute force** | Explores all choices, no caching | Small inputs / to derive the recurrence first |
| **Recursion + memo (top-down DP)** | Same recursion but caches results | Subproblems overlap; transitions complex; sparse states |
| **Tabulation (bottom-up DP)** | Iteratively fills a table | Want speed + space optimization; clear fill order |
| **Greedy** | Makes one locally-best choice, never reconsiders | A local choice is **provably** globally optimal (e.g. activity selection) — NO revisiting |

> ⭐ **DP vs Greedy in one line:** Greedy commits to one choice and never
> looks back; DP tries **all** choices and keeps the best. If a greedy choice
> can be wrong later (e.g. coin change with coins {1,3,4}, amount 6), you need
> DP. When unsure, DP is the safe, always-correct answer.

> Top-down vs bottom-up: **same time complexity.** Pick top-down when the
> recurrence is easy to write and not all states are needed; pick bottom-up
> when you want iterative control and easy space optimization.

---

## 8. Common Pitfalls 🎤

- Defining a fuzzy state → derive nonsense recurrence. **State first, in English.**
- Wrong loop direction in 1D knapsack (backward = once, forward = unlimited).
- Off-by-one between string index (`i-1`) and dp index (`i`).
- Forgetting base cases / initializing `dp` to wrong sentinel (∞ vs 0 vs -1).
- Interval/palindrome DP: filling by row instead of by **length**.
- Returning `dp[n]` when the answer is `max over all cells` (LIS!).
- Integer overflow on counting DP — use `long`.

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Two properties that make a problem DP?
   **A:** Optimal substructure + overlapping subproblems.
2. **Q:** Memoization vs tabulation in one line?
   **A:** Memoization = top-down recursion with a cache; tabulation = bottom-up iterative table fill.
3. **Q:** Same time complexity?
   **A:** Yes — both visit each unique state once.
4. **Q:** When prefer top-down?
   **A:** Complex/sparse states, not all states needed, easier to write from brute force.
5. **Q:** When prefer bottom-up?
   **A:** Want iterative control, no recursion stack risk, easy space optimization.
6. **Q:** The 5 framework steps?
   **A:** State → recurrence → base cases → order of computation → answer location.
7. **Q:** First thing to do on any DP problem?
   **A:** Define the state in one precise English sentence.
8. **Q:** Keyword clues that scream DP?
   **A:** "count ways", "min/max cost", "can you reach", "longest/shortest", "choose at each step".
9. **Q:** 0/1 knapsack recurrence?
   **A:** `dp[i][c] = max(skip dp[i-1][c], take dp[i-1][c-w]+v)`.
10. **Q:** 1D knapsack: forward or backward capacity loop for 0/1?
    **A:** Backward — so each item is used at most once.
11. **Q:** Coin change (min coins) recurrence?
    **A:** `dp[a] = min(dp[a-c] + 1)` over coins c.
12. **Q:** Unbounded vs 0/1 in 1D code?
    **A:** Forward loop = unbounded (reuse), backward = 0/1 (once).
13. **Q:** LCS match vs mismatch transition?
    **A:** Match → `dp[i-1][j-1]+1`; mismatch → `max(dp[i-1][j], dp[i][j-1])`.
14. **Q:** Longest palindromic subsequence trick?
    **A:** LCS of s and reverse(s).
15. **Q:** LIS state and answer location?
    **A:** `dp[i]` = LIS ending at i; answer = max over all `dp[i]`.
16. **Q:** LIS faster than O(n^2)?
    **A:** O(n log n) via a tails array + binary search (patience sorting).
17. **Q:** Edit distance operations and cost?
    **A:** Insert/delete/replace, each cost 1; match costs 0.
18. **Q:** House robber recurrence?
    **A:** `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.
19. **Q:** Subset sum = which classic pattern?
    **A:** 0/1 knapsack with boolean cells.
20. **Q:** Unique paths recurrence?
    **A:** `dp[i][j] = dp[i-1][j] + dp[i][j-1]`.
21. **Q:** Why fill palindrome/interval DP by length?
    **A:** A cell depends on a shorter inner interval, which must be computed first.
22. **Q:** When is bitmask DP appropriate?
    **A:** Small n (≈ ≤ 20) with a subset/visited-set state; e.g. TSP.
23. **Q:** What is a rolling array?
    **A:** Keeping only the last row(s) of the table to cut space to O(width).
24. **Q:** DP vs greedy — the deciding question?
    **A:** Can a locally-best choice be provably globally optimal? If yes greedy, else DP.
25. **Q:** Counting DP gotcha in Java?
    **A:** Use `long` to avoid overflow on large counts.
