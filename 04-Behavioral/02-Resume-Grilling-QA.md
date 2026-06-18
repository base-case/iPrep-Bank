# Resume Grilling — Line-by-Line Technical Q&A (Om Patel)

> This is the most important file. Interviewers read your resume top to bottom and pick at the strongest claims. Every bullet you wrote is an invitation to ask "how exactly?" — so be ready to defend each one with real, specific, technical detail.
>
> Rules of engagement:
> - **Never bluff.** If you didn't do something, say what you *did* do. "I haven't done X, but here's how I'd approach it" is a strong answer.
> - **Lead with the decision, then the reason.** "I used offset pagination because the dataset was bounded and users needed page numbers."
> - **Have one concrete example per claim.** Vague = weak.
> - 🎤 = a question to expect. ✍️ = a draft answer to adapt into your own words.

---

## SECTION A — Liquify Solutions: DMS / WMS / TMS (your core experience)

### A1. System overview & architecture

🎤 **"Tell me about what you've been building at Liquify."**
> ✍️ "I'm an SDE at Liquify in Ahmedabad, working mostly on backend for a pharma client. We build and maintain three systems: a Document Management System (DMS) for their documents and records, a Warehouse Management System (WMS) for inventory/stock operations, and a Training Management System (TMS) for employee training and compliance. My work is the backend in Java and Spring Boot with PostgreSQL — building secure REST APIs, role-based access control, and optimizing database queries, pagination, schema, and report generation."

🎤 **"Walk me through the architecture of these systems."**
> ✍️ "It's a fairly standard layered Spring Boot backend. Requests hit REST controllers, which delegate to a service layer holding the business logic, which talks to a repository/persistence layer over PostgreSQL. Authentication and authorization are handled by a Spring Security filter chain in front of the controllers, using JWT. The frontend is React, talking to these APIs over HTTP/JSON. Each system is its own backend service domain, but they share the same auth model and conventions so a user and their roles are consistent across DMS, WMS, and TMS."

🎤 **"How are the three systems related? Are they one app or separate?"**
> ✍️ "They serve the same pharma client and share a common foundation — the same authentication, the same role-based access approach, and shared conventions — but they're distinct domains. DMS is about documents and controlled records, WMS is about warehouse/inventory operations, and TMS is about training and compliance tracking. In a pharma context they connect through compliance: e.g. a document (DMS) defines a procedure, training on it is tracked in TMS, and warehouse operations in WMS have to follow those documented procedures. So they're separate systems with a shared identity/access layer and overlapping compliance data."

> Coaching note: If you only worked deeply on one of the three, say so honestly: "I worked most directly on the DMS backend; I contributed to WMS/TMS but DMS is where I owned the most." Interviewers respect a clear scope.

🎤 **"Why a layered/monolith design instead of microservices?"**
> ✍️ "For a single client with a defined scope, a well-structured modular monolith per system is simpler to build, deploy, and reason about — there's less operational overhead than microservices, and we still get clean separation through the layered design and per-domain modules. Microservices would add network complexity and distributed-transaction problems we didn't need at this scale. If a part needed independent scaling later, the clean layering makes it possible to extract."

---

### A2. Security & RBAC (expect heavy drilling here)

🎤 **"How exactly did you implement role-based access control?"** ⭐
> ✍️ "Authentication is JWT-based via Spring Security. After login, the user has a token carrying their identity and roles. On each request, a security filter validates the token and sets the authenticated user with their authorities in the security context. Authorization is then enforced at the API layer — I restrict endpoints/methods by role, so for example only an admin role can hit admin operations, and regular users are scoped to their own data. The role model maps users to roles, and roles to the operations they're allowed. I keep checks close to the endpoints so it's explicit what each role can do."

🎤 **"Walk me through your JWT authentication flow end to end."** ⭐
> ✍️ "1) User submits credentials to a login endpoint. 2) Spring Security authenticates them against the stored (hashed) credentials. 3) On success, the server generates a signed JWT containing the user id, roles, issued-at, and expiry, signed with a server-side secret. 4) The client stores the token and sends it on each request in the `Authorization: Bearer` header. 5) A JWT filter runs before the controllers — it extracts the token, verifies the signature and expiry, loads the user/roles, and populates the SecurityContext. 6) Authorization checks then decide if that role can access the endpoint. If the token is missing/invalid/expired, the request is rejected with 401."

🎤 **"Where do you store the token on the client? Access vs refresh token?"**
> ✍️ "The access token is short-lived and sent as a Bearer token. For storage, the trade-off is localStorage (simple but exposed to XSS) vs an httpOnly cookie (protected from JS, but you must handle CSRF). For sensitive pharma data the more defensive choice is an httpOnly, secure cookie so client-side scripts can't read the token. A refresh token (longer-lived) is used to get new access tokens without re-login — it should be stored even more carefully, ideally httpOnly, and the access token kept short-lived so a leaked one expires fast."

> Coaching note: Be honest about what you actually shipped. If you used localStorage, say "we used localStorage and accepted the XSS trade-off by keeping tokens short-lived; httpOnly cookies would be the hardening step." Showing you *know the trade-off* matters more than the choice.

🎤 **"How do you handle token expiry and revocation?"**
> ✍️ "Expiry is built into the JWT — once past the `exp` claim the filter rejects it. The tricky part with stateless JWTs is revocation, because a valid signature is accepted until it expires. The mitigations: keep access tokens short-lived so the revocation window is small; use refresh tokens that can be invalidated server-side (a stored refresh-token table you can delete from on logout/compromise); and for hard revocation, maintain a denylist of token IDs (`jti`) checked in the filter. So short-lived access tokens plus revocable refresh tokens give you a stateless-but-controllable model."

🎤 **"JWT vs session-based auth — why JWT?"**
> ✍️ "JWTs are stateless — the server doesn't keep session state, the token itself carries the claims, which scales well and is friendly to APIs and multiple clients. Sessions are simpler to revoke (just drop the session server-side) but need shared session storage. We went stateless with JWT and added refresh tokens to recover the revocation control that sessions give you for free."

🎤 **"How do you protect against common attacks (SQL injection, XSS, etc.)?"**
> ✍️ "SQL injection: I use parameterized queries / JPA bindings, never string-concatenated SQL. XSS: keep tokens out of JS-readable storage where possible and rely on the React frontend's escaping plus input validation. I validate and constrain inputs server-side, don't leak internal details in error messages, enforce authorization on every endpoint (not just hide buttons in the UI), and hash credentials. Security being client-data-sensitive, I treat the backend as the source of truth and never trust the client."

🎤 **"You hide a button for a role in the UI — is that enough?"**
> ✍️ "No. UI hiding is convenience, not security — anyone can call the API directly. The real enforcement is server-side authorization on the endpoint. The UI restriction is just UX on top of the backend check."

---

### A3. Database, queries, performance (expect deep drilling)

🎤 **"You say you optimized DB queries. What was slow and how did you measure it?"** ⭐
> ✍️ "The pain points were search and report-generation endpoints that slowed as data grew. I didn't guess — I measured: timing the slow endpoints and running `EXPLAIN ANALYZE` in PostgreSQL on the heavy queries to see the actual execution plan. That's how I found a report query doing a sequential scan and filtering large result sets in memory, and some N+1 patterns where one query triggered many follow-ups."

🎤 **"Okay, so what did you actually change to make them faster?"** ⭐
> ✍️ "Three main things: (1) **Indexing** — I added composite indexes matching the columns we actually filtered and sorted on, which turned sequential scans into index scans. (2) **Query shape** — I rewrote N+1 patterns into single joins/batched queries and selected only the columns I needed instead of full entities. (3) **Pagination** — instead of loading everything and slicing in Java, I pushed `LIMIT`/`OFFSET` into SQL so the database only returns one page. I also avoided unnecessary `COUNT(*)` calls when the UI didn't need an exact total. Net effect: heavy endpoints dropped from seconds to a few hundred milliseconds."

🎤 **"How did you implement pagination — offset or cursor? Why?"** ⭐
> ✍️ "I used offset/limit pagination (`LIMIT ... OFFSET ...`), because the UI needed page numbers and jump-to-page, and our result sets were bounded enough that deep offsets weren't a real problem. The trade-off I'm aware of: offset pagination gets slower on very deep pages because the DB still scans and discards the skipped rows, and rows can shift between page loads. Cursor/keyset pagination (`WHERE id > last_seen ORDER BY id LIMIT n`) is more efficient and stable for large or infinitely-scrolling datasets, but it doesn't give arbitrary page jumps. So it's offset for paged report tables; I'd move to keyset if we needed deep, high-volume scrolling."

🎤 **"What makes a good index? Can you over-index?"**
> ✍️ "A good index matches your query's filter and sort columns, with column order chosen for how you query (the leftmost column should be the one you filter on). Composite indexes help when you filter on multiple columns together. And yes — you can over-index: every index costs storage and slows down writes (inserts/updates must maintain it), so I only add indexes that real queries use, and I verify with `EXPLAIN ANALYZE` that the planner actually picks them."

🎤 **"Walk me through a schema you designed."**
> ✍️ "Take the document side of DMS: I had documents, versions, users, roles, and access mappings. A `documents` table held metadata (title, type, owner, timestamps, status), with a `document_versions` table referencing it so we keep history rather than overwriting — important for pharma audit/compliance. Users and roles are separate tables with a join table for the many-to-many, and access is derived from roles. I normalized to avoid duplicated data, used foreign keys for integrity, indexed the columns we searched/filtered on, and used appropriate types (timestamps, enums/status codes) so the data stays clean. The version history table was a deliberate choice because regulated documents need an audit trail."

🎤 **"How do you handle report generation efficiently?"**
> ✍️ "Reports aggregate a lot of data, so the goal is to do the work in the database, not the app. I push filtering, joins, and aggregation into SQL with proper indexing rather than pulling raw rows into Java and computing there. For heavy or repeated reports, you can pre-aggregate or cache results, and stream/paginate large outputs instead of building giant in-memory lists. Measuring with `EXPLAIN ANALYZE` told me where the time actually went so I optimized the real bottleneck."

🎤 **"Why PostgreSQL for the pharma systems but MongoDB for postER?"** ⭐
> ✍️ "It's about the data shape. The pharma systems have highly relational, structured data — documents, versions, users, roles, warehouse records, training records — with strong integrity and audit requirements. PostgreSQL gives me ACID transactions, foreign keys, joins, and a mature query planner, which is exactly what regulated, relational data needs. postER's data is more flexible and document-shaped — generated content, user/prompt records, varied structures that evolve quickly — so MongoDB's schema-flexible document model fit the fast-moving side project better. I pick the database to match the data and the consistency requirements, not by habit."

🎤 **"Have you used transactions? When?"**
> ✍️ "Yes — Spring's `@Transactional`. I use it when multiple writes must succeed or fail together, so the database is never left half-updated. For example, an operation that updates a record and writes a related audit/version entry should be atomic; if the second write fails, the first rolls back. I'm also mindful of keeping transactions short so they don't hold locks longer than needed."

---

### A4. Java / Spring Boot / Kotlin

🎤 **"Why Kotlin alongside Java? When do you reach for which?"** ⭐
> ✍️ "They run on the same JVM and interoperate, so it's not either/or. Kotlin gives me null safety, data classes, and more concise code, which reduces boilerplate and a whole class of null-pointer bugs. I use Kotlin where conciseness and null safety pay off, and Java where the existing code or libraries are Java-first. Because I already knew Java and Spring well, picking up Kotlin was mostly learning the differences rather than a new ecosystem."

🎤 **"Explain the Spring Boot request lifecycle."**
> ✍️ "A request comes in, passes through the servlet filter chain — including the Spring Security/JWT filter that authenticates it — then hits the DispatcherServlet, which routes to the right `@RestController` method based on the URL and HTTP method. The controller calls the service layer (business logic), which calls repositories that talk to PostgreSQL. The return value is serialized back to JSON and sent as the response. Cross-cutting concerns like transactions and exception handling are applied around the service/controller via Spring's proxies and `@ControllerAdvice`."

🎤 **"How do you handle errors/exceptions in your APIs?"**
> ✍️ "Centralized exception handling with `@ControllerAdvice`/`@ExceptionHandler` so I return consistent error responses with the right HTTP status — 400 for bad input, 401/403 for auth, 404 for not found, 500 for unexpected. I avoid leaking internal details (stack traces, SQL) to clients, log the real error server-side for debugging, and validate inputs early so I fail fast with a clear message."

🎤 **"How do you test your backend?"**
> ✍️ "Unit tests for service-layer business logic, and I verify endpoints with Postman during development. For integration, Spring Boot supports spinning up the context and hitting endpoints. I focus tests on the logic that's easy to break — auth/role checks, query/pagination edge cases, and error handling." *(Be honest about your real coverage; if it's mostly manual Postman + some unit tests, say that.)*

---

## SECTION B — postER (AI social-media content creator)

🎤 **"Give me the architecture of postER."**
> ✍️ "React + Tailwind frontend, Node/Express backend, MongoDB for storage. The user enters a prompt; the backend calls an AI model to generate content; the result comes back to the UI; users can then publish to Instagram via its API, and subscriptions/payments are handled through Dodo. The backend is the trusted layer — it holds the AI keys, Instagram credentials, and payment logic; the frontend never touches secrets directly."

🎤 **"How does the AI integration actually work?"** ⭐
> ✍️ "The frontend sends the user's prompt to my Express backend. The backend builds the full request — combining the user's prompt with any system instructions/templates that shape the output — and calls the AI provider's API with my server-side key. I handle the response, do any cleanup/formatting, store what's needed in MongoDB, and return the generated content to the UI. Keeping the call server-side means the API key never reaches the browser and I can add validation, rate limiting, and error handling around the AI call."

🎤 **"How do you handle prompt design / output quality?"**
> ✍️ "I don't just pass the raw user prompt — I wrap it with structured instructions (tone, format, platform constraints) so the model returns usable, on-format content. I iterate on that prompt template based on outputs, and validate/clean the response before showing it. It's prompt engineering plus guardrails around the model's output."

🎤 **"How did you integrate payments with Dodo?"** ⭐
> ✍️ "Payments run through the backend, not the client. I integrate Dodo's checkout/subscription flow so a user subscribes, and I rely on server-side verification — listening for Dodo's webhook/confirmation rather than trusting the client to say 'I paid.' On confirmed payment I update the user's subscription status in MongoDB, which then gates access to paid features. The key principle: never unlock paid features based on a client claim; verify server-side from the provider."

🎤 **"How did the Instagram API integration work?"**
> ✍️ "Through Instagram's Graph API. The user authorizes access (OAuth), I get a token to act on their behalf, and the backend calls the publishing endpoints to push the generated content out. I keep the access tokens and app credentials server-side and handle the API's constraints — required formats, the publish flow steps, and error responses — gracefully so a failed post gives the user a clear message rather than crashing."

🎤 **"How do you manage API keys, secrets, and rate limits?"** ⭐
> ✍️ "Secrets live in environment variables / config on the server, never in the frontend and never committed to Git — I keep them out of the repo with `.gitignore` and `.env`. All third-party calls (AI, Instagram, Dodo) go through my backend so keys stay server-side. For rate limits, I handle the providers' limits by checking for rate-limit responses and backing off/retrying or queueing, and I can throttle my own endpoints so one user can't hammer the AI API. The backend is the single trusted choke point for every external call."

🎤 **"What happens if the AI or Instagram API fails or is slow?"**
> ✍️ "I wrap external calls in error handling with timeouts so a slow provider doesn't hang the request forever. On failure I return a clear error to the user and don't leave the system in a half-done state — e.g. I don't mark content as published if the Instagram call failed. For transient errors, a retry with backoff helps; for hard failures, the user sees an actionable message."

---

## SECTION C — retroUI (reusable React component library)

🎤 **"How did you design the component API?"** ⭐
> ✍️ "I designed components to be controlled through props with sensible defaults — so a developer can drop a component in and it just works, but can customize appearance and behavior through props (variants, sizes, colors, disabled states, event handlers). I kept the prop naming consistent across components so once you learn one, the others feel familiar, and I used composition (children/slots) so components stay flexible instead of trying to anticipate every use case with config flags."

🎤 **"How do you make components reusable and customizable?"**
> ✍️ "A few principles: keep components presentational and stateless where possible so they're predictable; expose styling hooks via props and Tailwind utility classes / className overrides so consumers can theme them; provide variants for the common cases but allow overrides for the rest; and favor composition over deeply configured monoliths. The retro styling is the default theme, but the customization points mean it isn't locked in."

🎤 **"How is it published and consumed? How do you handle versioning?"**
> ✍️ "The library is structured so it can be packaged and imported into a React project — a consumer installs it and imports the components they need. Versioning follows semver thinking: patch for fixes, minor for new backward-compatible components/props, major when I change an existing component's API in a breaking way. Keeping the prop API stable is what makes a component library trustworthy to depend on." *(If you published to npm, say so; if it's a shared internal/GitHub package, say that honestly.)*

🎤 **"How do you keep the look consistent across components?"**
> ✍️ "Shared design tokens — consistent spacing, colors, and typography via Tailwind config — so every component pulls from the same scale instead of hardcoding values. That's what gives a component library its 'consistency' selling point: the building blocks visibly belong to the same family."

🎤 **"Why build your own instead of using Material UI / shadcn?"**
> ✍️ "Mostly to learn how a component library is actually designed — the API design, customization, and consistency problems you only understand by building one — and to have a distinct retro aesthetic that off-the-shelf libraries don't give. For a production app with no special design needs, reaching for a mature library is the pragmatic choice; retroUI was about owning the design system end to end."

---

## SECTION D — Tooling: Docker, Git, Postman

🎤 **"How do you use Docker?"**
> ✍️ "I use Docker to containerize the app and its dependencies so it runs the same on my machine, a teammate's, and the server — no 'works on my machine' problems. I write a Dockerfile to build the app image, and use containers for dependencies like the database during development. It makes setup reproducible and deployment cleaner." *(Be honest about depth — if it's mainly local/dev containers, say so rather than claiming production orchestration.)*

🎤 **"Image vs container? What's a Dockerfile?"**
> ✍️ "An image is the immutable blueprint — your app plus its dependencies and runtime, built in layers. A container is a running instance of that image. A Dockerfile is the recipe: base image, copy code, install dependencies, build, and define the start command. Build once, run many."

🎤 **"What's your Git workflow?"**
> ✍️ "Feature-branch workflow: I branch off main for a feature or fix, commit in small logical chunks with clear messages, push, and open a pull request for review before it merges. Code review catches issues and keeps the codebase consistent. I keep main deployable, pull/rebase to stay current, and resolve conflicts carefully rather than force-pushing over shared history."

🎤 **"How do you resolve a merge conflict?"**
> ✍️ "I pull the latest target branch, let Git mark the conflicts, then resolve each by understanding *both* changes rather than blindly keeping one side — sometimes the right answer is a combination. After resolving I re-test before committing the merge, because a syntactically clean merge can still be logically wrong."

🎤 **"How do you use Postman?"**
> ✍️ "For developing and testing APIs — I hit endpoints with various inputs, set the `Authorization` header to test auth/role behavior, check status codes and response shapes, and save collections so I and the team can re-run them. It's my main tool for verifying an endpoint behaves correctly, including the failure cases."

---

## SECTION E — Education & the hackathon

🎤 **"Tell me about the Odoo Hackathon result."**
> ✍️ "At the Odoo Hackathon in Gandhinagar my team finished in the top 150 out of ~2,300 teams. The win was disciplined scoping under time pressure — we built the smallest complete, demoable product instead of an ambitious half-finished one, integrated continuously, and I took the parts of the stack I was fastest at. It taught me how much deciding *what not to build* matters under a deadline."

🎤 **"Your CGPA is 9.21 — how do you balance academics and real projects?"**
> ✍️ "I treated college as fundamentals and projects as application. The theory — data structures, databases, systems — is what lets me reason about query plans, schema design, and trade-offs at work. I kept the CGPA strong while building real things like postER and retroUI and starting at Liquify, because the projects made the theory stick."

---

## SECTION F — Curveball / pressure questions

🎤 **"What's something on your resume you're least confident defending?"**
> ✍️ Pick the honest one and frame it as growth. e.g. "My DevOps depth — I use Docker comfortably for dev and deployment, but I haven't run large production orchestration like Kubernetes yet. It's the next thing I want to go deeper on." Honesty here builds trust.

🎤 **"If I gave you the DMS again from scratch, what would you do differently?"**
> ✍️ "I'd design the indexing and pagination strategy up front instead of optimizing reactively after queries got slow — measuring early would've saved a refactor. I'd also formalize the audit/versioning model from day one given it's pharma, and invest earlier in automated tests around the auth and query-edge cases since those are the riskiest parts."

🎤 **"You didn't do X — how would you approach it?"**
> ✍️ "I haven't done X directly, but here's how I'd reason about it..." then walk through fundamentals. Interviewers often *want* to see how you think about the unknown, not just recite the known.

> Final coaching note: For every bullet on your resume, be able to answer "how?", "why that choice?", and "what was the trade-off?". If you can answer those three for each claim, you're ready for the technical grilling.
