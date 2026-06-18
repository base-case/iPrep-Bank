# Java — Deep Interview Prep

> Om's core language. Interviewers will go deep here. The goal of this file is not just *what* but *why*, with examples tied to the pharma DMS/WMS/TMS systems you built (RBAC, JWT, pagination, query optimization).

---

## 1. JDK vs JRE vs JVM ⭐

These three terms get confused constantly. Here is the clean mental model:

```
+-----------------------------------------------------------+
|  JDK  (Java Development Kit)                               |
|   = everything you need to WRITE + RUN Java                |
|   +---------------------------------------------------+   |
|   |  JRE  (Java Runtime Environment)                  |   |
|   |   = everything you need to RUN Java               |   |
|   |   +-------------------------------------------+   |   |
|   |   |  JVM (Java Virtual Machine)               |   |   |
|   |   |   = the engine that executes bytecode     |   |   |
|   |   +-------------------------------------------+   |   |
|   |   + core libraries (java.lang, java.util ...) |   |   |
|   +---------------------------------------------------+   |
|   + compiler (javac), debugger (jdb), tools (jar,     |   |
|     javadoc, jshell ...)                               |   |
+-----------------------------------------------------------+
```

- **JVM** — the *abstract machine*. It loads `.class` bytecode, verifies it, and executes it (interpreting + JIT compiling to native machine code). The JVM is what makes Java platform independent — each OS has its own JVM implementation, but they all run the *same* bytecode.
- **JRE** — JVM **+** the standard class libraries (`java.lang`, `java.util`, `java.io`, etc.). If you only want to *run* a Java app, you need the JRE.
- **JDK** — JRE **+** development tools: `javac` (compiler), `jar`, `javadoc`, `jdb`, `jshell`. To *develop*, you need the JDK.

🎤 **"Can you run a Java program with only the JRE?"** — Yes, you can run a pre-compiled `.jar`/`.class`. You cannot *compile* `.java` source without `javac`, which lives in the JDK. (Note: since Java 11, the standalone JRE is no longer shipped separately by Oracle — you typically get a full JDK and use `jlink` to build trimmed runtimes.)

---

## 2. How Java Runs — compile → bytecode → JVM ⭐

```
   YourCode.java
        |
        |  javac (compile-time)
        v
   YourCode.class   <-- platform-INDEPENDENT bytecode
        |
        |  loaded by ClassLoader at runtime
        v
   +--------------------- JVM ---------------------+
   |  1. Class Loader     -> loads .class          |
   |  2. Bytecode Verifier-> security/integrity    |
   |  3. Interpreter      -> executes bytecode     |
   |  4. JIT Compiler     -> hot code -> native    |
   |  5. Runtime data areas (heap, stack, ...)     |
   +-----------------------------------------------+
        |
        v
   Native machine code on THIS OS/CPU
```

Step by step:

1. **`javac`** compiles `.java` → `.class` (bytecode). Bytecode is an intermediate, CPU-neutral instruction set.
2. At runtime the **ClassLoader** loads the needed `.class` files (lazily, on first use).
3. The **Bytecode Verifier** checks the bytecode is well-formed and won't violate memory safety.
4. The **Interpreter** starts executing bytecode instruction by instruction.
5. The **JIT (Just-In-Time) compiler** watches for "hot" methods (called many times) and compiles them to native machine code so they run at near-native speed. This is why a long-running Java server (like your Spring Boot APIs) gets faster after warm-up.

**"Write Once, Run Anywhere" (WORA):** the same `.class` runs on Windows, Linux, macOS because each platform ships a JVM that knows how to translate bytecode to *its* native instructions. The bytecode never changes.

---

## 3. Platform Independence (and where it ends)

- **Java is platform independent** at the bytecode level.
- **The JVM is platform dependent** — there's a different JVM binary per OS/architecture.

So Java itself is portable *because* the JVM is not. The non-portable part is pushed down into the JVM, and your code stays portable.

🎤 **"Is the JVM platform independent?"** — No. The *bytecode* is; the JVM is a native program compiled for a specific platform.

---

## 4. OOP in Java

The four pillars, each with the Java mechanism:

| Pillar | Meaning | Java mechanism |
|---|---|---|
| **Encapsulation** | Hide internal state, expose behavior | `private` fields + getters/setters |
| **Abstraction** | Expose *what*, hide *how* | `interface`, `abstract class` |
| **Inheritance** | Reuse via "is-a" | `extends`, `implements` |
| **Polymorphism** | One interface, many forms | Overriding (runtime) + overloading (compile-time) |

**Inheritance example (tie-in to your domain):**

```java
abstract class Document {                  // abstraction
    private final String id;               // encapsulation
    protected Document(String id) { this.id = id; }
    public String getId() { return id; }
    public abstract void archive();        // each subclass defines "how"
}

class BatchRecord extends Document {       // inheritance ("is-a" Document)
    BatchRecord(String id) { super(id); }
    @Override public void archive() {      // polymorphism (override)
        // move to cold storage, write audit log...
    }
}
```

**Polymorphism — runtime vs compile-time:**

```java
// Compile-time (overloading): same name, different params
void save(BatchRecord r) { }
void save(BatchRecord r, boolean audit) { }

// Runtime (overriding): JVM picks method based on actual object type
Document d = new BatchRecord("B-1");
d.archive();   // calls BatchRecord.archive() — decided at runtime (dynamic dispatch)
```

**Interface vs abstract class** 🎤 ⭐:

| | Interface | Abstract class |
|---|---|---|
| Multiple inheritance | Yes (a class can implement many) | No (single class inheritance) |
| State (fields) | Only `public static final` constants | Can hold instance fields |
| Constructors | No | Yes |
| Methods | abstract, `default`, `static`, `private` (Java 9+) | abstract + concrete |
| Use when | Defining a *capability/contract* (e.g. `Comparable`, your `UserDetails`) | Sharing *common base state + behavior* |

---

## 5. Access Modifiers

| Modifier | Same class | Same package | Subclass (diff pkg) | Anywhere |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| *default* (no keyword) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

Rule of thumb: **make everything as private as possible** (least privilege). For your security/DTO code, keep fields private and expose only what callers need — this is encapsulation and limits the blast radius of mistakes.

---

## 6. static vs instance

- **Instance members** belong to an *object* — each object has its own copy.
- **`static` members** belong to the *class* — one copy shared across all objects.

```java
class TokenCounter {
    static int totalIssued = 0;   // shared across all instances
    int issuedByThis = 0;         // per-instance

    void issue() { totalIssued++; issuedByThis++; }
}
```

Key facts:
- A `static` method **cannot** access instance fields/`this` directly (there's no specific object).
- `static` blocks run **once** when the class is first loaded — useful for one-time init.
- Constants are usually `static final`.
- Overuse of mutable `static` state is a classic source of bugs and thread-safety issues (shared mutable state across threads).

🎤 **"Can you override a static method?"** — No. Statics are resolved at compile time by reference type (this is *method hiding*, not overriding). Only instance methods are dynamically dispatched.

---

## 7. final vs finally vs finalize ⭐

Different things that just sound alike:

- **`final`** — a *keyword* (modifier):
  - `final` variable → cannot be reassigned (constant reference).
  - `final` method → cannot be overridden.
  - `final` class → cannot be subclassed (e.g. `String` is `final`).
- **`finally`** — a *block* in try/catch that **always** runs (whether or not an exception is thrown) — used for cleanup. (Exception: it can be skipped by `System.exit()` or a JVM crash.)
- **`finalize()`** — a *method* the GC *used* to call before reclaiming an object. **Deprecated since Java 9** — unpredictable, slow, never guaranteed to run. Use try-with-resources / `Cleaner` / explicit `close()` instead.

```java
final int MAX = 100;                 // final: constant
try { risky(); }
finally { connection.close(); }      // finally: always cleanup
// finalize(): don't use — deprecated
```

---

## 8. == vs .equals(), and the equals/hashCode contract ⭐⭐

**`==`** compares *references* for objects (do two variables point to the **same object**?) and *values* for primitives.

**`.equals()`** compares *logical equality* (are these two objects *meaningfully* equal?) — but only if the class overrides it. The default `Object.equals()` is just `==`.

```java
String a = new String("BATCH");
String b = new String("BATCH");
System.out.println(a == b);        // false — different objects
System.out.println(a.equals(b));   // true  — same content
```

### The equals/hashCode contract ⭐ (very common interview question)

If you override `equals()`, you **must** override `hashCode()`. The contract:

1. **Consistent:** multiple calls return the same result if the object doesn't change.
2. **equal objects ⇒ equal hashcodes:** `a.equals(b) == true` **must** imply `a.hashCode() == b.hashCode()`.
3. The reverse is **not** required: equal hashcodes do **not** imply equality (collisions are allowed).

**Why it matters:** `HashMap`/`HashSet` first use `hashCode()` to find the bucket, then `equals()` to confirm. If you break the contract, an object you `put` can become *unfindable*:

```java
class User {
    String email;
    // BAD: overrides equals but NOT hashCode
    @Override public boolean equals(Object o) { /* compares email */ }
}
Set<User> set = new HashSet<>();
set.add(new User("a@x.com"));
set.contains(new User("a@x.com")); // may be FALSE — different bucket!
```

**Correct version:**

```java
@Override public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof User u)) return false;
    return Objects.equals(email, u.email);
}
@Override public int hashCode() {
    return Objects.hash(email);
}
```

🎤 **"Two unequal objects — can they have the same hashCode?"** — Yes, that's a *collision*, perfectly legal. **"Two equal objects with different hashCodes?"** — That violates the contract and breaks hash collections.

---

## 9. String: immutability, String pool, StringBuilder, StringBuffer ⭐

### String is immutable

Once created, a `String`'s contents never change. Methods like `concat`, `replace`, `toUpperCase` return a **new** String.

**Why immutable?**
- **Security** — used for class names, file paths, DB URLs, usernames; if mutable, code holding a reference could change it after a validation check (TOCTOU). Relevant to your auth code: a token/username String can't be tampered with after you validate it.
- **Thread-safety** — immutable objects are inherently thread-safe, no synchronization needed.
- **String pool / interning** — because they're immutable, the JVM can safely *share* identical String literals.
- **Safe as HashMap keys** — hashCode can be cached and never goes stale.

### String pool

String *literals* are interned in a special area (in the heap). Identical literals point to the same object:

```java
String a = "BATCH";        // goes into the pool
String b = "BATCH";        // reuses the SAME pooled object
System.out.println(a == b);          // true (same reference)

String c = new String("BATCH"); // 'new' forces a NEW heap object
System.out.println(a == c);          // false
System.out.println(a == c.intern()); // true — intern() returns pooled ref
```

### String vs StringBuilder vs StringBuffer ⭐

| | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable? | ❌ immutable | ✅ mutable | ✅ mutable |
| Thread-safe? | ✅ (immutable) | ❌ | ✅ (synchronized) |
| Performance | slow for many concats | **fastest** | slower (locking) |
| Use when | few/no changes | lots of concatenation, single thread | concatenation across threads (rare) |

**Why concatenating String in a loop is bad:** each `+=` creates a new String + copies, giving O(n²) work. Use `StringBuilder`:

```java
// BAD — O(n^2), tons of garbage
String csv = "";
for (Row r : rows) csv += r.toCsv() + "\n";

// GOOD — O(n)
StringBuilder sb = new StringBuilder();
for (Row r : rows) sb.append(r.toCsv()).append('\n');
String csv = sb.toString();
```

> Note: a *single* `"a" + "b" + "c"` (compile-time constant or simple expression) is fine — the compiler optimizes it. The problem is concatenation **inside loops**.

---

## 10. Wrapper classes & autoboxing

Each primitive has a wrapper object: `int→Integer`, `long→Long`, `boolean→Boolean`, etc. Needed because generics/collections only hold objects (`List<Integer>`, not `List<int>`).

- **Autoboxing** — `int → Integer` automatically.
- **Unboxing** — `Integer → int` automatically.

```java
List<Integer> list = new ArrayList<>();
list.add(5);          // autobox: int 5 -> Integer.valueOf(5)
int x = list.get(0);  // unbox: Integer -> int
```

**Pitfalls** 🎤:

```java
// 1. Integer cache: valueOf caches -128..127
Integer a = 127, b = 127;
System.out.println(a == b); // true  (cached, same object)
Integer c = 128, d = 128;
System.out.println(c == d); // false (new objects) — ALWAYS use .equals for Integers!

// 2. Unboxing null -> NullPointerException
Integer n = map.get("missing"); // null
int v = n;                       // NPE on unbox
```

---

## 11. Collections Framework — Deep Dive ⭐⭐

### Hierarchy

```
                 Iterable
                    |
                Collection
        ___________|__________________
       |           |                  |
      List        Set               Queue
       |           |                  |
  ArrayList     HashSet          PriorityQueue
  LinkedList    LinkedHashSet     ArrayDeque
  Vector        TreeSet
                                  (Map is SEPARATE — not a Collection)
                  Map
        ___________|___________
       |       |        |       |
   HashMap  LinkedHashMap  TreeMap  Hashtable
                |
        ConcurrentHashMap
```

> **Map is NOT a Collection** — it stores key→value pairs, not single elements. Common gotcha.

### List implementations: ArrayList vs LinkedList ⭐

| Operation | ArrayList | LinkedList |
|---|---|---|
| Backing | dynamic array | doubly-linked nodes |
| `get(i)` | **O(1)** | O(n) (must walk) |
| `add` at end | O(1) amortized | O(1) |
| `add`/`remove` in middle | O(n) (shift) | O(1) *if you have the node*, O(n) to find it |
| Memory | compact | extra node pointers |
| Cache locality | great | poor |

**Practical takeaway:** in your APIs you almost always want **ArrayList** — random access is fast, memory is compact, and you rarely insert in the middle. LinkedList is rarely the right answer in practice (even queue/deque is better served by `ArrayDeque`).

### HashMap internals ⭐⭐ (the heavy-hitter question)

A `HashMap` is an **array of buckets**. Each bucket holds entries whose keys hash to that bucket.

```
hash(key) -> index = (n - 1) & hash   (n = array length, power of 2)

  index   bucket
  +----+
  | 0  | --> [k1,v1] -> [k9,v9]            (linked list of collisions)
  | 1  | --> null
  | 2  | --> [k3,v3]
  | 3  | --> (>=8 entries) => TREE (red-black) instead of list
  +----+
```

**put(key, value) flow:**
1. Compute `hash = key.hashCode()` then spread the bits (`h ^ (h >>> 16)`) to reduce collisions.
2. Find bucket index = `(n - 1) & hash`.
3. If bucket empty → place entry.
4. If occupied (collision) → walk the chain; if a key `equals()` an existing key → **replace** value; else **append**.
5. **Treeify:** if a single bucket's chain length ≥ **8** *and* table size ≥ 64, the chain converts to a **red-black tree** → lookups in that bucket go O(n) → O(log n) (defense against hash-flooding / bad hashCodes).
6. **Resize:** when `size > capacity * loadFactor` (default load factor **0.75**), capacity **doubles** and all entries are **rehashed** into the bigger table.

**Key numbers to memorize** 🎤:
- Default initial capacity = **16**
- Default load factor = **0.75**
- Treeify threshold = **8** (and table ≥ 64); untreeify back to list at **6**
- Resize = double capacity, rehash everything

**Why power-of-2 capacity?** so `index = (n-1) & hash` works as a cheap bitmask instead of `%`.

**Why 0.75 load factor?** a balance: lower = fewer collisions but wasted space; higher = more collisions. 0.75 is the sweet spot empirically.

🎤 **"What if two keys collide?"** — They go into the same bucket as a list (or tree if it gets long); `equals()` distinguishes them. **"Average vs worst case lookup?"** — O(1) average, O(log n) worst case (treeified bucket), historically O(n) before treeify (Java 8).

**Pre-size your maps** if you know the count: `new HashMap<>(expected / 0.75 + 1)` avoids repeated resizing — a small query-optimization win in hot paths.

### HashMap vs Hashtable vs ConcurrentHashMap ⭐

| | HashMap | Hashtable | ConcurrentHashMap |
|---|---|---|---|
| Thread-safe | ❌ | ✅ (synchronizes whole map) | ✅ (fine-grained) |
| Null key/values | 1 null key, many null values | none | none |
| Locking | — | locks entire map (slow) | locks per-bucket/CAS — high concurrency |
| Status | preferred single-thread | legacy, avoid | preferred concurrent |

`ConcurrentHashMap` doesn't lock the whole map; it uses bucket-level locking + CAS so many threads can read/write different buckets at once. Use it for shared caches in a multi-threaded server.

### HashSet & TreeMap/TreeSet

- **HashSet** is literally a `HashMap` with a dummy value — keys are the set elements. No order, O(1) ops.
- **LinkedHashSet/LinkedHashMap** preserve insertion order (LinkedHashMap can also do *access* order — basis for an LRU cache).
- **TreeMap/TreeSet** keep keys **sorted** (red-black tree), O(log n) ops, support range queries (`headMap`, `tailMap`, `ceilingKey`). Use when you need ordering.

---

## 12. Generics

Generics give **compile-time type safety** and remove casts.

```java
List<BatchRecord> records = new ArrayList<>();
records.add(new BatchRecord("B-1"));
BatchRecord r = records.get(0);  // no cast needed
```

- **Type erasure** — generics are a *compile-time* feature; at runtime `List<String>` and `List<Integer>` are both just `List`. The compiler inserts casts and erases the type parameter. Consequence: you can't do `new T()`, `instanceof List<String>`, or have generic arrays.
- **Bounded types:** `<T extends Number>` restricts T.
- **Wildcards (PECS — Producer Extends, Consumer Super):**
  - `? extends T` → read-only producer (you can *get* T out).
  - `? super T` → consumer (you can *put* T in).

```java
double sum(List<? extends Number> nums) { ... }   // produces Numbers
void addInts(List<? super Integer> sink) { sink.add(1); } // consumes Integers
```

---

## 13. Exception Handling

```
            Throwable
           /         \
       Error        Exception
    (don't catch)   /        \
            checked          RuntimeException (unchecked)
   (IOException,        (NullPointerException,
    SQLException)        IllegalArgumentException,
                         IndexOutOfBounds...)
```

- **Checked exceptions** — must be declared (`throws`) or caught at compile time. Represent recoverable conditions (file missing, DB error).
- **Unchecked (RuntimeException)** — programming bugs, not forced to handle (NPE, IllegalArgument).
- **Error** — serious JVM problems (`OutOfMemoryError`, `StackOverflowError`) — don't catch.

🎤 **"Checked vs unchecked?"** — Checked = compiler forces handling, recoverable. Unchecked = bugs, not enforced.

**try-with-resources** (auto-closes anything `AutoCloseable`) — prefer this over `finally`:

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    // use them
} // conn & ps auto-closed in reverse order, even on exception
```

**Custom exceptions** — model domain errors; in Spring you map them to HTTP statuses via `@ExceptionHandler` (covered in the Spring file):

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String msg) { super(msg); }
}
```

**Multi-catch & best practices:**
```java
try { ... }
catch (IOException | SQLException e) { log.error("io/db", e); }
```
- Never swallow exceptions silently (`catch (Exception e) {}`).
- Don't use exceptions for control flow.
- Catch the most specific type first.
- Always log or rethrow with context.

🎤 **"Can finally override a return?"** — Yes, a `return` in `finally` overrides one in `try` (and swallows exceptions). Considered an anti-pattern — never `return` from `finally`.

---

## 14. Multithreading & Concurrency ⭐⭐

### Thread vs Runnable

```java
// 1. extends Thread (couples your logic to Thread — avoid)
class Worker extends Thread { public void run() { ... } }

// 2. implements Runnable (preferred — decouples task from thread)
Runnable task = () -> processBatch();
new Thread(task).start();   // start() spawns a new thread; run() does NOT
```

Prefer **Runnable** (or better, an `ExecutorService`): a class can implement Runnable *and* extend something else, and the task is decoupled from how it's run.

🎤 **`start()` vs `run()`** — `start()` creates a new thread and calls `run()` on it. Calling `run()` directly executes on the *current* thread — no concurrency.

### Thread lifecycle

```
 NEW --start()--> RUNNABLE --scheduler--> RUNNING
                    ^   |                    |
                    |   | wait()/sleep()/IO  |
                    |   v                    |
              TIMED_WAITING / WAITING / BLOCKED
                    |
                    v
                TERMINATED (run() returns)
```

### synchronized

Provides **mutual exclusion** + **visibility**. Only one thread holds an object's monitor lock at a time.

```java
private final Object lock = new Object();
synchronized (lock) {        // block form
    balance += amount;       // atomic w.r.t. other synchronized(lock) blocks
}

public synchronized void m() { } // method form (locks 'this')
```

### volatile

Guarantees **visibility** (writes by one thread are seen by others — no caching in registers) and prevents instruction reordering. But it does **NOT** give atomicity for compound operations like `count++`.

```java
private volatile boolean running = true; // good: flag visible across threads
running = false;  // another thread sees it immediately

private volatile int count;
count++;  // NOT atomic (read-modify-write) — use AtomicInteger
```

🎤 **"volatile vs synchronized?"** — `volatile` = visibility only, no locking, no atomicity for compound ops. `synchronized` = visibility + atomicity + mutual exclusion (but with locking cost).

### Deadlock

Two threads each holding a lock the other needs:

```
Thread A: lock(X) ... wants lock(Y)
Thread B: lock(Y) ... wants lock(X)
         => both wait forever
```

**Avoid by:** always acquiring locks in a **consistent global order**; use `tryLock` with timeout; minimize lock scope; prefer higher-level concurrency utilities.

### Executor framework & thread pools ⭐

Don't manually spawn threads in a server — creating threads is expensive and unbounded thread creation can OOM. Use a **pool**:

```java
ExecutorService pool = Executors.newFixedThreadPool(10);
pool.submit(() -> processShipment(id));      // Runnable
Future<Report> f = pool.submit(() -> buildReport()); // Callable returns a value
Report r = f.get();   // blocks until done (or timeout)
pool.shutdown();      // graceful: finish queued tasks then stop
```

- **Runnable** → no return value, can't throw checked exceptions.
- **Callable<V>** → returns a value, can throw checked; paired with **Future<V>**.
- **Future** → handle to a pending result; `get()` blocks, `cancel()`, `isDone()`.
- **CompletableFuture** (Java 8) → composable async (`thenApply`, `thenCompose`, `allOf`) — non-blocking pipelines.

> In a Spring Boot app the servlet container (Tomcat) already manages a request thread pool, and `@Async` methods run on a configurable `TaskExecutor`. Same principle: bounded pools, never `new Thread()` per request.

### Concurrency utilities (java.util.concurrent)

- `AtomicInteger`/`AtomicLong` — lock-free atomic counters (CAS).
- `ConcurrentHashMap` — concurrent map (see above).
- `CountDownLatch` — wait for N tasks to finish.
- `Semaphore` — limit concurrent access to a resource (e.g. rate-limit DB connections).
- `ReentrantLock` — explicit lock with `tryLock`, fairness, multiple conditions.
- `BlockingQueue` — producer/consumer hand-off.

---

## 15. Java 8 Features ⭐⭐

### Lambdas & functional interfaces

A **functional interface** has exactly one abstract method (`@FunctionalInterface`). A lambda is an instance of it.

```java
@FunctionalInterface interface Validator { boolean valid(String s); }
Validator notBlank = s -> s != null && !s.isBlank();
```

Built-in functional interfaces:
| Interface | Abstract method | Use |
|---|---|---|
| `Function<T,R>` | `R apply(T)` | transform |
| `Predicate<T>` | `boolean test(T)` | filter |
| `Consumer<T>` | `void accept(T)` | side-effect |
| `Supplier<T>` | `T get()` | produce |
| `BiFunction<T,U,R>` | `R apply(T,U)` | two-arg transform |

### Streams API ⭐

A pipeline: **source → intermediate ops (lazy) → terminal op (triggers)**.

```java
// From your domain: active high-priority shipments, sorted, as DTOs
List<ShipmentDto> result = shipments.stream()
    .filter(s -> s.getStatus() == ACTIVE)        // intermediate (lazy)
    .filter(s -> s.getPriority() > 5)
    .sorted(Comparator.comparing(Shipment::getEta))
    .map(ShipmentMapper::toDto)                  // intermediate
    .collect(Collectors.toList());               // terminal -> runs the pipeline
```

More patterns:
```java
// grouping
Map<Status, List<Shipment>> byStatus =
    shipments.stream().collect(Collectors.groupingBy(Shipment::getStatus));

// counting per group
Map<Status, Long> counts =
    shipments.stream().collect(Collectors.groupingBy(Shipment::getStatus, Collectors.counting()));

// reduce / sum
int total = items.stream().mapToInt(Item::getQty).sum();

// any/all match
boolean anyExpired = batches.stream().anyMatch(Batch::isExpired);
```

- **Intermediate** ops (`filter`, `map`, `sorted`, `distinct`, `limit`) are **lazy** — nothing runs until a terminal op.
- **Terminal** ops (`collect`, `forEach`, `reduce`, `count`, `findFirst`) trigger execution.
- `parallelStream()` splits work across the common ForkJoinPool — use only for CPU-bound, large, stateless work; risky for ordered/shared state.

> **Important caution:** streams are great for in-memory transforms but are **NOT** a substitute for a good SQL query. For your pagination/query-optimization work, filter and page **in the database** (`WHERE`, `LIMIT/OFFSET`, indexes) — don't load 100k rows and `.filter()` in Java.

### Optional

A container that may or may not hold a value — kills NullPointerExceptions when used well.

```java
Optional<User> u = repo.findByEmail(email);
String name = u.map(User::getName).orElse("Unknown");
u.ifPresent(this::sendWelcome);
User found = repo.findById(id)
                 .orElseThrow(() -> new ResourceNotFoundException("user " + id));
```

Don't: call `.get()` without checking, or use `Optional` for fields/method params (it's for return types).

### Method references

Shorthand for lambdas:
| Form | Example | Equivalent lambda |
|---|---|---|
| Static | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Instance of object | `System.out::println` | `x -> System.out.println(x)` |
| Instance of arbitrary obj | `String::toUpperCase` | `s -> s.toUpperCase()` |
| Constructor | `User::new` | `() -> new User()` |

### default methods

Interfaces can carry concrete `default` methods — lets you add methods to an interface without breaking existing implementers (how `Collection.stream()` was added in Java 8).

```java
interface Audited {
    default void audit(String action) { System.out.println("AUDIT: " + action); }
}
```

---

## 16. JVM Memory Model & Garbage Collection ⭐

### Runtime memory areas

```
+--------------------------------------------------------------+
|                          JVM Memory                          |
|  +----------------------+   +------------------------------+ |
|  |       HEAP           |   |   STACK (per thread)         | |
|  |  (shared, GC'd)      |   |  - method frames             | |
|  |  +----------------+  |   |  - local primitives          | |
|  |  | Young Gen      |  |   |  - object REFERENCES          | |
|  |  |  Eden  S0  S1  |  |   +------------------------------+ |
|  |  +----------------+  |   +------------------------------+ |
|  |  | Old Gen (Tenured)| |  |  Metaspace (class metadata)  | |
|  |  +----------------+  |   |  (native memory, not heap)   | |
|  +----------------------+   +------------------------------+ |
|  + PC register, Native method stacks                         |
+--------------------------------------------------------------+
```

- **Heap** — where all **objects** live; shared by all threads; managed by GC. Split into **Young** (Eden + two Survivor spaces) and **Old/Tenured**.
- **Stack** — per-thread; holds method **frames**: local variables, primitives, and **references** (the object itself is on the heap). Overflows → `StackOverflowError` (e.g. infinite recursion).
- **Metaspace** (Java 8+, replaced PermGen) — class metadata, in **native** memory (grows dynamically; PermGen was fixed-size and caused `OutOfMemoryError: PermGen`).
- **PC register / native stacks** — bookkeeping.

🎤 **"Where do objects live, heap or stack?"** — Objects on the **heap**; the **reference** variable on the stack. **"Where do local primitives live?"** — On the **stack** (inside the method frame).

### How GC works — generational hypothesis

**Hypothesis:** most objects die young. So GC focuses on the young generation.

```
1. New objects -> Eden.
2. Eden fills -> MINOR GC: live objects copied to Survivor; dead reclaimed.
3. Survive enough minor GCs (age threshold) -> promoted to Old Gen.
4. Old Gen fills -> MAJOR/FULL GC (more expensive, can pause longer).
```

- **Minor GC** — collects Young Gen; frequent, fast.
- **Major/Full GC** — collects Old Gen (and more); rarer, slower, longer pauses.
- GC is based on **reachability** — an object is collectable when no live thread can reach it via references (not reference counting, so it handles cycles).

### GC algorithms (good to name-drop)
- **Serial** — single thread, small apps.
- **Parallel (Throughput)** — multiple GC threads, max throughput.
- **G1 (Garbage First)** — default since Java 9; splits heap into regions, targets low pause times — good for server apps like your Spring Boot services.
- **ZGC / Shenandoah** — ultra-low-pause (sub-millisecond) for large heaps.

🎤 **"Can you force GC?"** — `System.gc()` only *suggests* it; the JVM may ignore you. Don't rely on it. **"What is a memory leak in Java?"** — Objects you no longer need but still reference (so GC can't collect them) — e.g. forgetting to remove entries from a static `Map`, or unclosed resources/listeners.

---

## 17. Pass-by-value (the classic trap) ⭐

**Java is always pass-by-value.** For objects, the *value passed* is a **copy of the reference**, not the object and not the variable.

```java
void rename(User u) {
    u.setName("X");        // AFFECTS caller — same object, mutated via the copied ref
    u = new User("Y");     // does NOT affect caller — only reassigns local copy
}
```

So: you *can* mutate the object a reference points to, but you *cannot* repoint the caller's variable. Reassigning the parameter inside the method has no effect outside.

🎤 **"Is Java pass by reference?"** — No. It's pass-by-value where the value happens to be a reference. Mutating the object works; reassigning the parameter doesn't.

---

## 18. Immutability (how & why)

To make a class immutable:
1. `final` class (no subclass override).
2. All fields `private final`.
3. No setters.
4. Set everything in the constructor.
5. **Defensive copies** of mutable fields in and out (e.g. copy incoming `Date`/`List`).

```java
public final class AuditEvent {
    private final String user;
    private final Instant at;
    private final List<String> tags;
    public AuditEvent(String user, Instant at, List<String> tags) {
        this.user = user; this.at = at;
        this.tags = List.copyOf(tags);   // defensive copy
    }
    public List<String> getTags() { return tags; } // already unmodifiable
}
```

Benefits: thread-safe by default, safe as map keys, easy to reason about. (Java 16+ `record`s give you immutability with less boilerplate.)

---

## 19. Common Pitfalls Checklist

- Comparing Strings/Integers with `==` instead of `.equals()`.
- Overriding `equals` without `hashCode` (breaks hash collections).
- `String` concatenation in loops (use `StringBuilder`).
- Unboxing a `null` Integer → NPE.
- `ConcurrentModificationException` — modifying a collection while iterating (use `Iterator.remove()` or `removeIf`).
- Mutable `static` shared state across threads.
- Catching `Exception` too broadly / swallowing exceptions.
- Relying on `finalize()` or `System.gc()`.
- Memory leaks via long-lived collections (static caches without eviction).
- Loading huge result sets into memory instead of paging in SQL.

---

## ⚡ Rapid-Fire Q&A

1. **JDK vs JRE vs JVM?** JVM runs bytecode; JRE = JVM + libs (to run); JDK = JRE + tools like javac (to develop).
2. **Why is Java platform independent?** Source compiles to platform-neutral bytecode; each OS has its own JVM that runs it.
3. **Is the JVM platform independent?** No — there's a separate JVM per platform; the bytecode is what's portable.
4. **What is the JIT?** Compiles hot bytecode to native code at runtime for speed.
5. **`==` vs `.equals()`?** `==` compares references (or primitive values); `.equals()` compares logical equality if overridden.
6. **equals/hashCode contract?** Equal objects must have equal hashCodes; override both together or break hash collections.
7. **Can unequal objects share a hashCode?** Yes — a legal collision.
8. **Why is String immutable?** Security, thread-safety, string pooling, safe hashing/keys.
9. **String pool?** Interned area where identical String literals share one object.
10. **String vs StringBuilder vs StringBuffer?** Immutable; mutable+fast+unsafe; mutable+synchronized+slower.
11. **ArrayList vs LinkedList?** Array (O(1) get) vs linked nodes (O(1) middle insert if you have the node); ArrayList usually wins.
12. **HashMap default capacity / load factor?** 16 and 0.75.
13. **When does a HashMap bucket treeify?** Chain ≥ 8 and table ≥ 64 → red-black tree (back to list at 6).
14. **HashMap resize?** When size > capacity×0.75, capacity doubles and entries rehash.
15. **Why power-of-2 capacity?** Lets index = (n-1) & hash, a cheap bitmask.
16. **HashMap vs Hashtable vs ConcurrentHashMap?** Unsynchronized; fully synchronized (legacy); fine-grained concurrent (preferred).
17. **Null keys?** HashMap allows one null key; Hashtable/ConcurrentHashMap allow none.
18. **Is Map a Collection?** No — separate hierarchy (key/value pairs).
19. **HashSet internals?** Backed by a HashMap with a dummy value.
20. **Checked vs unchecked exceptions?** Compiler-enforced & recoverable vs runtime bugs not enforced.
21. **try-with-resources?** Auto-closes AutoCloseable resources in reverse order, even on exception.
22. **final vs finally vs finalize?** Keyword (constant/no-override) vs always-run block vs deprecated GC hook.
23. **`start()` vs `run()`?** start() spawns a new thread; run() executes on the current thread.
24. **Thread vs Runnable?** Prefer Runnable — decouples task from thread, allows other inheritance.
25. **volatile vs synchronized?** Visibility only vs visibility + atomicity + mutual exclusion (locking).
26. **Is `count++` atomic with volatile?** No — use AtomicInteger or synchronized.
27. **How to avoid deadlock?** Acquire locks in a consistent order; use tryLock with timeout.
28. **Callable vs Runnable?** Callable returns a value and can throw checked exceptions; pairs with Future.
29. **Why a thread pool?** Threads are expensive; pools bound and reuse them (ExecutorService).
30. **What is a functional interface?** One abstract method; target type for a lambda.
31. **Intermediate vs terminal stream ops?** Intermediate are lazy (filter/map); terminal trigger execution (collect/forEach).
32. **What is Optional for?** Return type that may be empty — avoids NPEs; don't use for fields/params.
33. **Where do objects vs primitives live?** Objects on the heap; local primitives and references on the stack.
34. **Metaspace vs PermGen?** Metaspace (Java 8+) is native memory, auto-growing; replaced fixed-size PermGen.
35. **Minor vs major GC?** Minor collects young gen (fast/frequent); major/full collects old gen (slow/rare).
36. **Is Java pass-by-value or reference?** Always pass-by-value; for objects the value is a copy of the reference.
37. **How to make a class immutable?** final class, final private fields, no setters, defensive copies.
38. **What causes ConcurrentModificationException?** Modifying a collection during iteration — use Iterator.remove / removeIf.
39. **What is type erasure?** Generics exist only at compile time; type params are erased at runtime.
40. **Can you override a static method?** No — statics are hidden, not overridden (resolved by reference type).
