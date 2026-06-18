# 14 — Tries & Advanced Structures

> The trie is a must-know prefix structure. The "advanced" section is
> awareness-level: know **what each solves and when to reach for it** — you
> rarely implement segment trees live, but you should recognize the need.

---

## 1. Trie (Prefix Tree) ⭐

### What it is
A **trie** stores strings by sharing common prefixes. Each edge is a character;
each path from the root spells a prefix. A flag marks where a complete word ends.

```
 Words: "cat", "car", "card", "dog"

              (root)
             /      \
           c          d
           |          |
           a          o
          / \         |
         t*  r        g*
             | \
             d* (end)
        * = end-of-word

  "car" and "card" share the path c-a-r; "card" continues to d.
```

### Node structure (Java)

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];  // 'a'..'z'
    boolean isEnd;                            // true if a word ends here
}
```

(For arbitrary characters, use `HashMap<Character, TrieNode>` instead of an array.)

### Insert / Search / startsWith

```java
class Trie {
    private final TrieNode root = new TrieNode();

    void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int i = c - 'a';
            if (node.children[i] == null) node.children[i] = new TrieNode();
            node = node.children[i];
        }
        node.isEnd = true;
    }

    boolean search(String word) {            // exact word present?
        TrieNode node = walk(word);
        return node != null && node.isEnd;
    }

    boolean startsWith(String prefix) {      // any word with this prefix?
        return walk(prefix) != null;
    }

    private TrieNode walk(String s) {        // returns node at end of s, or null
        TrieNode node = root;
        for (char c : s.toCharArray()) {
            int i = c - 'a';
            if (node.children[i] == null) return null;
            node = node.children[i];
        }
        return node;
    }
}
```

### Complexity

| Operation | Time | Space |
|---|---|---|
| insert | O(L) | O(L · 26) worst per word |
| search | O(L) | — |
| startsWith | O(L) | — |

where **L = length of the word/prefix**. Note: **independent of how many words
are stored** — that's the trie's superpower vs a HashSet for prefix queries.

### Uses & When to Use a Trie
- **Autocomplete / typeahead** — find all words sharing a prefix.
- **Spell-check / dictionary** lookups.
- **Prefix matching** (IP routing, longest-prefix match).
- **Word Search II** — search many words in a grid simultaneously (DFS + trie).
- **Word break / replace-words** problems.

> ⭐ **Reach for a trie when:** the problem repeatedly asks about **prefixes**,
> you have **many strings** with shared prefixes, or you must search **multiple
> patterns at once**. If it's just "is this exact string present", a `HashSet`
> is simpler — use a trie only when prefixes matter.

> 🎤 **Trie vs HashSet?** HashSet gives O(L) exact lookup but **cannot** answer
> "does any word start with X" efficiently. The trie answers prefix queries in
> O(L) and naturally enumerates all completions.

---

## 2. Segment Tree & Fenwick / BIT (awareness)

### Problem they solve
Both handle **range queries with point/range updates** on an array faster than
the naive O(n) per query.

```
 Naive:   range-sum query = O(n),  update = O(1)
 Prefix sums: query O(1) but update O(n) (must rebuild)
 Segment tree / BIT:  BOTH query AND update in O(log n)   <- the win
```

### Segment Tree
A binary tree where each node stores an aggregate (sum/min/max) over a range.

```
                 [0..7] sum=36
               /              \
        [0..3]=10          [4..7]=26
        /     \             /      \
    [0..1]  [2..3]      [4..5]   [6..7]
```

- Build O(n), query O(log n), update O(log n).
- Supports range-min/max/sum/gcd; with **lazy propagation**, range updates too.
- Use when: many interleaved range queries AND updates; the aggregate isn't
  invertible by simple prefix sums (e.g. range-min).

### Fenwick Tree / Binary Indexed Tree (BIT)
A leaner structure for **prefix sums with point updates**. Uses bit tricks
(`i & -i`) to jump. Simpler and smaller than a segment tree but limited to
invertible aggregates (sums, XOR).

```java
class BIT {
    int[] tree;
    BIT(int n) { tree = new int[n + 1]; }
    void update(int i, int delta) {          // 1-indexed
        for (; i < tree.length; i += i & -i) tree[i] += delta;
    }
    int query(int i) {                        // prefix sum [1..i]
        int sum = 0;
        for (; i > 0; i -= i & -i) sum += tree[i];
        return sum;
    }
    // range sum [l..r] = query(r) - query(l-1)
}
```

> **When:** BIT for prefix-sum / count-of-smaller / inversion-count problems.
> Segment tree when you need min/max/gcd ranges or lazy range updates.

---

## 3. LRU Cache ⭐ (HashMap + Doubly Linked List)

A super-common **design** interview. Need O(1) `get` and `put` with eviction of
the **least recently used** item when full.

```
 HashMap: key -> node          (O(1) lookup)
 Doubly linked list: ordering by recency
      head <-> [MRU] <-> ... <-> [LRU] <-> tail
      (most recently used near head; evict from tail)
```

- `get`: look up node in map, **move it to the front** (most recent), return value.
- `put`: insert/update at front; if over capacity, **remove the tail** node and
  its map entry.
- Doubly linked list gives O(1) removal from the middle (you have the node
  pointer); HashMap gives O(1) lookup.

```java
class LRUCache {
    class Node { int key, val; Node prev, next; Node(int k, int v){key=k;val=v;} }
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0,0), tail = new Node(0,0);
    private final int cap;

    LRUCache(int capacity) {
        cap = capacity;
        head.next = tail; tail.prev = head;        // empty list
    }
    private void remove(Node n){ n.prev.next = n.next; n.next.prev = n.prev; }
    private void addFront(Node n){
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
    public int get(int key) {
        if (!map.containsKey(key)) return -1;
        Node n = map.get(key);
        remove(n); addFront(n);                    // mark as recently used
        return n.val;
    }
    public void put(int key, int value) {
        if (map.containsKey(key)) remove(map.get(key));
        Node n = new Node(key, value);
        map.put(key, n); addFront(n);
        if (map.size() > cap) {                    // evict LRU (tail.prev)
            Node lru = tail.prev;
            remove(lru); map.remove(lru.key);
        }
    }
}
```

> 🎤 The interviewer wants to hear: **HashMap for O(1) lookup + doubly linked
> list for O(1) reordering/eviction**. (Java's `LinkedHashMap` with
> `accessOrder=true` does this for you, but they usually want the manual build.)
> LFU cache is the harder follow-up.

---

## 4. Interval / Sweep-Line (idea)

Turn each interval into two **events**: a `+1` at its start and a `-1` at its
end. Sort all events by position and sweep, keeping a running count.

```
 Intervals: [1,5] [2,6] [4,8]
 Events:  +1@1  +1@2  -1@5  +1@4  -1@6  -1@8
 Sweep sorted:  1:+1=1  2:+1=2  4:+1=3(peak)  5:-1=2  6:-1=1  8:-1=0
 -> max overlap (e.g. min meeting rooms) = 3
```

> **When:** "max concurrent intervals", "min rooms", "skyline", "points covered
> by most ranges". Sort events, sweep, track the running tally / max.

---

## 5. Quickselect — kth Element in O(n) Average

Find the kth smallest/largest **without** fully sorting. Like quicksort but
recurse into **only one** side of the partition.

```
 Partition around a pivot:  [ < pivot | pivot | > pivot ]
   if pivot lands at index k  -> found
   if k < pivot index         -> recurse LEFT only
   else                       -> recurse RIGHT only
 Average O(n)  (n + n/2 + n/4 + ... = 2n).  Worst O(n^2) (bad pivots).
```

```java
int quickselect(int[] a, int k) {            // k = 0-indexed kth smallest
    int lo = 0, hi = a.length - 1;
    while (lo < hi) {
        int p = partition(a, lo, hi);
        if (p == k) return a[p];
        else if (p < k) lo = p + 1;          // discard left half
        else hi = p - 1;                     // discard right half
    }
    return a[lo];
}
int partition(int[] a, int lo, int hi) {
    int pivot = a[hi], i = lo;
    for (int j = lo; j < hi; j++)
        if (a[j] < pivot) { int t=a[i];a[i]=a[j];a[j]=t; i++; }
    int t=a[i];a[i]=a[hi];a[hi]=t;
    return i;
}
```

> **When:** "kth largest/smallest", "median", "top-k" where you don't need them
> sorted. Heap alternative is O(n log k) and easier to reason about; quickselect
> is O(n) average but O(n²) worst (randomize the pivot to avoid it).

| Task | Best tool |
|---|---|
| kth element, one-shot | Quickselect O(n) avg |
| top-k, streaming / stable | Min-heap of size k, O(n log k) |
| fully sorted output | Sort O(n log n) |

---

## ⚡ Rapid-Fire Q&A

1. **Q:** What is a trie?
   **A:** A prefix tree where each path from the root spells a string prefix.
2. **Q:** Trie node fields in Java?
   **A:** `TrieNode[26] children` (or a HashMap) + `boolean isEnd`.
3. **Q:** insert/search/startsWith complexity?
   **A:** O(L) where L is the word/prefix length, independent of word count.
4. **Q:** Trie vs HashSet?
   **A:** HashSet only does exact lookup; trie answers prefix queries and enumerates completions.
5. **Q:** When to use a trie?
   **A:** Prefix-heavy queries, many strings with shared prefixes, or matching multiple patterns at once.
6. **Q:** Classic trie LeetCode problem?
   **A:** Word Search II (trie + grid DFS), autocomplete, replace words.
7. **Q:** Why startsWith differs from search?
   **A:** search also requires `isEnd`; startsWith just needs the path to exist.
8. **Q:** What do segment trees / BIT solve?
   **A:** Range queries with updates, both in O(log n).
9. **Q:** Why not just prefix sums?
   **A:** Prefix sums give O(1) query but O(n) update; segment tree/BIT give O(log n) for both.
10. **Q:** Segment tree vs BIT?
    **A:** BIT is simpler, limited to invertible aggregates (sums/XOR); segment tree handles min/max/gcd and lazy range updates.
11. **Q:** BIT's bit trick?
    **A:** `i & -i` isolates the lowest set bit to move up/down the tree.
12. **Q:** LRU cache data structures?
    **A:** HashMap (O(1) lookup) + doubly linked list (O(1) reorder/evict).
13. **Q:** Where is the LRU item?
    **A:** At the tail; the most recently used is at the head.
14. **Q:** Java shortcut for LRU?
    **A:** `LinkedHashMap` with `accessOrder=true` and overridden `removeEldestEntry`.
15. **Q:** On get, what must you do?
    **A:** Move the accessed node to the front (mark most recently used).
16. **Q:** What is a sweep line?
    **A:** Convert intervals to +1/-1 events, sort by position, sweep to track concurrency.
17. **Q:** Sweep-line use cases?
    **A:** Max overlapping intervals, min meeting rooms, skyline.
18. **Q:** What is quickselect?
    **A:** Quicksort that recurses into only one partition to find the kth element.
19. **Q:** Quickselect complexity?
    **A:** O(n) average, O(n²) worst (mitigate with a random pivot).
20. **Q:** kth largest — heap or quickselect?
    **A:** Heap O(n log k) is simpler/stable; quickselect O(n) average if you want linear.
21. **Q:** Top-k streaming structure?
    **A:** A size-k min-heap (PriorityQueue).
22. **Q:** Trie space concern?
    **A:** Up to O(alphabet) pointers per node; use a HashMap for sparse/large alphabets.
