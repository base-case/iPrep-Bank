# 08 — Trees & Binary Search Trees ⭐

> **Goal:** Speak tree terminology fluently, traverse in every order (recursive + iterative + BFS), reason about BST operations and balance, and recognize the handful of recursive patterns that power almost every tree interview question.

---

## 1. Terminology

```
              (10)            <- root (no parent)
             /    \
          (5)      (15)       <- 5,15 are children of 10; 10 is their parent
         /  \         \
      (3)   (7)       (20)    <- 3,7,20 are LEAVES (no children)
```

| Term | Meaning |
|------|---------|
| **Root** | Top node, no parent |
| **Leaf** | Node with no children |
| **Edge** | Link between parent and child |
| **Height (of node)** | Edges on the **longest path down to a leaf**. Leaf height = 0 |
| **Depth (of node)** | Edges from the **root down to that node**. Root depth = 0 |
| **Height of tree** | Height of the root |
| **Subtree** | A node plus all its descendants |
| **Balanced** | For every node, left & right heights differ by ≤ 1 → height ≈ log n |
| **Ancestor / Descendant** | Nodes above / below on the same path |

**Height vs Depth memory hook:** Depth counts *down from the root* (how deep you've dug). Height counts *up from the leaves* (how tall you stand).

---

## 2. Tree Types

```
FULL: every node has 0 or 2 children     COMPLETE: all levels full except last,
        (10)                              last level filled LEFT to RIGHT
       /    \                                     (10)
     (5)    (15)                                 /    \
                                              (5)      (15)
PERFECT: full AND all leaves at same level   /  \      /
        (10)                              (3)   (7)  (12)
       /    \                             ^ used for HEAP storage in arrays
     (5)    (15)
    /  \    /  \
  (3) (7)(12)(20)
```

| Type | Definition |
|------|-----------|
| **Full** | Every node has 0 or 2 children |
| **Complete** | All levels full except possibly the last, which fills left→right (heaps!) |
| **Perfect** | Full + all leaves on the same level (has exactly 2^h − 1 nodes) |
| **Balanced** | Height stays ~log n (AVL, Red-Black guarantee this) |
| **Degenerate** | Each node has one child → behaves like a linked list (height n) |

### Binary Tree vs BST

- **Binary tree:** each node ≤ 2 children. No ordering rule.
- **Binary Search Tree (BST):** for every node — **all left descendants < node < all right descendants**. This ordering enables O(log n) search when balanced.

```
   Binary Tree (no order)        BST (ordered)
        (8)                          (8)
       /   \                        /   \
     (3)   (1)                    (3)   (10)
     /                            /  \      \
   (9)                          (1)  (6)   (14)
```

---

## 3. Java Node Structure

```java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}
```
Recursion is *natural* for trees: a tree is defined recursively (a node + left subtree + right subtree), so most algorithms mirror that shape.

---

## 4. Traversals ⭐

Reference tree for all examples:

```
            (1)
           /   \
         (2)    (3)
        /   \
      (4)   (5)
```

### Depth-First (DFS) — three orders

The order is defined by **when you visit the current node** relative to its children:

| Order | Pattern | Output above | Primary use |
|-------|---------|--------------|-------------|
| **Inorder** | Left → **Node** → Right | `4 2 5 1 3` | **BST → sorted ascending** ⭐ |
| **Preorder** | **Node** → Left → Right | `1 2 4 5 3` | Copy/serialize a tree (root first) |
| **Postorder** | Left → Right → **Node** | `4 5 2 3 1` | Delete tree, compute height/values bottom-up |

```java
void inorder(TreeNode n, List<Integer> out) {
    if (n == null) return;
    inorder(n.left, out);
    out.add(n.val);          // <- move this line for pre/post order
    inorder(n.right, out);
}
```
⭐ **Inorder of a BST yields a fully sorted sequence.** This single fact validates BSTs, finds the kth smallest, etc.

### Iterative traversals (when recursion depth is a risk)

**Inorder (explicit stack):**
```java
void inorderIter(TreeNode root) {
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode cur = root;
    while (cur != null || !stack.isEmpty()) {
        while (cur != null) { stack.push(cur); cur = cur.left; } // go left
        cur = stack.pop();
        System.out.print(cur.val + " ");                         // visit
        cur = cur.right;                                          // go right
    }
}
```

**Preorder (explicit stack):** push root; pop+visit; push **right then left** (so left pops first).
```java
Deque<TreeNode> st = new ArrayDeque<>(); st.push(root);
while (!st.isEmpty()) {
    TreeNode n = st.pop(); visit(n);
    if (n.right != null) st.push(n.right);
    if (n.left  != null) st.push(n.left);
}
```

### Breadth-First (BFS) / Level-Order ⭐ — use a Queue

Visit level by level, top to bottom. Output: `1 2 3 4 5`.

```java
void levelOrder(TreeNode root) {
    if (root == null) return;
    Queue<TreeNode> q = new LinkedList<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();              // # nodes on THIS level
        for (int i = 0; i < size; i++) {  // process one level at a time
            TreeNode n = q.poll();
            System.out.print(n.val + " ");
            if (n.left  != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        // here: one full level processed (great for "level averages", zigzag, right-side view)
    }
}
```
**When BFS:** shortest path / minimum depth, level-by-level processing, "right side view", "level order". DFS uses a **stack** (or recursion); BFS uses a **queue**.

All traversals are **O(n) time** (visit each node once) and **O(h) space** for DFS recursion / **O(width)** for BFS queue.

---

## 5. BST Operations

### Search — O(log n) balanced, O(n) worst

```java
TreeNode search(TreeNode n, int target) {
    if (n == null || n.val == target) return n;
    return target < n.val ? search(n.left, target) : search(n.right, target);
}
```
Each comparison **discards half** the remaining tree — that's where log n comes from. In a degenerate (linked-list-shaped) BST, you discard nothing → O(n).

### Insert

Walk down as in search; attach the new node where you fall off (hit `null`).
```java
TreeNode insert(TreeNode n, int val) {
    if (n == null) return new TreeNode(val);
    if (val < n.val) n.left  = insert(n.left, val);
    else             n.right = insert(n.right, val);
    return n;
}
```

### Delete — three cases ⭐

```
Case 1: leaf            -> just remove it
Case 2: one child       -> replace node with its child
Case 3: two children    -> replace value with INORDER SUCCESSOR
                           (smallest in right subtree), then delete that
```

```
Delete 5 (two children):           Find successor = min of right subtree = 6
        (8)                                   (8)
       /   \           --->                  /   \
     (5)   (10)                            (6)   (10)
     /  \                                  /
   (3)  (7)(6)...                        (3) (7)
```
```java
TreeNode delete(TreeNode n, int val) {
    if (n == null) return null;
    if (val < n.val) n.left  = delete(n.left, val);
    else if (val > n.val) n.right = delete(n.right, val);
    else {                                   // found node to delete
        if (n.left == null) return n.right;  // 0 or 1 child
        if (n.right == null) return n.left;
        TreeNode succ = n.right;             // inorder successor
        while (succ.left != null) succ = succ.left;
        n.val = succ.val;                    // copy successor value
        n.right = delete(n.right, succ.val); // delete successor
    }
    return n;
}
```

### Why balance matters

| Shape | Height | Search/Insert/Delete |
|-------|--------|----------------------|
| Balanced | ~log₂ n | **O(log n)** |
| Degenerate (sorted insert) | n | **O(n)** — no better than a list |

Inserting already-sorted data into a plain BST produces the worst case. **Self-balancing trees** fix this.

---

## 6. Balanced Trees (Conceptual)

You won't code these in an interview, but explain *why* they exist and the idea.

| Tree | Idea | Balance guarantee |
|------|------|-------------------|
| **AVL** | Strictly balanced; rotations keep `|height(L) − height(R)| ≤ 1` at every node | Tightest balance → fastest lookups, more rotations on write |
| **Red-Black** | Color rules + rotations keep longest path ≤ 2× shortest | Looser balance → fewer rotations, faster inserts/deletes |

Both guarantee **O(log n)** for search/insert/delete by performing **rotations** (local restructurings) after modifications. Red-Black backs Java's `TreeMap`/`TreeSet`. **Takeaway:** balancing trades a little work per write to guarantee log-n operations forever, avoiding the degenerate O(n) case.

---

## 7. Common Tree Patterns ⭐

Almost all of these are **"solve children first, then combine"** — i.e. recurse, then use the returned values (postorder thinking).

### Height / Max Depth
```java
int height(TreeNode n) {
    if (n == null) return 0;
    return 1 + Math.max(height(n.left), height(n.right));
}
```

### Diameter (longest path between any two nodes)
At each node the longest path *through* it = leftHeight + rightHeight. Track a global max while computing heights.
```java
int diameter = 0;
int depth(TreeNode n) {
    if (n == null) return 0;
    int l = depth(n.left), r = depth(n.right);
    diameter = Math.max(diameter, l + r);  // path through this node
    return 1 + Math.max(l, r);
}
```

### Lowest Common Ancestor (LCA)

**General binary tree:** if both targets appear in different subtrees, current node is the LCA.
```java
TreeNode lca(TreeNode n, TreeNode p, TreeNode q) {
    if (n == null || n == p || n == q) return n;
    TreeNode l = lca(n.left, p, q), r = lca(n.right, p, q);
    if (l != null && r != null) return n;   // split point = LCA
    return l != null ? l : r;
}
```
**BST shortcut:** use ordering — go left if both smaller, right if both larger, else current node is the LCA. O(h).

### Path Sum (root-to-leaf equals target)
```java
boolean hasPathSum(TreeNode n, int target) {
    if (n == null) return false;
    if (n.left == null && n.right == null) return n.val == target; // leaf
    int rem = target - n.val;
    return hasPathSum(n.left, rem) || hasPathSum(n.right, rem);
}
```

### Validate BST ⭐

Pass down a valid **(min, max)** range — node must fall strictly inside it. (Comparing only to direct children is a classic bug — a deep descendant can still violate.)
```java
boolean isValid(TreeNode n, long min, long max) {
    if (n == null) return true;
    if (n.val <= min || n.val >= max) return false;
    return isValid(n.left, min, n.val) && isValid(n.right, n.val, max);
}
// call: isValid(root, Long.MIN_VALUE, Long.MAX_VALUE)
```
*Alternative:* an inorder traversal must be strictly increasing.

### Serialize / Deserialize

Convert tree ↔ string (e.g. preorder with `null` markers `#`). Preorder makes reconstruction easy because the root comes first.
```
   1
  / \   ->  serialize (preorder): "1,2,#,#,3,#,#"
 2   3      deserialize: read tokens in the same order, rebuild root-first
```

### Invert / Mirror — swap left and right at every node.
### Same Tree / Symmetric — compare structure + values recursively in lockstep.

---

## 8. Recognition Clues ⭐

| Clue | Likely approach |
|------|-----------------|
| "sorted output from a tree" / "kth smallest" | **Inorder** traversal of BST |
| "level by level", "minimum depth", "right side view" | **BFS** (queue) |
| "height / depth / diameter / balanced?" | postorder recursion returning heights |
| "lowest common ancestor" | LCA recursion (BST: use ordering) |
| "path from root to leaf summing to X" | DFS carrying remaining sum |
| "is this a valid BST?" | range (min,max) recursion or inorder-increasing |
| "serialize / reconstruct" | preorder with null markers |
| "search/insert in sorted hierarchy, O(log n)" | BST operations |

**Default instinct for trees:** *write a recursive helper that returns what the parent needs from each subtree, then combine.*

---

## ⚡ Rapid-Fire Q&A

1. **Q:** Height vs depth? **A:** Depth = edges from root down to node; height = edges from node down to deepest leaf.
2. **Q:** BST property? **A:** All left descendants < node < all right descendants.
3. **Q:** Inorder traversal of a BST gives? **A:** Values in sorted ascending order.
4. **Q:** Preorder order? **A:** Node → Left → Right.
5. **Q:** Postorder order, and a use? **A:** Left → Right → Node; deleting a tree / bottom-up aggregation.
6. **Q:** BFS uses which data structure? **A:** A queue.
7. **Q:** DFS uses which? **A:** A stack (or the call stack via recursion).
8. **Q:** Time complexity of any full traversal? **A:** O(n).
9. **Q:** BST search complexity, balanced vs worst? **A:** O(log n) vs O(n).
10. **Q:** What creates the O(n) worst case? **A:** A degenerate (skewed) tree, e.g. inserting sorted data.
11. **Q:** Deleting a node with two children — what replaces it? **A:** Its inorder successor (smallest in right subtree).
12. **Q:** Complete vs full tree? **A:** Complete = all levels full except last (left-filled); full = every node has 0 or 2 children.
13. **Q:** Which tree type do heaps use? **A:** Complete binary tree.
14. **Q:** Why do AVL/Red-Black trees exist? **A:** To guarantee O(log n) by keeping height ~log n via rotations.
15. **Q:** AVL vs Red-Black tradeoff? **A:** AVL stricter balance (faster reads), RB looser (faster writes).
16. **Q:** Common validate-BST bug? **A:** Only comparing to immediate children instead of carrying a (min,max) range.
17. **Q:** Diameter definition? **A:** Longest path (in edges/nodes) between any two nodes.
18. **Q:** LCA in a general tree — key idea? **A:** The node where the two targets first split into different subtrees.
19. **Q:** LCA in a BST — shortcut? **A:** Use value ordering; descend until the split point.
20. **Q:** Which traversal best for serialization and why? **A:** Preorder — root comes first, easing reconstruction.
21. **Q:** Space cost of recursive DFS? **A:** O(h) — height of the tree.
22. **Q:** Perfect tree with height h has how many nodes? **A:** 2^(h+1) − 1.
23. **Q:** How to get the kth smallest in a BST? **A:** Inorder traversal, stop at the kth element.
24. **Q:** Default instinct for tree problems? **A:** Recursive helper returning what the parent needs, then combine.
