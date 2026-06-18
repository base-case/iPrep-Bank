# Node.js & Express — Interview Prep

> Tailored for Om Patel. You build full-stack apps; **postER** has a Node + Express + MongoDB backend with **Dodo Payments** and the **Instagram API** plus AI integration. Tie every backend concept back to postER's request flow: client → Express → auth → DB/3rd-party API → response.

---

## 1. What is Node.js & Why?

**Node.js is a JavaScript runtime built on Chrome's V8 engine** that lets you run JS outside the browser — on the server.

### The two pillars

1. **V8** compiles JS to fast machine code.
2. **libuv** — a C library that provides the **event loop** and an async, non-blocking I/O model (plus a thread pool).

### Why Node? Non-blocking I/O

Node is **single-threaded** (for your JS) but **non-blocking**. Instead of one thread per request (classic blocking servers), Node uses **one thread + an event loop** to juggle thousands of concurrent connections, because most server work is **I/O-bound** (DB queries, network calls, file reads) — time spent *waiting*, not computing.

```
Traditional (thread-per-request):     Node (event loop):
 req1 → Thread1 (waits on DB...)       req1 ─┐
 req2 → Thread2 (waits on DB...)       req2 ─┼─► single thread dispatches I/O,
 req3 → Thread3 (waits on DB...)       req3 ─┘   keeps working while I/O happens
 (many threads, much memory)           (1 thread, callbacks fire when I/O done)
```

**Why JS on the server is nice for you:** one language across postER's React frontend and Node backend; shared types (TypeScript), shared validation, faster context switching.

**When Node is NOT ideal:** CPU-bound work (video encoding, heavy crypto, big ML) blocks the single thread. Offload to worker threads, a queue, or another service.

---

## 2. The Event Loop ⭐⭐ (the #1 Node interview topic)

The event loop is what lets one thread handle async work. It runs in **phases**, each with a callback queue.

```
   ┌───────────────────────────────────────────────────┐
   │                   EVENT LOOP                        │
   └───────────────────────────────────────────────────┘

   ┌─────────────┐
┌─►│   timers    │  setTimeout / setInterval callbacks due
│  └──────┬──────┘
│  ┌──────▼───────────────┐
│  │ pending callbacks    │  some deferred system/TCP errors
│  └──────┬───────────────┘
│  ┌──────▼──────┐
│  │ idle, prepare│  (internal)
│  └──────┬──────┘
│  ┌──────▼──────┐        ┌───────────────────────┐
│  │    poll      │ ◄────► │ retrieve new I/O events│  (fs, network…)
│  └──────┬──────┘        │ execute I/O callbacks  │
│  ┌──────▼──────┐        └───────────────────────┘
│  │    check     │  setImmediate callbacks
│  └──────┬──────┘
│  ┌──────▼───────────┐
│  │ close callbacks  │  socket.on('close'), etc.
│  └──────┬───────────┘
└─────────┘  (loop repeats)

  *** Between EVERY phase, the MICROTASK queues drain completely: ***
        1) process.nextTick queue   (highest priority)
        2) Promise (then/catch/finally) microtask queue
```

### Microtasks vs Macrotasks

- **Macrotasks**: timers (`setTimeout`), `setImmediate`, I/O callbacks — scheduled into event-loop *phases*.
- **Microtasks**: `process.nextTick` and resolved `Promise` callbacks — drained **after each phase / after the current operation**, *before* moving on. Microtasks always run before the next macrotask.

### `process.nextTick` vs `setImmediate` vs `Promise` ⭐

```js
console.log('1: sync');

setTimeout(() => console.log('2: setTimeout (timers phase)'), 0);
setImmediate(() => console.log('3: setImmediate (check phase)'));
Promise.resolve().then(() => console.log('4: Promise microtask'));
process.nextTick(() => console.log('5: nextTick microtask'));

console.log('6: sync');

// OUTPUT:
// 1: sync
// 6: sync
// 5: nextTick microtask     ← microtasks first, nextTick before promises
// 4: Promise microtask
// 2: setTimeout  (or 3 first — timer vs immediate order is not guaranteed at top level)
// 3: setImmediate
```

**Priority:** `process.nextTick` > `Promise` microtasks > macrotask phases (timers/check/I-O).

> **Why single-threaded but non-blocking?** Your JS runs on one thread, so no data races and a simple mental model. I/O is handed off to libuv (which uses the OS or a thread pool) and the result comes back as a callback — so the one thread never *waits*; it keeps processing other events.

---

## 3. Blocking vs Non-Blocking

```js
// ❌ Blocking — freezes the entire event loop until file is read
const data = fs.readFileSync('big.txt');   // nothing else runs meanwhile
console.log(data);

// ✅ Non-blocking — registers a callback, loop keeps going
fs.readFile('big.txt', (err, data) => { console.log(data); });
console.log('runs first');
```

**Rule:** never block the event loop. One synchronous heavy operation stalls *every* connected user. Avoid `*Sync` calls in request handlers; avoid heavy CPU loops on the main thread.

---

## 4. Callbacks → Promises → async/await (and callback hell)

```js
// 1) Callback hell ("pyramid of doom")
getUser(id, (err, user) => {
  getPosts(user.id, (err, posts) => {
    getComments(posts[0].id, (err, comments) => {
      // nested, hard to read, error handling repeated
    });
  });
});

// 2) Promises — flatten with .then chaining
getUser(id)
  .then(user => getPosts(user.id))
  .then(posts => getComments(posts[0].id))
  .then(comments => {...})
  .catch(err => {...});           // one place for errors

// 3) async/await — reads like sync, errors via try/catch
async function load(id) {
  try {
    const user = await getUser(id);
    const posts = await getPosts(user.id);
    const comments = await getComments(posts[0].id);
    return comments;
  } catch (err) { /* handle */ }
}
```

**Parallel vs sequential awaits** (common gotcha — saves real latency in postER):

```js
// ❌ sequential — waits for each in turn
const a = await fetchA();
const b = await fetchB();
// ✅ parallel — both start immediately
const [a, b] = await Promise.all([fetchA(), fetchB()]);
```

> In postER, fetching a user's Instagram profile and their scheduled posts are independent → run them with `Promise.all`.

---

## 5. libuv & the Thread Pool

`libuv` powers the event loop **and** maintains a **thread pool** (default size 4, `UV_THREADPOOL_SIZE`) for operations the OS can't do async natively:

- File system (`fs`) operations
- DNS lookups (`dns.lookup`)
- Some crypto (`pbkdf2`, `bcrypt`'s async work)
- Compression (`zlib`)

```
JS (1 thread) ──► libuv ──┬─► OS async (network sockets — no thread needed)
                          └─► Thread Pool (fs, crypto, dns, zlib) ──► callback when done
```

**Interview point:** network I/O usually uses the OS's async facilities (epoll/kqueue/IOCP) — *no* pool thread. The pool is for things like file and CPU-ish crypto work. This is why a flood of `bcrypt` hashes can saturate the 4-thread pool.

---

## 6. Streams & Buffers

**Buffer**: a fixed-length chunk of raw binary data (Node's pre-typed-array way of handling bytes).

**Streams**: process data in **chunks** instead of loading it all into memory — essential for large files/uploads.

```js
// ❌ loads entire file into memory
fs.readFile('huge.mp4', (e, data) => res.end(data));

// ✅ stream it chunk-by-chunk (constant memory)
fs.createReadStream('huge.mp4').pipe(res);
```

Four stream types: **Readable**, **Writable**, **Duplex**, **Transform**. `.pipe()` connects them. Useful in postER for uploading/streaming media (images/videos) to Instagram or to storage without buffering whole files in RAM.

---

## 7. Modules — CommonJS vs ESM

```js
// CommonJS (classic Node)
const express = require('express');
module.exports = router;

// ES Modules (modern; needs "type":"module" or .mjs / TS config)
import express from 'express';
export default router;
```

| | CommonJS | ESM |
|---|---|---|
| Syntax | `require` / `module.exports` | `import` / `export` |
| Loading | synchronous, runtime | static, hoisted, async-capable |
| Tree-shaking | no | yes |
| Top-level await | no | yes |

> postER (and most TS Node apps) typically compile to/use ESM-style imports. Don't mix the two carelessly in one file.

---

## 8. npm Basics

- `package.json` — manifest: deps, scripts, metadata.
- `dependencies` vs `devDependencies` (build/test tools) vs `peerDependencies`.
- `package-lock.json` — pins exact versions for reproducible installs. **Commit it.**
- Semver: `^1.2.3` (minor+patch), `~1.2.3` (patch only), `1.2.3` (exact).
- `npm ci` for clean, lockfile-exact installs (CI/CD).
- `npx` runs a package binary without a global install.

---

## 9. Express ⭐

Express is a minimal, unopinionated web framework for Node — routing + middleware.

### Routing

```js
const express = require('express');
const app = express();

app.get('/posts', getAllPosts);
app.get('/posts/:id', getPostById);   // req.params.id
app.post('/posts', createPost);       // req.body
app.put('/posts/:id', updatePost);
app.delete('/posts/:id', deletePost);

// Routers split features into modules
const postRouter = express.Router();
postRouter.get('/', getAllPosts);
app.use('/api/posts', postRouter);
```

### Middleware — the heart of Express

A **middleware** is a function `(req, res, next)` that runs in order. It can read/modify `req`/`res`, end the response, or call `next()` to pass control along.

```
 Incoming Request
       │
       ▼
 ┌──────────────┐  next()  ┌──────────────┐  next()  ┌──────────────┐
 │  cors()      │ ───────► │ express.json │ ───────► │  authMiddleware│
 │ (logging)    │          │ (body parse) │          │ (verify JWT)   │
 └──────────────┘          └──────────────┘          └──────┬───────┘
                                                            │ next()
                                                            ▼
                                                   ┌──────────────────┐
                                                   │  route handler   │ ──► res.json(...)
                                                   │ (controller)     │
                                                   └──────────────────┘
       │ (if any throws / calls next(err))
       ▼
 ┌──────────────────────────┐
 │ error-handling middleware │  (err, req, res, next)  ──► res.status(500)...
 └──────────────────────────┘
```

```js
// Application-level middleware
app.use(express.json());                 // parse JSON bodies → req.body
app.use(cors());
app.use((req, res, next) => {            // custom logger
  console.log(`${req.method} ${req.url}`);
  next();                                // MUST call next() or request hangs
});

// Route-level middleware (auth guard)
app.get('/me', authMiddleware, getProfile);
```

**Key rule:** if a middleware neither calls `next()` nor sends a response, the request **hangs forever**.

### Error-handling middleware

Has **four** args `(err, req, res, next)` — that 4-arg signature is how Express recognizes it. Register it **last**.

```js
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ error: err.message || 'Server error' });
});
```

### req/res lifecycle & body parsing

```
req in → middleware chain → controller → res out
```

- `req.params` (URL params), `req.query` (`?a=1`), `req.body` (parsed by `express.json()`), `req.headers`.
- `res.status(201).json({...})`, `res.send()`, `res.redirect()`. **Send exactly one response.**

---

## 10. Building a REST API in Express

```js
// REST = resources + HTTP verbs + status codes
GET    /api/posts        // list           → 200
GET    /api/posts/:id    // read one        → 200 / 404
POST   /api/posts        // create          → 201
PUT    /api/posts/:id    // replace/update  → 200
DELETE /api/posts/:id    // delete          → 204

// Controller example
async function createPost(req, res, next) {
  try {
    const post = await Post.create(req.body);   // Mongoose
    res.status(201).json(post);
  } catch (err) { next(err); }                  // forward to error middleware
}
```

**Status codes to know:** 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, 429 Too Many Requests, 500 Server Error.

---

## 11. Authentication — JWT & bcrypt (tie to postER) ⭐

### Password hashing with bcrypt

Never store plaintext passwords. **bcrypt** hashes with a per-password **salt** and a tunable **cost factor** (slow on purpose, to resist brute force).

```js
const bcrypt = require('bcrypt');
const hash = await bcrypt.hash(plainPassword, 10);   // 10 = salt rounds
const ok   = await bcrypt.compare(plainPassword, hash);
```

### JWT (stateless auth)

A **JWT** is `header.payload.signature`, signed with a server secret. The server doesn't store sessions; it verifies the signature on each request.

```js
const jwt = require('jsonwebtoken');

// login: issue token
const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET, { expiresIn: '1d' });

// middleware: verify on protected routes
function auth(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];   // "Bearer <token>"
  if (!token) return res.status(401).json({ error: 'No token' });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
}
```

```
postER auth flow:
 register → bcrypt.hash → store user
 login    → bcrypt.compare → jwt.sign → return token
 request  → "Authorization: Bearer <jwt>" → auth middleware verifies → controller
```

**Notes that score points:** store JWT in an httpOnly cookie (XSS-safe) or memory, not localStorage if avoidable; keep access tokens short-lived + use refresh tokens; never put secrets/passwords in the JWT payload (it's only base64, not encrypted).

> For **Instagram API** and **Dodo Payments** in postER, you also handle **OAuth tokens** (store/refresh long-lived tokens securely) and **webhook signature verification** for payment events — verify the signature so nobody can fake a "payment succeeded" call.

---

## 12. MVC / Project Structure

```
postER-backend/
├── src/
│   ├── models/        // Mongoose schemas (User, Post, Subscription)
│   ├── controllers/   // request handlers (business logic entry)
│   ├── routes/        // express.Router definitions
│   ├── middleware/    // auth, error handler, rate limiter
│   ├── services/      // 3rd-party: instagram, dodoPayments, ai
│   ├── config/        // db connection, env
│   └── app.js / server.js
└── .env
```

**Flow:** Route → Middleware → Controller → Service/Model → DB. Keeps things testable and separated (thin controllers, logic in services).

---

## 13. Error Handling & Async Errors

```js
// ❌ async throws are NOT auto-caught by Express (pre v5)
app.get('/x', async (req, res) => { throw new Error('boom'); }); // unhandled

// ✅ wrap with try/catch + next, or an asyncHandler wrapper
const asyncHandler = fn => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);
app.get('/x', asyncHandler(async (req, res) => { /* may throw */ }));
```

Also handle process-level safety nets:

```js
process.on('unhandledRejection', err => { /* log, maybe exit */ });
process.on('uncaughtException', err => { /* log, exit gracefully */ });
```

---

## 14. Environment Variables

```js
require('dotenv').config();
const PORT = process.env.PORT || 3000;
const dbUri = process.env.MONGO_URI;
```

- Keep secrets (JWT secret, DB URI, Dodo/Instagram API keys) in `.env`.
- **Never commit `.env`** — add to `.gitignore`; provide a `.env.example`.
- Validate required env vars at startup and fail fast if missing.

---

## 15. Scaling Node

Node is single-threaded — to use all CPU cores and survive load:

```
            ┌───────────────────────────────┐
            │     PM2 / Cluster master       │
            └───────────────────────────────┘
              │        │        │        │
          worker1  worker2  worker3  worker4   ← one per CPU core
           (own event loop each, share port)
```

- **Cluster module** — fork one process per CPU core; OS/master load-balances connections.
- **PM2** — production process manager: clustering, auto-restart on crash, zero-downtime reloads, logs, monitoring.
- **Worker Threads** — run **CPU-bound** JS off the main thread (image processing, heavy parsing) without blocking the event loop.
- Horizontal scale: multiple machines behind a load balancer; keep app **stateless** (JWT, external session store like Redis) so any instance can handle any request.

```js
// Worker threads for CPU work (so the event loop stays free)
const { Worker } = require('worker_threads');
new Worker('./heavyTask.js', { workerData: payload });
```

---

## 16. CORS

Browsers block cross-origin requests by default (Same-Origin Policy). CORS headers let your API allow specific origins.

```js
const cors = require('cors');
app.use(cors({ origin: 'https://poster.app', credentials: true }));
```

> postER's React frontend (one origin) calling the Express API (another origin) needs CORS configured to the frontend's origin — not `*` if you send cookies/credentials.

---

## 17. Security Basics ⭐

- **helmet** — sets secure HTTP headers (CSP, HSTS, X-Frame-Options) with one line: `app.use(helmet())`.
- **Rate limiting** — `express-rate-limit` to throttle abuse/brute-force (esp. on login & AI/generation endpoints, which cost money in postER).
- **Input validation** — `zod` / `joi` / `express-validator`; never trust client input.
- **NoSQL injection** — attackers send `{ "$gt": "" }` as a field; sanitize (`express-mongo-sanitize`) and validate types. Don't pass raw `req.body` into a query operator.
- **SQL injection** — always use **parameterized queries** / an ORM; never string-concatenate SQL.
- **Secrets** in env, **HTTPS** everywhere, **httpOnly** cookies, validate **webhook signatures** (Dodo Payments), least-privilege DB users, keep deps patched (`npm audit`).

```js
app.use(helmet());
app.use(rateLimit({ windowMs: 15*60*1000, max: 100 }));
app.use(mongoSanitize());
```

---

## 18. Connecting to MongoDB (Mongoose basics)

**Mongoose** is an ODM (Object Data Modeling) for MongoDB: schemas, validation, middleware, query helpers.

```js
const mongoose = require('mongoose');
await mongoose.connect(process.env.MONGO_URI);   // connection pool managed for you

const postSchema = new mongoose.Schema({
  caption:   { type: String, required: true },
  imageUrl:  String,
  scheduledAt: Date,
  status:    { type: String, enum: ['draft','scheduled','posted'], default: 'draft' },
  author:    { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
}, { timestamps: true });

const Post = mongoose.model('Post', postSchema);

// CRUD
await Post.create({ caption: 'Hello', author: userId });
const posts = await Post.find({ author: userId }).sort('-createdAt').limit(20);
const post  = await Post.findById(id).populate('author');   // join the ref
await Post.findByIdAndUpdate(id, { status: 'posted' });
```

> postER models: `User`, `Post`, `Subscription`/`Payment`. Mongoose `populate` joins a Post to its User; schema `enum` enforces valid post statuses; `timestamps` gives createdAt/updatedAt for free.

---

## ⚡ Rapid-Fire Q&A

1. **What is Node.js?** A JS runtime on V8 with non-blocking I/O via libuv, for running JS server-side.
2. **Is Node single-threaded?** Your JS runs on one thread, but I/O is offloaded (libuv + OS + thread pool), so it's non-blocking.
3. **What is the event loop?** The mechanism that processes async callbacks in phases on the single thread.
4. **Event loop phases?** timers → pending callbacks → poll → check → close callbacks (microtasks drain between each).
5. **Microtask vs macrotask?** Microtasks (nextTick, Promises) run before the next macrotask (timers, setImmediate, I/O).
6. **nextTick vs setImmediate vs Promise?** Priority: process.nextTick > Promise microtasks > setImmediate (check phase).
7. **Blocking vs non-blocking?** Blocking stalls the whole loop (`readFileSync`); non-blocking registers a callback.
8. **What is libuv?** The C library giving Node its event loop and a thread pool (default 4) for fs/dns/crypto.
9. **Does network I/O use the thread pool?** Usually no — it uses OS async (epoll/kqueue/IOCP); the pool is for fs/crypto/dns.
10. **Why is Node bad for CPU work?** It blocks the single JS thread; use worker threads or a separate service.
11. **Callback hell — fix?** Promises (`.then` chains) and async/await with try/catch.
12. **Sequential vs parallel awaits?** Use `Promise.all` to run independent async ops concurrently.
13. **What are streams?** Process data in chunks (constant memory) instead of loading it all — Readable/Writable/Duplex/Transform.
14. **What is a Buffer?** Raw fixed-length binary data container in Node.
15. **CommonJS vs ESM?** `require/module.exports` (sync) vs `import/export` (static, tree-shakeable, top-level await).
16. **What is Express?** A minimal Node web framework providing routing and middleware.
17. **What is middleware?** A `(req,res,next)` function in the chain that can modify req/res, end the response, or call `next()`.
18. **Error-handling middleware signature?** `(err, req, res, next)` — four args; register last.
19. **What happens if you don't call `next()`?** The request hangs.
20. **How do you parse JSON bodies?** `app.use(express.json())` → populates `req.body`.
21. **req.params vs req.query vs req.body?** URL params vs query string vs request body.
22. **What is REST?** Resources addressed by URLs, manipulated via HTTP verbs with proper status codes.
23. **bcrypt — why?** Salted, slow, one-way hashing of passwords to resist brute force.
24. **What is a JWT?** A signed `header.payload.signature` token enabling stateless auth.
25. **Where to store JWT?** Prefer httpOnly cookie (XSS-safe); never store secrets in the payload (it's just base64).
26. **How to handle async errors in Express?** try/catch + `next(err)`, or an asyncHandler wrapper.
27. **How to scale Node?** Cluster module / PM2 (one process per core), worker threads for CPU, horizontal scaling with stateless apps.
28. **Worker threads vs cluster?** Threads share memory for CPU tasks in one process; cluster forks whole processes for concurrency.
29. **What is CORS?** Headers that allow controlled cross-origin browser requests past the Same-Origin Policy.
30. **NoSQL injection defense?** Validate types, sanitize input (mongo-sanitize), never feed raw input into query operators.
31. **What does helmet do?** Sets secure HTTP headers (CSP, HSTS, etc.).
32. **What is Mongoose?** An ODM for MongoDB — schemas, validation, middleware, `populate` for refs.
33. **Where do secrets go?** In `.env` (gitignored), loaded via dotenv; validate at startup.
