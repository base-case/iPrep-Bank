# 🏗️ High-Level Design (HLD) Fundamentals

> HLD = designing the **big-picture architecture** of a system: how servers, databases,
> caches, and queues fit together to handle scale. For a ~2-year candidate you won't be
> asked to design Netflix — but you must know the building blocks and *why* each exists.

---

## 1. Client–Server model

```
  ┌────────┐   request (HTTP)   ┌────────┐   query   ┌──────────┐
  │ Client │ ─────────────────► │ Server │ ────────► │ Database │
  │(browser│ ◄───────────────── │ (API)  │ ◄──────── │          │
  │ /app)  │   response (JSON)  └────────┘   rows     └──────────┘
```
Your React app is the client; your Spring Boot API is the server; PostgreSQL is the DB.

---

## 2. Scaling: Vertical vs Horizontal ⭐

```
  VERTICAL (scale up)              HORIZONTAL (scale out)
  ─────────────────               ──────────────────────
  Bigger machine                  More machines
  (more CPU/RAM)                  (many servers behind a load balancer)

      ┌────┐                          ┌────┐ ┌────┐ ┌────┐
      │ 🖥️ │ → 🖥️🖥️ (bigger)            │ 🖥️ │ │ 🖥️ │ │ 🖥️ │
      └────┘                          └────┘ └────┘ └────┘
  Simple, but a hard ceiling      No ceiling, but needs statelessness
  & single point of failure       + a load balancer
```

| | Vertical | Horizontal |
|--|----------|-----------|
| How | Upgrade one machine | Add more machines |
| Limit | Hardware max | Virtually unlimited |
| Failure | Single point of failure | Resilient (others survive) |
| Complexity | Low | Higher (LB, stateless apps) |

> 💡 Your **stateless JWT auth** is what makes horizontal scaling easy — any server can
> handle any request because there's no server-side session.

---

## 3. Load Balancing

A **load balancer (LB)** distributes incoming traffic across multiple servers.

```
                 ┌──────────────┐
   clients ────► │ Load Balancer│ ──► Server 1
                 │              │ ──► Server 2
                 │              │ ──► Server 3
                 └──────────────┘
```
**Algorithms:** Round Robin, Least Connections, IP Hash, Weighted.
**Bonus:** health checks (stop sending traffic to a dead server), SSL termination.

---

## 4. Caching ⭐

Store frequently-accessed data in fast memory to avoid recomputing/re-querying.

```
  Request → check Cache ──hit──► return fast (✅ microseconds)
                  │
                miss
                  ▼
            query Database → store in cache → return
```

**Where caches live:** browser, CDN, application (in-memory), distributed (**Redis**/Memcached), DB query cache.

**Cache invalidation strategies** (the "hardest problem in CS"):
- **TTL** (expire after N seconds) — simplest.
- **Write-through** (write to cache + DB together).
- **Write-back** (write cache now, DB later — fast but risky).
- **Cache-aside** (app checks cache, loads on miss — most common).

> 🗣️ For your systems: *"I'd cache frequent read-heavy lookups like role/permission data
> or common report parameters in Redis, with TTL-based invalidation, to cut DB load."*

---

## 5. Database scaling

```
  REPLICATION (copies):        SHARDING (splits):
  ┌─────────┐                  ┌──────────┐ ┌──────────┐
  │ Primary │ (writes)         │ Shard A  │ │ Shard B  │
  └────┬────┘                  │ users    │ │ users    │
       │ replicate             │ A–M      │ │ N–Z      │
  ┌────▼────┐ ┌─────────┐      └──────────┘ └──────────┘
  │ Replica │ │ Replica │      data split across DBs by a shard key
  └─────────┘ └─────────┘
   (reads)     (reads)
```

- **Replication** — copies of data; **read replicas** offload read traffic (great for
  your report-heavy pharma system). Primary handles writes.
- **Sharding** — split data across DBs by a key (e.g. user ID range). Scales writes, but
  adds complexity (cross-shard queries are hard).
- **Connection pooling** — reuse DB connections instead of opening one per request (HikariCP in Spring Boot).

---

## 6. SQL vs NoSQL choice

```
  Choose SQL (Postgres/MySQL) when:        Choose NoSQL (Mongo) when:
  • Structured, relational data            • Flexible/changing schema
  • Strong consistency & transactions      • Massive horizontal scale
  • Complex queries, joins, reports        • Document/JSON-shaped data
  • (your pharma systems ✅)               • (your postER project ✅)
```
*Full detail in `03-Tech-Stack/05-Databases-SQL-vs-NoSQL.md`.*

---

## 7. CAP Theorem (keep it simple) ⭐

In a distributed system, during a **network partition** you can only guarantee 2 of 3:

```
        Consistency
           /  \
          /    \      Pick at most 2.
         /      \     Under a partition, choose C or A.
  Availability — Partition tolerance
```
- **C**onsistency — every read sees the latest write.
- **A**vailability — every request gets a (non-error) response.
- **P**artition tolerance — system works despite network splits.

Since network partitions are unavoidable, real systems choose **CP** (consistent, e.g.
banking) or **AP** (available, e.g. social feeds). One line: *"You can't have perfect
consistency and availability when the network splits — you pick which to sacrifice."*

---

## 8. Message Queues (async processing) ⭐

```
  Producer ──► [ Queue: msg1, msg2, msg3 ] ──► Consumer(s)
  (API)         (Kafka / RabbitMQ / SQS)        (workers)
```
**Why:** decouple slow work from the request. Instead of making the user wait for a
heavy task (sending emails, generating a big report, calling an external API), drop a
message on a queue and process it in the background.

**Benefits:** decoupling, resilience (retry on failure), buffering spikes, scalability.

> 🗣️ For your pharma system: *"Heavy report generation could be offloaded to a queue —
> the API returns immediately, a worker builds the report, then notifies the user."*

---

## 9. CDN (Content Delivery Network)

Geographically distributed servers that cache **static content** (images, JS, CSS) close
to users → faster load, less origin load. Your React build's static assets would be
served via a CDN.

---

## 10. REST API design best practices ⭐

```
  GET    /documents          → list (use pagination!)
  GET    /documents/42       → one
  POST   /documents          → create
  PUT    /documents/42       → full update
  PATCH  /documents/42       → partial update
  DELETE /documents/42       → delete
```
- **Nouns, not verbs** in URLs (`/documents`, not `/getDocuments`).
- **Proper status codes** (200, 201, 400, 401, 403, 404, 429, 500).
- **Statelessness** — each request carries everything needed (e.g. JWT).
- **Versioning** (`/api/v1/...`).
- **Pagination, filtering, sorting** via query params.
- **Idempotency** — GET/PUT/DELETE should be safe to repeat.

---

## 11. Idempotency

An operation is **idempotent** if doing it multiple times has the same effect as once.
- `GET`, `PUT`, `DELETE` → idempotent. `POST` → usually not.
- Important for retries: if a payment request times out and the client retries, an
  idempotency key prevents charging twice (relevant to postER's payments!).

---

## 🧭 Reference architecture (memorize this picture)

```
                    ┌─────┐
   Users ──► CDN ──►│ LB  │
                    └──┬──┘
            ┌──────────┼──────────┐
            ▼          ▼          ▼
        ┌──────┐   ┌──────┐   ┌──────┐
        │ App1 │   │ App2 │   │ App3 │   (stateless API servers)
        └───┬──┘   └───┬──┘   └───┬──┘
            └────┬─────┴─────┬────┘
                 ▼           ▼
            ┌─────────┐  ┌────────────┐
            │  Cache  │  │  Message   │
            │ (Redis) │  │  Queue     │──► Workers (async jobs)
            └─────────┘  └────────────┘
                 │
                 ▼
         ┌────────────────┐
         │   Database     │  Primary (writes)
         │  + Read Replicas│  Replicas (reads)
         └────────────────┘
```

---

## 🎯 How to APPROACH an HLD interview question (framework)

```
  1. REQUIREMENTS   → functional (what it must do) + non-functional
                      (scale, latency, availability). Ask numbers: users? QPS?
  2. ESTIMATE       → rough scale (reads vs writes, storage). Keep it light.
  3. API DESIGN     → define the main endpoints.
  4. DATA MODEL     → key entities & DB choice (SQL vs NoSQL + why).
  5. HIGH-LEVEL     → draw boxes: client → LB → app → cache → DB → queue.
  6. DEEP DIVE      → expand the part they care about (e.g. how to scale reads).
  7. BOTTLENECKS    → single points of failure, hot spots, then add caching/
                      replication/queues to fix them.
```

> 🗣️ Opening line: *"Let me first clarify the functional and non-functional requirements
> and rough scale, then sketch the high-level components, and we can deep-dive wherever
> you'd like."*

---

## ⚡ Rapid-Fire Q&A

**🎤 Vertical vs horizontal scaling?** Up = bigger machine; out = more machines. Horizontal scales further and is fault-tolerant but needs statelessness + a load balancer.

**🎤 What does a load balancer do?** Distributes traffic across servers, does health checks, can terminate SSL.

**🎤 Why cache?** Avoid expensive repeated work/DB hits → faster responses, less load.

**🎤 Cache-aside vs write-through?** Cache-aside: app loads cache on miss. Write-through: writes go to cache+DB together (consistent, slower writes).

**🎤 Hardest part of caching?** Invalidation — keeping cache consistent with the source of truth.

**🎤 Replication vs sharding?** Replication = copies (scale reads, redundancy). Sharding = split data (scale writes/storage).

**🎤 What's a read replica?** A copy that serves reads to offload the primary — ideal for report-heavy systems.

**🎤 Explain CAP simply.** Under a network partition you must choose Consistency or Availability — can't fully have both.

**🎤 Why use a message queue?** Decouple slow/background work from the request, add resilience and buffering, scale workers independently.

**🎤 Kafka vs RabbitMQ (one line)?** Kafka = high-throughput log/streaming; RabbitMQ = traditional message broker with flexible routing.

**🎤 What is idempotency and why care?** Same result no matter how many times you call it — critical for safe retries (e.g. payments).

**🎤 REST best practice for URLs?** Use nouns + HTTP verbs, proper status codes, statelessness, versioning, pagination.

**🎤 What makes an app horizontally scalable?** Statelessness — no server-side session; state in token/DB/cache (your JWT setup).

**🎤 What is connection pooling?** Reusing a pool of DB connections instead of opening/closing per request (HikariCP in Spring Boot).

**🎤 What does a CDN do?** Caches static assets near users geographically for speed and reduced origin load.

**🎤 First step in any HLD question?** Clarify functional + non-functional requirements and rough scale before drawing anything.

**🎤 How do you find a bottleneck?** Look for single points of failure and hot spots, then relieve with caching, replicas, queues, or sharding.
