# 06 — Linked List

> Linked lists are less about the structure and more about **pointer choreography**. The
> interview wins come from four reusable patterns: **dummy node**, **fast & slow pointers**,
> **in-place reversal**, and **merge two sorted lists**. Get the ASCII diagrams in your head
> and most list problems collapse into one of these.

---

## TL;DR — Pattern triggers

```
"reverse the list / a sublist / in groups of k"   → IN-PLACE REVERSAL
"detect a cycle / find cycle start"               → FAST & SLOW (Floyd's)
"find the middle"                                 → FAST & SLOW
"nth node from the end"                            → TWO POINTERS (gap of n)
"merge / sort / partition"                         → DUMMY NODE + pointer splicing
"remove node(s)"                                   → DUMMY NODE (handles head removal)
"reorder / palindrome list"                        → find middle + reverse + merge
```

---

## The structure

A linked list is a chain of **nodes**; each node holds a value and a **pointer** to the next
node. Unlike arrays, the elements are **not contiguous** in memory.

### Singly linked
```
head
 │
 ▼
┌───┬───┐   ┌───┬───┐   ┌───┬───┐
│ 1 │ ●─┼──▶│ 2 │ ●─┼──▶│ 3 │ ●─┼──▶ null
└───┴───┘   └───┴───┘   └───┴───┘
```

### Doubly linked (prev + next)
```
null ◀─┬───┬───┬─▶  ◀─┬───┬───┬─▶  ◀─┬───┬───┬─▶ null
       │ ● │ 1 │ ● │   │ ● │ 2 │ ● │   │ ● │ 3 │ ● │
       └───┴───┴───┘   └───┴───┴───┘   └───┴───┴───┘
```

### Circular
The last node points back to the head (or to some earlier node) instead of `null`.
```
┌───┬───┐   ┌───┬───┐   ┌───┬───┐
│ 1 │ ●─┼──▶│ 2 │ ●─┼──▶│ 3 │ ●─┼──┐
└───┴───┘   └───┴───┘   └───┴───┘  │
   ▲                               │
   └───────────────────────────────┘
```

## Node in Java
```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}

// Doubly linked:
class DListNode {
    int val;
    DListNode prev, next;
}
```

---

## Linked List vs Array

| Operation                     | Array        | Linked List          |
|-------------------------------|--------------|----------------------|
| Access by index               | **O(1)**     | O(n) (must walk)     |
| Search (unsorted)             | O(n)         | O(n)                 |
| Insert/delete at **front**    | O(n) (shift) | **O(1)**             |
| Insert/delete at **end**      | O(1)* amortized | O(1) with tail ptr / O(n) without |
| Insert/delete in **middle**   | O(n) (shift) | O(1) *if you have the node*; O(n) to find it |
| Memory                        | contiguous, cache-friendly | scattered, per-node pointer overhead |
| Resize                        | may reallocate | grows naturally    |

> **When to choose a linked list:** frequent insertions/deletions at the ends or at a known
> node, no need for random access, and unknown/volatile size.
> **When to choose an array:** need random access by index, want cache locality, mostly reads.
> In practice Java's `ArrayList` wins most of the time due to cache behavior; reach for
> `LinkedList` rarely. But interviewers love the manual pointer work — that's the real point.

---

## Core operations with pointer diagrams

### Insert after a node `p`
```
before:   p ─▶ X ─▶ ...
new node: n(val)

  n.next = p.next;   // n ─▶ X
  p.next = n;        // p ─▶ n

after:    p ─▶ n ─▶ X ─▶ ...
```
```java
void insertAfter(ListNode p, int val) {
    ListNode n = new ListNode(val);
    n.next = p.next;     // STEP 1: link new node forward FIRST
    p.next = n;          // STEP 2: then relink predecessor
}
```
> ⚠️ **Order matters.** If you do `p.next = n` first, you lose the reference to `X` (the old next).

### Delete the node after `p`
```
before:   p ─▶ D ─▶ Y ─▶ ...
  p.next = p.next.next;   // p ─▶ Y  (D is now unreachable → GC'd)
after:    p ─▶ Y ─▶ ...
```

### Search
```java
ListNode find(ListNode head, int target) {
    for (ListNode cur = head; cur != null; cur = cur.next)
        if (cur.val == target) return cur;
    return null;   // O(n)
}
```

---

# THE KEY PATTERNS ⭐

## Pattern 1 — Dummy / Sentinel Node ⭐

Create a fake node *before* the head so the "real" head is never a special case. Lets you
handle **removing/inserting at the head** with the same code as anywhere else.

```
dummy ─▶ head ─▶ ... 
  ↑
  return dummy.next at the end (the real, possibly-new head)
```

### Template — Remove all nodes with a target value
```java
ListNode removeElements(ListNode head, int target) {
    ListNode dummy = new ListNode(0, head);
    ListNode prev = dummy;
    while (prev.next != null) {
        if (prev.next.val == target) prev.next = prev.next.next;  // unlink
        else                         prev = prev.next;
    }
    return dummy.next;   // new head (head itself may have been removed)
}
```
> WHY: without a dummy, removing the head requires special-case code. The sentinel makes the
> head "just another node."

---

## Pattern 2 — Fast & Slow Pointers ⭐ (Floyd's)

Two pointers, `slow` moves 1 step, `fast` moves 2. Used for cycles, middle, nth-from-end.

### 2a. Find the middle
```
fast moves twice as fast → when fast hits the end, slow is at the middle.

[1]──[2]──[3]──[4]──[5]──null
 s    
 f
        s
        f
              s
              f → null-ish → slow at middle (3)
```
```java
ListNode middle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;        // +1
        fast = fast.next.next;   // +2
    }
    return slow;   // for even length, returns the SECOND middle
}
```

### 2b. Detect a cycle
```
If there's a loop, fast eventually laps slow and they MEET inside the loop.
No loop → fast reaches null.
```
```java
boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;   // they met → cycle
    }
    return false;
}
```

### 2c. Find the cycle's START node (Floyd's, part 2)
After they meet, reset one pointer to head; advance both by 1 — they meet at the cycle start.
```java
ListNode detectCycleStart(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {                 // meeting point found
            ListNode p = head;
            while (p != slow) { p = p.next; slow = slow.next; }
            return p;                        // cycle entry
        }
    }
    return null;
}
```
> 🎤 **Why does resetting to head work?** Let the distance from head to the cycle start be `a`,
> and from the start to the meeting point be `b`. The math (distance fast travels = 2× slow's)
> shows the remaining loop distance back to the start also equals `a`. So a pointer from head and
> one from the meeting point, both at speed 1, converge exactly at the cycle entry.

### 2d. Nth node from the end (gap of n)
```
Advance `fast` n steps first, THEN move both until fast hits the end.
The gap of n means slow lands n-from-end.

n=2:   [1][2][3][4][5]
        s        f          ← fast started 2 ahead
              s        f
                    s        f→null  → slow at 4 (2nd from end)
```
```java
ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0, head);   // dummy handles "remove the head" case
    ListNode fast = dummy, slow = dummy;
    for (int i = 0; i < n; i++) fast = fast.next;   // create the gap
    while (fast.next != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;                // unlink the nth-from-end
    return dummy.next;
}
```

---

## Pattern 3 — In-Place Reversal ⭐⭐

The single most-tested list skill. Walk the list flipping each `next` pointer backward.

### Iterative — step-by-step pointer diagram
```
Reverse 1 ─▶ 2 ─▶ 3 ─▶ null

Pointers: prev, cur, nxt

start:   prev=null   cur→[1]→[2]→[3]→null

step 1:  nxt = cur.next        (save [2])
         cur.next = prev       null ◀─[1]   [2]→[3]
         prev = cur            prev=[1]
         cur  = nxt            cur=[2]

step 2:  nxt=[3]; [2].next=[1]; prev=[2]; cur=[3]
         null ◀─[1]◀─[2]   [3]→null

step 3:  nxt=null; [3].next=[2]; prev=[3]; cur=null
         null ◀─[1]◀─[2]◀─[3]   cur=null → DONE

return prev  (the new head = [3])
```
```java
ListNode reverse(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode nxt = cur.next;   // 1. SAVE next (or you lose the rest of the list)
        cur.next = prev;           // 2. flip the pointer
        prev = cur;                // 3. advance prev
        cur = nxt;                 // 4. advance cur
    }
    return prev;                   // prev is the new head
}
```

### Recursive reversal
```java
ListNode reverseRec(ListNode head) {
    if (head == null || head.next == null) return head;  // base: empty or single node
    ListNode newHead = reverseRec(head.next);   // reverse the rest
    head.next.next = head;   // the node ahead now points back to me
    head.next = null;        // I become the new tail
    return newHead;          // unchanged all the way up
}
```
```
reverseRec on 1→2→3:
  recurse to 3 (newHead = 3)
  unwind at 2:  3.next... actually 2.next.next = 2  → 3→2 ; 2.next = null
  unwind at 1:  2.next.next = 1  → 2→1 ; 1.next = null
  result: 3→2→1
```
> ⚠️ **#1 pitfall:** forgetting to save `cur.next` before overwriting it. Once you do
> `cur.next = prev`, the original forward link is gone — save it first.
> Recursive version uses O(n) stack space; iterative is O(1) — prefer iterative when asked.

---

## Pattern 4 — Merge Two Sorted Lists ⭐

Splice nodes from two sorted lists into one, using a **dummy** to anchor the result.

```
a: 1 → 4 → 5
b: 2 → 3 → 6

dummy → (pick smaller head each step) → 1 → 2 → 3 → 4 → 5 → 6
```
```java
ListNode mergeTwoLists(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; }
        else                { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = (a != null) ? a : b;   // attach the remaining tail
    return dummy.next;
}
```
> WHY a dummy here: you don't yet know which list owns the smaller head, so the sentinel lets
> you build the result without branching on "is this the first node?"

---

## Composite example — Reorder / Palindrome (combine 3 patterns)

"Is this list a palindrome?" = **find middle** (fast/slow) + **reverse second half** + compare.
"Reorder L0→Ln→L1→Ln-1…" = find middle + reverse second half + merge alternately. These show
why mastering the four primitives pays off — hard problems are just compositions.

---

## Common pitfalls ⭐

| Pitfall                                   | Fix                                              |
|-------------------------------------------|--------------------------------------------------|
| Losing the rest of the list on reversal   | Save `cur.next` **before** reassigning it.       |
| NullPointerException walking off the end  | Guard `while (fast != null && fast.next != null)`|
| Special-casing the head for insert/delete | Use a **dummy/sentinel** node.                   |
| Creating an accidental cycle              | Set the new tail's `next = null` when splitting. |
| Off-by-one in nth-from-end                | Use a dummy and create the gap before moving both.|
| Even vs odd middle confusion              | Decide if you want the first or second middle, then set the loop condition accordingly. |
| Returning `head` after reversal           | Return `prev` (iterative) / `newHead` (recursive). |

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Singly vs doubly linked list difference?
   **A:** Doubly has a `prev` pointer too, enabling O(1) backward traversal and easier deletion of a known node.

2. **Q:** Array vs linked list — access by index?
   **A:** Array O(1); linked list O(n) (must walk from head).

3. **Q:** Where is a linked list strictly better than an array?
   **A:** O(1) insert/delete at the front (or at a known node), versus O(n) shifting in an array.

4. **Q:** What is a dummy/sentinel node and why use it?
   **A:** A fake node before the head so head insertions/removals need no special case; return `dummy.next`.

5. **Q:** Fast & slow pointer speeds?
   **A:** Slow +1 per step, fast +2.

6. **Q:** How do fast/slow pointers find the middle?
   **A:** When fast reaches the end, slow is at the middle (the loop runs while `fast` and `fast.next` are non-null).

7. **Q:** How do you detect a cycle?
   **A:** Floyd's: if fast and slow ever meet, there's a cycle; if fast hits null, there isn't.

8. **Q:** After detecting a cycle, how do you find its start?
   **A:** Reset one pointer to head, advance both by 1; they meet at the cycle entry.

9. **Q:** Why does resetting to head find the cycle start?
   **A:** Distance head→start equals distance meeting-point→start (from the 2× speed relation).

10. **Q:** How to find the nth node from the end in one pass?
    **A:** Advance `fast` n steps ahead, then move both until fast ends; slow is n-from-end. Use a dummy.

11. **Q:** Iterative reversal — the four steps?
    **A:** Save `nxt = cur.next`; `cur.next = prev`; `prev = cur`; `cur = nxt`.

12. **Q:** What does iterative reverse return?
    **A:** `prev` — the new head.

13. **Q:** Space complexity: iterative vs recursive reversal?
    **A:** Iterative O(1); recursive O(n) due to call-stack depth.

14. **Q:** Recursive reversal core lines?
    **A:** `head.next.next = head; head.next = null;` then return the unchanged `newHead`.

15. **Q:** Most common reversal bug?
    **A:** Overwriting `cur.next` before saving it, losing the rest of the list.

16. **Q:** Merge two sorted lists — what anchors the result?
    **A:** A dummy node; `tail` splices the smaller head each step, then attaches the leftover tail.

17. **Q:** Time/space of merging two sorted lists?
    **A:** O(n+m) time, O(1) extra space (relinking, no new nodes).

18. **Q:** How do you check if a list is a palindrome efficiently?
    **A:** Find the middle, reverse the second half, compare both halves — O(n) time, O(1) space.

19. **Q:** What guard prevents NPE in fast/slow loops?
    **A:** `while (fast != null && fast.next != null)`.

20. **Q:** Deleting a known middle node in a singly list — what's needed?
    **A:** A pointer to its predecessor; then `prev.next = prev.next.next`. (Or copy next's value if no predecessor.)

21. **Q:** Why are arrays often faster than linked lists in practice?
    **A:** Contiguous memory → better cache locality; linked nodes are scattered with pointer overhead.

22. **Q:** Reverse-in-groups-of-k and reorder problems build on which primitives?
    **A:** In-place reversal + dummy node (+ find-middle / merge) — compositions of the core patterns.
