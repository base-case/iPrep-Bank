# Spring Boot & Spring Security — Deep Interview Prep

> Om's strongest area. You built pharma DMS/WMS/TMS with **Spring Boot + Spring Security + JWT + RBAC** over PostgreSQL, secured REST APIs, and optimized DB queries with pagination. Interviewers **will** drill into how your auth actually works — this file gives you the full mental model and the exact words to say.

---

## 1. Spring vs Spring Boot ⭐

**Spring Framework** is a large ecosystem providing IoC/DI, AOP, transactions, MVC, data access, etc. Powerful but needs lots of manual configuration (XML or Java config, wiring beans, choosing servers).

**Spring Boot** sits **on top of** Spring and removes the boilerplate:

| Problem (plain Spring) | Spring Boot solution |
|---|---|
| Manual bean/XML config | **Auto-configuration** (configures beans based on classpath) |
| Picking & wiring dependencies | **Starters** (curated dependency bundles) |
| Deploying a WAR to external Tomcat | **Embedded server** (run a fat JAR with `java -jar`) |
| No production tooling | **Actuator** (health, metrics, info endpoints) |
| Hard to tune | **`application.properties`/`yml`** externalized config |

🎤 **One-liner:** *"Spring Boot is opinionated Spring — it auto-configures sensible defaults, bundles dependencies via starters, and embeds a server so I can build production-ready apps fast with minimal config."*

> Spring Boot is **not** a separate framework or a replacement — it's a convenience layer over Spring.

---

## 2. IoC & Dependency Injection ⭐⭐

**Inversion of Control (IoC):** instead of *your code* creating its dependencies (`new`), you hand control to the **Spring container**, which creates and supplies them. The flow of control is *inverted*.

**Dependency Injection (DI):** the concrete technique — the container *injects* a bean's collaborators rather than the bean constructing them.

**Why?** Loose coupling, testability (inject mocks), single place to manage object graphs.

### Three injection styles

```java
// 1. CONSTRUCTOR injection (PREFERRED)
@Service
public class ShipmentService {
    private final ShipmentRepository repo;
    public ShipmentService(ShipmentRepository repo) {   // injected via constructor
        this.repo = repo;
    }
}

// 2. SETTER injection
@Service
public class ReportService {
    private MailClient mail;
    @Autowired public void setMail(MailClient mail) { this.mail = mail; }
}

// 3. FIELD injection (discouraged)
@Service
public class AuditService {
    @Autowired private AuditRepository repo;  // hard to test, hides dependencies
}
```

### Why constructor injection is preferred ⭐ (very common follow-up)

1. **Immutability** — fields can be `final`; the object is fully initialized once built.
2. **Mandatory dependencies are explicit** — you can't construct the object without them; no half-built beans.
3. **Easy unit testing** — just `new ShipmentService(mockRepo)`, no Spring/reflection needed.
4. **Fails fast on missing/circular deps** — at construction, not later via NPE.
5. **No `@Autowired` needed** — since Spring 4.3, a single constructor is auto-wired.

🎤 **"Field vs constructor injection?"** — Field injection hides dependencies, can't be `final`, needs reflection to test, and lets you build objects in an invalid state. Constructor injection avoids all of that. *Use constructor injection.*

---

## 3. Bean Lifecycle & Scopes ⭐

A **bean** is just an object the Spring container manages.

### Lifecycle (diagram)

```
   container starts
        |
   1. Instantiate bean (call constructor)
        |
   2. Populate properties / inject dependencies
        |
   3. Aware callbacks (BeanNameAware, ApplicationContextAware...)
        |
   4. @PostConstruct  /  InitializingBean.afterPropertiesSet()
        |              (init logic: open pools, warm caches)
        v
   ====> BEAN IS READY (in use) <====
        |
   ...application runs...
        |
   5. @PreDestroy / DisposableBean.destroy()
        |              (cleanup: close connections)
        v
   container shuts down
```

```java
@Component
public class CacheWarmer {
    @PostConstruct public void init()    { /* preload reference data */ }
    @PreDestroy   public void cleanup()  { /* flush / close */ }
}
```

### Scopes

| Scope | Meaning |
|---|---|
| **singleton** (default) | **one** instance per Spring container, shared everywhere |
| **prototype** | a new instance every time it's requested |
| **request** | one per HTTP request (web) |
| **session** | one per HTTP session (web) |
| **application** | one per ServletContext |

🎤 **Why is singleton the default?** Most beans (services, repositories, controllers) are **stateless** — they hold no per-request data, only collaborators. One shared, thread-safe instance is memory-efficient and fast. *Caveat:* because it's shared across threads, **don't store mutable request state in a singleton bean's fields** — keep state in method parameters/local variables. This is exactly why your `ShipmentService` holds only the repo (a dependency), not per-request data.

---

## 4. Stereotype annotations

All are specializations of `@Component` (so component-scanning picks them up). They differ in *intent* and a bit of behavior:

| Annotation | Layer / purpose |
|---|---|
| `@Component` | generic Spring-managed bean |
| `@Service` | business/service layer (semantic marker) |
| `@Repository` | data-access layer — **also translates DB exceptions** into Spring's `DataAccessException` |
| `@Controller` | web MVC controller (returns views) |
| `@RestController` | `@Controller` + `@ResponseBody` — returns data (JSON), for REST APIs |

🎤 **`@Controller` vs `@RestController`?** `@RestController` = `@Controller + @ResponseBody`, so every method returns the body serialized to JSON instead of resolving a view name. You used `@RestController` for your REST APIs.

🎤 **Why `@Repository` if it's just a Component?** It adds **exception translation** — JPA/JDBC vendor exceptions become Spring's consistent `DataAccessException` hierarchy.

---

## 5. @Autowired, @Qualifier, @Primary

- **`@Autowired`** — inject a bean by type.
- Problem: **two beans of the same type** → `NoUniqueBeanDefinitionException`. Resolve with:
  - **`@Qualifier("beanName")`** — pick a specific one.
  - **`@Primary`** — mark one as the default winner.

```java
public interface NotificationChannel { void send(String msg); }

@Service @Primary class EmailChannel implements NotificationChannel { ... }
@Service @Qualifier("sms") class SmsChannel implements NotificationChannel { ... }

@Service
class AlertService {
    private final NotificationChannel channel;
    AlertService(@Qualifier("sms") NotificationChannel channel) { // explicit pick
        this.channel = channel;
    }
}
```

---

## 6. Auto-configuration & Starters ⭐

**Starters** are dependency descriptors that pull in a curated, version-aligned set of libraries:
- `spring-boot-starter-web` → Spring MVC + embedded Tomcat + Jackson.
- `spring-boot-starter-data-jpa` → Hibernate + Spring Data JPA + transaction mgmt.
- `spring-boot-starter-security` → Spring Security.

**Auto-configuration:** `@SpringBootApplication` enables `@EnableAutoConfiguration`. Spring Boot inspects the **classpath** and **existing beans** and conditionally configures things via `@Conditional` annotations:

```
@SpringBootApplication =
    @Configuration         (this class can define beans)
  + @EnableAutoConfiguration (auto-configure based on classpath)
  + @ComponentScan         (scan this package + subpackages for stereotypes)
```

Example: if `DataSource` + JPA are on the classpath and you set a DB URL, Boot auto-configures a `DataSource`, `EntityManagerFactory`, and `TransactionManager`. If you define your *own* bean, Boot **backs off** (`@ConditionalOnMissingBean`) — your config wins.

🎤 **"How does auto-config know what to configure?"** — `@Conditional` checks: `@ConditionalOnClass` (is X on classpath?), `@ConditionalOnMissingBean` (did you already define it?), `@ConditionalOnProperty`, etc.

---

## 7. application.properties / yml & Profiles

Externalized config — no recompile to change behavior across environments:

```yaml
# application.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/wms
    username: ${DB_USER}        # from env var
  jpa:
    hibernate.ddl-auto: validate
    show-sql: false
app:
  jwt:
    secret: ${JWT_SECRET}
    access-expiry-ms: 900000    # 15 min
```

**Profiles** — environment-specific config:
- Files: `application-dev.yml`, `application-prod.yml`.
- Activate: `spring.profiles.active=prod` (or env var / CLI).
- `@Profile("dev")` on a bean → only created in that profile.

Inject values: `@Value("${app.jwt.secret}")` or, better, a typed `@ConfigurationProperties("app.jwt")` POJO.

---

## 8. Building REST APIs ⭐

```java
@RestController
@RequestMapping("/api/v1/shipments")
public class ShipmentController {

    private final ShipmentService service;
    public ShipmentController(ShipmentService service) { this.service = service; }

    @GetMapping("/{id}")                                  // GET /api/v1/shipments/42
    public ResponseEntity<ShipmentDto> get(@PathVariable Long id) {
        return ResponseEntity.ok(service.findById(id));  // 200
    }

    @GetMapping                                           // GET ...?status=ACTIVE&page=0
    public Page<ShipmentDto> list(@RequestParam(defaultValue = "ALL") String status,
                                  Pageable pageable) {
        return service.search(status, pageable);
    }

    @PostMapping                                          // POST /api/v1/shipments
    public ResponseEntity<ShipmentDto> create(@Valid @RequestBody CreateShipmentReq req) {
        ShipmentDto created = service.create(req);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);  // 201
    }

    @PutMapping("/{id}")
    public ShipmentDto update(@PathVariable Long id, @Valid @RequestBody UpdateReq req) {
        return service.update(id, req);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();        // 204
    }
}
```

| Annotation | Purpose |
|---|---|
| `@RequestMapping` | base path / generic mapping (method-agnostic) |
| `@GetMapping`/`@PostMapping`/... | HTTP-verb-specific shortcuts |
| `@PathVariable` | bind a URL path segment (`/{id}`) |
| `@RequestParam` | bind a query parameter (`?status=`) |
| `@RequestBody` | deserialize JSON request body → object |
| `ResponseEntity<T>` | full control of status + headers + body |

**HTTP status codes to know:** 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized (not authenticated), 403 Forbidden (authenticated but no permission), 404 Not Found, 409 Conflict, 500 Internal Server Error.

🎤 **401 vs 403?** 401 = *who are you?* (no/invalid credentials). 403 = *I know who you are, but you're not allowed* (RBAC denies). You'll hit 403 when a user lacks the required role in your pharma data endpoints.

---

## 9. Exception Handling — @ControllerAdvice ⭐

Centralize error handling so controllers stay clean and responses are consistent:

```java
@RestControllerAdvice                 // = @ControllerAdvice + @ResponseBody
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> notFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                             .body(new ApiError("NOT_FOUND", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)  // @Valid failures
    public ResponseEntity<ApiError> invalid(MethodArgumentNotValidException ex) {
        String msg = ex.getBindingResult().getFieldErrors().stream()
            .map(f -> f.getField() + ": " + f.getDefaultMessage())
            .collect(Collectors.joining(", "));
        return ResponseEntity.badRequest().body(new ApiError("VALIDATION", msg));
    }

    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ApiError> denied(AccessDeniedException ex) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
                             .body(new ApiError("FORBIDDEN", "Not allowed"));
    }
}
```

- `@ExceptionHandler` on a method maps an exception type → response.
- `@ControllerAdvice` makes it apply **globally** across all controllers.
- Never leak stack traces / DB details to clients (security) — return clean `ApiError` DTOs.

---

## 10. Validation — @Valid & Bean Validation

```java
public record CreateShipmentReq(
    @NotBlank String trackingNo,
    @NotNull @Positive Integer weightKg,
    @Email String contactEmail,
    @Size(max = 500) String notes
) {}
```

- `@Valid` on the `@RequestBody` triggers validation **before** your method runs.
- A failure throws `MethodArgumentNotValidException` → handled in your `@ControllerAdvice` → **400**.
- Common constraints: `@NotNull`, `@NotBlank`, `@Size`, `@Min/@Max`, `@Positive`, `@Email`, `@Pattern`.
- Validate at the boundary so bad data never reaches your service/DB — important for pharma data integrity.

---

## 11. Spring Data JPA ⭐⭐

### JPA vs Hibernate

- **JPA** is a *specification* (interfaces/annotations: `@Entity`, `EntityManager`).
- **Hibernate** is the most common *implementation* of JPA (the default in Spring Boot).
- **Spring Data JPA** sits *above* JPA — generates repository implementations for you so you write interfaces, not boilerplate DAOs.

```
Your code -> Spring Data JPA -> JPA (spec) -> Hibernate (impl) -> JDBC -> PostgreSQL
```

### Entity mapping

```java
@Entity
@Table(name = "shipments")
public class Shipment {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String trackingNo;

    @Enumerated(EnumType.STRING)
    private Status status;

    @ManyToOne(fetch = FetchType.LAZY)        // many shipments -> one warehouse
    @JoinColumn(name = "warehouse_id")
    private Warehouse warehouse;

    @OneToMany(mappedBy = "shipment", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<ShipmentItem> items = new ArrayList<>();
}
```

### Repositories

```java
public interface ShipmentRepository extends JpaRepository<Shipment, Long> {
    // derived query — Spring generates SQL from the method name
    List<Shipment> findByStatus(Status status);
    Optional<Shipment> findByTrackingNo(String trackingNo);

    // pagination built in
    Page<Shipment> findByStatus(Status status, Pageable pageable);

    // custom JPQL
    @Query("SELECT s FROM Shipment s WHERE s.warehouse.id = :wid AND s.status = :st")
    List<Shipment> active(@Param("wid") Long warehouseId, @Param("st") Status st);
}
```

`JpaRepository` gives you `save`, `findById`, `findAll`, `delete`, `count`, pagination, sorting — for free.

### Relationships & fetch types

- `@OneToMany`, `@ManyToOne`, `@OneToOne`, `@ManyToMany`.
- **LAZY** (default for `*ToMany`) — load the association only when accessed.
- **EAGER** (default for `*ToOne`) — load it immediately with the parent.
- **Best practice:** make associations **LAZY** and fetch what you need explicitly. EAGER everywhere causes huge unintended joins.

### N+1 problem & fix ⭐ (favorite interviewer trap)

**The problem:** you load N shipments, then accessing each one's `items` (lazy) fires **one extra query per shipment** → 1 + N queries.

```java
List<Shipment> shipments = repo.findAll();          // 1 query
for (Shipment s : shipments)
    s.getItems().size();                            // N more queries! (N+1)
```

**Fixes:**
1. **JOIN FETCH** — load the association in one query:
   ```java
   @Query("SELECT DISTINCT s FROM Shipment s JOIN FETCH s.items WHERE s.status = :st")
   List<Shipment> withItems(@Param("st") Status st);
   ```
2. **`@EntityGraph`** on the repo method — declarative fetch.
3. **Batch fetching** — `@BatchSize` / `hibernate.default_batch_fetch_size` to fetch lazy collections in batches (turns N into N/batchSize).

🎤 *Say this:* "I watched for N+1 when listing entities with child collections — I'd use a `JOIN FETCH` or `@EntityGraph` to collapse it into one query, and I verified with SQL logging."

### Pagination with Pageable ⭐ (tie directly to your work)

You implemented pagination + query optimization for confidential pharma data. The clean Spring way:

```java
// Controller: Spring binds ?page=0&size=20&sort=eta,desc automatically
@GetMapping
public Page<ShipmentDto> list(@RequestParam Status status, Pageable pageable) {
    return service.search(status, pageable);
}

// Service / repo
Page<Shipment> page = repo.findByStatus(status, pageable);
// page.getContent(), getTotalElements(), getTotalPages(), getNumber()
```

**Why this matters (your query-optimization angle):**
- It translates to SQL `LIMIT`/`OFFSET` — the DB returns only the page, not the whole table. Never load everything into memory and slice in Java.
- A `Page` also runs a `COUNT` query for total pages; if you don't need totals, return a **`Slice`** (no count query — cheaper).
- For **large offsets**, `OFFSET` gets slow (DB still scans skipped rows) — **keyset / cursor pagination** (`WHERE id > :lastSeenId ORDER BY id LIMIT n`) scales better. Good thing to mention as an optimization.
- Always pair pagination with an **index** on the sort/filter columns (e.g. index on `status`, `eta`) — that's the real query optimization.

### Transactions — @Transactional & propagation ⭐

`@Transactional` wraps a method in a DB transaction: **commit** on normal return, **rollback** on a `RuntimeException`.

```java
@Service
public class TransferService {
    @Transactional   // both updates commit together, or neither does
    public void transfer(Long fromId, Long toId, int qty) {
        inventory.decrement(fromId, qty);
        inventory.increment(toId, qty);     // if this throws, the first rolls back
    }
}
```

- By default rolls back on **unchecked** exceptions only; use `rollbackFor = Exception.class` for checked ones.
- Implemented via an **AOP proxy** — so a `@Transactional` method called *from within the same class* (self-invocation) **bypasses the proxy** and the transaction won't apply. Common gotcha.
- **Propagation** (how a method joins an existing transaction):
  - `REQUIRED` (default) — join the current tx, or start one.
  - `REQUIRES_NEW` — always start a new, independent tx (suspends the outer).
  - `SUPPORTS`, `MANDATORY`, `NEVER`, `NESTED`.
- **Isolation** levels control dirty/non-repeatable/phantom reads (`READ_COMMITTED` default on PostgreSQL).

🎤 **"Why didn't my @Transactional work?"** — Usually **self-invocation** (calling it from the same bean, bypassing the proxy) or the method isn't `public`, or the exception was checked.

---

## 12. Spring Security — Deep ⭐⭐⭐

### Authentication vs Authorization

- **Authentication (AuthN)** — *who are you?* Verify identity (username/password, JWT).
- **Authorization (AuthZ)** — *what are you allowed to do?* Check roles/permissions (your RBAC).

### The Security Filter Chain ⭐⭐

Spring Security is fundamentally a **chain of servlet filters** in front of your controllers. Every request passes through it **before** reaching your code.

```
   HTTP request
        |
        v
 +----------------------------------------------------------+
 |  Servlet container (Tomcat)                              |
 |                                                          |
 |   DelegatingFilterProxy -> FilterChainProxy             |
 |        |                                                 |
 |        v   ===== Spring Security Filter Chain =====      |
 |   +--------------------------------------------------+   |
 |   | SecurityContextPersistenceFilter                 |   |
 |   | CorsFilter                                       |   |
 |   | CsrfFilter                                       |   |
 |   | [ JwtAuthenticationFilter ]  <-- YOUR custom one |   |
 |   | UsernamePasswordAuthenticationFilter (form login)|   |
 |   | ... BearerTokenAuthenticationFilter ...          |   |
 |   | ExceptionTranslationFilter                       |   |
 |   | AuthorizationFilter (was FilterSecurityIntercep.)|   |
 |   +--------------------------------------------------+   |
 |        |                                                 |
 |        v  (only if authenticated + authorized)          |
 |   DispatcherServlet -> your @RestController             |
 +----------------------------------------------------------+
```

Key idea: by the time the request reaches your controller, Security has either **authenticated** the user (and stored an `Authentication` in the `SecurityContext`) or **rejected** it (401/403). Authorization is enforced by the last filter (`AuthorizationFilter`).

### Core components

| Component | Role |
|---|---|
| `SecurityFilterChain` | the configured chain of filters (you define it in a `@Bean`) |
| `AuthenticationManager` | orchestrates authentication; delegates to providers |
| `AuthenticationProvider` | actually verifies credentials (e.g. `DaoAuthenticationProvider`) |
| `UserDetailsService` | loads a user (by username) from your DB |
| `UserDetails` | the loaded user: username, hashed password, **authorities/roles** |
| `PasswordEncoder` | hashes & verifies passwords (**BCrypt**) |
| `SecurityContextHolder` | holds the current `Authentication` (thread-local) |

### UserDetailsService + PasswordEncoder

```java
@Service
public class AppUserDetailsService implements UserDetailsService {
    private final UserRepository users;
    public AppUserDetailsService(UserRepository users) { this.users = users; }

    @Override
    public UserDetails loadUserByUsername(String email) {
        AppUser u = users.findByEmail(email)
            .orElseThrow(() -> new UsernameNotFoundException(email));
        return User.withUsername(u.getEmail())
                   .password(u.getPasswordHash())          // BCrypt hash from DB
                   .authorities(u.getRoles().stream()      // ROLE_ADMIN, ROLE_PHARMACIST...
                        .map(r -> "ROLE_" + r.name())
                        .toArray(String[]::new))
                   .build();
    }
}

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();   // adaptive, salted, slow-by-design
}
```

**Why BCrypt?** It's a *slow*, *salted*, adaptive hash. Salt defeats rainbow tables; slowness defeats brute force; the work factor can increase as hardware improves. Never store plaintext or fast hashes (MD5/SHA-1) — critical for the confidential pharma user data you handled.

### Security config (modern, no JWT yet)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity        // enables @PreAuthorize
public class SecurityConfig {

    @Bean
    public SecurityFilterChain chain(HttpSecurity http,
                                     JwtAuthFilter jwtFilter) throws Exception {
        http
          .csrf(csrf -> csrf.disable())               // stateless REST -> CSRF off
          .cors(Customizer.withDefaults())
          .sessionManagement(s -> s.sessionCreationPolicy(STATELESS)) // no HTTP session
          .authorizeHttpRequests(auth -> auth
              .requestMatchers("/api/auth/**").permitAll()        // login/refresh open
              .requestMatchers("/api/admin/**").hasRole("ADMIN")  // RBAC
              .anyRequest().authenticated())
          .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }
}
```

---

## 13. JWT — End to End ⭐⭐⭐ (your exact setup — be ready to whiteboard this)

### What a JWT is

A **JSON Web Token** is a compact, signed, self-contained token: `header.payload.signature`, each part **Base64URL**-encoded, joined by dots.

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiJvbUBleC5jb20iLCJyb2xlcyI6WyJBRE1JTiJdfQ . 3xK9...sig
   ^ HEADER                ^ PAYLOAD (claims)                                  ^ SIGNATURE
```

- **Header** — algorithm + type, e.g. `{"alg":"HS256","typ":"JWT"}`.
- **Payload (claims)** — `sub` (subject/username), `roles`, `iat` (issued at), `exp` (expiry), and any custom claims. **Not encrypted — only Base64-encoded — so never put secrets/passwords in it.**
- **Signature** — `HMACSHA256(base64(header) + "." + base64(payload), secret)`. This proves the token wasn't tampered with and was issued by *you*. Change one byte of the payload and the signature no longer matches.

🎤 **"Is a JWT encrypted?"** — No, it's **signed**, not encrypted. Anyone can decode/read the payload; they just can't forge a valid signature without the secret. Use HTTPS so it isn't sniffed.

### Why stateless?

The server stores **no session**. All the info needed (user + roles + expiry) lives *inside* the token, verified by signature on each request. This scales horizontally — any server instance can validate the token; no shared session store needed. That's why the config uses `SessionCreationPolicy.STATELESS`.

### Full auth flow (login → protected request)

```
 ===================== 1) LOGIN (issue token) =====================
 Client                          Server (Spring Security)
   |  POST /api/auth/login            |
   |  { email, password }  --------->  |
   |                                   | AuthenticationManager.authenticate()
   |                                   |   -> UserDetailsService loads user
   |                                   |   -> BCrypt.matches(raw, hash) ?
   |                                   | OK -> build claims {sub, roles, exp}
   |                                   | sign with secret -> ACCESS + REFRESH JWT
   |  <-- 200 { accessToken,           |
   |           refreshToken }          |
   |                                   |
 (client stores tokens; sends access token on every call)

 ============ 2) PROTECTED REQUEST (validate token) ==============
 Client                          JwtAuthenticationFilter
   |  GET /api/shipments               |
   |  Authorization: Bearer <access>   |
   |  ------------------------------->  | extract token from header
   |                                   | verify signature + not expired
   |                                   | parse username + roles from claims
   |                                   | build UsernamePasswordAuthenticationToken
   |                                   | SecurityContextHolder.setAuthentication(..)
   |                                   |        |
   |                                   |        v  (now authenticated)
   |                                   | AuthorizationFilter checks roles (RBAC)
   |  <-- 200 data  (or 401/403) ------ |
```

### Where the JWT filter sits in the chain

Your `JwtAuthenticationFilter` (a `OncePerRequestFilter`) runs **early**, before `UsernamePasswordAuthenticationFilter`. If it finds and validates a `Bearer` token, it populates the `SecurityContext`; otherwise it just continues (and a later filter returns 401 for protected routes).

```java
public class JwtAuthFilter extends OncePerRequestFilter {
    private final JwtService jwt;
    private final UserDetailsService uds;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws Exception {
        String header = req.getHeader("Authorization");
        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            if (jwt.isValid(token)) {                          // signature + expiry
                String username = jwt.getSubject(token);
                UserDetails user = uds.loadUserByUsername(username);
                var auth = new UsernamePasswordAuthenticationToken(
                        user, null, user.getAuthorities());    // authorities = roles
                auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(req));
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        }
        chain.doFilter(req, res);   // always continue the chain
    }
}
```

### Issuing & validating the token

```java
@Service
public class JwtService {
    @Value("${app.jwt.secret}")      private String secret;
    @Value("${app.jwt.access-expiry-ms}") private long accessExpiry;

    public String generate(UserDetails user) {
        return Jwts.builder()
            .setSubject(user.getUsername())
            .claim("roles", user.getAuthorities().stream()
                                .map(GrantedAuthority::getAuthority).toList())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + accessExpiry))
            .signWith(Keys.hmacShaKeyFor(secret.getBytes()), SignatureAlgorithm.HS256)
            .compact();
    }

    public boolean isValid(String token) {
        try {
            Jwts.parserBuilder().setSigningKey(key()).build().parseClaimsJws(token);
            return true;                 // valid signature AND not expired
        } catch (JwtException e) {
            return false;                // tampered / expired / malformed
        }
    }
}
```

### Access token vs Refresh token ⭐

| | Access token | Refresh token |
|---|---|---|
| Lifetime | **short** (e.g. 15 min) | **long** (e.g. 7 days) |
| Sent on | every API request | only to `/api/auth/refresh` |
| Purpose | authorize API calls | mint a new access token without re-login |
| If stolen | limited damage (expires soon) | bigger risk → store securely, allow revocation |

**Why two tokens?** Short-lived access tokens limit the damage window if one leaks; the refresh token lets the user stay logged in without re-entering credentials. Refresh tokens are often stored server-side (or as a hashed record) so they can be **revoked** — the classic answer to *"JWTs can't be revoked"*: keep a refresh-token store / token blacklist.

🎤 **"JWT downside?"** — Can't easily revoke a still-valid access token (it's self-contained). Mitigations: short expiry + refresh tokens + a server-side blacklist/version counter.

---

## 14. RBAC — Role-Based Access Control ⭐ (your pharma data protection)

### Roles vs Authorities

- **Authority** — a granted permission string. In Spring Security a **role is just an authority with the `ROLE_` prefix**.
  - `hasRole("ADMIN")` checks the authority `ROLE_ADMIN`.
  - `hasAuthority("ROLE_ADMIN")` is the equivalent (no auto-prefix).
- A user has a set of authorities; endpoints/methods require specific ones.

### Two enforcement layers

**1. URL-based (in the security config)** — coarse-grained:
```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/admin/**").hasRole("ADMIN")
    .requestMatchers("/api/inventory/**").hasAnyRole("WAREHOUSE", "ADMIN")
    .anyRequest().authenticated())
```

**2. Method-level security (`@PreAuthorize`)** — fine-grained, where it matters:
```java
@Service
public class BatchRecordService {

    @PreAuthorize("hasRole('PHARMACIST')")
    public BatchRecord viewConfidential(Long id) { ... }

    @PreAuthorize("hasRole('ADMIN') or #ownerId == authentication.name")
    public void update(Long ownerId, UpdateReq req) { ... }   // owner-or-admin

    @PreAuthorize("hasAuthority('REPORT_EXPORT')")
    public byte[] exportAuditTrail() { ... }
}
```

- Enable with `@EnableMethodSecurity` (newer) / `@EnableGlobalMethodSecurity(prePostEnabled=true)` (older).
- `@PreAuthorize` runs **before** the method (via an AOP proxy) and can reference method args (`#id`) and `authentication`.
- `@PostAuthorize` checks **after** (e.g. filter on the returned object).
- A denied check throws `AccessDeniedException` → your handler returns **403**.

🎤 *Say this about your work:* "For confidential pharma records I layered RBAC: coarse URL rules in the `SecurityFilterChain` plus `@PreAuthorize` on sensitive service methods, so only the right roles (e.g. PHARMACIST/ADMIN) could read or export batch data. Roles came from the JWT claims, which the JWT filter loaded into the SecurityContext."

🎤 **"Role vs permission/authority?"** — A role is a coarse grouping (`ROLE_ADMIN`); authorities can be fine-grained permissions (`REPORT_EXPORT`). In Spring, role = authority with `ROLE_` prefix. Fine-grained authorities scale better than role explosion.

---

## 15. AOP — Aspect-Oriented Programming

Handles **cross-cutting concerns** (logging, security, transactions, auditing) that would otherwise be scattered across many methods.

| Term | Meaning |
|---|---|
| **Aspect** | a module of cross-cutting logic |
| **Advice** | the action (`@Before`, `@After`, `@Around`, `@AfterThrowing`) |
| **Join point** | a point where advice can run (a method call) |
| **Pointcut** | an expression selecting which join points |

```java
@Aspect @Component
public class AuditAspect {
    @Around("@annotation(Audited)")        // any method annotated @Audited
    public Object audit(ProceedingJoinPoint pjp) throws Throwable {
        long t = System.currentTimeMillis();
        Object result = pjp.proceed();     // run the actual method
        log.info("{} took {}ms", pjp.getSignature(), System.currentTimeMillis() - t);
        return result;
    }
}
```

**How it works:** Spring wraps your bean in a **proxy** (JDK dynamic proxy if it implements an interface, else CGLIB subclass). Calls go through the proxy, which runs the advice around the real method. **This is exactly why `@Transactional` and `@PreAuthorize` work** — and why **self-invocation bypasses them** (an internal call doesn't go through the proxy).

---

## 16. Filters vs Interceptors

Both run before/after your controller, but at different layers:

```
Request -> [ Servlet Filters ] -> DispatcherServlet -> [ HandlerInterceptors ] -> Controller
```

| | Filter | Interceptor |
|---|---|---|
| Layer | Servlet (before Spring MVC) | Spring MVC (inside DispatcherServlet) |
| Knows about | raw request/response | handler method, ModelAndView |
| API | `jakarta.servlet.Filter` | `HandlerInterceptor` (`preHandle`/`postHandle`) |
| Use for | security, CORS, logging raw traffic, **JWT auth** | app-level concerns needing handler context |

> Spring **Security** (and your JWT filter) operates as **filters** — it must run before MVC even chooses a controller.

---

## 17. CORS Configuration

CORS = browser rule that blocks cross-origin requests unless the server opts in. Your React frontend (different origin/port) calling the API needs CORS enabled:

```java
@Bean
public CorsConfigurationSource corsConfig() {
    CorsConfiguration c = new CorsConfiguration();
    c.setAllowedOrigins(List.of("https://wms.example.com"));
    c.setAllowedMethods(List.of("GET","POST","PUT","DELETE","OPTIONS"));
    c.setAllowedHeaders(List.of("Authorization","Content-Type"));
    c.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource src = new UrlBasedCorsConfigurationSource();
    src.registerCorsConfiguration("/**", c);
    return src;
}
```

- Wire it into Security with `.cors(Customizer.withDefaults())`.
- The browser sends a **preflight** `OPTIONS` request first for non-simple requests — make sure it isn't blocked by auth.
- CORS is a **browser** mechanism — it doesn't protect your server (a non-browser client ignores it); it protects users from malicious cross-site scripts.

---

## 18. Common Spring Interview Traps

- **Singleton beans holding mutable request state** → race conditions. Keep services stateless.
- **`@Transactional` self-invocation** → no transaction (proxy bypassed). Also must be `public`.
- **N+1 queries** → use JOIN FETCH / `@EntityGraph`.
- **EAGER fetching everywhere** → giant joins; prefer LAZY.
- **Forgetting `@EnableMethodSecurity`** → `@PreAuthorize` silently does nothing.
- **CSRF on stateless JWT APIs** → disable it (you're not using cookies/sessions); but DON'T disable it for cookie-session apps.
- **Putting secrets in the JWT payload** → it's only Base64, readable by anyone.
- **Returning entities directly** → leaks DB structure & causes lazy-loading serialization errors; map to DTOs.
- **field `@Autowired`** → use constructor injection.
- **Loading full tables then slicing in Java** → page in SQL with `Pageable`.

---

## ⚡ Rapid-Fire Q&A

1. **Spring vs Spring Boot?** Boot is opinionated Spring: auto-config + starters + embedded server, minimal setup.
2. **What is IoC?** The container, not your code, creates and wires objects — control is inverted.
3. **What is DI?** The container injects a bean's dependencies instead of the bean creating them.
4. **Best injection type?** Constructor — immutable (`final`), explicit, testable, fails fast.
5. **Why avoid field injection?** Hides dependencies, can't be final, needs reflection to test, allows invalid state.
6. **Default bean scope?** Singleton — one shared instance per container.
7. **Why singleton default?** Beans are usually stateless; sharing one is memory-efficient and fast.
8. **prototype scope?** New instance every request for the bean.
9. **@Controller vs @RestController?** RestController = Controller + @ResponseBody (returns JSON, not views).
10. **Why @Repository?** Marks DAO layer and translates DB exceptions to DataAccessException.
11. **@Qualifier vs @Primary?** Both resolve multiple candidates — Qualifier picks by name, Primary sets a default.
12. **What enables auto-config?** @EnableAutoConfiguration + @Conditional checks on classpath/beans.
13. **What is a starter?** A curated, version-aligned dependency bundle (e.g. starter-web).
14. **How to set up profiles?** application-{profile}.yml + spring.profiles.active; @Profile on beans.
15. **@PathVariable vs @RequestParam?** Path segment (/{id}) vs query param (?x=).
16. **@RequestBody?** Deserializes the JSON body into an object.
17. **401 vs 403?** 401 = not authenticated; 403 = authenticated but not authorized.
18. **@ControllerAdvice?** Global exception handling across all controllers via @ExceptionHandler.
19. **How does @Valid fail?** Throws MethodArgumentNotValidException → map to 400.
20. **JPA vs Hibernate?** JPA is the spec; Hibernate is the default implementation.
21. **What is Spring Data JPA?** Generates repository implementations from interfaces.
22. **LAZY vs EAGER?** Load association on access vs immediately with the parent.
23. **N+1 problem?** 1 query + N for lazy children; fix with JOIN FETCH / @EntityGraph / batch size.
24. **How to paginate?** Accept a Pageable, return Page; translates to SQL LIMIT/OFFSET.
25. **Page vs Slice?** Page runs a count query (total pages); Slice doesn't (cheaper).
26. **Why is large OFFSET slow?** DB still scans skipped rows; use keyset/cursor pagination.
27. **@Transactional rollback default?** Rolls back on unchecked exceptions; add rollbackFor for checked.
28. **Why did @Transactional not apply?** Self-invocation bypasses the proxy, or method not public.
29. **REQUIRED vs REQUIRES_NEW?** Join existing tx vs always start a new independent one.
30. **AuthN vs AuthZ?** Who you are vs what you're allowed to do.
31. **What is the security filter chain?** Ordered servlet filters that authenticate/authorize before your controller.
32. **Role of UserDetailsService?** Loads a user (username, hash, authorities) from your DB.
33. **Why BCrypt?** Salted, slow, adaptive hash — defeats rainbow tables and brute force.
34. **What is a JWT?** Signed token: header.payload.signature, Base64URL-encoded.
35. **Is a JWT encrypted?** No — signed only; payload is readable, just not forgeable.
36. **Where does the JWT filter sit?** Early (OncePerRequestFilter), before UsernamePasswordAuthenticationFilter; populates SecurityContext.
37. **Why stateless sessions?** All info is in the token; no server session → scales horizontally.
38. **Access vs refresh token?** Short-lived for API calls vs long-lived to mint new access tokens.
39. **JWT downside?** Hard to revoke a live token; mitigate with short expiry + refresh + blacklist.
40. **Role vs authority?** Role = authority with ROLE_ prefix; authorities can be fine-grained permissions.
41. **How to protect a method by role?** @PreAuthorize("hasRole('ADMIN')") with @EnableMethodSecurity.
42. **What makes @PreAuthorize/@Transactional work?** AOP proxies wrapping the bean.
43. **Filter vs interceptor?** Filter = servlet layer (raw req); interceptor = MVC layer (handler context).
44. **Why disable CSRF for JWT APIs?** Stateless, no cookies/session — CSRF doesn't apply; keep it for cookie-session apps.
45. **What is CORS?** Browser cross-origin policy; server opts in via allowed origins/methods/headers.
46. **Why return DTOs not entities?** Avoid leaking schema and lazy-loading serialization errors.
