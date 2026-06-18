# 🌐 Computer Networks — Interview Prep

> Theory prep for Om Patel. Tied to your full-stack work (REST APIs, JWT auth, CORS) where useful.

---

## 1. OSI Model vs TCP/IP Model

The **OSI model** is a 7-layer conceptual framework for how data moves across a network. The **TCP/IP model** is the practical 4-layer model the internet actually uses. Each layer adds its own "envelope" (header) around the data — like nesting boxes.

```
   OSI (7 layers)              TCP/IP (4)        Example for a web request
 ┌───────────────────┐     ┌──────────────┐
 │ 7 Application      │ ┐   │ Application  │   HTTP / DNS / TLS — your REST API call
 │ 6 Presentation     │ ├──►│              │   encryption (TLS), JSON formatting
 │ 5 Session         │ ┘   │              │   keeps the conversation/session
 ├───────────────────┤     ├──────────────┤
 │ 4 Transport       │ ───►│ Transport    │   TCP/UDP — ports, reliability (segments)
 ├───────────────────┤     ├──────────────┤
 │ 3 Network         │ ───►│ Internet     │   IP — addressing & routing (packets)
 ├───────────────────┤     ├──────────────┤
 │ 2 Data Link       │ ┐   │ Network      │   MAC, Ethernet, switches (frames)
 │ 1 Physical        │ ┘──►│ Access       │   cables, Wi-Fi, bits on the wire
 └───────────────────┘     └──────────────┘
```

| Layer | Job | Unit | Examples |
|-------|-----|------|----------|
| Application | App-level protocols | Data | HTTP, DNS, FTP, SMTP |
| Presentation | Encrypt/format/translate | Data | TLS/SSL, JPEG, JSON |
| Session | Open/maintain/close sessions | Data | session mgmt |
| Transport | End-to-end delivery, ports | Segment | TCP, UDP |
| Network | Logical addressing & routing | Packet | IP, ICMP, routers |
| Data Link | Node-to-node, MAC addresses | Frame | Ethernet, switches |
| Physical | Raw bits over medium | Bits | cables, Wi-Fi radio |

> Mnemonic (top→bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

🎤 **Q: OSI vs TCP/IP?** OSI is a 7-layer theoretical reference; TCP/IP is the 4-layer model actually used on the internet (it merges OSI's top 3 into Application and bottom 2 into Network Access).

---

## 2. TCP vs UDP ⭐

| | **TCP** | **UDP** |
|---|---|---|
| Connection | Connection-oriented (handshake) | Connectionless (fire-and-forget) |
| Reliability | Guaranteed delivery, retransmits | No guarantee; packets may be lost |
| Ordering | In-order | No ordering guarantee |
| Speed | Slower (more overhead) | Faster (less overhead) |
| Flow/congestion control | Yes | No |
| Header size | 20+ bytes | 8 bytes |
| Use cases | Web (HTTP), APIs, email, file transfer | Video/voice streaming, gaming, DNS |

```
TCP:  reliable, ordered  ──►  [1][2][3][4]  every packet arrives, in order
UDP:  fast, no guarantee ──►  [1][3][4]      packet 2 lost — nobody resends
```

> 💼 Your **REST APIs run over HTTP, which uses TCP** — that's why responses are reliable and ordered. UDP is for cases where speed beats perfection (a dropped video frame is fine).

🎤 **Q: When choose UDP over TCP?** When low latency matters more than reliability — live video, voice, gaming, DNS lookups.

---

## 3. TCP 3-Way Handshake

Before sending data, TCP establishes a connection by syncing sequence numbers.

```
   Client                              Server
     │                                   │
     │ ──────── SYN (seq=x) ───────────► │   "Let's connect, my seq is x"
     │                                   │
     │ ◄──── SYN-ACK (seq=y, ack=x+1) ── │   "OK, my seq is y, got yours"
     │                                   │
     │ ──────── ACK (ack=y+1) ─────────► │   "Got it — connected!"
     │                                   │
     │ ========= data flows ===========  │
```

Why three steps? Both sides must confirm they can **send AND receive**. Closing uses a **4-way handshake** (FIN / ACK each way).

🎤 **Q: Why 3 packets, not 2?** Both client and server must agree on initial sequence numbers and confirm two-way communication works.

---

## 4. ⭐ What Happens When You Type a URL and Press Enter

The interviewer's favorite end-to-end question. Walkthrough for `https://example.com`:

```
1. URL PARSING
   Browser splits scheme(https), host(example.com), path(/).

2. DNS RESOLUTION  (name → IP)
   Check caches: browser → OS → router → ISP resolver.
   If miss: resolver asks Root → TLD(.com) → Authoritative server
   → returns IP, e.g. 93.184.216.34.

3. TCP CONNECTION
   3-way handshake (SYN, SYN-ACK, ACK) to the server's IP on port 443.

4. TLS HANDSHAKE  (because HTTPS)
   Negotiate version/cipher, server sends certificate, verify it,
   exchange keys → encrypted channel established.

5. HTTP REQUEST
   Browser sends:  GET / HTTP/1.1
                   Host: example.com
                   (cookies, headers...)

6. SERVER PROCESSES & RESPONDS
   App server (maybe your Spring Boot!) handles it,
   returns 200 OK + HTML body.

7. BROWSER RENDERS
   Parse HTML → build DOM, CSSOM → fetch CSS/JS/images
   (more requests) → layout → paint pixels on screen.
```

```
You ─► DNS (get IP) ─► TCP handshake ─► TLS handshake ─► HTTP GET
                                                            │
   pixels ◄── render ◄── parse HTML ◄── 200 OK response ◄──┘
```

🎤 **Q (must memorize):** DNS resolves the name to an IP → TCP connects → TLS secures it → HTTP request/response → browser parses and renders.

---

## 5. HTTP Basics

HTTP = **stateless** request/response protocol for the web. Each request is independent (the server doesn't remember the last one by default).

### Methods
| Method | Purpose | Safe? | Idempotent? |
|--------|---------|-------|-------------|
| GET | Read data | ✅ | ✅ |
| POST | Create / submit | ❌ | ❌ |
| PUT | Replace/update fully | ❌ | ✅ |
| PATCH | Partial update | ❌ | ❌ |
| DELETE | Remove | ❌ | ✅ |

> **Idempotent** = doing it multiple times has the same effect as once (GET, PUT, DELETE). POST isn't (two POSTs = two records).

### Status Codes
| Range | Meaning | Common ones |
|-------|---------|-------------|
| **1xx** | Informational | 100 Continue |
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirection | 301 Moved Permanently, 304 Not Modified |
| **4xx** | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| **5xx** | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

> 💼 In your REST APIs: return **201** on create, **200** on read, **204** on delete, **401** when the JWT is missing/invalid, **403** when the user lacks the role (RBAC), **400** on validation errors.

### Headers
Key-value metadata: `Content-Type: application/json`, `Authorization: Bearer <jwt>`, `Cache-Control`, `Accept`, `Cookie`.

### HTTP/1.1 vs 2 vs 3
| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Connections | One request at a time per connection (head-of-line blocking) | **Multiplexing** many streams on one TCP connection | Multiplexing over **QUIC (UDP)** |
| Format | Text | Binary | Binary |
| Header compression | No | Yes (HPACK) | Yes (QPACK) |
| Transport | TCP | TCP | UDP (QUIC) — avoids TCP head-of-line blocking |

🎤 **Q: What does HTTP/2 multiplexing solve?** It sends multiple requests/responses concurrently over one connection, removing HTTP/1.1's head-of-line blocking.

---

## 6. HTTPS & TLS Handshake (simple)

**HTTPS = HTTP over TLS.** It gives **encryption** (eavesdroppers can't read), **integrity** (no tampering), and **authentication** (you're really talking to example.com via its certificate).

```
   Client                                     Server
     │ ── ClientHello (TLS versions, ciphers) ─► │
     │ ◄─ ServerHello + Certificate (public key) │
     │     verify cert against trusted CA        │
     │ ── key exchange (derive session key) ───► │
     │ ◄════ secure encrypted channel ═════════► │
```

It uses **asymmetric** crypto (public/private key) just to safely agree on a shared **symmetric** session key, then encrypts the actual data with the faster symmetric key.

🎤 **Q: Why does HTTPS use both asymmetric and symmetric encryption?** Asymmetric securely exchanges a key but is slow; symmetric is fast for bulk data. So they use asymmetric to set up, symmetric to transfer.

---

## 7. DNS Resolution Steps

DNS is the internet's **phone book** — it maps human names to IP addresses.

```
Browser cache ─► OS cache ─► Router cache ─► ISP resolver (recursive)
                                                  │ (if not cached)
                                                  ▼
   Root server ─► .com TLD server ─► Authoritative server (example.com)
                                                  │
                                          returns IP 93.184.216.34
```

Record types: **A** (name→IPv4), **AAAA** (IPv6), **CNAME** (alias), **MX** (mail), **NS** (name server), **TXT**.

🎤 **Q: What does a DNS resolver do?** It recursively queries Root → TLD → authoritative servers to turn a domain name into an IP, caching the result.

---

## 8. IP Addressing

An **IP address** identifies a device on a network.

| | **IPv4** | **IPv6** |
|---|---|---|
| Size | 32-bit | 128-bit |
| Format | 192.168.1.1 (dotted decimal) | 2001:0db8::1 (hex, colons) |
| Address space | ~4.3 billion (running out) | Practically unlimited |

### Public vs Private
- **Public IP** — routable on the internet, globally unique.
- **Private IP** — used inside a LAN, not routable on the internet. Ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. **NAT** translates private↔public at the router.

### Subnet basics (simple)
A subnet splits a network. The mask says which part is **network** vs **host**.
```
192.168.1.0/24   → /24 = first 24 bits are the network
                   network: 192.168.1.x , 256 addresses (254 usable hosts)
```
Bigger prefix (/24) = smaller network; smaller prefix (/16) = larger network.

🎤 **Q: Why do we have private IPs and NAT?** IPv4 addresses are scarce; private IPs let many devices share one public IP via NAT.

---

## 9. Ports

A **port** is a number (0–65535) identifying a specific app/service on a host. The IP gets you to the machine; the port gets you to the right program.

```
   IP address  =  the building's street address
   Port        =  the specific apartment/office number
```
Well-known ports: **80** HTTP, **443** HTTPS, **22** SSH, **53** DNS, **5432** PostgreSQL, **3306** MySQL, **27017** MongoDB.

🎤 **Q: What's a socket?** An IP + port combination identifying one endpoint of a connection.

---

## 10. REST Principles & Statelessness

**REST** = an architectural style for APIs using HTTP. Core principles:
- **Resources** identified by URLs (`/users/42`).
- **HTTP methods** for actions (GET/POST/PUT/DELETE).
- **Stateless** — each request carries everything needed; the server stores no client session between requests.
- **Uniform interface** & standard status codes.
- **Representations** — usually JSON.

```
GET    /api/users         → list users
GET    /api/users/42      → one user
POST   /api/users         → create
PUT    /api/users/42      → update
DELETE /api/users/42      → delete
```

> 💼 **Statelessness + your JWT:** because REST is stateless, the server doesn't keep a session — so each request includes a **JWT** in `Authorization: Bearer <token>`. The server validates the token (signature, expiry, roles) on every request. That's exactly your RBAC/JWT design.

🎤 **Q: What does stateless mean in REST?** The server keeps no client state between requests; each request must carry all info (like the auth token) needed to process it.

---

## 11. Cookies vs Sessions vs Tokens ⭐

Three ways to remember "who is logged in" on a stateless protocol.

| | **Cookie** | **Session** | **Token (JWT)** |
|---|---|---|---|
| Stored | In browser, sent automatically | Data on **server**, ID in cookie | In client (header/storage) |
| Server state | Minimal | **Stateful** (server stores session) | **Stateless** (server stores nothing) |
| Scaling | — | Harder (sticky sessions / shared store) | Easier (no server store) |
| Contains | Small key/value | Session ID → server lookup | Signed claims (user id, roles, expiry) |

```
SESSION (stateful):
  login → server creates session, stores it, sends session_id cookie
  request → cookie sent → server looks up session

JWT (stateless):
  login → server signs a token with user+roles → client stores it
  request → Authorization: Bearer <jwt> → server verifies SIGNATURE (no DB lookup)
```

A **JWT** has 3 parts: `header.payload.signature` (base64). The signature (signed with a server secret) proves it wasn't tampered with.

> 💼 You built **JWT-based RBAC**: the token's payload carries the user's roles; your Spring Security filter verifies the signature and checks the role before allowing the endpoint. Stateless = scales horizontally, no shared session store needed.

🎤 **Q: Session vs JWT — main trade-off?** Sessions are stateful (easy to revoke, but need server storage/scaling care); JWTs are stateless (scale easily, but harder to revoke before expiry).

---

## 12. CORS

**CORS (Cross-Origin Resource Sharing)** is a browser security rule. By default, a page on `origin A` can't call an API on `origin B` (different scheme/host/port) via JavaScript — the **Same-Origin Policy**. CORS is how the server **opts in** to allow it.

```
   Frontend  http://localhost:3000  ──fetch──►  API  http://localhost:8080
   Different origin! Browser blocks the response unless the API replies with:
       Access-Control-Allow-Origin: http://localhost:3000
```

- For "non-simple" requests the browser first sends a **preflight** `OPTIONS` request asking "am I allowed?"; the server answers with allowed origins/methods/headers.
- CORS is enforced by the **browser**, not the server — and not by tools like Postman.

> 💼 You hit this in React + Spring Boot full-stack: configure CORS on the backend (`@CrossOrigin` or a `CorsConfiguration`) to allow your frontend origin, methods, and the `Authorization` header.

🎤 **Q: Is CORS a server-side security feature?** No — it's a browser-enforced policy; the server just declares what cross-origin access it permits.

---

## 13. WebSockets vs Polling

For real-time updates (chat, notifications, live dashboards):

| | **Polling** | **Long Polling** | **WebSocket** |
|---|---|---|---|
| How | Client asks repeatedly on a timer | Server holds request until data ready | Persistent **two-way** connection |
| Efficiency | Wasteful (many empty responses) | Better | Best (push, no repeated requests) |
| Direction | Client→server only | Client→server | **Full-duplex** both ways |

```
Polling:    client ─?─►server ─?─►server ─?─►  (asks again & again)
WebSocket:  client ◄════ open connection ════► server (both push anytime)
```

A WebSocket starts as an HTTP request, then **upgrades** (`Upgrade: websocket`) to a persistent TCP connection.

🎤 **Q: When use WebSockets over polling?** When you need low-latency, server-pushed, bidirectional updates (chat, live feeds) instead of clients repeatedly asking.

---

## 14. Load Balancing Basics

A **load balancer** spreads incoming traffic across multiple servers so no single server is overwhelmed → improves scalability and availability.

```
                      ┌──► Server 1
   Clients ──► LB ────┼──► Server 2
                      └──► Server 3
```

Algorithms: **Round Robin**, **Least Connections**, **IP Hash**, **Weighted**. The LB also does **health checks** (skip a dead server).

> 💡 Stateless services (JWT auth!) load-balance easily because any server can handle any request. Stateful sessions need sticky sessions or a shared store — another reason JWTs scale well.

🎤 **Q: Why is statelessness nice for load balancing?** Any server can serve any request, so the LB can freely distribute traffic without sticky sessions.

---

## 15. What a CDN Does

A **CDN (Content Delivery Network)** is a network of servers spread worldwide that **cache static content** (images, CSS, JS, videos) close to users.

```
   User in India ──► nearby CDN edge (cached) ──► fast!
                       │ (cache miss)
                       └──► origin server (far away)
```

Benefits: **lower latency** (content is geographically closer), **less load** on your origin server, **better availability**, **DDoS absorption**.

🎤 **Q: Why use a CDN?** To serve static assets from a location near the user — faster load times and reduced origin server load.

---

## ⚡ Rapid-Fire Q&A

1. **How many OSI layers?** 7 (Application down to Physical).
2. **TCP/IP layers?** 4 — Application, Transport, Internet, Network Access.
3. **Which layer does IP work at?** Network (OSI L3) / Internet layer.
4. **Which layer do TCP/UDP work at?** Transport (L4).
5. **TCP vs UDP in one line?** TCP = reliable, ordered, connection-based; UDP = fast, connectionless, no guarantees.
6. **When use UDP?** Streaming, gaming, voice, DNS — speed over reliability.
7. **What is the 3-way handshake?** SYN → SYN-ACK → ACK to establish a TCP connection.
8. **Why three handshake steps?** To sync sequence numbers and confirm two-way communication.
9. **First step after typing a URL?** DNS resolution (name → IP).
10. **What secures HTTPS?** A TLS handshake establishing an encrypted channel.
11. **GET vs POST?** GET reads (safe, idempotent); POST creates (not idempotent).
12. **What's idempotent?** Repeating the call gives the same result (GET, PUT, DELETE).
13. **200 vs 201 vs 204?** OK / Created / No Content (success with empty body).
14. **401 vs 403?** 401 = not authenticated; 403 = authenticated but not authorized.
15. **500 vs 404?** 500 = server error; 404 = resource not found.
16. **What does HTTP/2 add?** Multiplexing, binary framing, header compression.
17. **What transport does HTTP/3 use?** QUIC over UDP.
18. **What is DNS?** Maps domain names to IP addresses.
19. **DNS A vs CNAME record?** A = name→IPv4; CNAME = alias to another name.
20. **IPv4 vs IPv6 size?** 32-bit vs 128-bit.
21. **Private IP ranges?** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.
22. **What is NAT?** Translates private IPs to a public IP at the router.
23. **What's a port?** A number identifying a specific service on a host (e.g. 443 HTTPS).
24. **HTTPS default port?** 443 (HTTP is 80).
25. **What is REST statelessness?** Server keeps no client state; each request carries all needed info.
26. **Session vs JWT?** Session is server-stored & stateful; JWT is client-held & stateless.
27. **What are the 3 parts of a JWT?** Header, payload, signature.
28. **What is CORS?** Browser rule controlling cross-origin requests; server opts in via headers.
29. **Is CORS enforced by server or browser?** The browser.
30. **What is a preflight request?** An OPTIONS request the browser sends to check CORS permission.
31. **WebSocket vs polling?** WebSocket = persistent two-way push; polling = repeated client requests.
32. **What does a load balancer do?** Distributes traffic across servers for scale and availability.
33. **What is a CDN?** Geographically distributed cache for static content, served near users.
34. **What's a socket?** An IP + port endpoint of a connection.
35. **Why does JWT scale well behind a load balancer?** Stateless — any server can validate any request without shared session storage.
