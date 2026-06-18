# 🧩 Low-Level Design (LLD) Problems

> LLD = designing the **classes, interfaces, and relationships** for a feature. The
> interviewer cares less about the "right" answer and more about your *approach*: do you
> clarify, model cleanly, apply OOP/SOLID, and handle edge cases?

---

## 🪜 The 5-step approach (use this for EVERY LLD question)

```
  1. CLARIFY     →  Ask about scope & requirements. Never start coding immediately.
  2. ENTITIES    →  Identify the nouns → classes. Identify the verbs → methods.
  3. RELATIONS   →  How do classes relate? (has-a, is-a, associations, multiplicity)
  4. PATTERNS    →  Apply SOLID + design patterns where they fit naturally.
  5. EDGE CASES  →  Concurrency, failures, extensibility, scale.
```

> 🗣️ **Always start with:** *"Before I design, let me clarify a few requirements…"* —
> this single habit separates strong candidates from weak ones.

---

## Problem 1 — Design a Parking Lot 🚗

### Step 1 — Clarify
- Multiple floors? Multiple entry/exit gates?
- Vehicle types (bike, car, truck)? Different spot sizes?
- Payment on exit? Hourly pricing?
- Assume: multi-floor, 3 vehicle types, ticket on entry, pay on exit.

### Step 2 — Entities (nouns)
`ParkingLot`, `Floor`, `ParkingSpot`, `Vehicle`, `Ticket`, `Payment`, `Gate`.

### Step 3 — Relationships
```
  ParkingLot  ──has many──►  Floor
  Floor       ──has many──►  ParkingSpot
  ParkingSpot ──holds────►  Vehicle (0 or 1)
  Vehicle     ──gets─────►  Ticket
  Ticket      ──leads to──►  Payment
```

### Class diagram (ASCII)
```
  ┌──────────────┐     ┌──────────┐     ┌───────────────┐
  │  ParkingLot  │1   *│  Floor   │1   *│  ParkingSpot  │
  │  floors[]    ├────►│ spots[]  ├────►│ isFree, size  │
  │ parkVehicle()│     └──────────┘     │ vehicle       │
  └──────────────┘                      └───────────────┘
        │
        ▼
  ┌──────────┐        ┌──────────────┐
  │  Ticket  │───────►│   Payment    │
  └──────────┘        └──────────────┘

  Vehicle (abstract) ◄── Car, Bike, Truck   (polymorphism)
  SpotSize enum: SMALL, MEDIUM, LARGE
```

### Java skeleton
```java
enum VehicleType { BIKE, CAR, TRUCK }
enum SpotSize    { SMALL, MEDIUM, LARGE }

abstract class Vehicle {
    String plate; VehicleType type;
}
class Car extends Vehicle {}   // is-a Vehicle (polymorphism / LSP)

class ParkingSpot {
    SpotSize size;
    boolean isFree = true;
    Vehicle vehicle;
    boolean fits(Vehicle v) { /* size logic */ return true; }
}

class Floor {
    List<ParkingSpot> spots;
    Optional<ParkingSpot> findFreeSpot(Vehicle v) {
        return spots.stream().filter(s -> s.isFree && s.fits(v)).findFirst();
    }
}

class ParkingLot {
    List<Floor> floors;
    Ticket parkVehicle(Vehicle v) {
        for (Floor f : floors) {
            var spot = f.findFreeSpot(v);
            if (spot.isPresent()) { /* occupy, issue ticket */ return new Ticket(); }
        }
        throw new RuntimeException("Lot full");
    }
}
```

### Patterns & what the interviewer wants
- **Strategy** for pricing (hourly vs flat); **Factory** for creating vehicle/spot types.
- **Singleton** for the `ParkingLot` instance.
- Edge cases: lot full, concurrent parking (two cars → same spot), payment failure.
- They look for: clean entities, polymorphic vehicles, extensibility (add EV charging spot without rewriting).

---

## Problem 2 — Design a Rate Limiter 🚦 (your security domain!)

> Perfect for you — rate limiting protects APIs from abuse, directly relevant to your
> secure-API work.

### Step 1 — Clarify
- Per-user or per-IP? Limit like "100 requests/minute"?
- Distributed (multiple servers) or single instance?
- What happens on limit hit → reject with HTTP **429 Too Many Requests**.

### Common algorithms (know these!)
```
  TOKEN BUCKET   → bucket holds N tokens, refills at a rate; each request takes 1.
                   Allows bursts. (Most popular.)
  LEAKY BUCKET   → requests queue and leak out at a fixed rate. Smooths bursts.
  FIXED WINDOW   → count per fixed time window (e.g. per minute). Simple but
                   has boundary spikes.
  SLIDING WINDOW → smooths the fixed-window boundary problem. More accurate.
```

### Token Bucket diagram
```
        refill +r tokens/sec
              │
              ▼
        ┌───────────┐
        │  ●●●●●○○   │  capacity = N
        └───────────┘
              │  each request removes 1 token
              ▼
    token available? → allow ✅     else → reject (429) ❌
```

### Java skeleton (token bucket, per user)
```java
class TokenBucket {
    private final int capacity;
    private double tokens;
    private final double refillPerSec;
    private long lastRefill;          // timestamp

    synchronized boolean allowRequest() {
        refill();
        if (tokens >= 1) { tokens -= 1; return true; }
        return false;                 // → caller returns HTTP 429
    }
    private void refill() {
        long now = System.currentTimeMillis();
        double add = (now - lastRefill) / 1000.0 * refillPerSec;
        tokens = Math.min(capacity, tokens + add);
        lastRefill = now;
    }
}

class RateLimiter {
    private Map<String, TokenBucket> buckets = new ConcurrentHashMap<>();
    boolean allow(String userId) {
        return buckets.computeIfAbsent(userId, k -> new TokenBucket()).allowRequest();
    }
}
```

### What the interviewer wants
- Mention **distributed** case: store counters in **Redis** (atomic INCR + TTL) so all
  servers share the limit.
- Thread-safety (note the `synchronized` / `ConcurrentHashMap`).
- Return proper status (**429**) + `Retry-After` header.

> 🗣️ *"In a real deployment with multiple instances I'd centralize the counter in Redis
> using atomic operations, because an in-memory limiter per server would let total
> traffic exceed the limit."*

---

## Problem 3 — Design a Notification System 🔔

### Step 1 — Clarify
- Channels: email, SMS, push? Multiple at once?
- Priority? Retries on failure? Templates?

### Step 2 — Entities
`Notification`, `NotificationChannel` (Email/SMS/Push), `NotificationService`,
`User`, `Template`.

### Class diagram
```
  ┌──────────────────────┐
  │ NotificationService  │ send(user, msg, channels[])
  └──────────┬───────────┘
             │ uses (Strategy)
             ▼
   NotificationChannel (interface)  send(to, msg)
        ▲          ▲          ▲
   EmailChannel  SmsChannel  PushChannel
```

### Java skeleton
```java
interface NotificationChannel { void send(String to, String msg); }  // Strategy

class EmailChannel implements NotificationChannel {
    public void send(String to, String msg) { /* SMTP */ }
}
class SmsChannel implements NotificationChannel {
    public void send(String to, String msg) { /* Twilio */ }
}

class NotificationService {
    void notify(User u, String msg, List<NotificationChannel> channels) {
        for (NotificationChannel c : channels) {
            try { c.send(u.contact(), msg); }
            catch (Exception e) { retryOrQueue(c, u, msg); }   // resilience
        }
    }
}
```

### Patterns
- **Strategy** — each channel is an interchangeable algorithm.
- **Factory** — create the right channel from a type string.
- **Observer** — subscribers get notified on events.
- **Decorator** — add logging/encryption to a channel.
- Edge cases: retries with backoff, dead-letter queue for permanent failures, rate
  limiting, idempotency (don't send the same notification twice).

---

## 🎯 General tips for LLD rounds

1. **Talk while you design** — narrate your reasoning; it's a conversation, not a silent exam.
2. **Start simple, then extend** — get a working core, then handle the "what if we add X?".
3. **Name SOLID/patterns out loud** when you apply them — signals maturity.
4. **Draw** boxes & arrows; don't keep it all verbal.
5. **Always cover edge cases & concurrency** at the end.

---

## ⚡ Rapid-Fire Q&A

**🎤 First thing to do in an LLD question?** Clarify requirements & scope — never jump to code.

**🎤 How do you find classes?** Nouns in the problem → classes; verbs → methods.

**🎤 How to model "a car has an engine"?** Composition (has-a) — `Car` holds an `Engine` field.

**🎤 Which pattern for multiple payment/notification types?** Strategy (+ Factory to create them).

**🎤 How to handle concurrency in a parking lot?** Lock/synchronize spot assignment or use atomic operations so two vehicles can't take one spot.

**🎤 Best rate-limiting algorithm?** Token Bucket — allows bursts, simple, widely used.

**🎤 How to rate-limit across many servers?** Central store like Redis with atomic INCR + expiry.

**🎤 HTTP status for rate limit exceeded?** 429 Too Many Requests (often with a `Retry-After` header).

**🎤 How to make a notification system resilient?** Retries with backoff, queues, dead-letter queue, idempotency keys.

**🎤 How to make your design extensible?** Program to interfaces (OCP) so new types are new classes, not edits.

**🎤 Difference: association vs composition vs aggregation?** Association = general "uses"; aggregation = has-a with independent lifecycle; composition = has-a where part dies with the whole.

**🎤 How do you keep classes testable?** Depend on interfaces (DIP), inject dependencies, single responsibility per class.
