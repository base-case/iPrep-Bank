# Testing — A Beginner-Friendly Guide

> Goal: understand **why** we test, the kinds of tests, and how to write them in Java (JUnit + Mockito + Spring Boot) and a bit in JS — so you can confidently answer "How do you test your code?" in an interview.

---

## 1. Why Testing Matters

Imagine you build a pharma **WMS** (Warehouse Management System). A user scans a product, the stock count goes down. Now six months later you "improve" the stock logic. Did you just break the scan? Without tests, you find out **in production** — when a warehouse worker can't ship medicine. With tests, you find out in **2 seconds** on your laptop.

Testing gives you three big things:

1. **Catch bugs early** — A bug found while coding costs minutes. The same bug found in production costs hours, money, and trust. Bugs get *more expensive* the later you find them.
2. **Confidence to refactor** — Tests are a safety net. You can clean up messy code, and if the tests still pass, you know you didn't break anything.
3. **Living documentation** — A good test shows *how the code is supposed to be used*. New devs read tests to understand behavior.

```
Cost of fixing a bug (the later, the worse):

While coding   |  $
Code review    |  $$
QA / staging   |  $$$
Production      |  $$$$$$$$$
```

**Analogy:** Tests are like a smoke detector. They don't stop you from cooking — they just scream *before* the kitchen burns down.

---

## 2. The Testing Pyramid ⭐

The testing pyramid tells you **how many of each kind of test** to write. The shape is the lesson.

```
            /\
           /  \         E2E  (few)        slow, brittle, expensive
          /----\
         /      \       Integration (some)  medium speed
        /--------\
       /          \     Unit  (many)         fast, cheap, reliable
      /------------\
```

- **Bottom = Unit tests (most)** — small, fast, test one piece in isolation. You write LOTS of these.
- **Middle = Integration tests (fewer)** — check that pieces work *together* (e.g. service + real DB).
- **Top = E2E tests (fewest)** — drive the whole app like a real user. Powerful but slow and flaky.

**Why more unit tests?** Because they are:
- **Fast** — milliseconds, so you can run thousands per build.
- **Cheap** — easy to write, easy to fix.
- **Precise** — when one fails, you know *exactly* which method broke.

E2E tests are valuable but slow and "flaky" (they fail randomly due to timing, network, etc.). If you build a pyramid upside-down (lots of E2E, few unit) your test suite becomes slow and untrustworthy — that's called the **"ice cream cone" anti-pattern**.

```
   Ice-cream cone (BAD):        Pyramid (GOOD):
   ----------------             /\
    \   E2E (many) /           /  \
     \------------/           /----\
      \   integ  /           /      \
       \--------/           /--------\
        \ unit /           / unit many\
         \----/           /------------\
```

🎤 **Q: Why is the testing pyramid shaped that way?**
Because unit tests are fast, cheap, and pinpoint failures, so we want lots of them at the base. E2E tests are slow and brittle, so we keep them few at the top. The shape optimizes for fast feedback and reliability.

---

## 3. Types of Tests (clear definitions + examples)

| Type | What it checks | Example from Om's work |
|------|----------------|------------------------|
| **Unit** | One method/class in **isolation** | `calculateStockAfterDispatch()` returns correct number |
| **Integration** | Two+ components working **together** | Service saves an order, real PostgreSQL stores it |
| **Functional** | A feature meets the **requirement** (behavior, not internals) | "Creating a shipment reduces inventory" works end-to-end in the service layer |
| **E2E (End-to-End)** | The **whole system** as a user uses it | Log in → create order → see it in the dashboard (via browser) |
| **Regression** | Old bugs **stay fixed**, old features still work | After a code change, re-run all tests to ensure nothing broke |
| **Smoke** | The app **starts and basic things work** | App boots, `/health` returns 200, DB connects |

Quick definitions:

- **Unit test** — Tests a single "unit" (usually one method) with everything else faked/mocked. *"Does this gear turn correctly?"*
- **Integration test** — Tests that real units connect properly. *"Do the gears mesh?"*
- **Functional test** — Tests *what* the system does (a requirement), not *how*. Black-box.
- **E2E test** — Simulates a real user across the full stack (UI → API → DB). *"Does the whole machine run?"*
- **Regression test** — Not a new kind of test really; it's *re-running* tests after changes to catch newly-introduced breaks. "Did my change *regress* (go backward)?"
- **Smoke test** — A quick sanity check after deploy. Named after hardware: "plug it in — does smoke come out?"

---

## 4. Unit Testing in Java with JUnit 5 ⭐

**JUnit 5** is the standard testing framework for Java. Here's the anatomy.

### The AAA Pattern (Arrange–Act–Assert)
Every good test has three clear sections:

```
Arrange  →  set up inputs and objects
Act      →  call the method you're testing
Assert   →  check the result is what you expected
```

### Basic structure

```java
import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;

class StockCalculatorTest {

    private StockCalculator calculator;

    @BeforeEach              // runs before EVERY test → fresh state
    void setUp() {
        calculator = new StockCalculator();
    }

    @Test                    // marks a method as a test
    void shouldReduceStockWhenDispatching() {
        // Arrange
        int currentStock = 100;
        int dispatched   = 30;

        // Act
        int result = calculator.afterDispatch(currentStock, dispatched);

        // Assert
        assertEquals(70, result, "Stock should drop by dispatched amount");
    }

    @Test
    void shouldThrowWhenDispatchingMoreThanAvailable() {
        assertThrows(IllegalArgumentException.class,
            () -> calculator.afterDispatch(10, 50));
    }
}
```

### Common annotations

| Annotation | Meaning |
|-----------|---------|
| `@Test` | This method is a test |
| `@BeforeEach` | Run before each test (fresh setup) |
| `@AfterEach` | Run after each test (cleanup) |
| `@BeforeAll` | Run once before all tests (must be `static`) |
| `@AfterAll` | Run once after all tests |
| `@Disabled` | Skip this test |
| `@DisplayName("...")` | Friendly name in the report |

### Common assertions

```java
assertEquals(expected, actual);        // values match
assertTrue(condition);                 // is true
assertFalse(condition);                // is false
assertNull(obj);   assertNotNull(obj); // null checks
assertThrows(Exception.class, () -> ...); // expects an exception
assertAll(...);                        // group many asserts, report all failures
```

**Why `@BeforeEach`?** Tests must be *independent*. If test A leaves a dirty object and test B uses it, your tests become order-dependent and unreliable. `@BeforeEach` rebuilds a clean object every time.

---

## 5. Mockito & Mocking ⭐

### The problem mocks solve
Say you're unit-testing an `OrderService`. It calls a `OrderRepository` that talks to PostgreSQL. If your "unit" test hits the real DB, it's:
- **Slow** (network + disk),
- **Fragile** (needs a running DB),
- **Not a unit test** (you're testing the DB too!).

You want to test **only** the service logic. So you replace the repository with a **fake stand-in** — a **mock**.

```
Without mock:   OrderService → Repository → PostgreSQL  (slow, real)

With mock:      OrderService → [Mock Repository]        (fast, fake)
                                  ↑ you control what it returns
```

**Analogy:** Testing a car's stereo? You don't need a real engine running — you just need *power* coming in. A mock is a battery that pretends to be the engine.

### Mockito basics

```java
import org.mockito.*;
import static org.mockito.Mockito.*;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock                          // fake repository
    private OrderRepository repo;

    @InjectMocks                   // real service, with the mock injected
    private OrderService service;

    @Test
    void shouldReturnOrderById() {
        // Arrange — tell the mock what to return ("stubbing")
        Order fake = new Order(1L, "Paracetamol", 50);
        when(repo.findById(1L)).thenReturn(Optional.of(fake));

        // Act
        Order result = service.getOrder(1L);

        // Assert
        assertEquals("Paracetamol", result.getProductName());

        // Verify the mock was actually called (behavior check)
        verify(repo).findById(1L);
    }
}
```

Key Mockito tools:
- `when(mock.method()).thenReturn(value)` → **stub** a return value.
- `when(...).thenThrow(...)` → make it throw.
- `verify(mock).method()` → assert the method **was called** (and how many times: `verify(mock, times(2))...`).
- `@Mock` → create a mock. `@InjectMocks` → put mocks into the class under test.

### Mock vs Stub vs Spy vs Fake

These words confuse everyone. Here's the simple version:

| Term | What it is | Use when |
|------|-----------|----------|
| **Stub** | Returns canned answers, no logic | You just need a method to give back a value |
| **Mock** | A stub that *also records calls*, so you can `verify()` behavior | You care **how** the code interacted with a dependency |
| **Spy** | Wraps a **real** object; real methods run unless you override some | You want mostly-real behavior, faking just one method |
| **Fake** | A real, lightweight working implementation | e.g. an in-memory list instead of a real DB |

```java
// Spy example: real object, but override one method
List<String> spyList = spy(new ArrayList<>());
spyList.add("real");                  // really adds
when(spyList.size()).thenReturn(100); // but lies about size
```

🎤 **Q: Mock vs stub?**
A stub gives canned return values (state). A mock additionally lets you verify *interactions* (behavior — "was this method called with these args?"). In Mockito the same object often does both.

---

## 6. Testing a Spring Boot App (brief)

Spring gives focused test "slices" so you don't always boot the whole app.

| Annotation | Loads | Use for |
|-----------|-------|---------|
| `@SpringBootTest` | The **whole** application context | Full integration tests |
| `@WebMvcTest(XController.class)` | Just the **web/controller** layer | Test controllers + JSON, with mocked services |
| `@DataJpaTest` | Just the **JPA/repository** layer (uses in-memory or test DB) | Test queries/repositories |

### Controller test with MockMvc
`MockMvc` lets you fire fake HTTP requests without a real server.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired private MockMvc mockMvc;
    @MockBean  private OrderService service;   // mock the service layer

    @Test
    void shouldReturnOrderJson() throws Exception {
        when(service.getOrder(1L))
            .thenReturn(new Order(1L, "Aspirin", 20));

        mockMvc.perform(get("/orders/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.productName").value("Aspirin"));
    }
}
```

### Repository test with @DataJpaTest

```java
@DataJpaTest
class OrderRepositoryTest {
    @Autowired private OrderRepository repo;

    @Test
    void shouldFindByProductName() {
        repo.save(new Order(null, "Ibuprofen", 10));
        var found = repo.findByProductName("Ibuprofen");
        assertFalse(found.isEmpty());
    }
}
```

**Tip for Om:** In your DMS/WMS/TMS backends, use `@WebMvcTest` for controllers (fast, mock the service), `@DataJpaTest` for custom queries, and a few `@SpringBootTest` integration tests for critical flows like "dispatch reduces stock end-to-end."

---

## 7. TDD — Test-Driven Development

TDD means you write the **test first**, then the code. It runs in a tight loop:

```
   ┌─────────────────────────────────────┐
   │                                     │
   ▼                                     │
 RED  ───►  GREEN  ───►  REFACTOR  ──────┘
 (write a   (write just   (clean up code,
  failing    enough code   tests still
  test)      to pass)      pass)
```

1. **Red** — Write a test for behavior that doesn't exist yet. It fails (red). Good — it proves the test works.
2. **Green** — Write the *simplest* code to make it pass. Don't over-engineer.
3. **Refactor** — Now improve the code (naming, structure) knowing the test protects you.

**Why TDD helps:**
- Forces you to think about *what* the code should do before *how*.
- Guarantees every line is covered by a test.
- Leads to small, testable, well-designed units.

You don't have to do strict TDD always, but knowing it shows maturity in interviews.

---

## 8. Test Coverage — and Why 100% Isn't the Goal

**Coverage** = the % of your code lines/branches executed by tests. Tools: JaCoCo (Java), Istanbul/nyc (JS).

```
Coverage tells you what is NOT tested.
It does NOT tell you the tests are GOOD.
```

You can have 100% coverage with **zero assertions** — code runs but nothing is checked. That's useless. Conversely, chasing 100% means writing pointless tests for trivial getters.

**Sane target:** ~70–85% on meaningful logic. Cover the *important, risky, complex* code well; don't obsess over the last few percent. Coverage is a *guide*, not a *goal*.

🎤 **Q: Is 100% coverage the goal?**
No. Coverage measures lines executed, not correctness. High coverage with weak assertions proves nothing. Aim to cover important business logic thoroughly; 100% often wastes effort on trivial code.

---

## 9. Good Test Qualities — FIRST Principles

A good test is **FIRST**:

| Letter | Means | Why |
|--------|-------|-----|
| **F** — Fast | Runs in milliseconds | So you run them constantly |
| **I** — Isolated | Doesn't depend on other tests or order | Reliable, debuggable |
| **R** — Repeatable | Same result every run, any machine | No flakiness |
| **S** — Self-validating | Pass/fail automatically (asserts) | No manual checking |
| **T** — Timely | Written with (or before) the code | Tests stay relevant |

Other signs of a good test:
- **One reason to fail** — test one behavior per test.
- **Clear name** — `shouldThrowWhenStockNegative()` reads like a sentence.
- **No logic in tests** — no loops/ifs that could hide bugs in the test itself.

---

## 10. What to Test vs What Not to Test

**Do test:**
- Business logic (calculations, validations, state changes) — e.g. stock math, order rules.
- Edge cases (zero, negative, null, empty, max).
- Error paths (exceptions thrown correctly).
- Bug fixes (write a test that reproduces the bug first).

**Usually don't test:**
- Trivial getters/setters with no logic.
- Third-party libraries (trust they tested themselves).
- The framework itself (Spring, Hibernate).
- Auto-generated code.

**Rule of thumb:** Test *your* logic and *your* decisions, not other people's code.

---

## 11. Frontend Testing (for Om's React work)

For **postER (MERN)** and **retroUI**, the standard combo is **Jest** (test runner/assertions) + **React Testing Library** (RTL).

Philosophy of RTL: *test what the user sees and does*, not internal state.

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import LoginButton from './LoginButton';

test('shows welcome after clicking login', async () => {
  render(<LoginButton />);

  // Act like a user
  await userEvent.click(screen.getByRole('button', { name: /log in/i }));

  // Assert what the user sees
  expect(screen.getByText(/welcome/i)).toBeInTheDocument();
});
```

Backend (Node/Express) testing: **Jest + Supertest** to hit routes:

```js
const request = require('supertest');
test('GET /posts returns 200', async () => {
  const res = await request(app).get('/posts');
  expect(res.statusCode).toBe(200);
});
```

Key idea (same as Java): mock external dependencies (DB, APIs) so unit tests stay fast and isolated. In Jest, `jest.fn()` and `jest.mock()` are your mock tools.

---

## 12. How to Answer "How Do You Test Your Code?" 🎤⭐

Give a structured, real answer. A great template:

> "I follow the testing pyramid — mostly **unit tests** with JUnit 5 and Mockito to test business logic in isolation, mocking dependencies like repositories so tests are fast. For the data layer I use `@DataJpaTest`, and for controllers `@WebMvcTest` with MockMvc. I add a smaller set of **integration tests** with `@SpringBootTest` for critical end-to-end flows — like, in my WMS, that dispatching an order actually reduces stock in the database. I use the **AAA pattern**, aim for meaningful coverage rather than 100%, and when I fix a bug I write a failing test first to make sure it stays fixed. On the React side I use Jest and React Testing Library, testing behavior from the user's perspective."

Why this works: it shows the **pyramid**, **real tools**, a **concrete example from your work**, and **good habits** (AAA, regression test on bug fix, coverage judgment).

---

## ⚡ Rapid-Fire Q&A

1. **Q: Why test at all?** A: Catch bugs early (cheaper), enable safe refactoring, and document behavior.
2. **Q: What's the testing pyramid?** A: Many fast unit tests at the base, fewer integration tests, very few slow E2E tests at the top.
3. **Q: Why more unit tests than E2E?** A: Unit tests are fast, cheap, and pinpoint failures; E2E are slow and flaky.
4. **Q: What's a unit test?** A: Tests one method/class in isolation, dependencies mocked.
5. **Q: Unit vs integration test?** A: Unit = one piece alone; integration = pieces working together (e.g. with a real DB).
6. **Q: What is a smoke test?** A: A quick post-deploy sanity check that the app starts and basics work.
7. **Q: What is regression testing?** A: Re-running tests after changes to ensure nothing previously working broke.
8. **Q: What is the AAA pattern?** A: Arrange (setup), Act (call), Assert (check).
9. **Q: What does `@BeforeEach` do?** A: Runs before each test to give a fresh, isolated state.
10. **Q: Why use a mock?** A: To isolate the unit under test from slow/real dependencies like the DB.
11. **Q: Mock vs stub?** A: Stub = canned return values; mock = also verifies interactions (was it called?).
12. **Q: What's a spy?** A: A wrapper around a real object where you can override just some methods.
13. **Q: What's a fake?** A: A lightweight real implementation, e.g. an in-memory DB.
14. **Q: `when().thenReturn()` does what?** A: Stubs a mock to return a fixed value for a call.
15. **Q: What does `verify()` do?** A: Asserts a mock method was called (and how many times).
16. **Q: `@WebMvcTest` vs `@DataJpaTest` vs `@SpringBootTest`?** A: Web layer only / JPA layer only / whole app context.
17. **Q: What is MockMvc?** A: Lets you fire fake HTTP requests to controllers without a real server.
18. **Q: What is TDD?** A: Write a failing test, write minimal code to pass, then refactor — red, green, refactor.
19. **Q: Is 100% coverage the goal?** A: No — coverage shows what ran, not correctness. Cover important logic well.
20. **Q: What does FIRST stand for?** A: Fast, Isolated, Repeatable, Self-validating, Timely.
21. **Q: What's a flaky test?** A: One that passes/fails randomly without code changes — usually timing or shared state.
22. **Q: Should you test getters/setters?** A: No, not if they have no logic.
23. **Q: What tools test React?** A: Jest + React Testing Library (test user behavior, not internals).
24. **Q: How do you test an Express route?** A: Jest + Supertest to send requests and assert responses.
25. **Q: First thing you do when you get a bug?** A: Write a failing test that reproduces it, then fix until green.
