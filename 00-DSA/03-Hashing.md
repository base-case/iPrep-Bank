# 03 — Hashing

> The single highest-leverage interview pattern. Most "make it faster" problems become `O(n)` once you spot the hashmap.

---

## What hashing is

A **hash function** maps a key (of any type) to an integer index into a fixed-size array (the bucket table).

```
key  ->  hash(key)  ->  index = hash & (capacity-1)  ->  bucket
"cat" ->   3450126   ->        ...                  ->   bucket[6]
```

A good hash function is:
- **Deterministic** — same key → same hash, always.
- **Uniform** — spreads keys evenly to minimize collisions.
- **Fast** — `O(1)` to compute.

In Java, `hashCode()` produces the int; `HashMap` then spreads/mixes it and masks it to a bucket. **If you override `equals()`, override `hashCode()`** (and keep them consistent), or keys "vanish."

---

## How HashMap / HashSet work internally (brief)

> Deep dive lives in the Java internals file; here's the working model.

```
Buckets (array of size = capacity, power of 2):

 [0] -> null
 [1] -> ("apple",3) -> ("grape",9)        <- collision: chained list
 [2] -> null
 [3] -> ("kiwi",1)
 [4] -> ("mango",7) -> ... (8+ nodes) -> becomes a red-black tree
```

- **Buckets:** array slots; index derived from the key's hash.
- **Collision:** two keys land in the same bucket → stored in a chain (linked list); Java **treeifies** a bucket to a red-black tree once it holds ≥8 nodes → worst case `O(log n)` instead of `O(n)`.
- **Load factor** (default `0.75`): when `size > capacity × 0.75`, the table **resizes** (doubles capacity) and rehashes — keeps chains short so ops stay `O(1)` average.
- `HashSet` is just a `HashMap` where you only use the keys.

| Operation | Average | Worst (Java) |
|---|---|---|
| put / get / remove / contains | `O(1)` | `O(log n)` (treeified bucket) |

---

## ⭐ HashMap vs HashSet vs TreeMap — when to use each

| | Backing | Order | Key ops | Use when |
|---|---|---|---|---|
| **HashMap** | Hash table | **None** | `O(1)` avg | Key→value lookups, frequency maps, caches |
| **HashSet** | HashMap | **None** | `O(1)` avg | Membership / "seen before" / dedup |
| **TreeMap** | Red-black tree | **Sorted by key** | `O(log n)` | Need sorted order, range queries, floor/ceiling |
| **LinkedHashMap** | Hash + linked list | **Insertion order** | `O(1)` avg | Predictable iteration / LRU cache |
| **TreeSet** | TreeMap | **Sorted** | `O(log n)` | Sorted unique set, nearest-value queries |

**Decision flow:**
```
Need key->value?  --yes--> need ORDER/range?  --yes--> TreeMap
       |                          |
       no                         no -> HashMap (or LinkedHashMap if order matters)
       v
Just membership?  --> need sorted/nearest? --yes--> TreeSet
                              no -> HashSet
```

`TreeMap` superpowers (all `O(log n)`): `firstKey/lastKey`, `floorKey(k)` (≤k), `ceilingKey(k)` (≥k), `higherKey/lowerKey`, `headMap/tailMap/subMap` (ranges).

---

## ⭐ The Hashing Pattern (interview core)

Five recurring shapes. Memorize the **clue → tool** mapping.

### 1. Frequency map — "how many times does each X appear?"
```java
Map<Character,Integer> freq = new HashMap<>();
for (char c : s.toCharArray())
    freq.merge(c, 1, Integer::sum);     // or getOrDefault(c,0)+1
```
Clues: "most frequent", "first non-repeating", "k most common", anagram counts.

### 2. Seen-set — "have I encountered this before?"
```java
Set<Integer> seen = new HashSet<>();
for (int x : arr) {
    if (!seen.add(x)) return true;      // add() returns false if already present
}
return false;                           // -> contains duplicate?
```
Clues: "contains duplicate", "first repeated", cycle detection by value, dedup.

### 3. Complement lookup — Two Sum ⭐
Instead of checking all pairs (`O(n²)`), ask "have I already seen `target - x`?"
```java
int[] twoSum(int[] nums, int target) {
    Map<Integer,Integer> seen = new HashMap<>();   // value -> index
    for (int i = 0; i < nums.length; i++) {
        int need = target - nums[i];
        if (seen.containsKey(need)) return new int[]{seen.get(need), i};
        seen.put(nums[i], i);
    }
    return new int[]{-1, -1};                       // O(n)
}
```
Clues: "two elements that sum/differ/pair to X", "find pair", "exists a + b = target".

### 4. Grouping / bucketing — "group items that share a property"
Key the map by the shared signature.
```java
// Group anagrams: signature = sorted characters (or count string)
Map<String,List<String>> groups = new HashMap<>();
for (String w : words) {
    char[] c = w.toCharArray(); Arrays.sort(c);
    String key = new String(c);
    groups.computeIfAbsent(key, k -> new ArrayList<>()).add(w);
}
```
Clues: "group by", "anagrams together", "categorize", "items with same X".

### 5. ⭐ Prefix-sum + HashMap — "subarray summing to k"
Turn an `O(n²)` subarray scan into `O(n)`. Store running prefix sums; a subarray `(j..i]` sums to `k` iff `prefix[i] - prefix[j] = k`, i.e. you've **seen** `prefix - k`.

```
nums:   [1,  2,  3]   k = 3
running: 1   3   6
seen counts of running sums; at each i check (running - k):
 i=0 run=1, need 1-3=-2 ? no ; store 1
 i=1 run=3, need 3-3= 0 ? yes(seen{0:1}) -> +1  (subarray [1,2])
 i=2 run=6, need 6-3= 3 ? yes(seen{...3:1}) -> +1 (subarray [3])
 answer = 2
```
```java
int subarraySum(int[] nums, int k) {
    Map<Integer,Integer> count = new HashMap<>();
    count.put(0, 1);                       // empty prefix
    int run = 0, ans = 0;
    for (int x : nums) {
        run += x;
        ans += count.getOrDefault(run - k, 0);
        count.merge(run, 1, Integer::sum);
    }
    return ans;                            // O(n) time & space
}
```
Clues: "count/number of subarrays with sum = k", "longest subarray summing to k", "subarray with equal 0s and 1s" (map values to +1/-1).

---

## Collision handling: chaining vs open addressing

When two keys hash to the same bucket:

```
CHAINING (Java HashMap):              OPEN ADDRESSING (e.g. linear probing):
 [3] -> (k1) -> (k2) -> (k3)           collision -> try next slot
        each bucket holds a list        [3]=k1  [4]=k2(was meant for 3)
```

| | Chaining | Open addressing |
|---|---|---|
| Collisions stored | In a list/tree per bucket | In other empty slots |
| Memory | Extra node pointers | Slots only; needs lower load factor |
| Clustering | None | Primary/secondary clustering hurts |
| Deletion | Easy | Needs tombstones |
| Java uses | **Chaining** (+ treeify) | — |

---

## ⭐ When hashing turns O(n²) into O(n)

The mental trigger: **"I'm about to write a nested loop comparing pairs — can a hashmap remember what I've already seen?"**

| Brute force `O(n²)` | With hashing `O(n)` |
|---|---|
| Check every pair for `a+b=target` | Complement set (Two Sum) |
| For each element, scan rest for a duplicate | Seen-set |
| For every subarray, recompute its sum | Prefix-sum + HashMap |
| For each item, count matches by re-scanning | Frequency map |
| Intersect two arrays by nested compare | Put one in a HashSet, scan the other |

You trade `O(n)` **space** for the speedup — say this out loud in interviews.

---

## When NOT to use hashing

- **You need order / sorted output / ranges** → HashMap iteration order is undefined. Use `TreeMap`/`TreeSet` (sorted) or `LinkedHashMap` (insertion order).
- **Floor/ceiling/nearest-key queries** → TreeMap, not HashMap.
- **Tight memory budget** → a hashmap's overhead (nodes, slack, boxing) may not fit; a sorted array + binary search uses less.
- **Keys are a small dense integer range** → a plain `int[]`/`boolean[]` array as a "direct-address table" is faster and lighter than a HashMap.
- **You need worst-case guarantees** (e.g., adversarial inputs) → hashing is average `O(1)` but worst `O(log n)`; balanced trees give guaranteed `O(log n)`.
- **Mutable keys** → never use a mutable object as a key; if its fields change, its hashCode changes and you lose it.

---

## Java code templates

### Counting (two idioms)
```java
// getOrDefault
map.put(key, map.getOrDefault(key, 0) + 1);
// merge (cleanest)
map.merge(key, 1, Integer::sum);
```

### Grouping (build lists per key)
```java
map.computeIfAbsent(key, k -> new ArrayList<>()).add(value);
```

### Safe read with default
```java
int v = map.getOrDefault(key, 0);
```

### Iterating entries
```java
for (Map.Entry<String,Integer> e : map.entrySet()) {
    String k = e.getKey();
    int    v = e.getValue();
}
```

> `merge`, `computeIfAbsent`, and `getOrDefault` eliminate the verbose `if (containsKey) ... else ...` blocks — use them.

---

## 🎤 "See this clue → use a hashmap"

| Clue in the prompt | Move |
|---|---|
| "contains duplicate" / "first repeated" | **HashSet** seen |
| "two numbers that add up to..." | **complement HashMap** (Two Sum) |
| "how many / most frequent / first unique" | **frequency HashMap** (or int[26]) |
| "group anagrams" / "items with same key" | **HashMap of lists**, signature key |
| "count subarrays with sum k" | **prefix sum + HashMap** |
| "subarray with equal 0s and 1s" | map 0→-1, prefix sum + HashMap |
| "longest substring without repeating chars" | sliding window + **HashSet/HashMap** |
| "need sorted keys / floor / ceiling / range" | **TreeMap** (NOT HashMap) |
| "intersection / difference of two collections" | put one in a **HashSet** |
| "is it an anagram" | char-count map / int[26] |

---

## ⚡ Rapid-Fire Q&A

1. **Q:** What is a hash function? **A:** A deterministic map from a key to an integer used to pick a bucket.
2. **Q:** Three properties of a good hash function? **A:** Deterministic, uniform distribution, fast.
3. **Q:** If you override equals(), what else must you override? **A:** `hashCode()` — consistently.
4. **Q:** Average vs worst-case HashMap get? **A:** `O(1)` average; `O(log n)` worst (treeified bucket in Java).
5. **Q:** What is a collision? **A:** Two keys mapping to the same bucket.
6. **Q:** How does Java handle collisions? **A:** Chaining (linked list), treeified to a red-black tree at ≥8 nodes.
7. **Q:** What's the load factor and its default? **A:** size/capacity threshold for resizing; default `0.75`.
8. **Q:** What happens at the load-factor threshold? **A:** Capacity doubles and entries are rehashed.
9. **Q:** Chaining vs open addressing? **A:** Chaining stores collisions in per-bucket lists; open addressing probes other slots.
10. **Q:** HashSet internally? **A:** A HashMap using only keys.
11. **Q:** HashMap vs TreeMap — key difference? **A:** HashMap unordered `O(1)`; TreeMap sorted `O(log n)`.
12. **Q:** When use TreeMap over HashMap? **A:** Need sorted keys, ranges, or floor/ceiling queries.
13. **Q:** When use LinkedHashMap? **A:** Need predictable insertion order / LRU cache.
14. **Q:** Two Sum in O(n) — how? **A:** For each x, check a HashMap for `target - x` (complement).
15. **Q:** Idiom to count occurrences? **A:** `map.merge(k, 1, Integer::sum)` or `getOrDefault`.
16. **Q:** Idiom to group into lists? **A:** `computeIfAbsent(k, x -> new ArrayList<>()).add(v)`.
17. **Q:** Anagram-grouping key? **A:** Sorted characters or a character-count signature string.
18. **Q:** Count subarrays summing to k — pattern? **A:** Prefix sum + HashMap of seen prefix counts.
19. **Q:** Why seed the prefix map with {0:1}? **A:** To count subarrays starting at index 0.
20. **Q:** Subarray with equal 0s and 1s — trick? **A:** Map 0→-1, then it's "subarray with sum 0".
21. **Q:** When does hashing turn O(n²) into O(n)? **A:** When a nested pair/duplicate/sum scan can be replaced by "have I seen X?".
22. **Q:** Cost of the speedup? **A:** `O(n)` extra space.
23. **Q:** When NOT to use a HashMap? **A:** Need order/ranges (use TreeMap), tight memory, or dense-int keys (use an array).
24. **Q:** Best structure for floor/ceiling queries? **A:** `TreeMap` (`floorKey`/`ceilingKey`).
25. **Q:** Why never use a mutable object as a key? **A:** Changing its fields changes its hashCode → the entry becomes unreachable.
