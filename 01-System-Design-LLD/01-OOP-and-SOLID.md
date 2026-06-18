# 🧱 OOP & SOLID Principles

> The foundation of every Low-Level Design interview. If you can explain these *with
> examples from your own code*, you'll outshine candidates who only recite definitions.

---

## Part 1 — The 4 Pillars of OOP

OOP = organizing code around **objects** (data + behavior together) instead of loose
functions. The four pillars:

```
        ┌──────────────────────────────────────────────┐
        │                    OOP                        │
        ├───────────────┬──────────────┬───────────────┤
        │ Encapsulation │ Abstraction  │ Inheritance   │  + Polymorphism
        └───────────────┴──────────────┴───────────────┘
```

### 1. Encapsulation — "hide the internals"
Bundle data + the methods that operate on it into one unit, and **hide the internal
state** behind controlled access (private fields + public getters/setters).

**Analogy:** a capsule/pill — you swallow it, you don't see the chemistry inside. Or a
car: you use the steering wheel, not the engine internals.

```java
public class BankAccount {
    private double balance;            // hidden — can't be set directly

    public void deposit(double amt) {  // controlled access with rules
        if (amt > 0) balance += amt;
    }
    public double getBalance() { return balance; }
}
```

**Why it matters:** you can change internals without breaking callers, and you enforce
invariants (balance can't go negative). In your RBAC system, encapsulation means the
permission-checking logic lives inside a class that exposes a clean `hasAccess()` method.

### 2. Abstraction — "show only what matters"
Expose **what** an object does, hide **how**. Achieved via abstract classes & interfaces.

**Analogy:** a TV remote — a power button (the *what*), you don't care about the
infrared circuitry (the *how*).

```java
interface PaymentGateway {           // the "what"
    boolean pay(double amount);
}
class DodoPayment implements PaymentGateway {  // the "how" (your postER project!)
    public boolean pay(double amount) { /* call Dodo API */ return true; }
}
```

### 3. Inheritance — "reuse via is-a"
A child class inherits fields/methods from a parent. Models an **"is-a"** relationship.

```java
class User { String name; void login() {} }
class Admin extends User { void deleteUser() {} }   // Admin IS-A User
```

**Caution:** inheritance creates tight coupling. **Favor composition** (more below).

### 4. Polymorphism — "many forms"
Same interface, different behavior. Two kinds:

| Type | Also called | How | Example |
|------|-------------|-----|---------|
| **Compile-time** | Overloading / static | Same method name, different params | `print(int)` vs `print(String)` |
| **Runtime** | Overriding / dynamic | Subclass redefines parent method | `gateway.pay()` runs Dodo's or Stripe's version |

```java
PaymentGateway gateway = new DodoPayment();  // declared as interface
gateway.pay(100);   // runtime decides DodoPayment.pay() runs — polymorphism
```

> 🗣️ This is the heart of **Dependency Injection** in Spring — you code to interfaces,
> and the concrete implementation is plugged in at runtime.

---

### 🎤 Abstraction vs Encapsulation (classic trap)

| | Abstraction | Encapsulation |
|--|-------------|---------------|
| **Solves** | Complexity (hide design detail) | Data safety (hide data) |
| **Focus** | *What* an object does | *How* state is protected |
| **Tool** | Interfaces, abstract classes | Access modifiers (private), getters/setters |
| **Level** | Design level | Implementation level |

One line: *"Abstraction hides complexity; encapsulation hides data."*

---

## Part 2 — Composition vs Inheritance

```
INHERITANCE  (is-a):     class Car extends Vehicle
COMPOSITION  (has-a):    class Car { private Engine engine; }
```

**"Favor composition over inheritance"** — why?
- Inheritance is rigid: a change in the parent can break all children (fragile base class).
- Deep inheritance trees get hard to reason about.
- Composition is flexible: swap parts at runtime, combine behaviors freely.

```java
// ❌ Inheritance forces a rigid hierarchy
class FlyingCar extends Car { /* but what about a Boat-Car? */ }

// ✅ Composition: assemble capabilities
class Vehicle {
    private Engine engine;
    private List<Capability> capabilities;  // fly, float, drive — mix freely
}
```

> 🎤 *"When would you NOT use inheritance?"* → When the relationship isn't truly
> "is-a", when you'd otherwise duplicate a base class across unrelated types, or when
> you need to vary behavior at runtime — use composition/strategy instead.

---

## Part 3 — Coupling & Cohesion (quality metrics)

```
  COHESION  → how focused one module is.   HIGH cohesion = GOOD (does one thing well)
  COUPLING  → how dependent modules are.   LOW coupling  = GOOD (change one ≠ break others)
```

**Goal: High cohesion, low coupling.** Your layered architecture (Controller → Service
→ Repository) achieves this — each layer has one job and depends on the next only
through interfaces.

---

## Part 4 — SOLID Principles ⭐⭐

Five rules for maintainable OOP. Memorize the acronym **S-O-L-I-D**.

```
  S  Single Responsibility   — one class, one reason to change
  O  Open/Closed             — open to extension, closed to modification
  L  Liskov Substitution     — subclasses must be usable as their base
  I  Interface Segregation   — many small interfaces > one fat one
  D  Dependency Inversion     — depend on abstractions, not concretions
```

### S — Single Responsibility Principle (SRP)
*A class should have only one reason to change.*

```java
// ❌ BAD — this class does 3 jobs
class UserService {
    void register(User u) {}
    void sendEmail(User u) {}       // email concern
    void saveToDb(User u) {}        // persistence concern
}

// ✅ GOOD — split responsibilities
class UserService    { void register(User u) {} }
class EmailService   { void sendEmail(User u) {} }
class UserRepository { void save(User u) {} }
```
**Hook:** *"One class, one job."*

### O — Open/Closed Principle (OCP)
*Open for extension, closed for modification.* Add new behavior without editing existing,
tested code.

```java
// ❌ BAD — adding a payment type means editing this method every time
double fee(String type) {
    if (type.equals("dodo")) ...
    else if (type.equals("stripe")) ...   // must edit to add more
}

// ✅ GOOD — extend by adding a new class, don't touch existing code
interface PaymentGateway { double fee(); }
class DodoPayment   implements PaymentGateway { public double fee(){return 2;} }
class StripePayment implements PaymentGateway { public double fee(){return 3;} }
// New gateway? Add a new class. Existing code untouched.
```
**Hook:** *"Add new code, don't edit old code."*

### L — Liskov Substitution Principle (LSP)
*A subclass should be usable anywhere its parent is expected, without surprises.*

```java
// ❌ BAD — Penguin breaks the contract
class Bird { void fly() {} }
class Penguin extends Bird {
    void fly() { throw new UnsupportedOperationException(); } // surprise! breaks callers
}

// ✅ GOOD — model it correctly
interface Bird {}
interface FlyingBird extends Bird { void fly(); }
class Sparrow implements FlyingBird { public void fly(){} }
class Penguin implements Bird {}   // simply isn't a FlyingBird
```
**Hook:** *"Subtypes must not break the parent's promises."*

### I — Interface Segregation Principle (ISP)
*Don't force a class to implement methods it doesn't use.* Prefer small, role-specific
interfaces.

```java
// ❌ BAD — fat interface
interface Worker { void code(); void test(); void deploy(); }
class Intern implements Worker {
    public void code(){}
    public void test(){}
    public void deploy(){ /* interns can't deploy — forced empty */ }
}

// ✅ GOOD — split
interface Coder  { void code(); }
interface Tester { void test(); }
interface Deployer { void deploy(); }
class Intern implements Coder, Tester {}   // only what it needs
```
**Hook:** *"No fat interfaces — implement only what you use."*

### D — Dependency Inversion Principle (DIP)
*High-level modules shouldn't depend on low-level modules — both depend on abstractions.*

```java
// ❌ BAD — service is glued to a concrete DB class
class OrderService {
    private MySQLDatabase db = new MySQLDatabase();  // hard dependency
}

// ✅ GOOD — depend on an interface, inject the implementation
interface Database { void save(Order o); }
class OrderService {
    private final Database db;
    OrderService(Database db) { this.db = db; }   // injected
}
```
**Hook:** *"Depend on interfaces, not concrete classes."*

---

### ⭐ How Spring's Dependency Injection = Dependency Inversion (say this!)

This is the perfect "I use SOLID in real life" answer:

```
You write:                          Spring does at runtime:
─────────────                       ───────────────────────
@Service
class DocumentService {             1. Sees DocumentService needs a DocumentRepository
  private final DocumentRepository repo;   (an interface)
  DocumentService(DocumentRepository r){    2. Finds/creates the concrete bean
    this.repo = r;                  3. Injects it via the constructor
  }
}
```

> 🗣️ *"In my Spring Boot work I never `new` up dependencies — I declare an interface in
> the constructor and Spring injects the implementation. That's Dependency Inversion in
> practice: my service depends on the `DocumentRepository` abstraction, not a concrete
> class, which makes it testable and swappable."*

---

## ⚡ Rapid-Fire Q&A

**🎤 What are the 4 pillars of OOP?** Encapsulation, Abstraction, Inheritance, Polymorphism.

**🎤 Abstraction vs Encapsulation?** Abstraction hides complexity (what); encapsulation hides data (how/protection).

**🎤 Overloading vs Overriding?** Overloading = same name, different params, compile-time. Overriding = subclass redefines parent method, runtime.

**🎤 Compile-time vs runtime polymorphism?** Overloading (resolved by compiler) vs overriding (resolved by JVM at runtime via dynamic dispatch).

**🎤 Why favor composition over inheritance?** More flexible, less coupling, no fragile base-class problem, behavior swappable at runtime.

**🎤 What is tight vs loose coupling?** Tight = modules heavily depend on each other's internals (bad). Loose = depend via interfaces (good).

**🎤 High cohesion meaning?** A module does one well-defined job — easier to maintain and test.

**🎤 Expand SOLID.** Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.

**🎤 Real example of SRP?** Splitting a UserService that also emailed and saved to DB into separate User, Email, Repository classes.

**🎤 How do you achieve OCP?** Program to interfaces; add new implementations instead of editing existing code (e.g. new payment gateway class).

**🎤 Example of an LSP violation?** A `Penguin extends Bird` that throws in `fly()` — it can't substitute a Bird that flies.

**🎤 Why is ISP useful?** Avoids forcing classes to implement irrelevant methods; smaller interfaces are easier to implement and mock.

**🎤 How does Spring use DIP?** It injects interface-typed dependencies (constructor injection) so high-level classes depend on abstractions, not concretions.

**🎤 Can you achieve abstraction without interfaces?** Yes — abstract classes also provide abstraction; interfaces are the purest form.

**🎤 Is Java pass-by-value or reference?** Always pass-by-value (for objects, the *reference value* is copied) — see the Java file.

**🎤 What's an abstract class vs interface?** Abstract class can have state + concrete methods, single inheritance; interface is a pure contract (since Java 8 can have default methods), multiple inheritance of type.

**🎤 Why are private fields + getters better than public fields?** Encapsulation — you can add validation/logic later and change internals without breaking callers.

**🎤 Give a polymorphism example from your work.** Coding to a `PaymentGateway` interface in postER so Dodo (or any provider) plugs in without changing calling code.
