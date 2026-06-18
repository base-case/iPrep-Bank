# Databases: SQL vs NoSQL — Interview Prep

> Tailored for Om Patel. You use **PostgreSQL** and **MySQL** (pharma frontends) *and* **MongoDB** (postER). That's a great story: you can argue *why* each fits its project. Lean into "I picked Postgres for pharma because X, Mongo for postER because Y."

---

## 1. Relational Model vs Document Model

### Relational (SQL)

Data lives in **tables** (rows = records, columns = fields). A fixed **schema** defines columns and types. Relationships are modeled with **foreign keys** and reassembled with **JOINs**.

```
users                       orders
┌────┬─────────┐            ┌────┬─────────┬────────┐
│ id │ name    │            │ id │ user_id │ total  │
├────┼─────────┤            ├────┼─────────┼────────┤
│ 1  │ Om      │◄──────────┤│ 10 │   1     │  99.0  │   (FK user_id → users.id)
│ 2  │ Asha    │            │ 11 │   1     │  42.0  │
└────┴─────────┘            └────┴─────────┴────────┘

SELECT u.name, o.total FROM users u JOIN orders o ON o.user_id = u.id;
```

### Document (NoSQL — MongoDB)

Data lives in **collections** of **documents** (JSON-like / BSON). Schema is **flexible**; related data is often **embedded** in one document.

```js
// one document holds the user AND their orders (embedded)
{
  _id: ObjectId("..."),
  name: "Om",
  orders: [
    { id: 10, total: 99.0 },
    { id: 11, total: 42.0 }
  ]
}
// read the whole user+orders in ONE query, no JOIN
```

---

## 2. SQL vs NoSQL — Deep Comparison ⭐

| Aspect | SQL (Relational) | NoSQL (e.g. MongoDB document) |
|---|---|---|
| **Data model** | Tables, rows, columns | Documents (JSON/BSON) in collections |
| **Schema** | Rigid, predefined; migrations to change | Flexible/dynamic; fields can vary per doc |
| **Relationships** | Foreign keys + JOINs | Embedding or referencing (manual joins / `$lookup`) |
| **Query language** | SQL (standard, declarative) | DB-specific (Mongo query/aggregation) |
| **Scaling** | Vertical mostly; horizontal is harder | Built for horizontal scaling (sharding) |
| **Transactions** | Strong **ACID** | **BASE**; multi-doc ACID added (with cost) |
| **Consistency** | Strong consistency | Often eventual (tunable) |
| **Best for** | Structured, relational, transactional data | Evolving schema, hierarchical/denormalized, high write/scale |
| **Examples** | PostgreSQL, MySQL, SQL Server | MongoDB, DynamoDB, Cassandra, Redis |
| **Joins** | Native, fast, optimized | Discouraged; prefer embedding |
| **Data integrity** | Enforced by DB (constraints, FKs) | Enforced mostly by the app |

### When to choose which (the decision rubric)

**Choose SQL when:**
- Data is **structured and relational** (users ↔ orders ↔ products).
- You need **strong transactions / ACID** (money, inventory, medical records).
- Reporting with complex JOINs and aggregations.
- Data integrity must be enforced *by the database* (constraints, FKs).

**Choose NoSQL (MongoDB) when:**
- Schema **evolves rapidly** or varies per record.
- Data is **document/hierarchical** and read together (read the whole thing at once).
- You need to **scale horizontally** for huge write/read volume.
- Fast iteration in early-stage products.

> **Neither is "better."** The right answer in interviews is "it depends on the access patterns and consistency needs."

---

## 3. PostgreSQL vs MySQL (you use both)

Both are mature, open-source, ACID relational databases. Differences worth knowing:

| | PostgreSQL | MySQL |
|---|---|---|
| Philosophy | Standards-compliant, feature-rich, "object-relational" | Fast, simple, widely deployed |
| Data types | Rich: `JSONB`, arrays, `hstore`, custom types, ranges | Standard + JSON (less powerful than JSONB) |
| Complex queries | Stronger: CTEs, window functions, full-text, advanced indexing (GIN/GiST) | Improving, historically simpler |
| Concurrency | **MVCC** (great for mixed read/write) | MVCC via InnoDB |
| JSON support | **JSONB** (indexed, queryable binary JSON) | JSON type (functional but weaker) |
| Strictness | Strict by default | Historically lenient (silent coercions) |
| Extensions | PostGIS, many extensions | Fewer |
| Use case | Complex queries, data integrity, analytics, geo | Read-heavy web apps, simple CRUD, LAMP stack |

**One-liner:** Postgres = correctness + advanced features; MySQL = simple, fast, ubiquitous. For complex pharma data with integrity needs, **Postgres** is the stronger default.

---

## 4. MongoDB Deep-Dive

### Documents & Collections

- **Document** — a BSON record (JSON + extra types like `Date`, `ObjectId`, binary). Up to 16MB each.
- **Collection** — a group of documents (loosely "a table").
- **BSON** — Binary JSON: typed, faster to traverse, supports more types than plain JSON.

### Embedding vs Referencing ⭐ (the key schema decision)

**Embed** (denormalize) — nest related data in one document.

```js
// Embed: post with its comments inside
{
  _id: 1, caption: "Launch day!",
  comments: [
    { user: "asha", text: "🔥" },
    { user: "raj",  text: "nice" }
  ]
}
```
✅ Read everything in one query; atomic single-doc updates.
❌ Documents can grow unbounded; duplication; 16MB cap.

**Reference** (normalize) — store an id pointing to another document.

```js
{ _id: 1, caption: "Launch day!", author: ObjectId("u123") }   // author in users collection
// fetch with populate / $lookup
```
✅ No duplication; good for large/shared/independent data.
❌ Needs extra queries or `$lookup` (joins) to assemble.

**Rule of thumb:**
- **Embed** when data is read together, owned by the parent, and bounded ("contains" / one-to-few). → e.g. an address inside a user.
- **Reference** when data is large, shared, grows unbounded, or accessed independently ("many" / many-to-many). → e.g. users ↔ posts.

> In **postER**: embed small things like a post's settings/metadata in the Post doc; **reference** the `author` (User) and `payment`/`subscription` records since those are large and independent.

### Schema Design Patterns

- **Embedded one-to-few**: address inside user.
- **Referencing one-to-many / many-to-many**: posts reference author.
- **Bucket pattern**: group time-series (e.g., analytics events per hour) into bucket docs.
- **Computed/precomputed pattern**: store aggregates (like counts) to avoid recompute.
- **Schema versioning**: a `schemaVersion` field to migrate gradually.

### Indexes

Indexes make reads fast (avoid full collection scans); they cost write speed + storage.

```js
db.posts.createIndex({ author: 1, createdAt: -1 });  // compound, sorted
db.users.createIndex({ email: 1 }, { unique: true }); // unique constraint
```
- Single-field, compound, multikey (arrays), text, geospatial, TTL (auto-expire).
- Use `explain()` to confirm a query hits an index (`IXSCAN` not `COLLSCAN`).

### Aggregation Pipeline (basics)

A pipeline of stages that transform documents — Mongo's analytics/grouping engine.

```js
db.posts.aggregate([
  { $match:  { status: 'posted' } },                       // filter
  { $group:  { _id: '$author', total: { $sum: 1 } } },     // count per author
  { $sort:   { total: -1 } },                              // order
  { $limit:  10 }
]);
// common stages: $match, $group, $sort, $project, $lookup (join), $unwind, $limit
```

### When Mongo Wins / Loses

✅ **Wins:** evolving schema, document-shaped data read as a unit, fast prototyping, horizontal scale, high write throughput.
❌ **Loses:** complex multi-entity transactions, heavy relational JOINs/reporting, strict integrity requirements, when you'd just be reimplementing a relational model in JSON.

---

## 5. ACID vs BASE

### ACID (SQL guarantees)

- **Atomicity** — all-or-nothing (a transaction fully commits or fully rolls back).
- **Consistency** — DB moves from one valid state to another (constraints hold).
- **Isolation** — concurrent transactions don't corrupt each other.
- **Durability** — once committed, survives crashes.

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;   -- both succeed or neither does
```

### BASE (many NoSQL systems)

- **Basically Available** — system stays responsive.
- **Soft state** — state may change over time without input (due to replication).
- **Eventual consistency** — replicas converge eventually, not instantly.

**Trade-off (CAP theorem):** under a network partition you can't have both perfect consistency and availability — SQL leans **C**, many NoSQL stores lean **A**. MongoDB is tunable (read/write concerns).

---

## 6. Transactions in MongoDB

MongoDB supports **multi-document ACID transactions** (since 4.0, on replica sets/sharded clusters), but they're heavier than single-doc operations. **Single-document operations are always atomic** — which is *why* embedding often removes the need for a transaction.

```js
const session = await mongoose.startSession();
session.startTransaction();
try {
  await Account.updateOne({ _id: a }, { $inc: { balance: -100 } }, { session });
  await Account.updateOne({ _id: b }, { $inc: { balance:  100 } }, { session });
  await session.commitTransaction();
} catch (e) {
  await session.abortTransaction();
} finally {
  session.endSession();
}
```

**Interview point:** prefer designing your documents so the atomic unit is a single document; reach for multi-doc transactions only when you truly span collections (e.g., recording a payment + updating a subscription in postER).

---

## 7. Postgres vs Mongo — Why Om's Choices Are Right ⭐

This is your strongest interview moment — you can defend real decisions.

### Pharma frontends → PostgreSQL ✅

**Why it's the right call:**
- Pharma/medical data is **highly structured and relational** (patients, prescriptions, drugs, dosages, batches) with clear relationships → JOINs are natural.
- **Data integrity is critical** — constraints, foreign keys, and **ACID** transactions prevent invalid/partial states (you cannot have a half-recorded prescription).
- Strong **consistency** and auditability matter for compliance/regulation.
- Complex **reporting/analytics** (window functions, CTEs) on structured data.

### postER → MongoDB ✅

**Why it's the right call:**
- Content is **document-shaped**: a post has a caption, media, AI-generated variants, platform metadata, schedule — naturally one flexible document.
- **Schema evolves fast** in a personal/AI product (new fields for new AI features, new platforms) — no migration friction.
- Mostly read/write a post as a **unit**; few complex cross-entity JOINs.
- Easy horizontal scale if usage grows; fast iteration.

**The narrative:** "I match the database to the data's shape and consistency needs. Pharma is relational + transactional + regulated → Postgres. postER is flexible, document-shaped, fast-evolving → Mongo."

---

## 8. Data Modeling Examples

### Same domain (blog) modeled both ways

**SQL (normalized):**
```sql
CREATE TABLE users  (id SERIAL PRIMARY KEY, name TEXT);
CREATE TABLE posts  (id SERIAL PRIMARY KEY, user_id INT REFERENCES users(id), title TEXT);
CREATE TABLE comments(id SERIAL PRIMARY KEY, post_id INT REFERENCES posts(id), body TEXT);
-- assemble with JOINs
```

**MongoDB (embed comments, reference author):**
```js
// posts collection
{
  _id: 1,
  author: ObjectId("u1"),         // reference (users are big/shared)
  title: "Hello",
  comments: [                     // embed (read with the post, bounded)
    { user: "asha", body: "nice" }
  ]
}
```

---

## 9. Scaling

### Vertical vs Horizontal

```
Vertical scaling (scale UP):        Horizontal scaling (scale OUT):
  bigger CPU/RAM on one server        many servers sharing the load
  + simple   − hard limit, costly     + near-unlimited  − more complex
  (typical for SQL)                   (NoSQL's strength)
```

### Replication

Copy data to multiple nodes for **availability** and **read scaling**.

```
        ┌──────────┐  writes
        │ PRIMARY  │◄────────── app
        └────┬─────┘
   replicate │
     ┌───────┼────────┐
     ▼       ▼        ▼
 ┌───────┐┌───────┐┌───────┐  reads (replicas)
 │SECOND.││SECOND.││SECOND.│
 └───────┘└───────┘└───────┘
```
- MongoDB **replica set**: one primary (writes) + secondaries; auto **failover** if primary dies.
- SQL: primary/replica streaming replication.

### Sharding (horizontal partitioning)

Split data **across** nodes by a **shard key**.

```
 shard by user_id range/hash:
 ┌──────────┐  ┌──────────┐  ┌──────────┐
 │ Shard A  │  │ Shard B  │  │ Shard C  │
 │ users 0-3│  │ users 4-6│  │ users 7-9│
 └──────────┘  └──────────┘  └──────────┘
```
- Spreads write/read load and storage. **Choosing a good shard key is critical** (avoid hotspots).
- NoSQL is built for this; SQL sharding is possible but more manual/complex.

---

## 10. Indexing (both worlds)

An **index** is a sorted data structure (usually a **B-tree**) that lets the DB find rows/docs without scanning everything — trading slower writes + storage for much faster reads.

```sql
-- SQL
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE UNIQUE INDEX idx_users_email ON users(email);
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 5;  -- verify index use
```
```js
// MongoDB
db.posts.createIndex({ author: 1, createdAt: -1 });
db.posts.find({ author: id }).explain("executionStats");
```

**Rules:** index columns/fields used in `WHERE`/`JOIN`/`ORDER BY` (or Mongo `$match`/`$sort`); don't over-index (slows writes); compound index order matters (most selective / equality fields first).

---

## 11. ORMs / ODMs

An **ORM** (SQL) / **ODM** (document) maps DB rows/docs to objects in your code.

| Tool | Type | Stack |
|---|---|---|
| **Prisma** | ORM (TS-first) | Postgres/MySQL — type-safe queries, migrations |
| **Sequelize / TypeORM** | ORM | Node SQL |
| **Hibernate / JPA** | ORM | Java SQL |
| **Mongoose** | ODM | Node + MongoDB |

```js
// Prisma (SQL, type-safe)
const user = await prisma.user.findUnique({ where: { email }, include: { orders: true } });

// Mongoose (Mongo ODM)
const post = await Post.findById(id).populate('author');
```

**Pros:** productivity, type safety, migrations, less boilerplate, injection-safe (parameterized).
**Cons:** abstraction can hide inefficient queries (N+1), harder to hand-tune complex SQL — drop to raw queries when needed.

---

## 12. Connection Pooling

Opening a DB connection is expensive. A **pool** keeps a set of reusable open connections; requests borrow and return them.

```
 requests ──► [ pool: conn1, conn2, conn3, conn4 ] ──► DB
              (reuse instead of open/close each time)
```
- Prevents exhausting DB connections under load; reduces latency.
- Postgres: `pg.Pool` / Prisma manages it. MongoDB/Mongoose manage a pool by default (`maxPoolSize`).
- **Why it matters:** without pooling, a busy postER backend would open/close thousands of connections and crash the DB.

---

## 13. Interview Scenario Questions ("design schema for X — SQL or NoSQL?")

**🎤 "Design a banking/payments system."** → **SQL.** Money requires ACID transactions, strong consistency, and integrity. (Even in postER, the *payments/subscription* records lean toward strong consistency — Mongo transactions or careful design.)

**🎤 "Design a social media feed / content app (like postER)."** → **NoSQL (Mongo).** Posts are document-shaped, schema evolves, read as a unit, scale horizontally. Embed comments/metadata, reference authors.

**🎤 "Design an e-commerce catalog with varied product attributes."** → Often **NoSQL** for the flexible-attribute catalog; **SQL** for orders/inventory/payments. **Polyglot persistence** (use both) is a great answer.

**🎤 "Design a pharma/EHR system."** → **SQL (Postgres).** Highly relational, regulated, transactional, integrity-critical.

**🎤 "Design an analytics/event-logging system."** → High write volume, schema-light → **NoSQL** (or a columnar/time-series store); bucket pattern in Mongo.

**Framework to answer any of these:**
1. What does the data look like? (relational vs document)
2. What are the access patterns? (read together? complex joins?)
3. Consistency needs? (money/medical → strong → SQL)
4. Scale? (huge horizontal → NoSQL)
5. Does schema change often? (yes → NoSQL)

---

## ⚡ Rapid-Fire Q&A

1. **SQL vs NoSQL in one line?** SQL = structured tables + relations + ACID; NoSQL = flexible documents + horizontal scale.
2. **What is a relational DB?** Data in tables linked by foreign keys, queried with SQL and JOINs.
3. **What is a document DB?** Stores JSON-like documents in collections with flexible schema (MongoDB).
4. **What is BSON?** Binary JSON — MongoDB's typed, efficient storage format.
5. **Embedding vs referencing?** Embed related data in one doc (read together, bounded) vs store an id and join (large/shared/independent).
6. **When to embed?** One-to-few, owned by parent, read together, bounded size.
7. **When to reference?** One-to-many/many-to-many, large or shared data, accessed independently.
8. **What is ACID?** Atomicity, Consistency, Isolation, Durability — SQL transaction guarantees.
9. **What is BASE?** Basically Available, Soft state, Eventual consistency — many NoSQL systems.
10. **What is the CAP theorem?** Under a partition you trade Consistency vs Availability; can't have both fully.
11. **Does MongoDB support transactions?** Yes, multi-document ACID on replica sets; single-doc ops are always atomic.
12. **Postgres vs MySQL?** Postgres = feature-rich/standards/JSONB/complex queries; MySQL = simple, fast, ubiquitous.
13. **What is JSONB?** Postgres's indexed binary JSON type — query/index JSON inside a relational DB.
14. **What is a JOIN?** Combining rows from multiple tables on a related key.
15. **What is a foreign key?** A column referencing another table's primary key to enforce relationships.
16. **What is an index?** A sorted structure (B-tree) that speeds reads at the cost of writes/storage.
17. **Downside of indexes?** Slower writes and extra storage; over-indexing hurts.
18. **What is the aggregation pipeline?** Mongo's staged data-processing ($match/$group/$sort/$lookup).
19. **What is `$lookup`?** Mongo's equivalent of a SQL JOIN across collections.
20. **Vertical vs horizontal scaling?** Bigger single server vs more servers; NoSQL favors horizontal.
21. **What is replication?** Copying data to multiple nodes for availability and read scaling.
22. **What is sharding?** Partitioning data across nodes by a shard key for horizontal scale.
23. **Why does shard key choice matter?** A bad key creates hotspots and uneven load.
24. **What is an ORM/ODM?** Maps DB records to code objects (Prisma/Hibernate = ORM; Mongoose = ODM).
25. **What is connection pooling?** Reusing a set of open DB connections to cut latency and avoid exhaustion.
26. **What is the N+1 problem?** ORM fires one query per related record; fix with eager loading/joins.
27. **Why Postgres for pharma?** Relational, integrity-critical, transactional, regulated data.
28. **Why Mongo for postER?** Document-shaped content, evolving schema, read as a unit, easy horizontal scale.
29. **What is polyglot persistence?** Using different databases for different parts of one system.
30. **Designing a payments system — which DB?** SQL — ACID and strong consistency for money.
31. **Designing a content/social app — which DB?** NoSQL (Mongo) — flexible, document-shaped, scalable.
32. **What is eventual consistency?** Replicas converge over time rather than instantly.
