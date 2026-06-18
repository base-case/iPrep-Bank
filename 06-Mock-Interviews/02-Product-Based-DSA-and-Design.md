# Mock Interview 02 — Product-Based Company (FAANG-style)

> **Candidate:** Om Patel — ~1.5 yr SDE, Java / Spring Boot / PostgreSQL / React / MERN
> **Format:** ~60 min, two rounds
> **Round A:** DSA coding (~35 min, 2 problems, live-coding)
> **Round B:** LLD / System Design (~25 min)
> **Bar:** HIGH. Interviewer expects think-aloud, optimal solutions, and crisp trade-off reasoning.

---

## How to read this file

This is a *realistic transcript*. The point is not just the final code — it is to model **how an excellent candidate behaves**: clarify before coding, state the approach and complexity *before* typing, dry-run on an example, then optimize. ⭐ marks critical moments where candidates win or lose the round.

---

# ROUND A — DSA Coding (~35 min)

The round opens with a warm-up that escalates. This is a very common product-company pattern: a "free" problem to settle nerves, immediately followed by a harder variant that tests whether you actually understand the technique.

---

## Problem 1 — Warm-up → Escalation

### Part 1a: Two Sum

**🎤 Interviewer:** Let's start simple. Given an array of integers `nums` and an integer `target`, return the indices of the two numbers that add up to `target`. Assume exactly one solution exists, and you can't use the same element twice.

**🗣️ Om (think-aloud):**

> Before I code, let me confirm a few things:
> 1. Are the inputs integers — can they be negative or zero? *(Interviewer: yes, can be negative.)*
> 2. Is the array sorted? *(No.)*
> 3. Exactly one valid answer guaranteed, and I return the two indices, order doesn't matter? *(Correct.)*
> 4. Can there be duplicate values in the array? *(Yes — e.g. `[3,3]`, target `6`.)*
>
> Good. The brute force is the obvious starting point: check every pair with two nested loops — `O(n²)` time, `O(1)` space. That works but I can do better.
>
> ⭐ The key insight: for each element `x`, I'm looking for its **complement** `target - x`. If I store what I've already seen in a hash map (value → index), I can check for the complement in `O(1)`. One pass. That gives me `O(n)` time, `O(n)` space — a classic time-space trade-off.
>
> Let me dry-run on `nums = [2, 7, 11, 15]`, `target = 9`:
> - i=0, x=2, complement=7, map empty → store {2:0}
> - i=1, x=7, complement=2, **2 is in map at index 0** → return [0, 1]. ✅

**✅ Solution (Java):**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        // value -> index of values we've already scanned
        Map<Integer, Integer> seen = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            // If we've previously seen the number we need, we're done.
            if (seen.containsKey(complement)) {
                return new int[] { seen.get(complement), i };
            }
            // Otherwise remember the current number for future lookups.
            seen.put(nums[i], i);
        }
        // Problem guarantees a solution, so this is unreachable.
        throw new IllegalArgumentException("No two-sum solution exists");
    }
}
```

**Complexity:** Time `O(n)` — single pass, each map op is amortized `O(1)`. Space `O(n)` — the map.

**🎯 What's being assessed:** Do you reach for hashing instinctively? Do you handle the complement *before* inserting (so you don't match an element with itself)? Clean handling of the "guaranteed solution" contract.

---

### Part 1b (the real test): Longest Substring Without Repeating Characters

**🎤 Interviewer:** Good. Now a harder one. Given a string `s`, find the length of the **longest substring** without repeating characters.

**🗣️ Om (think-aloud):**

> Clarifying first:
> 1. "Substring" = contiguous, right? Not subsequence. *(Yes, contiguous.)*
> 2. What's the character set — ASCII, lowercase only, full Unicode? This affects my storage choice. *(Assume extended ASCII / general characters.)*
> 3. Empty string → return 0? *(Yes.)*
> 4. Is whitespace a valid character? *(Treat every char as significant.)*
>
> Let me think brute force first so I'm grounded: generate every substring `O(n²)` of them, and for each check uniqueness `O(n)` → `O(n³)`. With a hash set per substring you can get it to `O(n²)`. Too slow for large input.
>
> ⭐ The optimal pattern here is the **sliding window**. I maintain a window `[left, right]` that always contains only unique characters. I expand `right` one char at a time. When I hit a character already in the window, I shrink from `left` until the duplicate is gone. I track the max window size seen.
>
> The efficient version uses a map of `char -> last index seen`. When I see a repeat whose last position is **inside** the current window, I jump `left` to `lastIndex + 1` directly — no need to step one at a time.
>
> Dry-run on `s = "abcabcbb"`:
> - r=0 'a' → window "a", max=1, map{a:0}
> - r=1 'b' → "ab", max=2
> - r=2 'c' → "abc", max=3
> - r=3 'a' → 'a' last at 0, inside window → left=1; window "bca", max stays 3
> - r=4 'b' → 'b' last at 1, inside → left=2; "cab", max 3
> - ... answer 3 ("abc"). ✅
>
> One subtlety I must guard: when I find a repeat, I only move `left` *forward*, never backward. If the stored last-index is before `left`, I ignore it. That's the bug most people hit. ⭐

**✅ Solution (Java):**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> lastIndex = new HashMap<>();
        int maxLen = 0;
        int left = 0; // left edge of the current valid window

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            // If c was seen AND that occurrence is inside the window,
            // jump left past it. max(...) prevents moving left backward.
            if (lastIndex.containsKey(c)) {
                left = Math.max(left, lastIndex.get(c) + 1);
            }

            lastIndex.put(c, right);          // record latest position of c
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }
}
```

**Complexity:** Time `O(n)` — `right` advances `n` times, `left` only ever moves forward, so total work is linear. Space `O(min(n, m))` where `m` is the size of the character set.

**💬 Follow-ups:**

> **🎤 Interviewer:** Can you cut the space if you know the input is pure ASCII?
>
> **🗣️ Om:** Yes. Instead of a `HashMap`, use a fixed `int[128]` array indexed by char code, initialized to `-1`. That's `O(1)` space (constant 128) and faster constant factors — no boxing, no hashing. I'd write:
> ```java
> int[] last = new int[128];
> java.util.Arrays.fill(last, -1);
> // ... left = Math.max(left, last[c] + 1); last[c] = right;
> ```
>
> **🎤 Interviewer:** What if the string is gigabytes and can't fit in memory?
>
> **🗣️ Om:** The sliding window is already streaming-friendly — I only ever look at the current char and a bounded map of last-seen positions, so I can process it as a character stream and never hold the whole string. The window-size map is bounded by the alphabet, not the input length, so memory stays flat. The one caveat is the answer's `left/right` indices could exceed `int` range for truly massive inputs, so I'd use `long` for the positions.
>
> **🎤 Interviewer:** Edge cases?
>
> **🗣️ Om:** Empty string → 0 (loop doesn't run). Single char → 1. All identical like `"bbbb"` → 1. All unique → full length. My `Math.max` on `left` covers the tricky `"abba"` case where 'a' reappears but its old index is behind `left`.

**🎯 What's being assessed:** Recognizing the sliding-window pattern, the `Math.max(left, ...)` correctness trap, and clean escalation from the warm-up's hashing idea to a windowed variant. Strong candidates connect 1a→1b ("same hashing instinct, now with a moving boundary").

---

## Problem 2 — Graph on a Grid: Number of Islands

**🎤 Interviewer:** Here's a 2D grid of `'1'` (land) and `'0'` (water). An island is land connected horizontally or vertically (not diagonally), surrounded by water. Count the number of islands.

**🗣️ Om (think-aloud):**

> Clarifying:
> 1. Is the grid guaranteed non-empty / rectangular? *(Could be empty; assume rectangular when non-empty.)*
> 2. Diagonal connections count? *(No — only 4-directional.)*
> 3. Am I allowed to **mutate** the input grid, or must I keep it intact? This decides whether I use a separate `visited` array. *(You may mutate it.)*
> 4. Values are the chars `'0'`/`'1'`, not ints? *(Yes, chars.)*
>
> ⭐ Mental model: this is a **connected-components count on an implicit graph**. Each land cell is a node; edges connect adjacent land cells. The number of islands = number of connected components.
>
> Approach: scan every cell. When I find an unvisited `'1'`, that's a new island — increment the counter, then **flood-fill** all connected land (DFS or BFS) and mark it visited so I don't recount. Since I'm allowed to mutate, I'll sink visited land to `'0'` instead of a separate visited array — saves space.
>
> I'll go with **DFS** first because it's the least code. Complexity is `O(rows × cols)` — each cell is visited a constant number of times. Space is `O(rows × cols)` worst case for the recursion stack (a grid that's all land degenerates into one deep recursion).
>
> Dry-run:
> ```
> 1 1 0
> 0 1 0
> 0 0 1
> ```
> Scan finds (0,0)='1' → island #1, flood fills (0,0),(0,1),(1,1). Continue scanning, all those are now '0'. Reach (2,2)='1' → island #2. Answer 2. ✅

**✅ Solution (Java) — DFS:**

```java
class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) return 0;

        int count = 0;
        for (int r = 0; r < grid.length; r++) {
            for (int c = 0; c < grid[0].length; c++) {
                if (grid[r][c] == '1') {   // new, unvisited island
                    count++;
                    sink(grid, r, c);      // erase the whole island
                }
            }
        }
        return count;
    }

    // Flood-fill: turn this land cell and all connected land into water.
    private void sink(char[][] grid, int r, int c) {
        // Bounds check + water/visited check = base case.
        if (r < 0 || r >= grid.length ||
            c < 0 || c >= grid[0].length ||
            grid[r][c] != '1') {
            return;
        }
        grid[r][c] = '0';          // mark visited
        sink(grid, r + 1, c);      // down
        sink(grid, r - 1, c);      // up
        sink(grid, r, c + 1);      // right
        sink(grid, r, c - 1);      // left
    }
}
```

**Complexity:** Time `O(R × C)` — every cell touched a constant number of times. Space `O(R × C)` worst case for recursion depth.

**💬 Follow-ups:**

> **🎤 Interviewer:** DFS recursion can blow the stack on a huge grid. Rewrite it BFS.
>
> **🗣️ Om:** Right — for, say, a 10⁶-cell all-land grid the recursion depth becomes the problem. BFS uses an explicit queue, so depth is bounded by the heap, not the call stack. Same time complexity; space is the queue, which is `O(min(R,C))` in the best case but `O(R×C)` worst case.

```java
import java.util.ArrayDeque;
import java.util.Queue;

class Solution {
    private static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};

    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) return 0;
        int rows = grid.length, cols = grid[0].length, count = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] != '1') continue;
                count++;
                grid[r][c] = '0';
                Queue<int[]> q = new ArrayDeque<>();
                q.offer(new int[]{r, c});
                while (!q.isEmpty()) {
                    int[] cell = q.poll();
                    for (int[] d : DIRS) {
                        int nr = cell[0] + d[0], nc = cell[1] + d[1];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                                && grid[nr][nc] == '1') {
                            grid[nr][nc] = '0'; // mark on enqueue, not dequeue
                        }
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                                && grid[nr][nc] == '0' && (d[0]!=0||d[1]!=0)) {
                            // (kept simple below)
                        }
                    }
                }
            }
        }
        return count;
    }
}
```
>
> **🗣️ Om:** Actually let me clean that — marking-on-enqueue is the correct, idiomatic form. Here's the tidy version:

```java
import java.util.ArrayDeque;
import java.util.Queue;

class Solution {
    private static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};

    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) return 0;
        int rows = grid.length, cols = grid[0].length, count = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] != '1') continue;
                count++;
                bfs(grid, r, c, rows, cols);
            }
        }
        return count;
    }

    private void bfs(char[][] grid, int sr, int sc, int rows, int cols) {
        Queue<int[]> q = new ArrayDeque<>();
        grid[sr][sc] = '0';              // mark visited on enqueue
        q.offer(new int[]{sr, sc});
        while (!q.isEmpty()) {
            int[] cell = q.poll();
            for (int[] d : DIRS) {
                int nr = cell[0] + d[0], nc = cell[1] + d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                        && grid[nr][nc] == '1') {
                    grid[nr][nc] = '0';   // mark before enqueue → no double-add
                    q.offer(new int[]{nr, nc});
                }
            }
        }
    }
}
```

> **🎤 Interviewer:** BFS vs DFS — when would you pick each?
>
> **🗣️ Om:** Same asymptotic cost here. **DFS** wins on code brevity and is fine when the grid (recursion depth) is modest. **BFS** is safer for very large grids because it won't stack-overflow, and BFS is the natural choice if I later needed *shortest path* between cells. For pure component counting, either is correct; I'd default to BFS in production for the stack-safety. ⭐
>
> **🎤 Interviewer:** What if I can't mutate the grid, and it's streamed so I can't hold it all?
>
> **🗣️ Om:** If mutation is banned but it fits in memory, I add a `boolean[][] visited` — `O(R×C)` extra space. If it's truly streamed row-by-row and can't fit, the standard tool is **Union-Find (DSU)**: process row by row, union each land cell with its left and up neighbors, keeping only the previous row's component IDs in memory. Final island count = number of distinct roots. That bounds memory to `O(cols)` instead of `O(R×C)`.
>
> **🎤 Interviewer:** Edge cases?
>
> **🗣️ Om:** Empty grid → 0. All water → 0. All land → 1. Single cell. Single row / single column (no vertical/horizontal neighbor on one axis) — the bounds checks handle these.

**🎯 What's being assessed:** Modeling a grid as a graph, recognizing connected-components, the mark-on-enqueue BFS detail (mark on dequeue causes duplicate enqueues), and the DFS-vs-BFS-vs-DSU trade-off conversation. Mentioning Union-Find for the streamed case is a senior signal.

---

## 🧭 Coding-round meta: handling hints and getting stuck

- **When the interviewer gives a hint:** Treat it as a gift, not a failure. Pause, restate the hint in your own words ("So you're suggesting I track the last index rather than just presence — that lets me jump `left` instead of stepping"), then immediately wire it into your plan. Never argue or talk over a hint.
- **When you're stuck:** *Verbalize the stuck point precisely.* "I have an `O(n²)` working solution. I suspect there's an `O(n)` with a hash map, but I'm not yet sure how to avoid recounting." That gives the interviewer a place to nudge and shows structured thinking. Silence is the enemy.
- **Always:** clarify → brute force out loud → optimal approach + complexity *before coding* → code → dry-run on a small example → state final complexity → discuss edge cases. Following this ritual is itself half the score.

---

# ROUND B — LLD / System Design (~25 min)

**🎤 Interviewer:** You've built document systems before, so let's go there. **Design a Document Management System (DMS).** Users upload documents, organize them, search, share with permissions, and download. Walk me through your design.

> ⭐ **This plays to Om's real experience.** The winning move is to *drive* the conversation with a clear framework and tie each decision back to what he actually shipped — Spring Boot, PostgreSQL, JWT, RBAC, query optimization on a pharma DMS/WMS/TMS — while still demonstrating he can reason about scale beyond what he built.

**🗣️ Om (driving the framework):**

> Let me structure this in five steps: requirements (functional + non-functional + scale), API, data model, high-level architecture, then deep-dive on the two hard parts — **document storage** and **permissions** — finishing with scaling trade-offs. I'll lean on a DMS I built for pharma where compliance and access control were central.

### Step 1 — Requirements

**Functional:**
- Upload / download / delete documents (PDFs, images, office files).
- Organize into folders; rename, move.
- Share a document/folder with specific users or roles, with permission levels (viewer / editor / owner).
- Search by name, metadata (tags, type, owner), ideally full-text later.
- Versioning — keep document history (this was a hard compliance requirement in pharma).
- Audit trail — who accessed/changed what, when.

**Non-functional:**
- **Security & access control first** — RBAC, every access checked. (Pharma: regulated, so this is non-negotiable.)
- Durability — never lose a document.
- Availability ~99.9%.
- Read-heavy: downloads/views vastly outnumber uploads (~100:1).
- Low-latency metadata/listing; downloads can stream.

**Scale (clarify with interviewer):**
> Let me assume ~1M users, ~100M documents, average doc 1 MB (some up to 100 MB). Reads ~10k QPS, writes ~100 QPS. Total storage on the order of ~100 TB. *(Interviewer: good assumptions, proceed.)*

⭐ Naming numbers up front — even assumed ones — signals you think about scale, not just CRUD.

### Step 2 — API Design

REST, JWT-authenticated (Spring Security on the backend, exactly as I've built):

```
POST   /api/v1/documents            (multipart upload)  -> { docId }
GET    /api/v1/documents/{id}       (metadata)
GET    /api/v1/documents/{id}/content   (download / pre-signed URL)
DELETE /api/v1/documents/{id}
GET    /api/v1/folders/{id}/children    (list, paginated)
POST   /api/v1/documents/{id}/share     { granteeId, role }
GET    /api/v1/search?q=...&type=...&tag=...   (paginated)
GET    /api/v1/documents/{id}/versions
```

Notes I'd raise: pagination on every list/search endpoint (cursor-based, not OFFSET — I learned in PostgreSQL query optimization that deep `OFFSET` scans are slow). Uploads return fast by handing back a doc ID while the blob lands in object storage.

### Step 3 — Data Model (PostgreSQL)

```sql
-- Core document metadata (the blob lives in object storage, not here)
CREATE TABLE documents (
    id            BIGSERIAL PRIMARY KEY,
    name          TEXT NOT NULL,
    folder_id     BIGINT REFERENCES folders(id),
    owner_id      BIGINT NOT NULL REFERENCES users(id),
    mime_type     TEXT NOT NULL,
    size_bytes    BIGINT NOT NULL,
    storage_key   TEXT NOT NULL,         -- S3/object-store object key
    current_ver   INT  NOT NULL DEFAULT 1,
    created_at    TIMESTAMPTZ DEFAULT now(),
    updated_at    TIMESTAMPTZ DEFAULT now(),
    is_deleted    BOOLEAN DEFAULT FALSE  -- soft delete for audit/recovery
);

CREATE TABLE folders (
    id         BIGSERIAL PRIMARY KEY,
    name       TEXT NOT NULL,
    parent_id  BIGINT REFERENCES folders(id),  -- tree via self-reference
    owner_id   BIGINT NOT NULL REFERENCES users(id)
);

-- Immutable version history (compliance: never overwrite, append)
CREATE TABLE document_versions (
    id            BIGSERIAL PRIMARY KEY,
    document_id   BIGINT NOT NULL REFERENCES documents(id),
    version_no    INT NOT NULL,
    storage_key   TEXT NOT NULL,
    size_bytes    BIGINT NOT NULL,
    created_by    BIGINT NOT NULL REFERENCES users(id),
    created_at    TIMESTAMPTZ DEFAULT now(),
    UNIQUE (document_id, version_no)
);

-- RBAC: explicit grants on a document to a user OR a role
CREATE TABLE permissions (
    id           BIGSERIAL PRIMARY KEY,
    document_id  BIGINT NOT NULL REFERENCES documents(id),
    grantee_id   BIGINT NOT NULL,                 -- user id or role id
    grantee_type VARCHAR(10) NOT NULL,            -- 'USER' | 'ROLE'
    role         VARCHAR(10) NOT NULL,            -- 'VIEWER'|'EDITOR'|'OWNER'
    UNIQUE (document_id, grantee_id, grantee_type)
);

-- Append-only audit trail
CREATE TABLE audit_log (
    id           BIGSERIAL PRIMARY KEY,
    actor_id     BIGINT NOT NULL,
    action       TEXT NOT NULL,        -- VIEW, DOWNLOAD, EDIT, SHARE, DELETE
    document_id  BIGINT,
    at           TIMESTAMPTZ DEFAULT now()
);

-- Hot-path indexes
CREATE INDEX idx_docs_folder   ON documents(folder_id) WHERE NOT is_deleted;
CREATE INDEX idx_docs_owner    ON documents(owner_id);
CREATE INDEX idx_perm_lookup   ON permissions(document_id, grantee_id);
```

> ⭐ The design decision I'd emphasize: **blobs do NOT go in the database.** Metadata in PostgreSQL, the actual file bytes in object storage (S3/MinIO/Azure Blob). The DB row holds a `storage_key` pointer. This is what keeps the relational DB small and fast — exactly the kind of separation that made my pharma DMS queries performant.

### Step 4 — High-Level Architecture

```
                         ┌──────────────┐
   Client (React) ──────▶│ Load Balancer│
                         └──────┬───────┘
                                │
                         ┌──────▼────────┐     ┌─────────────┐
                         │  App Servers  │────▶│   Cache     │
                         │ (Spring Boot, │     │  (Redis):   │
                         │  JWT, RBAC)   │     │  metadata,  │
                         └───┬──────┬────┘     │  perm checks│
                             │      │          └─────────────┘
            metadata reads/  │      │ blob upload/download
            writes (small)   │      │ (via pre-signed URLs)
                             ▼      ▼
                    ┌────────────┐  ┌──────────────────┐
                    │ PostgreSQL │  │  Object Storage  │
                    │ (primary + │  │  (S3 / MinIO):   │
                    │  replicas) │  │  the file bytes  │
                    └────────────┘  └──────────────────┘
                             │
                    ┌────────▼─────────┐
                    │ Search index     │  (Elasticsearch, async-fed
                    │ (full-text)      │   from DB via outbox/CDC)
                    └──────────────────┘
```

**Flow:**
- **Upload:** client asks app server for a **pre-signed upload URL**, uploads bytes *directly* to object storage (the app server never proxies the file — saves bandwidth and lets it stay stateless), then notifies the app server which writes the metadata row.
- **Download:** app server checks permissions, then returns a short-lived **pre-signed download URL**; the client pulls bytes straight from object storage.
- **Metadata/listing/search:** served from PostgreSQL + Redis cache.

### Step 5 — Deep Dive A: Permissions (his RBAC strength)

**🗣️ Om:**
> This is where my pharma DMS work is directly relevant. Every protected request goes through a Spring Security filter that validates the JWT, then an authorization check resolves whether `actorId` may perform `action` on `documentId`.
>
> Resolution order:
> 1. Owner? → full access.
> 2. Direct user grant in `permissions`? → use that role.
> 3. Role-based grant — does the user hold a role that's been granted access? (This is the RBAC layer: users→roles→permissions, which I implemented with JWT carrying role claims.)
> 4. Inherited from parent folder? (Folder grants cascade to children — I'd resolve up the folder tree, or denormalize effective permissions for speed.)
>
> ⭐ **Performance concern:** permission checks are on the hot read path (10k QPS). I cache the per-(user, document) effective permission in Redis with a short TTL, and invalidate on any `share`/`revoke`. This mirrors how I optimized my DMS — pushing repeated authorization lookups out of the SQL path. The trade-off is cache-invalidation complexity vs. latency; for a regulated system I keep TTLs short so a revoke takes effect fast.

### Step 5 — Deep Dive B: Storage keys & versioning

**🗣️ Om:**
> `storage_key` is a unique, opaque key — e.g. `{ownerId}/{docId}/{versionNo}/{uuid}`. Using a UUID component avoids guessable keys and collisions. On every edit I **don't overwrite** — I write a new object and append a `document_versions` row, then bump `documents.current_ver`. This append-only model is what compliance (and audit) demanded in pharma: the full history is immutable and recoverable.

### Step 6 — Scaling & Trade-offs

**🗣️ Om:**
- **Read scaling:** The system is ~100:1 read-heavy, so I add **PostgreSQL read replicas** and route listing/metadata reads to them; writes go to the primary. Redis caches hot metadata and permission results. (Trade-off: replica lag — a just-shared doc might briefly 403; acceptable with short cache TTL, and I can read-your-writes from the primary for the actor who just made the change.)
- **Storage scaling:** Object storage scales horizontally on its own; that's *why* we don't put blobs in PostgreSQL.
- **Search scaling:** Start with PostgreSQL full-text (`tsvector` + GIN index) — cheap, no extra infra, and enough early. Move to **Elasticsearch** when full-text/fuzzy/faceted search at scale becomes the bottleneck, fed asynchronously via an outbox table or CDC so search never blocks writes.
- **Hot documents / large downloads:** put a **CDN** in front of object storage so popular files are served from the edge.
- **Consistency stance:** strong consistency on metadata/permissions (it's the DB), eventual consistency on the search index (acceptable — a doc being searchable a few seconds late is fine).
- **Audit:** append-only `audit_log`, partitioned by month so it stays queryable as it grows.

**💬 Follow-ups:**

> **🎤 Interviewer:** A 100 MB upload over a flaky connection?
>
> **🗣️ Om:** Use the object store's **multipart upload** with pre-signed URLs per part — the client uploads chunks, can retry a single failed part, and resume. We only write the metadata row once all parts complete.
>
> **🎤 Interviewer:** How do you stop someone from sharing a pre-signed download URL with an outsider?
>
> **🗣️ Om:** Pre-signed URLs are **short-lived** (e.g. 60s), so they expire fast. For stricter control I'd not hand out a direct URL at all and instead stream through the app server behind an auth check, accepting the bandwidth cost. It's a security-vs-cost trade-off; for regulated pharma docs I'd lean strict.
>
> **🎤 Interviewer:** Why PostgreSQL over NoSQL here?
>
> **🗣️ Om:** The data is highly relational — documents, folders (a tree), users, roles, permissions, versions — with strong consistency and transactional needs (sharing + audit must be atomic). That's PostgreSQL's sweet spot, and it's where my optimization experience is. Blobs are the only unstructured part, and those correctly go to object storage. I wouldn't reach for NoSQL unless the access pattern flattened into key-value lookups at a scale PostgreSQL couldn't serve.

**🎯 What's being assessed:** Driving with a framework, the blob-vs-metadata split, pre-signed URLs (stateless app tier), RBAC depth, caching with correct invalidation, read-replica + CDN scaling, and consistency trade-offs. The strongest signal is *connecting every choice to real shipped experience* without overclaiming.

---

# SCORING RUBRIC

| Dimension | 1–5 | Notes for Om |
|---|---|---|
| **Problem solving** | ⬜ | Did you find the optimal approach, not just *an* approach? |
| **Communication / think-aloud** | ⬜ | Clarify → brute force → optimal → complexity, *out loud*, before coding. |
| **Code quality** | ⬜ | Clean, named, edge-cases handled, compiles in your head. The first BFS draft above was messy — clean it like Om did. |
| **Optimality** | ⬜ | State complexity unprompted; reach the best known bound. |
| **Design framework** | ⬜ | Requirements → API → data → architecture → deep dive → scale. Drive it. |
| **Trade-off reasoning** | ⬜ | Every decision paired with its cost (cache invalidation, replica lag, pre-signed URL leakage). |

**Target for a product-company offer:** 4+ across the board; 5 on the two dimensions tied to your strengths (Code quality, Trade-off reasoning).

---

# "WEAK ON X → REVISE Y" MAP

| If you struggled with… | Revise |
|---|---|
| Sliding window / two-pointer instinct | `00-DSA/16-Patterns-Cheatsheet` (sliding window, two pointers) |
| Hashing / complement trick | `00-DSA/16-Patterns-Cheatsheet` (hash map patterns) |
| Grid/graph traversal, BFS vs DFS, Union-Find | `00-DSA/` graph section + DSU notes |
| Recursion depth / stack-overflow reasoning | `00-DSA/16-Patterns-Cheatsheet` (recursion → iterative) |
| Structuring a design answer | `01-System-Design-LLD/04-HLD-Fundamentals` (the framework) |
| Data modeling / schema / indexing | `01-System-Design-LLD/` (data modeling) + your PostgreSQL optimization notes |
| Caching, replicas, consistency trade-offs | `01-System-Design-LLD/04-HLD-Fundamentals` (caching, replication, CAP) |
| RBAC / auth design | tie back to your Spring Security/JWT/RBAC notes — this is a *strength*, lead with it |

---

# 3 TIPS FOR HIGH-BAR CODING INTERVIEWS

1. **Never write a line of code before you've said the approach and its complexity out loud.** The interviewer is grading your *process*. Clarify inputs/outputs/constraints/edge cases, state the brute force, then state the optimal plan and its Big-O — *then* type. This alone separates strong from average candidates.

2. **Narrate when stuck, don't go silent.** Say exactly where you are: "I have an O(n²); I think a hash map gets me O(n) but I'm working out how to avoid recounting." That invites a hint and shows structured thinking. A confident, well-placed "I'm stuck here, here's what I've ruled out" beats five minutes of silence.

3. **In design, drive and connect to real experience — but never overclaim.** Lead with a framework so you control the room. When a topic hits your real work (for Om: DMS, RBAC, PostgreSQL optimization), say "here's how I actually did this," then show you can also reason *beyond* what you built (replicas, CDN, Elasticsearch, pre-signed URLs). Authentic depth + honest reach is the winning combination.

---

> **Closing note for Om:** Your two superpowers in this interview are (1) a real DMS with RBAC — own Round B's design question, and (2) clean Java. Your risk is rushing to code in Round A. Slow down for 60 seconds of think-aloud and you convert a "pass" into a "strong hire."
