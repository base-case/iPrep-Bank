# 15 — Bit Manipulation

> Bit tricks feel like magic but are just a small set of patterns. They show up when a problem
> says **"appears once/twice"**, **"power of two"**, **"subsets of a small set"**, or
> **"without extra space"**. Master XOR and the i-th-bit operations and you've covered most of it.

---

## 1. Binary Representation & Two's Complement

A number is stored as bits (base 2). In Java an `int` is **32 bits**, a `long` is 64.

```
   decimal 13  =  0000 0000 0000 0000 0000 0000 0000 1101
                                                    8+4+0+1 = 13
```

**Signed vs unsigned:** Java's `int`/`long` are **signed** (no unsigned types except via methods).
The **most significant bit (MSB)** is the sign bit: 0 = non-negative, 1 = negative.

**Two's complement** (how negatives are stored): to get `-x`, **flip all bits and add 1**.

```
    5  = 0000 0101
   ~5  = 1111 1010   (flip)
   +1  = 1111 1011  = -5

   Why? It makes addition "just work": 5 + (-5) overflows cleanly to 0.
```

🎤 **"How are negative numbers stored?"** → Two's complement: invert the bits of the positive value
and add 1. The leading bit indicates the sign.

---

## 2. Bitwise Operators ⭐

| Op | Symbol | Meaning |
|----|--------|---------|
| AND | `&` | 1 only if **both** bits are 1 |
| OR | `\|` | 1 if **either** bit is 1 |
| XOR | `^` | 1 if bits **differ** |
| NOT | `~` | flips every bit |
| Left shift | `<<` | shift bits left (×2 per shift) |
| Right shift (arith) | `>>` | shift right, **keeps sign** |
| Right shift (logical) | `>>>` | shift right, **fills 0** (Java-specific) |

### Truth tables

```
   A B | A&B  A|B  A^B
   0 0 |  0    0    0
   0 1 |  0    1    1
   1 0 |  0    1    1
   1 1 |  1    1    0
```

### Examples

```java
6 & 3   // 0110 & 0011 = 0010 = 2
6 | 3   // 0110 | 0011 = 0111 = 7
6 ^ 3   // 0110 ^ 0011 = 0101 = 5
~6      // ...11111001 = -7        (two's complement)
1 << 4  // 0001 -> 10000 = 16      (1 * 2^4)
20 >> 2 // 10100 -> 101 = 5        (20 / 2^2)
```

### `>>` vs `>>>` in Java ⭐

```java
-8 >> 1   // = -4   arithmetic: sign bit (1) is preserved
-8 >>> 1  // = 2147483644   logical: a 0 is shifted in from the left
```

⚠️ Use `>>>` when treating an int as a raw bit pattern (e.g. unsigned-style operations, hashing).
Use `>>` for normal signed division-by-powers-of-two.

---

## 3. Common Single-Bit Tricks ⭐

Let `i` be a 0-indexed bit position (bit 0 = least significant).

```java
// Check the i-th bit (is it 1?)
boolean isSet = (n & (1 << i)) != 0;

// Set the i-th bit to 1
n = n | (1 << i);

// Clear the i-th bit to 0
n = n & ~(1 << i);

// Toggle the i-th bit
n = n ^ (1 << i);
```

```
   n = 1010 (10), i = 2
   1 << 2     = 0100
   check:  1010 & 0100 = 0000  -> bit 2 is 0
   set:    1010 | 0100 = 1110  (14)
   clear:  1010 & 1011 = 1010  (unchanged, was already 0)
   toggle: 1010 ^ 0100 = 1110  (14)
```

### Check if a number is a power of two
A power of two has **exactly one set bit**. `n & (n-1)` clears the lowest set bit — if the result
is 0 (and n > 0), it had only one bit.

```java
boolean isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
//  8 = 1000, 7 = 0111, 8 & 7 = 0000  -> power of two
//  6 = 0110, 5 = 0101, 6 & 5 = 0100  -> not
```

### Count set bits — Brian Kernighan's algorithm
`n & (n-1)` removes the lowest set bit; loop until n is 0. Runs once per set bit (not per bit).

```java
int countBits(int n) {
    int count = 0;
    while (n != 0) {
        n &= (n - 1);    // drop lowest set bit
        count++;
    }
    return count;
}
// Or just: Integer.bitCount(n);
```

### Isolate the lowest set bit

```java
int lowest = n & (-n);   // n & two's-complement(n)
// n = 1100 -> -n = ...0100 -> n & -n = 0100 (the lowest 1)
```

### Swap two numbers without a temp variable

```java
a = a ^ b;
b = a ^ b;   // = (a^b)^b = a
a = a ^ b;   // = (a^b)^a = b
```

---

## 4. XOR Patterns ⭐

XOR is the star of bit-manipulation interview questions. Memorize these properties:

```
   x ^ 0 = x          (identity)
   x ^ x = 0          (self-inverse)
   x ^ y = y ^ x      (commutative)
   a ^ b ^ a = b      (pairs cancel out)
```

### Single Number — find the element that appears once (others twice)
XOR everything: pairs cancel to 0, the lone element survives. **O(n) time, O(1) space.**

```java
int singleNumber(int[] nums) {
    int x = 0;
    for (int v : nums) x ^= v;
    return x;     // all duplicates cancel, the unique one remains
}
```

### Missing Number — find the missing value in 0..n
XOR all indices with all values; everything pairs up except the missing number.

```java
int missingNumber(int[] nums) {
    int x = nums.length;                 // start with n
    for (int i = 0; i < nums.length; i++)
        x ^= i ^ nums[i];                // pair index with value
    return x;
}
```

🎤 **"Why does XOR solve 'appears once' problems?"** → Because `x ^ x = 0` and `x ^ 0 = x`, every
value that appears an even number of times cancels itself out, leaving only the odd-occurrence one.

---

## 5. Bitmasking — subsets & state compression ⭐

An integer's bits can represent a **set** over a small universe (≤ ~20–30 elements). Bit `i` set
means "element i is in the set." This is the bridge to **bitmask DP**.

### Generate all subsets of a set of size n
There are `2^n` subsets; loop a mask from `0` to `2^n - 1`. Each mask IS a subset.

```java
List<List<Integer>> subsets(int[] nums) {
    int n = nums.length;
    List<List<Integer>> result = new ArrayList<>();
    for (int mask = 0; mask < (1 << n); mask++) {   // 0 .. 2^n - 1
        List<Integer> subset = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if ((mask & (1 << i)) != 0)              // is element i in this subset?
                subset.add(nums[i]);
        }
        result.add(subset);
    }
    return result;
}
```

```
   n = 3, masks 000..111:
   000 -> {}        100 -> {nums[2]}
   001 -> {nums[0]} 101 -> {nums[0], nums[2]}
   010 -> {nums[1]} 110 -> {nums[1], nums[2]}
   011 -> {0,1}     111 -> {0,1,2}
```

### State compression
Use a single int as the DP state instead of a boolean array — e.g. "which cities visited" in the
Travelling Salesman Problem: `dp[mask][i]` = best cost having visited the set `mask`, now at `i`.
A 20-element set fits in one int; `1 << 20 ≈ 1M` states.

🎤 **"When can you use a bitmask as state?"** → When the set of things is small (≤ ~20–22), so
`2^n` states fit in memory and an int/long can hold the mask.

---

## 6. Java Specifics

| Need | Use |
|------|-----|
| Count set bits | `Integer.bitCount(n)` / `Long.bitCount(n)` |
| Leading/trailing zeros | `Integer.numberOfLeadingZeros / numberOfTrailingZeros` |
| Highest one bit | `Integer.highestOneBit(n)` |
| Reverse bits | `Integer.reverse(n)` |
| Logical right shift | `>>>` (fills 0, ignores sign) |
| Arithmetic right shift | `>>` (preserves sign) |
| Binary string | `Integer.toBinaryString(n)` |

⚠️ Reminders:
- `int` is **32-bit signed**; left-shifting into the sign bit (`1 << 31`) gives `Integer.MIN_VALUE`.
- `1 << 31` overflows the sign; for big masks (> 31 bits) use `long` and `1L << i`.
- Operator precedence: `&`, `^`, `|` are **lower** than `==`. Always parenthesize:
  `(n & mask) != 0`, not `n & mask != 0`.

---

## 7. Recognition Clues

| Problem says... | Reach for... |
|-----------------|--------------|
| "every element appears twice except one" | **XOR all** (single number) |
| "missing number in 0..n" | **XOR** indices with values |
| "is it a power of two?" | `n > 0 && (n & (n-1)) == 0` |
| "count the 1 bits / hamming weight" | **Brian Kernighan** / `Integer.bitCount` |
| "generate all subsets" (small n) | **Bitmask** loop `0 .. 2^n-1` |
| "set/clear/toggle a flag" | i-th bit operations |
| "without extra space / O(1) space" | Often a bit trick (XOR / in-place mask) |
| "small set of states, visit all" (TSP) | **Bitmask DP** (state compression) |

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Size of `int` in Java? **A:** 32 bits, signed.
2. **Q:** How are negatives stored? **A:** Two's complement (flip bits, add 1).
3. **Q:** `x ^ x` = ? **A:** 0.
4. **Q:** `x ^ 0` = ? **A:** x.
5. **Q:** Check i-th bit? **A:** `(n & (1 << i)) != 0`.
6. **Q:** Set i-th bit? **A:** `n | (1 << i)`.
7. **Q:** Clear i-th bit? **A:** `n & ~(1 << i)`.
8. **Q:** Toggle i-th bit? **A:** `n ^ (1 << i)`.
9. **Q:** Test power of two? **A:** `n > 0 && (n & (n-1)) == 0`.
10. **Q:** What does `n & (n-1)` do? **A:** Clears the lowest set bit.
11. **Q:** Isolate lowest set bit? **A:** `n & (-n)`.
12. **Q:** Count set bits algorithm? **A:** Brian Kernighan (loop `n &= n-1`).
13. **Q:** Java method to count bits? **A:** `Integer.bitCount(n)`.
14. **Q:** Find the single number among pairs? **A:** XOR all elements.
15. **Q:** Find missing number 0..n? **A:** XOR all indices and values.
16. **Q:** Swap without temp? **A:** Three XORs: `a^=b; b^=a; a^=b;`.
17. **Q:** `<<` does what numerically? **A:** Multiplies by 2 per shift.
18. **Q:** `>>` vs `>>>`? **A:** `>>` keeps sign; `>>>` fills 0 (logical).
19. **Q:** `-8 >>> 1` = ? **A:** A large positive (2147483644), zero shifted in.
20. **Q:** Number of subsets of n elements? **A:** 2^n.
21. **Q:** Loop range to enumerate subsets? **A:** `0` to `(1 << n) - 1`.
22. **Q:** When is bitmask DP feasible? **A:** Small set, n ≤ ~20–22.
23. **Q:** Mask for > 31 bits — what type? **A:** `long`, with `1L << i`.
24. **Q:** Precedence gotcha with `&`? **A:** Lower than `==`; parenthesize.
25. **Q:** `~5` equals? **A:** -6 (two's complement of flip).
