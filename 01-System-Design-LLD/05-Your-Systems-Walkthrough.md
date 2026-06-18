# 🏆 Your Systems Walkthrough — DMS / WMS / TMS

> **This is your single biggest interview weapon.** Most candidates have only toy
> projects. You shipped *real enterprise systems for a pharma client*. When an
> interviewer says *"Tell me about a system you've built,"* this is your moment to
> dominate. This file teaches you how to present it with confidence and structure.

---

## 🎯 Why this matters so much

Interviewers can't easily verify LeetCode skills translate to real engineering. But a
candidate who can **clearly explain an architecture they built, the trade-offs they
made, and the problems they solved** instantly signals seniority. You have this. Most
2-year candidates don't.

**The trap to avoid:** rambling. *"Umm, so we built a document system, it had login,
and uh, some warehouse stuff..."* — kills the impression instantly.

**The goal:** a crisp, layered explanation you can give in **90 seconds**, then go
deeper on any layer the interviewer probes.

---

## 🧩 The 3 systems in one sentence each (memorize these)

| System | One-liner |
|--------|-----------|
| **DMS** — Document Management System | Stores, versions, and controls access to confidential pharma documents (SOPs, compliance records) with strict role-based permissions. |
| **WMS** — Warehouse Management System | Tracks inventory, stock movements, and warehouse operations for pharma goods. |
| **TMS** — Training Management System | Manages employee training programs, assignments, and completion records (critical for pharma regulatory compliance). |

> 💡 **Pharma context = your differentiator.** Pharma is *heavily regulated* (think
> audit trails, data integrity, access control, compliance like 21 CFR Part 11). This
> is WHY security and RBAC mattered so much — say that out loud. It shows you
> understand the *business reason* behind the tech.

---

## 🏛️ The high-level architecture (draw this on the whiteboard)

```
                          ┌─────────────────────────┐
                          │   React Frontend (SPA)   │
                          │  DMS / WMS / TMS portals │
                          └───────────┬─────────────┘
                                      │  HTTPS (REST + JWT in header)
                                      ▼
                  ┌───────────────────────────────────────┐
                  │        Spring Boot Backend            │
                  │                                       │
                  │   ┌─────────────────────────────┐     │
                  │   │  Security Filter Chain       │     │  ← JWT validation,
                  │   │  (JWT filter → RBAC checks)  │     │    role/authority checks
                  │   └──────────────┬──────────────┘     │
                  │                  ▼                    │
                  │   Controllers → Services → Repos      │  ← layered architecture
                  │   (REST API)   (business)  (JPA)      │
                  └──────────────────┬────────────────────┘
                                     │  JDBC / JPA
                                     ▼
                          ┌─────────────────────┐
                          │   PostgreSQL DB     │  ← relational, ACID,
                          │  (documents, stock, │    strong consistency
                          │   training, users,  │    (right choice for pharma)
                          │   roles, audit log) │
                          └─────────────────────┘
```

**Layered (n-tier) architecture** — explain it in these terms, interviewers love the vocabulary:

```
  Controller layer  →  handles HTTP, request/response, validation        (@RestController)
  Service layer     →  business logic, transactions, orchestration       (@Service)
  Repository layer  →  data access, queries                              (@Repository / JPA)
  Database          →  PostgreSQL — source of truth
```

> 🗣️ **Say:** *"I followed a clean layered architecture — controllers stay thin and
> just handle HTTP, business logic lives in the service layer, and data access is
> isolated in repositories. This keeps it testable and makes the security and
> transaction boundaries clear."*

---

## 🔐 The security story (your strongest sub-topic)

Pharma data is confidential → security wasn't optional. Here's the flow to narrate:

```
  1. User logs in  ──►  Spring Security authenticates credentials
                        (UserDetailsService + BCrypt password check)
                                    │
  2. On success    ──►  Backend issues a signed JWT
                        (header.payload.signature)
                        payload carries: userId, roles/authorities, expiry
                                    │
  3. Frontend      ──►  Stores token, sends it on every request:
                        Authorization: Bearer <jwt>
                                    │
  4. Each request  ──►  Custom JWT filter (early in the filter chain)
                        validates the signature + expiry, loads the user,
                        sets the SecurityContext
                                    │
  5. RBAC check    ──►  Endpoint/method checks required role/authority
                        (e.g. @PreAuthorize("hasRole('QA_MANAGER')"))
                        → allowed or 403 Forbidden
```

**RBAC in plain words:** every user has **roles** (e.g. Admin, Warehouse Operator, QA
Manager, Trainee). Each role maps to **permissions** on resources. A warehouse
operator can update stock but can't approve a controlled document; a trainee can view
training but can't assign it. The backend enforces this on *every* protected endpoint —
never trusting the frontend.

> 🗣️ **Power sentence:** *"Because it was confidential pharma data, I enforced
> authorization on the server for every request — the frontend hiding a button is
> convenience, not security. The JWT carried the user's roles, and Spring Security's
> method-level checks decided access."*

📌 *Deep JWT/RBAC mechanics are in `03-Tech-Stack/02-Spring-Boot-and-Security.md` —
master that file; this is where you'll be grilled hardest.*

---

## ⚡ The performance story (your DB optimization work)

You optimized **queries, pagination, and schema** to speed up search and report
generation. Frame it as a problem → action → result story:

```
  PROBLEM:   Reports and document/inventory searches were slow as data grew.
             Large result sets returned all at once; some queries did full scans.

  ACTIONS:   • Added indexes on frequently-filtered/joined columns
               (e.g. document status, warehouse item code, user/role lookups).
             • Replaced "return everything" with pagination so the API returns
               pages, not 50,000 rows at once.
             • Refined the schema (normalized where it reduced duplication,
               chose the right column types, added foreign keys for integrity).
             • Removed SELECT * and over-fetching; selected only needed columns.

  RESULT:    Faster search, faster report generation, lower memory/load,
             responsive UI even with large datasets.
```

**Pagination — be ready for the follow-up "offset or cursor?"**

```
  OFFSET pagination:   LIMIT 20 OFFSET 200   → simple, but slow on deep pages
                       (DB still scans & skips the first 200 rows)

  KEYSET / cursor:     WHERE id > :lastSeenId ORDER BY id LIMIT 20
                       → fast & stable even deep in the list; great for "load more"
```

> 🗣️ If you used offset (most common with Spring's `Pageable`), say so honestly and
> show you know the trade-off: *"I used offset-based pagination via Spring Data's
> Pageable since it fit our page-number UI. I know keyset pagination scales better for
> very deep pages, and I'd reach for it if we hit performance limits on large tables."*
> **Knowing the trade-off impresses more than the choice itself.**

---

## 🗄️ Why PostgreSQL (defend the choice)

> 🗣️ *"Pharma needs strong consistency, integrity, and auditability — relationships
> between users, roles, documents, inventory, and training records are highly
> structured. PostgreSQL gives ACID transactions, foreign-key integrity, and powerful
> querying for reports. A document store wouldn't give the same relational guarantees.
> For my AI project postER I used MongoDB instead, because that data was flexible and
> document-shaped — so I pick the database based on the data, not habit."*

This contrast (Postgres at work, Mongo in postER) is **gold** — it proves you choose
tools deliberately. See `03-Tech-Stack/05-Databases-SQL-vs-NoSQL.md`.

---

## 🎤 The questions they WILL ask — with how to answer

| 🎤 Question | Your angle |
|------------|-----------|
| ⭐ "Walk me through a system you built." | Use the 90-sec script below. |
| "How are DMS, WMS, TMS related?" | Separate domains, shared backend foundation (auth, users, roles, common architecture). Possibly shared user/role service. |
| ⭐ "How did you handle authentication & authorization?" | JWT issuance + filter validation + RBAC method checks (the security flow above). |
| ⭐ "How did you make it perform?" | Indexing + pagination + schema refinement (the performance story). |
| "What was the hardest bug/challenge?" | Pick one: a slow report query you diagnosed, or an access-control edge case. Use STAR. |
| "Why PostgreSQL?" | The consistency/integrity/relational answer above. |
| "How did you ensure data integrity?" | Foreign keys, transactions (`@Transactional`), validation, constraints. |
| "How would you scale this?" | Read replicas for reports, caching frequent lookups, connection pooling, async report generation via a queue. |
| "What would you do differently?" | Honest reflection: more automated tests, caching layer, audit-log improvements, keyset pagination for big tables. |
| "How did you handle versioning of documents (DMS)?" | Version rows per document, status workflow (draft→review→approved), keep history for audit. |

---

## 🎙️ Your 90-second master script (rehearse out loud!)

> *"At Liquify I built and maintained the backend for three systems for a pharma
> client — a Document Management System, a Warehouse Management System, and a Training
> Management System. The stack was Java with Spring Boot and PostgreSQL on the backend,
> and React on the frontend.*
>
> *Architecturally I kept it clean and layered — thin REST controllers, a service layer
> for business logic and transactions, and JPA repositories for data access. Because
> it was confidential pharma data, security was central: I implemented authentication
> with Spring Security and JWT, and role-based access control so every protected
> endpoint checked the user's role on the server — a warehouse operator and a QA
> manager see very different things.*
>
> *On the data side, as volumes grew, search and report generation got slow, so I
> optimized it — adding indexes on the columns we filtered and joined on, introducing
> pagination so we never returned huge result sets at once, and refining the schema for
> integrity and efficiency. That noticeably improved API performance and report speed.*
>
> *I chose PostgreSQL deliberately because the data was highly relational and needed
> strong consistency and auditability — which matters a lot in a regulated pharma
> environment."*

Then **stop** and let them dig in. You've shown architecture, security, performance,
and decision-making in 90 seconds.

---

## ✅ Pre-interview self-test (can you answer these out loud?)

1. Explain each of DMS/WMS/TMS in one sentence. ☐
2. Draw the request flow from React → Spring Boot → PostgreSQL. ☐
3. Trace a request through the security filter chain. ☐
4. Explain JWT issuance vs validation. ☐
5. Explain one concrete performance optimization you made and its result. ☐
6. Justify PostgreSQL over MongoDB for this domain. ☐
7. Describe how you'd scale it 10×. ☐
8. Name one thing you'd improve and why. ☐

> If any box is shaky, drill it. These eight answers carry most of your "experience"
> credibility in an interview.

---

## ⚡ Rapid-Fire Q&A

**🎤 What architecture pattern did you use?**
Layered / n-tier: Controller → Service → Repository → DB. Separation of concerns, testable, clear transaction & security boundaries.

**🎤 Where is business logic?**
In the Service layer — controllers stay thin (HTTP only), repositories handle data only.

**🎤 How do the three systems share code?**
Common foundation — authentication, users, roles, and the layered structure are shared; each system has its own domain entities and endpoints.

**🎤 Stateless or stateful auth?**
Stateless — JWT carries identity & roles, so the server doesn't keep session state. Scales horizontally easily.

**🎤 Where do you enforce authorization?**
Always on the server, per request, via Spring Security (method-level `@PreAuthorize` / role checks). Never trust the client.

**🎤 What made reports slow and how did you fix it?**
Large unfiltered scans and returning everything at once. Fixed with indexing, pagination, selecting only needed columns, and schema tuning.

**🎤 Offset or cursor pagination?**
[Your honest answer] — and explain the trade-off: offset is simple but slow deep in the list; keyset/cursor scales better.

**🎤 Why not MongoDB here?**
Highly relational, needs ACID, integrity, and auditability for regulated data — Postgres fits; a document store doesn't give the same relational guarantees.

**🎤 How would you handle a sudden 10× load?**
Read replicas for report-heavy reads, caching hot lookups (Redis), connection pooling, async/queued report generation, horizontal scaling (stateless JWT helps).

**🎤 How did you ensure data integrity in transactions?**
`@Transactional` service methods, DB constraints & foreign keys, validation before persistence.

**🎤 One thing you'd improve?**
Stronger automated test coverage, a caching layer for frequent reads, and keyset pagination on the largest tables.
