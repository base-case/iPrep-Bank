# Microservices & Architecture

> Goal: Understand WHY architectures exist and the TRADE-OFFS — not buzzwords.
> Honest truth for a 1.5-yr dev: knowing *when NOT* to use microservices impresses
> interviewers more than reciting "Eureka, Feign, Saga." We'll cover both.

---

## 1. What is a Monolith?

A **monolith** is one single application. All the code — UI handling, business
logic, database access — lives in **one codebase**, builds into **one artifact**
(one `.jar` / `.war`), and runs as **one process**.

Think of it like a **big house where everything is under one roof**: kitchen,
bedroom, bathroom — all connected, all share the same foundation and plumbing.

### ASCII Diagram

```
            ┌──────────────────────────────────────────┐
            │            MONOLITH (one .jar)            │
            │                                            │
   Browser ─┼─►  ┌──────────┐  ┌──────────┐  ┌────────┐  │
   / React  │    │  DMS     │  │   WMS    │  │  TMS   │  │
            │    │ (docs)   │  │(warehouse│  │(transport│ │
            │    └────┬─────┘  └────┬─────┘  └───┬────┘  │
            │         │             │            │       │
            │         └─────────────┼────────────┘       │
            │                       ▼                     │
            │            ┌──────────────────┐             │
            │            │  Shared Services  │            │
            │            │  (auth, utils)    │            │
            │            └─────────┬─────────┘            │
            └──────────────────────┼─────────────────────┘
                                   ▼
                       ┌────────────────────┐
                       │  ONE PostgreSQL DB  │
                       └────────────────────┘
```

> **Om's project** — your pharma DMS/WMS/TMS is most likely a **modular
> monolith**: one Spring Boot app, separate packages/modules for each area,
> one shared PostgreSQL database. That's completely normal and a *good* choice.

### Pros of a Monolith ✅

| Pro | Why it matters |
|-----|----------------|
| **Simple to build & run** | One project, one `mvn package`, one deploy. |
| **Easy local development** | Run the whole app on your laptop. |
| **Easy debugging** | One log file, one stack trace, no network hops. |
| **Fast in-process calls** | Method call, not a network request (nanoseconds). |
| **Easy transactions** | One DB → `@Transactional` just works. ACID for free. |
| **Less infra** | No service mesh, no message broker required. |

### Cons of a Monolith ❌

| Con | Why it hurts |
|-----|--------------|
| **Scaling is all-or-nothing** | Need more WMS power? You scale the *whole* app. |
| **One bug can crash everything** | A memory leak in TMS takes DMS down too. |
| **Slow deploys as it grows** | Tiny change → rebuild & redeploy everything. |
| **Tech lock-in** | Whole app is Java; can't use Python for one module. |
| **Hard for big teams** | 50 devs editing one codebase → merge conflicts, fear. |

---

## 2. What are Microservices?

**Microservices** split the application into **many small, independent services**.
Each service:
- owns **one business capability** (e.g. "Document Service", "Warehouse Service"),
- has its **own codebase**, its **own deployment**, often its **own database**,
- talks to others over the **network** (HTTP, messaging).

Analogy: instead of one big house, you have a **street of small specialized
shops** — a bakery, a pharmacy, a hardware store. Each runs independently. If the
bakery closes, the pharmacy still works. But now they must *phone each other*
to coordinate (network calls).

### ASCII Diagram

```
                         ┌───────────────────┐
            Browser ───► │    API GATEWAY    │  ◄── single front door
            / React      │ (auth, routing,   │
                         │  rate limiting)   │
                         └───┬───────┬──────┬┘
                ┌────────────┘       │      └────────────┐
                ▼                    ▼                   ▼
        ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
        │  DMS Service │    │  WMS Service │    │  TMS Service │
        │  (Spring Boot│    │ (Spring Boot │    │ (Spring Boot │
        └──────┬───────┘    └──────┬───────┘    └──────┬───────┘
               ▼                   ▼                    ▼
        ┌────────────┐      ┌────────────┐       ┌────────────┐
        │  DMS DB    │      │  WMS DB    │       │  TMS DB    │
        └────────────┘      └────────────┘       └────────────┘

        Services also talk to each other  ── HTTP / message queue ──►
```

### Pros of Microservices ✅

| Pro | Why it matters |
|-----|----------------|
| **Independent scaling** | Heavy WMS load? Scale *only* WMS to 10 instances. |
| **Independent deployment** | Ship a TMS fix without touching DMS. |
| **Fault isolation** | TMS crashes → DMS & WMS keep serving. |
| **Tech flexibility** | One service in Java, another in Go, if it makes sense. |
| **Team ownership** | Small team owns one service end-to-end. |

### Cons of Microservices ❌

| Con | Why it hurts |
|-----|--------------|
| **Operational complexity** | Many services to deploy, monitor, secure. |
| **Network is unreliable** | Calls can be slow, timeout, or fail. |
| **Distributed debugging** | A request hops 5 services → tracing is hard. |
| **Data consistency is hard** | No single DB → no easy ACID transaction. |
| **More infra & cost** | Gateways, brokers, service discovery, logging stack. |
| **Latency** | Network call (ms) vs in-process call (ns). |

---

## 3. ⭐ Monolith vs Microservices — Comparison

```
        MONOLITH                          MICROSERVICES
   ┌──────────────┐                  ┌────┐ ┌────┐ ┌────┐
   │  one app     │                  │ S1 │ │ S2 │ │ S3 │
   │  one deploy  │      vs.         └─┬──┘ └─┬──┘ └─┬──┘
   │  one DB      │                  ┌─┴─┐  ┌─┴─┐  ┌─┴─┐
   └──────────────┘                  │DB1│  │DB2│  │DB3│
                                     └───┘  └───┘  └───┘
```

| Dimension       | Monolith                         | Microservices                          |
|-----------------|----------------------------------|----------------------------------------|
| **Deployment**  | One artifact, deploy all at once | Many artifacts, deploy independently   |
| **Scaling**     | Scale the whole app together     | Scale each service separately          |
| **Complexity**  | Simple to run, code can get big  | Code per service small, *system* complex |
| **Data**        | One shared DB, easy transactions | DB per service, eventual consistency   |
| **Team**        | Good for small teams             | Good for many independent teams        |
| **Comms**       | In-process method calls (fast)   | Network calls (slower, can fail)       |
| **Debugging**   | One log, one trace               | Distributed tracing needed             |
| **Failure**     | One bug can take all down        | Failures isolated per service          |
| **Best for**    | Startups, small/medium apps      | Large orgs, huge scale, many teams     |

### ⭐ WHEN to choose each (the honest take)

> 🎤 **"Monolith or microservices for a new project?"**
> **Answer: Start with a (modular) monolith. Almost always.**

**Choose a MONOLITH when:**
- The team is small (a few devs) — like a typical services-company team.
- The product/domain is still changing fast — boundaries aren't clear yet.
- You want to ship quickly with low operational overhead.
- You don't yet have scale problems. (Most apps never do.)

**Choose MICROSERVICES when:**
- You have **many teams** that block each other in one codebase.
- Different parts have **very different scaling** needs (e.g. one part gets
  1000x the traffic).
- You need **independent deployments** for release speed.
- You have the **DevOps maturity** (CI/CD, monitoring, on-call) to run them.

> **🚩 Anti-pattern: starting with microservices.** Splitting a brand-new app into
> 10 services before you understand the domain leads to wrong boundaries, painful
> refactors, and a "distributed monolith" (all the pain, none of the benefit).
> **Martin Fowler's "MonolithFirst" advice.** Say this in an interview — it shows
> maturity.

> **Om's real answer:** "On our pharma system we run a modular monolith — clear
> modules for DMS, WMS, TMS in one Spring Boot app on one PostgreSQL DB. It keeps
> transactions simple and deploys easy for our team size. If one module ever
> needed very different scaling, we could extract it into its own service later."

---

## 4. How Services Communicate

Once you split into services, they must talk over the **network**. Two big styles:

### A) Synchronous — REST over HTTP

Service A calls Service B and **waits for the reply**.

```
   Order Service  ──HTTP GET /stock/123──►  Inventory Service
                  ◄──── 200 { qty: 5 } ─────
                  (waits here)
```

- ✅ Simple, familiar, easy to debug (it's just an HTTP call).
- ❌ A is **coupled** to B being up. If B is slow, A is slow. Chains amplify failure.

**In Spring** you'd use `RestTemplate`, `WebClient`, or **OpenFeign** (declarative):

```java
@FeignClient(name = "inventory-service")
public interface InventoryClient {
    @GetMapping("/stock/{id}")
    StockResponse getStock(@PathVariable Long id);
}
// Usage: just call inventoryClient.getStock(123) — Feign handles the HTTP.
```

### B) Asynchronous — Message Queues

Service A **publishes a message** and moves on. Service B consumes it later.
Brokers: **RabbitMQ, Apache Kafka**, AWS SQS.

```
   Order Service ──"OrderPlaced"──► [ QUEUE ] ──► Shipping Service
        │                                              (consumes
        └─ continues immediately,                       when ready)
           doesn't wait
```

- ✅ **Decoupled** — A doesn't care if B is up right now. Absorbs traffic spikes.
- ✅ Great for events: "OrderPlaced", "ShipmentCreated".
- ❌ Harder to reason about (eventual, not immediate). Need to handle duplicates.

> **Rule of thumb:** Use **sync (REST)** when you need an answer *now*.
> Use **async (queue)** for "fire and forget" events and to decouple services.

### C) gRPC (brief)

A high-performance binary protocol (uses HTTP/2 + Protocol Buffers). Faster and
smaller than JSON/REST, with strict contracts. Common for **internal**
service-to-service calls at scale. You don't need deep knowledge — just know it
exists and is "a faster, contract-first alternative to REST for internal comms."

---

## 5. ⭐ API Gateway

An **API Gateway** is a **single front door** in front of all your services.
Clients (React app, mobile) talk only to the gateway; the gateway routes to the
right service.

```
                    ┌─────────────────────────┐
   React / Mobile ─►│       API GATEWAY        │
                    │  • authentication (JWT)  │
                    │  • routing (/dms → DMS)  │
                    │  • rate limiting         │
                    │  • SSL termination       │
                    │  • request logging       │
                    └───┬──────────┬────────┬──┘
                        ▼          ▼        ▼
                      DMS svc    WMS svc   TMS svc
```

### Why an API Gateway? (what it solves)

- **Single entry point** — clients don't need to know 10 service URLs.
- **Authentication / authorization** in one place (check the JWT once).
- **Routing** — `/api/documents/**` → DMS, `/api/warehouse/**` → WMS.
- **Rate limiting** — stop one client from hammering you.
- **Cross-cutting concerns** — logging, CORS, SSL, all centralized.

> Analogy: a **hotel front desk**. Guests don't wander into the kitchen or
> laundry directly — they ask the front desk, which routes the request to the
> right department.

In Spring: **Spring Cloud Gateway**. In your monolith today, the Spring Boot app
*itself* is effectively the single entry point + a filter chain doing auth.

---

## 6. Service Discovery (brief)

In microservices, service instances come and go (auto-scaling, restarts), and
their IP addresses change. **Service discovery** is a "phone book" so services can
find each other by **name** instead of hard-coded IP.

```
   ┌──────────────┐  1. "I'm WMS, at 10.0.0.5"  ┌─────────────────┐
   │  WMS service │ ──────register────────────► │ SERVICE REGISTRY│
   └──────────────┘                             │  (Eureka)       │
   ┌──────────────┐  2. "Where is WMS?"         │  WMS → 10.0.0.5 │
   │  TMS service │ ──────────lookup──────────► │                 │
   └──────────────┘  ◄── "10.0.0.5" ───────────└─────────────────┘
```

In Spring: **Netflix Eureka** (registry). Modern setups often let the platform
(Kubernetes) handle discovery via DNS instead.

---

## 7. Database per Service & Data Consistency

A core microservices rule: **each service owns its own database.** No other service
is allowed to touch it directly — they must go through the owning service's API.

```
   DMS svc ──► [DMS DB]      WMS svc ──► [WMS DB]      TMS svc ──► [TMS DB]
      ▲                          ▲                         ▲
      └── only DMS touches DMS DB; others ask via the DMS API
```

**Why?** So services stay truly independent. If everyone shared one DB, a schema
change would break everyone — you'd have a distributed monolith.

### The hard part: consistency without one DB

In a monolith, a single `@Transactional` updates everything atomically (all-or-nothing).
Across services with separate DBs, **you can't have one transaction**. So you get:

- **Eventual consistency** — data becomes consistent *after a short delay*, not
  instantly. (e.g. order is placed; inventory updates a moment later via an event.)

- **Saga pattern (conceptual)** — a multi-step business process is broken into a
  sequence of local transactions, each emitting an event for the next step. If a
  step fails, you run **compensating actions** to undo prior steps.

```
   Place Order ──► Reserve Stock ──► Charge Payment ──► Ship
       │                │                  │ (fails!)
       │                │                  ▼
       │                └──◄── compensate: release stock
       └──◄── compensate: cancel order
```

> You don't need to implement a saga as a junior — just be able to *explain*
> the problem: "Once each service has its own DB, you lose easy ACID transactions,
> so you use eventual consistency and patterns like sagas with compensating
> transactions to keep data correct."

---

## 8. Distributed System Challenges (be honest)

Splitting into services trades **code complexity** for **system complexity**:

| Challenge | What happens |
|-----------|--------------|
| **Network failures** | Calls fail randomly. Need retries, timeouts, **circuit breakers** (stop calling a dead service — Resilience4j). |
| **Latency** | Every hop adds milliseconds. A 5-service chain is slow. |
| **Debugging** | One user request spans many services & logs. Need **distributed tracing** (correlation IDs, Zipkin/Jaeger) + **centralized logging** (ELK). |
| **Distributed transactions** | No global ACID; need sagas / eventual consistency. |
| **Versioning** | Service B changes its API → may break service A. |
| **Testing** | Integration testing across services is harder. |

> The famous **"Fallacies of Distributed Computing"**: developers wrongly assume
> the network is reliable, latency is zero, and bandwidth is infinite. It isn't.

---

## 9. Spring Cloud Ecosystem (conceptual awareness)

You don't need hands-on depth here — just know the building blocks exist and what
each *does*:

| Tool | Role | One-line "why" |
|------|------|----------------|
| **Spring Cloud Gateway** | API Gateway | Single entry, routing, auth, rate limit |
| **Netflix Eureka** | Service discovery | Services find each other by name |
| **Spring Cloud Config** | Config Server | Central, externalized config for all services |
| **OpenFeign** | Declarative HTTP client | Call another service like a Java interface |
| **Resilience4j** | Resilience | Circuit breaker, retry, timeout, fallback |
| **Spring Cloud Sleuth / Micrometer Tracing** | Tracing | Correlation IDs across services |

```
   [Config Server] ── pushes config ──► all services
   [Eureka] ── registry ──► services find each other
   [Gateway] ── front door ──► routes to services
   [Feign] ── inside a service ──► calls another service
   [Resilience4j] ── wraps calls ──► handles failures gracefully
```

> Interview-safe statement: "I haven't run a full Spring Cloud cluster in
> production, but I understand the pieces — Gateway for the entry point, Eureka
> for discovery, Config Server for central config, Feign for inter-service calls,
> and Resilience4j for fault tolerance."

---

## 10. The 12-Factor App (brief)

A checklist of best practices for building apps that are easy to deploy and scale
(cloud-friendly). A few key ones to remember:

- **Config in the environment** — no hard-coded secrets/URLs; use env vars
  (`application.yml` + profiles in Spring).
- **Stateless processes** — don't store session state in memory; an instance can
  be killed/replaced anytime. Put state in a DB or cache.
- **Logs as event streams** — write logs to stdout; let the platform collect them.
- **Dev/prod parity** — keep environments as similar as possible.
- **One codebase, many deploys** — same code runs in dev, staging, prod.

> Why it matters: stateless + externalized config is what makes **horizontal
> scaling** (running many copies) possible.

---

## 11. ⭐ "Would you use microservices for X?" — the mature answer

> 🎤 This is a *trap* question to see if you reach for buzzwords. Don't.

**The mature template:**

> "It depends on the context. My default is to **start with a well-structured
> (modular) monolith** because it's simpler to build, deploy, and debug, and it
> keeps transactions easy. I'd only move to microservices when there's a concrete
> reason — like independent teams blocking each other, very different scaling
> needs for different parts, or a need for independent deployments — *and* the team
> has the DevOps maturity (CI/CD, monitoring, on-call) to operate them. Splitting
> too early usually creates a distributed monolith: all the complexity, none of
> the benefit."

Then tie to your work:
> "On our pharma DMS/WMS/TMS, a modular monolith fit our team size and let us keep
> ACID transactions across modules. If, say, the warehouse module needed 10x
> scaling, that's the candidate I'd extract first."

> **For a 1.5-year dev, understanding trade-offs >> reciting tool names.** An
> interviewer trusts "it depends, start with a monolith" far more than someone who
> says "we should use Kafka and Eureka" without a reason.

---

## ⚡ Rapid-Fire Q&A

1. **Q: What is a monolith?**
   A: One application — all code in one codebase, built into one artifact, run as one process, usually with one database.

2. **Q: What are microservices?**
   A: An app split into small, independent services, each owning one capability, deployed separately, often with its own database, talking over the network.

3. **Q: Biggest advantage of a monolith?**
   A: Simplicity — easy to build, deploy, debug, and it gives you ACID transactions for free with one DB.

4. **Q: Biggest disadvantage of a monolith?**
   A: You scale and deploy everything together; one bad bug can take the whole app down.

5. **Q: Biggest advantage of microservices?**
   A: Independent deployment and scaling, plus fault isolation.

6. **Q: Biggest disadvantage of microservices?**
   A: Operational and distributed-system complexity — network failures, data consistency, distributed debugging.

7. **Q: Monolith or microservices for a new project?**
   A: Start with a modular monolith. Move to microservices only when there's a concrete need and the DevOps maturity to run them.

8. **Q: What's a "distributed monolith"?**
   A: Microservices so tightly coupled they must deploy together — you get all the complexity of distribution with none of the independence. An anti-pattern.

9. **Q: What is an API Gateway?**
   A: A single entry point in front of all services that handles routing, authentication, rate limiting, and other cross-cutting concerns.

10. **Q: Sync vs async communication?**
    A: Sync (REST/HTTP) — caller waits for a reply, simple but coupled. Async (message queue) — fire and forget, decoupled, eventual.

11. **Q: When use a message queue?**
    A: For events and decoupling — when the caller doesn't need an immediate answer and you want to absorb spikes (RabbitMQ, Kafka).

12. **Q: What is gRPC?**
    A: A fast, contract-first binary RPC protocol (HTTP/2 + Protobuf), often used for internal service-to-service calls.

13. **Q: What is service discovery?**
    A: A registry (like Eureka) that lets services find each other by name instead of hard-coded IPs as instances come and go.

14. **Q: What's the "database per service" pattern?**
    A: Each service owns its own DB; others access that data only through the service's API, keeping services independent.

15. **Q: Why is data consistency hard in microservices?**
    A: No single database means no global ACID transaction, so you rely on eventual consistency and patterns like sagas.

16. **Q: What is a saga?**
    A: A sequence of local transactions across services, each triggering the next via events, with compensating actions to undo if a step fails.

17. **Q: What is eventual consistency?**
    A: Data becomes consistent after a short delay rather than instantly — acceptable when immediate consistency isn't required.

18. **Q: What is a circuit breaker?**
    A: A pattern that stops calling a failing service for a while to prevent cascading failures (Resilience4j). Like a fuse box.

19. **Q: How do you debug across many services?**
    A: Distributed tracing with correlation IDs (Zipkin/Jaeger) plus centralized logging (ELK).

20. **Q: What is Spring Cloud Gateway / Eureka / Config Server / Feign?**
    A: Gateway = API gateway/routing; Eureka = service discovery; Config Server = central config; Feign = declarative HTTP client to call other services.

21. **Q: What is the 12-factor app?**
    A: A set of best practices for cloud-friendly apps — externalized config, stateless processes, logs to stdout, dev/prod parity, etc.

22. **Q: Why are stateless services important?**
    A: They let you run many copies and replace any instance freely, which enables horizontal scaling.

23. **Q: What architecture does your project use?**
    A: A modular monolith — one Spring Boot app with separate modules for DMS, WMS, TMS on one PostgreSQL DB, which fits our team size and keeps transactions simple.

24. **Q: What is "MonolithFirst"?**
    A: Martin Fowler's advice to start with a monolith and extract services later, once you understand the domain boundaries.

25. **Q: Why not just start with microservices?**
    A: You usually don't yet know the right service boundaries, you add huge operational overhead, and you risk a distributed monolith. The trade-offs rarely pay off early.
