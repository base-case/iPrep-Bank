# 🎨 Design Patterns

> Reusable solutions to common design problems. You don't need all 23 GoF patterns —
> master the ~10 that actually come up in interviews and that you already use in
> Spring/React without realizing it.

```
  CREATIONAL  → how objects are created      (Singleton, Factory, Builder)
  STRUCTURAL  → how objects are composed      (Adapter, Decorator, Proxy)
  BEHAVIORAL  → how objects interact/communicate (Strategy, Observer)
```

---

## 🟢 Creational Patterns

### 1. Singleton ⭐
**Problem:** ensure a class has exactly **one** instance with a global access point.
**Use:** config, logging, connection pools, caches. **Spring beans are singletons by
default** — say this!

```java
public class Logger {
    private static volatile Logger instance;     // volatile for visibility
    private Logger() {}                            // private constructor

    public static Logger getInstance() {
        if (instance == null) {                    // double-checked locking
            synchronized (Logger.class) {
                if (instance == null) instance = new Logger();
            }
        }
        return instance;
    }
}
```
**Thread-safety:** the naive version (no lock) can create two instances under
concurrency. Fixes: double-checked locking (above), eager init (`static final`), or best
of all an **enum singleton**.

> 🗣️ *"In Spring I rarely write Singletons manually — the container manages beans as
> singletons by default, giving one shared instance per application context."*

### 2. Factory Method ⭐
**Problem:** create objects without exposing the instantiation logic / `new` to the caller.
**Use:** when the exact type depends on input/config.

```java
interface Notification { void send(String msg); }
class EmailNotification implements Notification { public void send(String m){} }
class SmsNotification   implements Notification { public void send(String m){} }

class NotificationFactory {
    static Notification create(String type) {
        return switch (type) {
            case "email" -> new EmailNotification();
            case "sms"   -> new SmsNotification();
            default -> throw new IllegalArgumentException();
        };
    }
}
```
**Diagram:**
```
  Client → Factory.create("email") → returns Notification (Email or SMS)
                                       client doesn't know the concrete class
```

### 3. Builder ⭐
**Problem:** construct a complex object step-by-step, especially with many optional fields
(avoids a telescoping constructor with 8 params).

```java
User user = new User.Builder()
        .name("Om")
        .email("om@x.com")
        .role("ADMIN")          // optional fields, readable
        .build();
```
**Use:** objects with many optional params. You see this in Lombok's `@Builder` and in
Java's `StringBuilder`, `Stream.Builder`, HTTP client builders.

---

## 🟡 Structural Patterns

### 4. Adapter
**Problem:** make two incompatible interfaces work together (a "translator").
**Use:** integrating a third-party library whose interface doesn't match yours — e.g.
wrapping the **Dodo Payment** SDK behind your own `PaymentGateway` interface in postER.

```java
interface PaymentGateway { boolean pay(double amt); }

class DodoAdapter implements PaymentGateway {
    private DodoSdk dodo = new DodoSdk();
    public boolean pay(double amt) {
        return dodo.makeTransaction(amt);   // translate to the SDK's method
    }
}
```

### 5. Decorator
**Problem:** add behavior to an object **dynamically** without changing its class (and
without exploding subclasses).
**Use:** Java I/O streams (`new BufferedReader(new FileReader(...))`), adding
features like logging/compression.

```java
interface Coffee { double cost(); }
class Espresso implements Coffee { public double cost(){return 50;} }

class MilkDecorator implements Coffee {       // wraps a Coffee, adds cost
    private final Coffee c;
    MilkDecorator(Coffee c){ this.c = c; }
    public double cost(){ return c.cost() + 10; }
}
// new MilkDecorator(new Espresso()) → 60
```

### 6. Proxy ⭐ (ties to Spring AOP!)
**Problem:** provide a **stand-in** for another object to control access (lazy loading,
security checks, logging, caching).
**Use:** **Spring uses proxies for AOP** — when you add `@Transactional` or
`@PreAuthorize`, Spring wraps your bean in a proxy that runs the cross-cutting logic
before/after your method.

```
  Caller → [Proxy] → real Service
            └─ does: security check / open transaction / log
```

> 🗣️ *"My `@Transactional` and `@PreAuthorize` annotations work via the Proxy pattern
> — Spring creates a proxy around my service bean that opens a transaction or checks
> roles before delegating to my actual method."*

---

## 🔵 Behavioral Patterns

### 7. Strategy ⭐⭐ (you literally use this)
**Problem:** define a family of interchangeable algorithms; pick one at runtime.
**Use:** different payment methods, sorting strategies, different RBAC permission rules.

```java
interface DiscountStrategy { double apply(double price); }
class NoDiscount      implements DiscountStrategy { public double apply(double p){return p;} }
class FestiveDiscount implements DiscountStrategy { public double apply(double p){return p*0.8;} }

class Checkout {
    private DiscountStrategy strategy;            // swap at runtime
    Checkout(DiscountStrategy s){ this.strategy = s; }
    double total(double p){ return strategy.apply(p); }
}
```
**Diagram:**
```
  Context ──has──► Strategy (interface)
                      ▲       ▲
                NoDiscount  FestiveDiscount   ← pick one at runtime
```

### 8. Observer ⭐
**Problem:** when one object changes, notify many dependents automatically (publish/
subscribe).
**Use:** event systems, notifications, **React's state→re-render**, Spring's
`ApplicationEvent`s.

```java
interface Observer { void update(String event); }

class Subject {
    private List<Observer> observers = new ArrayList<>();
    void subscribe(Observer o){ observers.add(o); }
    void notifyAll(String e){ observers.forEach(o -> o.update(e)); }
}
```
**Diagram:**
```
  Subject (publisher) ──notify──► Observer1
                       ──notify──► Observer2   (all subscribers react)
```

### 9. Dependency Injection (pattern + principle)
Covered in SOLID — objects receive their dependencies instead of creating them. The
backbone of Spring. (See `01-OOP-and-SOLID.md`.)

---

## 📋 Quick reference — pattern → when → where you've seen it

| Pattern | Use when… | You've seen it in… |
|---------|-----------|--------------------|
| Singleton | Exactly one shared instance | Spring beans, loggers, config |
| Factory | Hide creation logic; type varies | `NotificationFactory`, Spring's `BeanFactory` |
| Builder | Many optional fields | Lombok `@Builder`, `StringBuilder` |
| Adapter | Incompatible interfaces | Wrapping Dodo SDK in postER |
| Decorator | Add behavior dynamically | Java I/O streams, middleware |
| Proxy | Control access / cross-cutting | **Spring AOP** (`@Transactional`, `@PreAuthorize`) |
| Strategy | Interchangeable algorithms | Payment methods, discount rules |
| Observer | One-to-many notifications | React re-render, event listeners |
| DI | Decouple object creation | All of Spring |

---

## 🧠 How to bring patterns up in interviews

Don't force them. The strongest move is recognizing patterns *you already used*:
- *"My payment integration uses the **Adapter** pattern — I wrapped the provider SDK behind my own interface."*
- *"Spring applies the **Proxy** pattern for my transactional and security annotations."*
- *"Choosing a permission rule per role is essentially the **Strategy** pattern."*

---

## ⚡ Rapid-Fire Q&A

**🎤 What is a design pattern?** A reusable, proven solution template for a recurring design problem — not code you copy, but an approach.

**🎤 Three categories?** Creational, Structural, Behavioral.

**🎤 How to make a Singleton thread-safe?** Double-checked locking with `volatile`, eager static init, or an enum singleton.

**🎤 Why is enum the best Singleton?** JVM guarantees one instance, handles serialization & reflection attacks for free.

**🎤 Are Spring beans singletons?** Yes by default (singleton scope) — one instance per application context. Other scopes: prototype, request, session.

**🎤 Factory vs Builder?** Factory decides *which* object to create; Builder decides *how* to assemble one complex object step by step.

**🎤 Adapter vs Decorator?** Adapter changes an interface to be compatible; Decorator keeps the interface but adds behavior.

**🎤 Decorator vs inheritance?** Decorator adds behavior at runtime via composition; inheritance is fixed at compile time.

**🎤 Where does Spring use Proxy?** AOP — `@Transactional`, `@PreAuthorize`, `@Cacheable` are implemented by wrapping beans in proxies.

**🎤 Strategy vs Factory?** Factory *creates* objects; Strategy *swaps behavior/algorithm* at runtime.

**🎤 Real Observer example?** Notification systems, event listeners, React component re-rendering when state changes.

**🎤 What pattern is React's prop-drilling fix (Context)?** A form of the Observer/Publish-Subscribe idea — consumers react to provider changes.

**🎤 Which pattern did you use in your projects?** Adapter (wrapping payment SDK), Strategy (per-role logic), and Spring's DI/Proxy throughout.

**🎤 Downside of Singleton?** Global state, hard to unit test, hidden dependencies — use sparingly.

**🎤 What problem does the Builder solve?** The telescoping-constructor problem (too many constructor overloads / unreadable long parameter lists).
