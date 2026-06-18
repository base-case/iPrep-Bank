# 07 — Recursion & Backtracking

> **Goal:** Understand the call stack deeply, recognize when recursion is natural, and master the **one backtracking template** that solves 90% of "generate all possible..." problems.

---

## 1. What Is Recursion?

A function that **calls itself** on a smaller version of the problem until it hits a stopping condition.

Every correct recursive function has exactly two ingredients:

| Ingredient | What it is | What happens if missing |
|------------|------------|--------------------------|
| **Base case** | The smallest input you can answer directly, no recursion | Infinite recursion → `StackOverflowError` |
| **Recursive case** | Solve a smaller subproblem, then combine | Function does nothing useful |

**Mental model:** "Assume my function already works for `n-1`. How do I build the answer for `n` from it?" This is the *leap of faith*. Don't trace every call in your head — trust the recursion.

```java
int factorial(int n) {
    if (n <= 1) return 1;        // base case
    return n * factorial(n - 1); // recursive case
}
```

---

## 2. How the Call Stack Works ⭐

Each call gets its own **stack frame** (parameters, local vars, return address). Frames pile up on the way *down* and unwind on the way *up*.

### Recursion tree — `factorial(4)`

```
factorial(4)
  → 4 * factorial(3)
        → 3 * factorial(2)
              → 2 * factorial(1)
                    → 1            (base case, returns)
              → 2 * 1 = 2          (returns)
        → 3 * 2 = 6                (returns)
  → 4 * 6 = 24                     (returns)
```

Stack growth over time (each line = state of the stack):

```
push f(4)          [f4]
push f(3)          [f4][f3]
push f(2)          [f4][f3][f2]
push f(1)          [f4][f3][f2][f1]   <- deepest, base case hit
pop  f(1)=1        [f4][f3][f2]
pop  f(2)=2        [f4][f3]
pop  f(3)=6        [f4]
pop  f(4)=24       []                 <- done
```

**Key insight:** the work *after* the recursive call (`n * ...`) happens during **unwinding** (pop), not on the way down.

### Fibonacci — the exponential warning

```java
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

```
                     fib(5)
              /                  \
          fib(4)                 fib(3)
         /      \               /      \
      fib(3)   fib(2)        fib(2)   fib(1)
      /    \    /   \         /   \
  fib(2) fib(1)fib(1)fib(0) fib(1)fib(0)
   / \
fib(1)fib(0)
```

Notice `fib(3)` is computed **twice**, `fib(2)` **three** times. This overlapping recomputation is why naive Fibonacci is **O(2ⁿ)** — and exactly the signal that **memoization / DP** is needed (see §8).

---

## 3. Recursion vs Iteration

| | Recursion | Iteration |
|--|-----------|-----------|
| Readability | Cleaner for trees, graphs, divide-and-conquer | Cleaner for linear scans |
| Memory | O(depth) stack frames | O(1) extra (usually) |
| Risk | Stack overflow on deep input | None |
| Speed | Function-call overhead | Faster (no overhead) |

**Rule of thumb:** Use recursion when the problem is *self-similar* (trees, backtracking, divide & conquer). Use iteration for simple loops. Any recursion can be rewritten iteratively with an explicit stack — sometimes you *must* (e.g. deep recursion in Java, which has no tail-call optimization).

---

## 4. Stack Overflow & Recursion Depth

- Java's default thread stack is ~512KB–1MB → roughly **10,000–20,000 frames** before `StackOverflowError`.
- Deep linear recursion (e.g. recursing over a 100,000-node linked list) **will** overflow.
- Fixes: convert to iteration with an explicit `Deque` stack, or increase thread stack size via `new Thread(null, task, "name", stackSize)`.

🎤 **"Why might recursion crash where a loop wouldn't?"** → Each recursive call consumes a stack frame; deep recursion exhausts the fixed-size call stack. A loop reuses one frame.

---

## 5. Tail Recursion

A call is **tail-recursive** when the recursive call is the *very last* operation — nothing left to do after it returns.

```java
// NOT tail recursive: multiply happens AFTER the call returns
int fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }

// Tail recursive: nothing happens after the call (uses accumulator)
int factTail(int n, int acc) { return n <= 1 ? acc : factTail(n - 1, n * acc); }
```

Some languages (Scala, Scheme) optimize tail calls into a loop (O(1) stack). **Java does NOT** do tail-call optimization, so this is mostly a conceptual interview point — know the definition, but in Java you'd convert to a loop manually.

---

## 6. Recurrence → Complexity

Translate the recursive structure into a recurrence, then solve it.

| Recurrence | Pattern | Complexity | Example |
|------------|---------|-----------|---------|
| T(n) = T(n-1) + O(1) | linear recursion | **O(n)** | factorial, sum of list |
| T(n) = T(n-1) + O(n) | linear + linear work | **O(n²)** | recursive selection sort |
| T(n) = 2·T(n-1) + O(1) | branching by 1 | **O(2ⁿ)** | naive fibonacci, subsets |
| T(n) = 2·T(n/2) + O(n) | divide & conquer | **O(n log n)** | merge sort |
| T(n) = 2·T(n/2) + O(1) | binary divide | **O(n)** | tree traversal |
| T(n) = T(n/2) + O(1) | halve each step | **O(log n)** | binary search |

**Shortcut for backtracking:** `branches ^ depth` × work-per-node. Subsets = 2ⁿ, permutations = n!, etc.

---

## 7. Memoization (Bridge to DP)

When recursion **recomputes the same subproblem**, cache results.

```java
int fib(int n, Integer[] memo) {
    if (n < 2) return n;
    if (memo[n] != null) return memo[n];      // cache hit
    return memo[n] = fib(n - 1, memo) + fib(n - 2, memo);
}
```

Fibonacci drops from **O(2ⁿ) → O(n)** because each `fib(k)` is computed once. This top-down caching *is* dynamic programming. Recognition: overlapping subproblems + optimal substructure → memoize. (Full treatment in the DP file.)

---

# 8. BACKTRACKING ⭐

Backtracking = **systematic brute force** that builds candidates incrementally and **abandons** ("backtracks") a partial candidate the moment it can't lead to a valid solution.

### The core motion: choose → explore → un-choose

```
        [ ]                       current partial solution
       / | \
   choose A                       (1) make a choice, add to state
      |
   explore deeper  ----------->   (2) recurse with the choice applied
      |
   un-choose A                    (3) REMOVE the choice (restore state)
       \ | /
        try B, C, ...             (4) move to next choice
```

The **un-choose** step is what makes it backtracking — you rewind the state so the next branch starts clean.

### ⭐ The Universal Backtracking Template

```java
void backtrack(State current, Input input, List<Solution> results) {
    if (isComplete(current)) {        // base case: found a full solution
        results.add(copyOf(current)); // ALWAYS copy — current keeps mutating
        return;
    }
    for (Choice choice : candidates(current, input)) {
        if (!isValid(choice, current)) continue; // PRUNE invalid branches early
        current.apply(choice);                   // CHOOSE
        backtrack(current, input, results);       // EXPLORE
        current.undo(choice);                    // UN-CHOOSE (backtrack)
    }
}
```

Memorize the three lines: **apply → recurse → undo**. Everything else is plugging in the problem's `candidates`, `isComplete`, and `isValid`.

> **Critical bug to avoid:** when you store a solution, add a **copy** (`new ArrayList<>(current)`), not the live list — otherwise later mutations corrupt every saved result.

---

## 9. Classic Problems

### A) Subsets (power set) ⭐

For each element: **include it or skip it** → 2ⁿ subsets.

```
                  []
          include 1 / \ skip 1
              [1]       []
        inc2 / \ skip   / \
         [1,2] [1]    [2] []
```

```java
void subsets(int[] nums, int i, List<Integer> cur, List<List<Integer>> res) {
    if (i == nums.length) { res.add(new ArrayList<>(cur)); return; }
    cur.add(nums[i]);              // choose: include nums[i]
    subsets(nums, i + 1, cur, res);
    cur.remove(cur.size() - 1);    // un-choose
    subsets(nums, i + 1, cur, res); // skip nums[i]
}
```
**Complexity:** O(2ⁿ × n) — 2ⁿ subsets, O(n) to copy each.

### B) Permutations

Arrange all n elements in every order → n! results. Track which are `used`.

```java
void permute(int[] nums, boolean[] used, List<Integer> cur, List<List<Integer>> res) {
    if (cur.size() == nums.length) { res.add(new ArrayList<>(cur)); return; }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;          // prune: already placed
        used[i] = true; cur.add(nums[i]);          // choose
        permute(nums, used, cur, res);              // explore
        used[i] = false; cur.remove(cur.size()-1); // un-choose
    }
}
```
**Complexity:** O(n! × n).

### C) Combinations (choose k from n)

Use a `start` index so you never reuse earlier elements (avoids duplicate combos).

```java
void combine(int n, int k, int start, List<Integer> cur, List<List<Integer>> res) {
    if (cur.size() == k) { res.add(new ArrayList<>(cur)); return; }
    for (int i = start; i <= n; i++) {
        cur.add(i);                        // choose
        combine(n, k, i + 1, cur, res);    // explore (i+1: no reuse)
        cur.remove(cur.size() - 1);        // un-choose
    }
}
```
**Subsets vs Combinations vs Permutations:**
- Order doesn't matter, any size → **subsets** (`start`, no `k` check)
- Order doesn't matter, fixed size k → **combinations** (`start` + `k`)
- Order matters, use all → **permutations** (`used[]`, no `start`)

### D) N-Queens ⭐

Place N queens on N×N board, no two attacking. Choice per **row**: which column.

```
Q . . .      Prune: a column / diagonal already attacked is invalid.
. . Q .      Check columns[], diag1[r+c], diag2[r-c+n].
. . . Q
. Q . .
```

```java
void solve(int row, int n, boolean[] col, boolean[] d1, boolean[] d2,
           int[] pos, List<int[]> res) {
    if (row == n) { res.add(pos.clone()); return; }
    for (int c = 0; c < n; c++) {
        int id1 = row + c, id2 = row - c + n; // diagonal ids
        if (col[c] || d1[id1] || d2[id2]) continue;    // PRUNE attack
        col[c] = d1[id1] = d2[id2] = true; pos[row] = c;   // choose
        solve(row + 1, n, col, d1, d2, pos, res);          // explore
        col[c] = d1[id1] = d2[id2] = false;                // un-choose
    }
}
```
Pruning here is huge — it turns an impossible brute force into something tractable.

### E) Sudoku Solver

For each empty cell, try digits 1–9; recurse; if stuck, backtrack. `isValid` checks row, column, and 3×3 box. Return `true` as soon as a full board is found (early exit).

### F) Word Search (grid DFS + backtrack)

Search a word in a grid moving 4 directions. Mark a cell visited before recursing, **un-mark** after (classic backtrack on a grid).

```java
boolean dfs(char[][] b, int r, int c, String w, int i) {
    if (i == w.length()) return true;
    if (r<0||c<0||r>=b.length||c>=b[0].length||b[r][c]!=w.charAt(i)) return false;
    char tmp = b[r][c]; b[r][c] = '#';          // choose (mark visited)
    boolean found = dfs(b,r+1,c,w,i+1) || dfs(b,r-1,c,w,i+1)
                 || dfs(b,r,c+1,w,i+1) || dfs(b,r,c-1,w,i+1);
    b[r][c] = tmp;                              // un-choose (restore)
    return found;
}
```

### G) Generate Parentheses

Build valid combos of n pairs. Prune with two counters.

```java
void gen(int open, int close, int n, StringBuilder sb, List<String> res) {
    if (sb.length() == 2 * n) { res.add(sb.toString()); return; }
    if (open < n) {                  // can still open
        sb.append('('); gen(open+1, close, n, sb, res); sb.deleteCharAt(sb.length()-1);
    }
    if (close < open) {              // can only close if unmatched '(' exists
        sb.append(')'); gen(open, close+1, n, sb, res); sb.deleteCharAt(sb.length()-1);
    }
}
```
The rules `open < n` and `close < open` are the **pruning** — they only generate valid strings, never invalid ones to discard.

---

## 10. Recognition Clues — When to reach for Backtracking ⭐

| Clue in the prompt | Signal |
|--------------------|--------|
| "find **all** possible / **all** combinations / permutations" | enumerate solution space |
| "**generate** all valid ..." | build incrementally |
| "partition / place / arrange" | backtracking placement |
| Constraints **small** (n ≤ 15–20, board ≤ 9×9) | exponential is acceptable |
| "does a valid configuration **exist**" | DFS + early return true |
| Asks for a **count** of arrangements | often backtrack (or DP) |

If it asks for an **optimal value** (max/min) over overlapping subproblems with large n → that's **DP**, not raw backtracking.

---

## 11. Pruning — The Difference Between Pass and TLE

Pruning = cutting branches that **cannot** produce a valid/better answer, *before* recursing.

- **Constraint pruning:** skip choices that violate a rule (N-Queens attack, used element).
- **Bound pruning:** if the partial sum already exceeds target, stop.
- **Ordering:** sort input so invalid branches are hit and skipped early (and to dedupe).
- **Dedup:** `if (i > start && nums[i] == nums[i-1]) continue;` skips duplicate siblings (needs sorted input).

Without pruning backtracking is just brute force; *with* it, it's practical.

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Two required parts of any recursion? **A:** Base case + recursive case.
2. **Q:** What causes `StackOverflowError`? **A:** Recursion too deep (or missing/incorrect base case) exhausting the call stack.
3. **Q:** What is the leap of faith? **A:** Assume the function already works for the smaller input and build on it.
4. **Q:** When does the work in `n * fib(n-1)` execute? **A:** During unwinding (after the recursive call returns).
5. **Q:** Why is naive Fibonacci O(2ⁿ)? **A:** It recomputes overlapping subproblems exponentially.
6. **Q:** Fix for that exponential cost? **A:** Memoization (cache results) → O(n).
7. **Q:** Does Java optimize tail recursion? **A:** No — convert to a loop manually if needed.
8. **Q:** Recurrence for merge sort? **A:** T(n)=2T(n/2)+O(n) → O(n log n).
9. **Q:** Backtracking in three words? **A:** Choose, explore, un-choose.
10. **Q:** Most common backtracking bug? **A:** Storing the live mutable list instead of a copy.
11. **Q:** Subsets count and complexity? **A:** 2ⁿ subsets, O(2ⁿ·n).
12. **Q:** Permutations count? **A:** n!.
13. **Q:** What distinguishes combinations from permutations in code? **A:** Combinations use a `start` index (order ignored); permutations use `used[]` (order matters).
14. **Q:** How do you avoid duplicate combinations? **A:** Pass `start = i+1` so earlier elements aren't reused.
15. **Q:** What's pruning? **A:** Skipping branches that can't lead to a valid/optimal solution before recursing.
16. **Q:** N-Queens: what do you track to prune? **A:** Used columns and both diagonals (r+c, r−c).
17. **Q:** Why backtrack on a grid (word search)? **A:** Mark a cell visited, recurse, then un-mark so other paths can use it.
18. **Q:** Pruning rule in generate-parentheses? **A:** open < n to add '(', close < open to add ')'.
19. **Q:** Input-size hint that screams backtracking? **A:** Very small n (≤ ~20) with "all possible/generate".
20. **Q:** Backtracking vs DP — quick rule? **A:** Enumerate everything → backtracking; optimize over overlapping subproblems at scale → DP.
21. **Q:** Complexity shortcut for backtracking? **A:** branches^depth × work per node.
22. **Q:** How to dedupe sibling branches? **A:** Sort, then `if (i>start && a[i]==a[i-1]) continue;`.
23. **Q:** Can every recursion be made iterative? **A:** Yes — with an explicit stack.
24. **Q:** Memory cost of recursion? **A:** O(max depth) stack frames.
