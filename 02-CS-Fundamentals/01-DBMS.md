# 📘 DBMS — Interview Prep (Deep Dive)

> Theory prep for Om Patel. Tailored to your real work: query optimization, schema design, indexing, pagination, transactions on PostgreSQL/MySQL/MongoDB.

---

## 1. What is a DBMS? DBMS vs RDBMS

**DBMS (Database Management System)** = software that lets you **store, retrieve, update, and manage** data. Think of it as a librarian who manages all the books (data) so you don't have to walk the shelves yourself.

**RDBMS (Relational DBMS)** = a DBMS where data is stored in **tables (relations)** with rows and columns, and tables can **relate** to each other via keys. PostgreSQL, MySQL are RDBMS. MongoDB is a (NoSQL) DBMS but **not** a classic RDBMS.

```
        DBMS  (any system that manages data)
          │
          ├── Hierarchical (tree)         e.g. old IMS
          ├── Network (graph)
          ├── Relational (tables) ──► RDBMS  e.g. PostgreSQL, MySQL, Oracle
          └── Document / Key-Value / etc. ──► NoSQL  e.g. MongoDB, Redis
```

| Feature              | DBMS (general)            | RDBMS                              |
|----------------------|---------------------------|------------------------------------|
| Data storage         | Files / any structure     | Tables (rows + columns)            |
| Relationships        | Often none                | Foreign keys link tables           |
| Normalization        | Not enforced              | Supported & encouraged             |
| ACID transactions    | Not guaranteed            | Fully supported                    |
| Examples             | File systems, XML stores  | PostgreSQL, MySQL, Oracle, SQL Server |
| Constraints (PK/FK)  | Limited                   | Strong (PK, FK, UNIQUE, CHECK)     |

🎤 **Q: Is every RDBMS a DBMS?** Yes. Every RDBMS is a DBMS, but not every DBMS is relational.

---

## 2. Keys ⭐

A **key** is one or more columns used to **uniquely identify** a row (or to link tables). Keys are the backbone of schema design — you used these heavily building pharma schemas.

```
              ┌──────────────── SUPER KEY ────────────────┐
              │   any column-set that uniquely identifies  │
              │   ┌──────── CANDIDATE KEY ────────┐        │
              │   │ minimal super keys            │        │
              │   │  ┌── PRIMARY KEY ──┐  others = │        │
              │   │  │ the chosen one  │  ALTERNATE│        │
              │   │  └─────────────────┘  KEYS     │        │
              │   └───────────────────────────────┘        │
              └────────────────────────────────────────────┘
```

| Key Type          | Meaning                                                                 | Example (Employee table)              |
|-------------------|------------------------------------------------------------------------|----------------------------------------|
| **Super Key**     | ANY set of columns that uniquely identifies a row (may have extras)     | {emp_id}, {emp_id, name}, {email, name}|
| **Candidate Key** | Minimal super key — no column can be removed                            | {emp_id}, {email}                      |
| **Primary Key**   | The candidate key you *choose* as the main identifier. NOT NULL, unique | emp_id                                 |
| **Alternate Key** | Candidate keys not chosen as primary                                    | email                                  |
| **Unique Key**    | Enforces uniqueness, but **CAN be NULL** (usually one NULL allowed)     | email                                  |
| **Foreign Key**   | Column that references a primary key in another table (the "link")      | dept_id → Department(dept_id)          |
| **Composite Key** | A key made of **2+ columns** together                                   | (order_id, product_id) in OrderItems   |

### Primary Key vs Unique Key
| | Primary Key | Unique Key |
|---|---|---|
| NULL allowed? | ❌ No | ✅ Yes (typically one) |
| How many per table? | Only **1** | Many |
| Creates index? | Yes (clustered in many DBs) | Yes (non-clustered) |

### Foreign Key — referential integrity
A FK guarantees the value exists in the parent table. You can control what happens when the parent row is deleted:

```sql
CREATE TABLE orders (
    order_id   SERIAL PRIMARY KEY,
    user_id    INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
        ON DELETE CASCADE   -- delete child rows when parent is deleted
        ON UPDATE RESTRICT  -- block update if children exist
);
```
Options: `CASCADE`, `RESTRICT`, `NO ACTION`, `SET NULL`, `SET DEFAULT`.

🎤 **Q: Can a foreign key be NULL?** Yes — it means "no relationship yet" (e.g. an employee not yet assigned to a department).

---

## 3. Normalization (1NF → BCNF) ⭐

**Normalization** = organizing tables to **reduce redundancy** and **avoid anomalies**. WHY? If the same fact is stored in many places, you get:
- **Insert anomaly** — can't add data without unrelated data.
- **Update anomaly** — must update the same fact in many rows; miss one → inconsistency.
- **Delete anomaly** — deleting a row accidentally loses other useful facts.

### Worked Example — Denormalized → Normalized

**❌ Denormalized (everything in one table):**

| order_id | cust_name | cust_city | product   | price | category   |
|----------|-----------|-----------|-----------|-------|------------|
| 1        | Riya      | Pune      | Aspirin   | 50    | Painkiller |
| 1        | Riya      | Pune      | Vitamin C | 30    | Supplement |
| 2        | Aman      | Mumbai    | Aspirin   | 50    | Painkiller |

Problems: Riya's city is repeated; Aspirin's price/category repeated; if Aspirin price changes you must update many rows (**update anomaly**).

---

#### 1NF — First Normal Form
**Rule:** Each cell holds a single **atomic** value; no repeating groups; each row unique.

❌ Violation: `phone = "123, 456"` (multiple values in one cell).
✅ Fix: one value per cell. The table above is already 1NF (each cell atomic). A multi-value column like `products = "Aspirin, Vitamin C"` would violate it.

#### 2NF — Second Normal Form
**Rule:** Be in 1NF **and** every non-key column depends on the **whole** composite key (no **partial dependency**).

Suppose PK is `(order_id, product)`. Then `cust_name`, `cust_city` depend only on `order_id` (part of the key) → **partial dependency**. Split:

**Orders**
| order_id | cust_name | cust_city |
|----------|-----------|-----------|
| 1        | Riya      | Pune      |
| 2        | Aman      | Mumbai    |

**Order_Items**
| order_id | product   | price | category   |
|----------|-----------|-------|------------|
| 1        | Aspirin   | 50    | Painkiller |
| 1        | Vitamin C | 30    | Supplement |
| 2        | Aspirin   | 50    | Painkiller |

#### 3NF — Third Normal Form
**Rule:** Be in 2NF **and** no **transitive dependency** (non-key column depending on another non-key column).

In Order_Items, `category` depends on `product`, not on the key → transitive. Split products out:

**Products**
| product   | price | category   |
|-----------|-------|------------|
| Aspirin   | 50    | Painkiller |
| Vitamin C | 30    | Supplement |

**Order_Items**
| order_id | product   |
|----------|-----------|
| 1        | Aspirin   |
| 1        | Vitamin C |
| 2        | Aspirin   |

Now changing Aspirin's price = **one** update. No anomalies. 🎉

#### BCNF — Boyce-Codd Normal Form
**Rule:** A stricter 3NF. For **every** functional dependency `X → Y`, `X` must be a **super key**.

BCNF catches edge cases 3NF misses: when a non-prime attribute determines part of a candidate key. Example: a table `(student, subject, teacher)` where each teacher teaches one subject, and a student-subject maps to a teacher. `teacher → subject` but `teacher` isn't a super key → violates BCNF. Decompose into `(teacher, subject)` and `(student, teacher)`.

```
Summary ladder (each builds on the previous):
1NF  → atomic values, no repeating groups
2NF  → 1NF + no partial dependency (full key)
3NF  → 2NF + no transitive dependency
BCNF → 3NF + every determinant is a super key
```

### When to DENORMALIZE
Normalization = fewer anomalies but **more JOINs** (slower reads). Sometimes you intentionally add redundancy for speed:
- **Read-heavy reporting/dashboards** — store a precomputed `total_amount` instead of summing items each time.
- **Avoid expensive JOINs** on hot paths (e.g. show `cust_name` directly on the order row).
- **Caching/materialized views** for analytics.

> 💼 **Your work:** When you optimized slow queries, denormalizing or adding a derived column (e.g. a cached count) can remove a costly JOIN — but you accept the cost of keeping that column in sync (often via triggers or app logic).

🎤 **Q: Trade-off of normalization?** Less redundancy & cleaner updates vs. more JOINs and slower reads. Choose based on read/write ratio.

---

## 4. ACID Properties ⭐ (banking example)

A **transaction** is a group of operations that must succeed or fail **as one unit**. ACID guarantees they behave reliably.

> Scenario: Transfer ₹500 from **Account A** to **Account B**.
> Step 1: A = A − 500. Step 2: B = B + 500.

| Property        | Meaning                                          | Banking example                                                                 |
|-----------------|--------------------------------------------------|---------------------------------------------------------------------------------|
| **Atomicity**   | All-or-nothing                                   | If Step 2 fails after Step 1, the whole transfer **rolls back** — A keeps ₹500. |
| **Consistency** | DB moves from one valid state to another         | Total money (A+B) is the same before & after. Constraints (no negative balance) hold. |
| **Isolation**   | Concurrent transactions don't interfere          | Two transfers from A at once won't both read the old balance and overdraw it.   |
| **Durability**  | Once committed, it survives crashes              | After "Transfer successful," a power cut won't lose it — it's on disk (WAL).     |

```
            ┌─────────────── TRANSACTION ───────────────┐
   BEGIN ──►│ A = A - 500                                │
            │ B = B + 500                                │──► COMMIT  (durable)
            └────────────────────────────────────────────┘
                     │ (any failure)
                     └──► ROLLBACK (atomicity → A restored)
```

🎤 **Q: Atomicity vs Consistency?** Atomicity = all-or-nothing execution. Consistency = the result never violates rules/constraints. Atomicity *helps achieve* consistency.

---

## 5. Transactions & States

```
            ┌─────────┐  read/write   ┌──────────┐  last op   ┌─────────────────┐
   BEGIN ──►│ ACTIVE  │──────────────►│ PARTIALLY│───────────►│   COMMITTED     │──► done
            └────┬────┘               │ COMMITTED│            └─────────────────┘
                 │ failure            └────┬─────┘
                 ▼                         │ failure
            ┌─────────┐                    ▼
            │ FAILED  │◄──────────────────┘
            └────┬────┘
                 │ rollback
                 ▼
            ┌──────────┐
            │ ABORTED  │ (terminated / restarted)
            └──────────┘
```

- **Active:** executing operations.
- **Partially committed:** final statement executed, not yet saved to disk.
- **Committed:** changes saved permanently.
- **Failed:** can't proceed normally.
- **Aborted:** rolled back to before the transaction.

In Spring Boot you use `@Transactional` — the framework issues BEGIN/COMMIT/ROLLBACK for you. An unchecked exception triggers rollback by default.

---

## 6. Concurrency Problems & Isolation Levels ⭐

When transactions run **at the same time**, things can go wrong:

| Problem                  | What happens                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Dirty Read**           | T1 reads data T2 wrote but **hasn't committed**; T2 rolls back → T1 read garbage. |
| **Non-Repeatable Read**  | T1 reads a row, T2 **updates & commits**, T1 reads again → **different value**.   |
| **Phantom Read**         | T1 runs a range query, T2 **inserts** a new matching row, T1 re-runs → **new rows appear**. |
| **Lost Update**          | Two transactions read & overwrite the same value; one update is lost.        |

### Isolation Levels (weakest → strongest)

| Isolation Level    | Dirty Read | Non-Repeatable | Phantom | Notes                                |
|--------------------|:----------:|:--------------:|:-------:|--------------------------------------|
| **Read Uncommitted** |   ✅ possible |   ✅ possible    | ✅ possible | Fastest, least safe                  |
| **Read Committed**   |   ❌      |   ✅ possible    | ✅ possible | Default in **PostgreSQL**            |
| **Repeatable Read**  |   ❌      |   ❌            | ✅ possible* | Default in **MySQL (InnoDB)**        |
| **Serializable**     |   ❌      |   ❌            | ❌      | Safest, slowest (acts as if serial)  |

*\*MySQL InnoDB Repeatable Read uses next-key locks and largely prevents phantoms too; PostgreSQL Serializable uses SSI.*

```
Safety  ▲                                    ● Serializable
        │                          ● Repeatable Read
        │                ● Read Committed
        │      ● Read Uncommitted
        └────────────────────────────────────────────►  Performance (lower as safety rises)
```

> ⚠️ Higher isolation = more locking = more contention & possible deadlocks. Pick the lowest level that's still correct for your use case.

🎤 **Q: Difference between non-repeatable read and phantom read?** Non-repeatable = an **existing row's value** changed. Phantom = **new rows appear/disappear** for the same query.

---

## 7. Locking & Deadlocks

Locks control concurrent access.

| Lock Type            | Also called | Allows                                              |
|----------------------|-------------|-----------------------------------------------------|
| **Shared (S)**       | Read lock   | Many readers at once; **no** writer                 |
| **Exclusive (X)**    | Write lock  | One writer; **no** other reader/writer              |

```
Compatibility:        Held: S        Held: X
   Request S    ─►   ✅ allowed     ❌ blocked
   Request X    ─►   ❌ blocked     ❌ blocked
```

### Deadlock
Two transactions each hold a lock the other needs → both wait forever.

```
   T1 holds lock on A, wants B  ──┐
                                  ├──►  circular wait = DEADLOCK
   T2 holds lock on B, wants A  ──┘
```

**Handling:**
- **Detection:** DB builds a wait-for graph; if a cycle exists it kills one transaction (the "victim") and rolls it back. PostgreSQL/MySQL do this automatically.
- **Prevention:** acquire locks in a **consistent order** (always lock A before B), keep transactions short, use lower isolation when safe.

🎤 **Q: How does a DB resolve deadlocks?** Detects the cycle and aborts one transaction; the app should catch the error and retry.

---

## 8. Indexing — Deep Dive ⭐⭐

> 💼 This is your sweet spot — you did query optimization at Liquify. Interviewers love this; explain it crisply.

An **index** is a separate data structure that lets the DB **find rows fast** without scanning the whole table — like the index at the back of a book instead of reading every page.

```
WITHOUT INDEX:  full table scan — check every row   O(n)
WITH INDEX:     jump straight to matching rows       O(log n)
```

### B-Tree vs Hash Index
| | **B-Tree (B+Tree)** | **Hash** |
|---|---|---|
| Structure | Balanced sorted tree | Hash table (key → bucket) |
| Good for | `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, range, prefix `LIKE 'abc%'` | **Exact `=` only** |
| Range queries | ✅ Yes (keys are sorted) | ❌ No |
| Default in most DBs | ✅ Yes | Rare |
| Lookup | O(log n) | O(1) average |

> Most of your PostgreSQL/MySQL indexes are **B-Tree** — that's why they speed up both equality and range/sort queries.

### Clustered vs Non-Clustered Index
```
CLUSTERED INDEX                          NON-CLUSTERED INDEX
─────────────────                        ───────────────────
The TABLE ROWS are physically            A SEPARATE structure with
stored in index order.                   key → pointer to the row.

[ id=1 | ... ]   ← rows sorted by id     index:  email → row_ptr ──┐
[ id=2 | ... ]                                                     │
[ id=3 | ... ]                           table rows  ◄─────────────┘

Only ONE per table (rows can be          Many per table.
sorted only one way).                    Extra lookup ("bookmark") to fetch row.
```
- **MySQL InnoDB:** the **primary key IS the clustered index**; secondary indexes store the PK and do a second lookup.
- **PostgreSQL:** has no true clustered index by default; all indexes are "secondary" (heap + index), though `CLUSTER` can reorder once.

### Composite Index — Column Order Matters (Leftmost Prefix Rule) ⭐
```sql
CREATE INDEX idx_user ON users (last_name, first_name);
```
This index can serve:
- `WHERE last_name = 'Patel'` ✅
- `WHERE last_name = 'Patel' AND first_name = 'Om'` ✅
- `WHERE first_name = 'Om'` ❌ (can't skip the leftmost column)

> **Rule:** put the **most selective / most-filtered** column that's used in equality first. Order columns by how queries filter them. This is a classic optimization you'd apply on a slow `WHERE` clause.

### When Indexes HURT
Indexes are **not free**:
- **Slow writes:** every `INSERT`/`UPDATE`/`DELETE` must also update each index.
- **Storage:** indexes take disk space.
- **Low selectivity:** indexing a column with few distinct values (e.g. `gender`, `is_active`) often won't help — the DB may prefer a full scan.
- **Too many indexes:** the optimizer wastes time and writes slow down.

```
Rule of thumb:
  Index columns used in  WHERE / JOIN / ORDER BY / GROUP BY.
  Don't index tiny tables or low-cardinality columns.
  Watch write-heavy tables — fewer indexes there.
```

🎤 **Q: Why is your query slow even with an index?** Common causes: function on the column (`WHERE LOWER(email)=...` skips the index), leading wildcard (`LIKE '%abc'`), low selectivity, implicit type cast, or stale statistics. Use `EXPLAIN` to confirm whether the index is actually used.

---

## 9. Query Execution & Optimizing a Slow Query ⭐

When you run SQL, the DB:
```
SQL text ─► Parser ─► Optimizer (picks a plan, uses statistics)
                         │
                         ▼
                   Execution plan ─► Executor ─► rows
```
The **optimizer** chooses *how* to run the query (which index, join order, scan type) based on table **statistics**.

### EXPLAIN / EXPLAIN ANALYZE
```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 42;
```
Look for:
- `Seq Scan` (full table scan) on a big table → maybe needs an index.
- `Index Scan` / `Index Only Scan` → good.
- High `rows` estimate vs actual → stale stats (run `ANALYZE`).
- Expensive joins / sorts.

### Checklist to speed up a slow query
1. **Avoid `SELECT *`** — fetch only needed columns (less I/O, enables index-only scans).
2. **Add the right index** (on WHERE/JOIN/ORDER BY columns; consider composite order).
3. **Filter early** — push `WHERE` conditions, avoid functions on indexed columns.
4. **Fix joins** — join on indexed keys; reduce row sets before joining.
5. **Use LIMIT / pagination** instead of loading everything.
6. **Update statistics** (`ANALYZE`) so the optimizer picks good plans.
7. **Avoid N+1 queries** in app code (batch or JOIN instead).
8. Consider **caching** or a **materialized view** for heavy read queries.

> 💼 At work you'd profile with `EXPLAIN ANALYZE`, spot a `Seq Scan`, add a composite index matching the `WHERE` clause, and verify the plan now shows an `Index Scan`.

---

## 10. JOINs ⭐ (with ASCII diagrams)

A JOIN combines rows from two tables based on a related column.

```
   A = Left table        B = Right table
```

### INNER JOIN — only matching rows in both
```
   A     B
  ┌───┐ ┌───┐
  │  ┌┼─┼┐  │      Result = the overlap (∩)
  │  │███│  │
  │  └┼─┼┘  │
  └───┘ └───┘
```
```sql
SELECT * FROM users u INNER JOIN orders o ON u.id = o.user_id;
```

### LEFT (OUTER) JOIN — all of A + matches from B (NULLs where none)
```
  ┌───┐ ┌───┐
  │███┌┼─┼┐  │     Result = all A, matched B (rest NULL)
  │███│███│  │
  │███└┼─┼┘  │
  └───┘ └───┘
```
```sql
SELECT * FROM users u LEFT JOIN orders o ON u.id = o.user_id;
-- users with no orders still appear, order columns = NULL
```

### RIGHT (OUTER) JOIN — all of B + matches from A
```sql
SELECT * FROM users u RIGHT JOIN orders o ON u.id = o.user_id;
```

### FULL (OUTER) JOIN — everything from both, matched where possible
```
  ┌───┐ ┌───┐
  │███┌┼─┼┐██│     Result = A ∪ B (unmatched sides get NULLs)
  │███│███│██│
  └───┘ └───┘
```

### CROSS JOIN — every row of A × every row of B (Cartesian product)
```sql
SELECT * FROM colors CROSS JOIN sizes;  -- 3 colors × 4 sizes = 12 rows
```

### SELF JOIN — a table joined to itself
```sql
-- find each employee's manager (manager is also an employee)
SELECT e.name AS emp, m.name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.id;
```

| Join Type   | Returns                                            |
|-------------|----------------------------------------------------|
| INNER       | Only matching rows                                 |
| LEFT        | All left + matching right (NULLs otherwise)        |
| RIGHT       | All right + matching left (NULLs otherwise)        |
| FULL        | All rows from both sides                            |
| CROSS       | Cartesian product (no condition)                   |
| SELF        | Table joined to itself                             |

🎤 **Q: INNER vs LEFT JOIN?** INNER returns only matched rows; LEFT keeps **all** left rows even when there's no right match (filled with NULL).

---

## 11. SQL vs NoSQL

| | **SQL (RDBMS)** | **NoSQL (e.g. MongoDB)** |
|---|---|---|
| Data model | Tables, fixed schema | Documents / key-value / column / graph |
| Schema | Rigid, defined upfront | Flexible, dynamic |
| Scaling | Vertical (bigger server) mainly | Horizontal (sharding) easily |
| Transactions | Strong ACID | Often eventual consistency (BASE); Mongo now supports multi-doc ACID |
| Joins | Native | Limited (embed or `$lookup`) |
| Best for | Structured, relational data, complex queries | Large-scale, flexible/evolving data, high write throughput |
| Examples | PostgreSQL, MySQL | MongoDB, Cassandra, Redis, DynamoDB |

> 💼 You use **both** — PostgreSQL/MySQL for relational pharma data with strict integrity, MongoDB for flexible document data. Good answer: "I pick SQL when relationships and consistency matter, NoSQL when the schema evolves fast or I need horizontal scale."

🎤 **Q: Is NoSQL always faster?** No — it's faster for certain access patterns (key lookups, scale-out writes), but complex queries with relationships are usually easier and efficient in SQL.

---

## 12. Aggregate Functions, GROUP BY, HAVING

Aggregates compute a single value over a set of rows: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.

```sql
SELECT category, COUNT(*) AS num, AVG(price) AS avg_price
FROM products
WHERE price > 0            -- filters ROWS before grouping
GROUP BY category          -- one result row per category
HAVING COUNT(*) > 5        -- filters GROUPS after aggregation
ORDER BY avg_price DESC;
```

```
Execution order (important!):
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

| | **WHERE** | **HAVING** |
|---|---|---|
| Filters | Individual rows | Groups (after GROUP BY) |
| Can use aggregates? | ❌ No | ✅ Yes |
| Runs | Before grouping | After grouping |

🎤 **Q: WHERE vs HAVING?** WHERE filters rows before grouping; HAVING filters groups after aggregation and can reference aggregate functions.

---

## 13. Views, Stored Procedures, Triggers

### View
A **virtual table** defined by a query. No data of its own — it runs the underlying query when accessed.
```sql
CREATE VIEW active_users AS
SELECT id, name FROM users WHERE is_active = true;
```
Use for: simplifying complex queries, security (expose only some columns). A **materialized view** *stores* the result (faster reads, must be refreshed).

### Stored Procedure
Precompiled SQL logic stored in the DB, called by name. Can take parameters, contain loops/conditions.
```sql
CREATE PROCEDURE give_raise(IN emp INT, IN amt NUMERIC)
LANGUAGE SQL AS $$
  UPDATE employees SET salary = salary + amt WHERE id = emp;
$$;
```
Pros: reusable, runs on the server (less network). Cons: business logic in the DB can be harder to version/test.

### Trigger
SQL that runs **automatically** in response to an event (`INSERT`/`UPDATE`/`DELETE`).
```sql
CREATE TRIGGER audit_change
AFTER UPDATE ON accounts
FOR EACH ROW EXECUTE FUNCTION log_change();
```
Use for: audit logs, maintaining denormalized/derived columns, enforcing complex rules.

| | View | Stored Procedure | Trigger |
|---|---|---|---|
| What | Saved query (virtual table) | Saved callable logic | Auto-runs on table event |
| Invoked | `SELECT` from it | Called explicitly | Implicitly by event |

🎤 **Q: View vs Materialized View?** A view runs its query each time (always fresh, no storage). A materialized view stores results (fast reads, can be stale until refreshed).

---

## 14. Pagination — OFFSET vs Keyset (Cursor) ⭐

> 💼 You implemented pagination at work — this is a great place to show depth.

### OFFSET / LIMIT (page-number style)
```sql
SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 40;  -- page 3
```
- ✅ Simple, supports jumping to any page.
- ❌ **Slow on deep pages:** the DB must scan and **discard** all skipped rows. `OFFSET 100000` reads 100,020 rows to return 20.
- ❌ Inconsistent if rows are inserted/deleted between page loads (items shift, duplicates/skips).

```
OFFSET 40 LIMIT 20:
  [skip 40 rows ........][return these 20] ──► wasted work grows with offset
```

### Keyset / Cursor Pagination (seek method)
Remember the **last seen value** and fetch rows after it.
```sql
SELECT * FROM orders
WHERE id > 1040          -- last id from previous page
ORDER BY id
LIMIT 20;
```
- ✅ **Fast & constant time** — uses the index to seek; no rows skipped.
- ✅ Stable under inserts/deletes.
- ❌ Can't jump to arbitrary page N; needs a unique, ordered column (often the PK or an indexed timestamp + tiebreaker).

```
Keyset:  index seek to id=1040 ──► read next 20 ✅ no scanning of skipped rows
```

| | OFFSET | Keyset / Cursor |
|---|---|---|
| Deep-page speed | Slow (scans skipped rows) | Fast (index seek) |
| Jump to page N | ✅ Easy | ❌ Hard |
| Stable with inserts | ❌ No | ✅ Yes |
| Best for | Small data, admin tables | Infinite scroll, large feeds, APIs |

🎤 **Q: Why is OFFSET pagination slow at high offsets?** Because the database still reads and throws away all rows before the offset. Keyset pagination avoids this by seeking directly via an index.

---

## ⚡ Rapid-Fire Q&A

1. **DBMS vs RDBMS?** RDBMS stores data in related tables with keys & ACID; DBMS is the broader category.
2. **What is a primary key?** A column (or set) that uniquely identifies a row; NOT NULL, only one per table.
3. **Primary key vs unique key?** PK: not null, one per table. Unique: allows NULL, many per table.
4. **What is a foreign key?** A column referencing another table's primary key, enforcing referential integrity.
5. **Candidate vs super key?** Super key = any unique column-set; candidate key = minimal super key.
6. **Composite key?** A key made of two or more columns together.
7. **Why normalize?** To remove redundancy and avoid insert/update/delete anomalies.
8. **2NF in one line?** 1NF + no partial dependency on a composite key.
9. **3NF in one line?** 2NF + no transitive dependency.
10. **BCNF?** Stricter 3NF: every determinant must be a super key.
11. **When denormalize?** Read-heavy systems where avoiding JOINs outweighs redundancy cost.
12. **Expand ACID.** Atomicity, Consistency, Isolation, Durability.
13. **Durability ensured how?** Write-ahead log / committed data persisted to disk.
14. **Dirty read?** Reading uncommitted data that may be rolled back.
15. **Phantom read?** New rows appear in a repeated range query.
16. **Default isolation in PostgreSQL?** Read Committed (MySQL InnoDB: Repeatable Read).
17. **Strongest isolation?** Serializable.
18. **Shared vs exclusive lock?** Shared = many readers; exclusive = one writer, blocks others.
19. **What causes a deadlock?** Circular wait — each transaction holds a lock the other needs.
20. **How are deadlocks resolved?** DB detects the cycle and aborts a victim transaction; app retries.
21. **B-tree vs hash index?** B-tree handles ranges & sorting; hash only exact equality.
22. **Clustered vs non-clustered index?** Clustered orders the actual table rows (one per table); non-clustered is a separate structure pointing to rows.
23. **Composite index column order rule?** Leftmost prefix — query must use the leading column(s); put most-filtered equality column first.
24. **When do indexes hurt?** Slow down writes, use storage, useless on low-cardinality columns.
25. **Why might an index be ignored?** Function on the column, leading wildcard LIKE, type mismatch, or low selectivity.
26. **Tool to inspect query plans?** EXPLAIN / EXPLAIN ANALYZE.
27. **Why avoid SELECT *?** Extra I/O, breaks index-only scans, fetches unneeded columns.
28. **INNER vs LEFT JOIN?** INNER keeps only matches; LEFT keeps all left rows with NULLs for non-matches.
29. **CROSS JOIN?** Cartesian product — every combination of both tables' rows.
30. **WHERE vs HAVING?** WHERE filters rows before grouping; HAVING filters groups after aggregation.
31. **View vs materialized view?** View runs the query live; materialized view stores results.
32. **What is a trigger?** SQL that auto-runs on an INSERT/UPDATE/DELETE event.
33. **SQL vs NoSQL choice?** SQL for structured/relational/consistent data; NoSQL for flexible schema & horizontal scale.
34. **OFFSET vs keyset pagination?** OFFSET scans & discards skipped rows (slow deep); keyset seeks via index (fast, stable).
35. **SQL execution order?** FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
