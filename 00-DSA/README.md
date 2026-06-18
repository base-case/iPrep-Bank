# 🧮 DSA Theory Bank

Complete data structures & algorithms theory — built for **pattern recognition**, not
just definitions. You've practiced problems; this bank cements the *theory*, the
*complexity*, and the *"which technique do I reach for?"* instinct that interviews test.

> Code examples are in **Java** (your primary language). Every file has ASCII diagrams,
> complexity tables, 🎤 interview questions, ⭐ high-frequency markers, and a
> ⚡ Rapid-Fire Q&A at the end.

---

## 📁 Files (study in this order)

```
00-DSA/
├── README.md                              ← you are here
├── 01-Complexity-Big-O.md                 time/space, Big-O/Θ/Ω, amortized
├── 02-Arrays-and-Strings.md               the workhorse; prefix sums
├── 03-Hashing.md                          HashMap/HashSet patterns
├── 04-Two-Pointers-and-Sliding-Window.md  the two most-asked patterns
├── 05-Stack-and-Queue.md                  monotonic stack, deque
├── 06-Linked-List.md                      pointers, fast/slow, reversal
├── 07-Recursion-and-Backtracking.md       recursion tree, the backtracking template
├── 08-Trees-and-BST.md                    traversals, BST ops, LCA
├── 09-Heaps-and-Priority-Queue.md         top-K, heapify
├── 10-Graphs.md                           BFS/DFS, topo sort, Dijkstra, union-find
├── 11-Searching-and-Sorting.md            binary search variants, sort algos
├── 12-Dynamic-Programming.md              the DP framework, classic patterns
├── 13-Greedy.md                           greedy vs DP, exchange argument
├── 14-Tries-and-Advanced.md               trie, intervals, advanced bits
├── 15-Bit-Manipulation.md                 tricks & XOR patterns
└── 16-Patterns-Cheatsheet.md              ⭐ "see this clue → use this pattern"
```

---

## 🧠 The meta-skill: pattern recognition

Most interview DSA problems map to ~15 patterns. The winning skill is reading a problem
and instantly thinking *"that's a sliding window"* or *"that's a graph BFS."* File
**`16-Patterns-Cheatsheet.md`** is your decoder ring — read it last, revise it most.

---

## 🔢 Complexity cheat (memorize)

```
  O(1)  <  O(log n)  <  O(n)  <  O(n log n)  <  O(n²)  <  O(2ⁿ)  <  O(n!)
  great                            good          ok        avoid    avoid
```

| n (input size) | Acceptable complexity |
|----------------|-----------------------|
| n ≤ 12         | O(n!) |
| n ≤ 20         | O(2ⁿ) |
| n ≤ 500        | O(n³) |
| n ≤ 5,000      | O(n²) |
| n ≤ 10⁶        | O(n log n) or O(n) |
| n > 10⁶        | O(n) or O(log n) |

> 💡 The constraints in a problem *tell you* the expected complexity → which hints at the
> pattern. n ≤ 10⁶ and a sorted array? Almost certainly O(n) two-pointer or O(log n)
> binary search.
