# Docker & CI/CD

> **Why this matters for Om:** Docker is on your resume, and CI/CD is how
> modern teams ship the pharma DMS/WMS/TMS work you build. Interviewers love
> these topics because they reveal whether you understand *how software
> actually gets to production*, not just how to write a function.

---

## Part 1 — Docker & Containers

### 🎤 ⭐ "What is containerization, and why do we need it?"

**The problem it solves — "It works on my machine!"**

Imagine you build a Spring Boot app on your laptop. It runs perfectly. You send
it to a teammate, and it crashes. Why? Maybe they have a different Java version,
a different OS, a missing environment variable, or a different Postgres version.
The code is identical, but the *environment* is different.

**Analogy — the shipping container 📦**

Before shipping containers, loading a cargo ship was chaos. Every item (barrels,
boxes, sacks) had a different shape and needed special handling. Then someone
invented the **standard steel shipping container**. Now it doesn't matter what's
inside — every crane, truck, and ship knows how to handle a container of a fixed
shape.

Docker does the same for software. You pack your app **plus everything it needs
to run** (the right Java version, libraries, config) into one standard
"container." That container runs the *exact same way* on your laptop, your
teammate's laptop, and the production server.

```
WITHOUT containers              WITH containers
------------------              ---------------
"Works on my machine"           "Works EVERYWHERE the same"
Different Java versions    →     Java version baked into the container
Missing libs               →     Libs baked in
"Did you set the env var?" →     Config baked in / passed in cleanly
```

> **In an interview:** *"A container packages my app together with its
> dependencies and runtime, so it runs identically everywhere. It kills the
> 'works on my machine' problem."*

---

### 🎤 ⭐ Containers vs Virtual Machines (VMs)

This is one of the **most common Docker questions**. Know it cold.

**The key idea:** A VM virtualizes the whole *machine* (including a full guest
operating system). A container virtualizes just the *application*, and **shares
the host's OS kernel**. That makes containers much lighter.

```
        VIRTUAL MACHINES                       CONTAINERS
   ┌──────────┬──────────┐              ┌──────────┬──────────┐
   │  App A   │  App B   │              │  App A   │  App B   │
   ├──────────┼──────────┤              ├──────────┼──────────┤
   │ Bins/Libs│ Bins/Libs│              │ Bins/Libs│ Bins/Libs│
   ├──────────┼──────────┤              └──────────┴──────────┘
   │ Guest OS │ Guest OS │  ← HEAVY!    ┌─────────────────────┐
   ├──────────┴──────────┤              │   Docker Engine     │
   │     Hypervisor      │              ├─────────────────────┤
   ├─────────────────────┤              │      Host OS        │  ← shared!
   │      Host OS        │              ├─────────────────────┤
   ├─────────────────────┤              │     Hardware        │
   │     Hardware        │              └─────────────────────┘
   └─────────────────────┘
```

Notice: VMs each carry a **full Guest OS** (gigabytes, slow to boot).
Containers share the host OS kernel — they only carry the app + libs.

| Feature        | Virtual Machine             | Container                      |
|----------------|-----------------------------|--------------------------------|
| Size           | GBs (full OS)               | MBs (just app + libs)          |
| Startup time   | Minutes                     | Seconds / milliseconds         |
| OS             | Each VM has its own full OS  | Share the host OS kernel       |
| Isolation      | Stronger (full separation)  | Lighter (process-level)        |
| Resource use   | Heavy                       | Light                          |
| Density        | Few per machine             | Many per machine               |
| Good analogy   | A house with its own land   | An apartment in a building     |

> **One-liner:** *"VMs virtualize hardware and run a full OS each; containers
> virtualize the OS and share the host kernel, so they're far lighter and
> start in seconds."*

---

### 🎤 Images vs Containers (class vs object analogy)

People mix these up constantly. Here's the clean mental model:

- **Image** = the *blueprint* / template. Read-only. It's what you build and
  push to a registry. (Think: a `Class` in Java.)
- **Container** = a *running instance* of an image. (Think: an `object` you
  create with `new`.)

```java
// Analogy in Java terms
class SpringBootApp { ... }          // ← the Docker IMAGE (blueprint)

SpringBootApp app1 = new SpringBootApp();  // ← a running CONTAINER
SpringBootApp app2 = new SpringBootApp();  // ← another container, SAME image
```

From **one image** you can start **many identical containers** (great for
scaling).

---

### Docker Architecture (the moving parts)

```
   ┌──────────────┐   commands    ┌─────────────────────────────┐
   │ Docker CLIENT │ ───────────▶ │       Docker DAEMON          │
   │ (docker ...)  │  (REST API)   │      (dockerd)               │
   └──────────────┘               │  builds/runs/manages stuff   │
                                   │  ┌────────┐   ┌───────────┐  │
                                   │  │ Images │   │Containers │  │
                                   │  └────────┘   └───────────┘  │
                                   └───────────▲─────────────────┘
                                               │ pull / push
                                               ▼
                                   ┌─────────────────────────────┐
                                   │   REGISTRY (e.g. Docker Hub) │
                                   │   stores & shares images     │
                                   └─────────────────────────────┘
```

- **Docker Client** — the `docker` command you type. Sends requests.
- **Docker Daemon (`dockerd`)** — the background engine that does the real work:
  building images, running containers.
- **Registry** — a storage hub for images. **Docker Hub** is the public default
  (like GitHub, but for images). Companies also run private registries (AWS ECR,
  GitHub Container Registry).

Flow: `docker pull postgres` → client asks daemon → daemon pulls the image from
the registry → you `docker run` it → a container starts.

---

### 🎤 ⭐ The Dockerfile (walk through a real Spring Boot one)

A **Dockerfile** is a recipe: a text file with step-by-step instructions to
build an image. Here's a **simple single-stage** version first, line by line:

```dockerfile
# 1. Start FROM a base image — gives us a Linux + Java 17 environment
FROM eclipse-temurin:17-jdk

# 2. Set the working directory INSIDE the container
WORKDIR /app

# 3. COPY the built jar from our machine into the image
COPY target/dms-app.jar app.jar

# 4. Tell Docker the app listens on port 8080 (documentation + tooling hint)
EXPOSE 8080

# 5. The command that runs when the container STARTS
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Line by line:**

| Instruction | What it does |
|-------------|--------------|
| `FROM`      | The base image to build on. Everything starts here. |
| `WORKDIR`   | Sets the current folder inside the container (like `cd`). |
| `COPY`      | Copies files from your machine into the image. |
| `RUN`       | Runs a command *at build time* (e.g. install deps, compile). |
| `EXPOSE`    | Documents which port the app uses (doesn't actually publish). |
| `CMD` / `ENTRYPOINT` | The command run *when the container starts*. |

**CMD vs ENTRYPOINT (quick):** `ENTRYPOINT` is the fixed command; `CMD`
provides default arguments that can be overridden. For a "this container = this
app" setup, `ENTRYPOINT ["java","-jar","app.jar"]` is common.

---

#### Layers & caching (WHY Dockerfiles are ordered the way they are)

Each instruction creates a **layer** (a cached snapshot). Docker reuses cached
layers if nothing changed. So **order matters**: put things that change rarely
first, things that change often last.

```
FROM ...           ← layer 1 (almost never changes → cached)
COPY pom.xml ...   ← layer 2 (changes rarely → cached)
RUN mvn dependency ← layer 3 (cached unless pom.xml changed)
COPY src ...       ← layer 4 (changes every commit → rebuilt)
```

If you `COPY src` *before* downloading dependencies, then **every code change
re-downloads all dependencies** — slow. Copy `pom.xml` and download deps first
so that layer stays cached.

---

#### 🎤 ⭐ Multi-stage builds (and WHY they matter)

**Problem:** You need the full JDK + Maven to *build* the app, but at *runtime*
you only need the JRE + jar. Shipping the whole JDK + build tools makes a fat,
insecure image.

**Solution — multi-stage build:** Use one stage to build, a second slim stage to
run. The final image only contains the runtime + jar.

```dockerfile
# ---------- STAGE 1: build ----------
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline      # cache deps (this layer rarely changes)
COPY src ./src
RUN mvn clean package -DskipTests  # produces target/*.jar

# ---------- STAGE 2: run (slim) ----------
FROM eclipse-temurin:17-jre        # JRE only, much smaller
WORKDIR /app
COPY --from=build /app/target/dms-app.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Why it's better:**
- **Smaller image** (JRE only, no Maven/JDK) → faster pulls, less disk.
- **More secure** → fewer tools inside = smaller attack surface (ties into your
  security focus — less to exploit).
- `COPY --from=build` grabs only the final jar from stage 1.

> **In an interview:** *"I use a multi-stage build so the final image is just
> the JRE plus the jar — smaller and more secure, since build tools never ship
> to production."*

---

### Key Docker commands (the ones you'll actually use)

```bash
docker build -t dms-app:1.0 .        # build an image from the Dockerfile here
docker run -p 8080:8080 dms-app:1.0  # run a container, map host:container port
docker run -d --name dms dms-app:1.0 # -d = detached (background)
docker ps                            # list RUNNING containers
docker ps -a                         # list ALL containers (incl. stopped)
docker images                        # list images on this machine
docker exec -it dms bash             # open a shell INSIDE a running container
docker logs dms                      # view a container's logs
docker logs -f dms                   # follow logs live
docker stop dms                      # stop a container
docker rm dms                        # remove a stopped container
docker rmi dms-app:1.0               # remove an image
```

**Port mapping `-p 8080:8080`** means: traffic to **host** port 8080 → forwards
to **container** port 8080. Format is `-p HOST:CONTAINER`. Without it, the
container's port is unreachable from outside.

---

### 🎤 docker-compose (running multiple containers together)

Your DMS app needs **Spring Boot + Postgres** together. Starting each by hand
and wiring networking is tedious. **Docker Compose** lets you describe the whole
multi-container setup in one YAML file and start it with one command.

```yaml
# docker-compose.yml
version: "3.8"

services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: dms
      POSTGRES_USER: dms_user
      POSTGRES_PASSWORD: secret      # in real life: use env vars / secrets!
    volumes:
      - pgdata:/var/lib/postgresql/data   # persist data (see Volumes below)
    ports:
      - "5432:5432"

  app:
    build: .                          # build from the Dockerfile in this folder
    depends_on:
      - db                            # start db first
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/dms
      SPRING_DATASOURCE_USERNAME: dms_user
      SPRING_DATASOURCE_PASSWORD: secret
    ports:
      - "8080:8080"

volumes:
  pgdata:                             # named volume, survives container restarts
```

```bash
docker compose up -d      # start everything in background
docker compose ps         # see what's running
docker compose logs -f    # tail logs from all services
docker compose down       # stop & remove everything
```

**Magic detail:** Inside Compose, the app reaches the database at the hostname
`db` (the service name), *not* `localhost`. Compose puts all services on a
shared **network** so they can find each other by name. That's why the JDBC URL
is `jdbc:postgresql://db:5432/dms`.

---

### Volumes, Networks, Ports (the 3 things you'll be asked about)

**Volumes — persistent data.** Containers are *ephemeral*: when you remove a
container, its internal data is gone. If Postgres stored data only inside the
container, you'd lose your whole database on restart! A **volume** is storage
that lives *outside* the container's lifecycle.

```
Container (temporary)              Volume (persistent)
┌───────────────────┐             ┌──────────────────┐
│  Postgres process │────writes──▶│  pgdata          │  survives container
│                   │             │  (on host disk)  │  remove/recreate
└───────────────────┘             └──────────────────┘
```

**Networks** — let containers talk to each other by name (e.g. `app` → `db`).
Compose creates one automatically.

**Ports** — `-p HOST:CONTAINER` exposes a container's port to the outside world.

---

### .dockerignore (small but smart)

Like `.gitignore`, but for `docker build`. It stops unnecessary/secret files
from being copied into the image — keeps images small and avoids leaking
secrets.

```
target/
.git/
.env            # ← never bake secrets into an image!
node_modules/
*.log
```

---

### 🎤 Kubernetes (conceptual awareness only)

You won't be expected to deploy K8s, but know *what it is and why*.

**The problem:** Docker runs containers on **one** machine. But in production
you might run **hundreds** of containers across **many** machines. Who restarts
a crashed container? Who scales up when traffic spikes? Who load-balances?

**Kubernetes (K8s)** is an **orchestrator** — it manages many containers across
many machines automatically:
- **Self-healing** — restarts crashed containers.
- **Scaling** — adds/removes containers based on load.
- **Load balancing** — spreads traffic.
- **Rolling updates** — deploys new versions with zero downtime.

**Pod** = the smallest unit in K8s — usually one container (sometimes a few that
must live together). K8s schedules *pods* onto machines (nodes).

```
Docker      = run a container          (one ship)
Compose     = run a few together       (a few ships, one harbor)
Kubernetes  = run & manage hundreds    (a whole shipping fleet, auto-managed)
```

> **In an interview:** *"Docker packages and runs containers; Kubernetes
> orchestrates many of them across a cluster — handling scaling, self-healing,
> and rolling deploys. I've used Docker and Compose hands-on; K8s I understand
> conceptually."* (Honest + confident.)

---

## Part 2 — CI/CD

### 🎤 ⭐ What do CI and CD actually mean?

| Term | Full name | What it means in plain words |
|------|-----------|------------------------------|
| **CI** | Continuous **Integration** | Every time someone pushes code, it's automatically **built and tested**. Catches bugs early. |
| **CD** | Continuous **Delivery** | After CI passes, the app is automatically **prepared and ready to deploy** (deploy is one manual click). |
| **CD** | Continuous **Deployment** | Goes one step further — every passing change is **automatically deployed to production**, no manual click. |

**Continuous Delivery vs Continuous Deployment** (the common trap):
- **Delivery** = always *ready* to ship, but a human presses "go."
- **Deployment** = ships *automatically*, no human in the loop.

```
Delivery:   commit → build → test → ...ready... → 👤 click → PROD
Deployment: commit → build → test → ............ → 🤖 auto → PROD
```

---

### 🎤 ⭐ Why CI/CD? (the WHY)

Without automation, deploying is manual: build by hand, hope tests pass, copy
files to a server, cross your fingers. This is slow and error-prone.

CI/CD gives you:
- **Catch bugs early** — tests run on *every* push, not once before release.
- **Consistency** — the same automated steps every time (no human mistakes).
- **Speed** — ship multiple times a day instead of once a month.
- **Confidence** — if the pipeline is green, you know it built and passed tests.
- **Fast feedback** — a broken build is flagged in minutes.

---

### A typical pipeline (ASCII)

```
 ┌────────┐   ┌───────┐   ┌──────┐   ┌──────────────┐   ┌─────────┐
 │ COMMIT │──▶│ BUILD │──▶│ TEST │──▶│ CONTAINERIZE │──▶│ DEPLOY  │
 │ (push) │   │ (mvn) │   │(junit)│   │ (docker img) │   │(to env) │
 └────────┘   └───────┘   └──────┘   └──────────────┘   └─────────┘
      │            │          │              │                │
   git push    compile     run unit/    build & push      pull image,
   triggers    code &      integration  image to a        run on the
   pipeline    package     tests        registry          server
                              │
                              ▼ if a test FAILS, pipeline STOPS here ❌
                              (bad code never reaches production)
```

The crucial idea: **if any step fails, the pipeline stops** and the broken code
never reaches users.

---

### CI/CD tools (brief)

| Tool | What it is |
|------|------------|
| **GitHub Actions** | CI/CD built into GitHub. YAML workflows in `.github/workflows/`. Easiest if your code is on GitHub. |
| **Jenkins** | The classic, self-hosted automation server. Very flexible, plugin-heavy. |
| **GitLab CI** | Built into GitLab, configured via `.gitlab-ci.yml`. |
| Others | CircleCI, Travis CI, Azure DevOps. |

---

### 🎤 A simple GitHub Actions YAML (Spring Boot)

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:                          # WHEN does this run?
  push:
    branches: [ main ]       # on push to main
  pull_request:
    branches: [ main ]       # and on PRs to main

jobs:
  build-and-test:
    runs-on: ubuntu-latest   # the machine the job runs on
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Build & run tests
        run: mvn clean verify          # compile + run tests

      - name: Build Docker image
        run: docker build -t dms-app:${{ github.sha }} .

      # (then: log in to a registry and push the image, then deploy)
```

**Plain reading:** "On every push/PR to `main`, spin up a Linux machine, grab
the code, install Java 17, build and test the app, then build a Docker image
tagged with the commit hash."

---

### Build artifacts

An **artifact** is the output a build produces — the thing you actually deploy.
For a Spring Boot app that's the **`.jar`** (or the **Docker image** that wraps
it). CI systems can store artifacts so you can download or reuse them, and you
deploy the *same tested artifact* to each environment (build once, deploy many).

---

### 🎤 Environments: dev / staging / prod

You don't test new code directly on real users. Code is promoted through stages:

```
 DEV ──────────▶ STAGING ──────────▶ PROD
 (developers)    (mirror of prod,     (real users,
                  final testing,       real pharma data —
                  QA)                  must be rock solid)
```

- **Dev** — fast iteration, may be unstable.
- **Staging** — looks like production; final realistic testing before release.
- **Prod** — live, real users. (For Om: real confidential pharma data — extra
  caution, no debugging here.)

The **same artifact** flows through all three. Config (DB URLs, secrets) changes
per environment, but the build doesn't.

---

### 🎤 How Docker + CI/CD fit together

They're a perfect pair:

```
 CI/CD builds and tests  ──▶  packages app as a Docker IMAGE  ──▶
 pushes image to registry ──▶  every environment pulls the SAME image
```

Because Docker guarantees "same everywhere," the image you tested in CI is
**byte-for-byte** the same image that runs in production. No "works in staging
but not prod" surprises. Docker is the *unit* that CI/CD moves around.

---

### 🎤 How to talk about deployment in an interview

A confident, honest answer (tailor to your real experience):

> *"For my pharma DMS, I built the Spring Boot app and containerized it with
> Docker, using a multi-stage build to keep the runtime image slim and secure.
> Locally I ran it alongside Postgres with docker-compose. For CI, a pipeline
> builds the app, runs the tests, and builds the Docker image on every push —
> so broken code never moves forward. The same image gets promoted from staging
> to production, which avoids environment drift."*

If you haven't done full CD to prod, say so honestly: *"I've set up the
build/test/containerize side; automated deploy to prod is something I understand
conceptually and would love to build out."* Honesty + understanding beats
overclaiming.

---

## ⚡ Rapid-Fire Q&A

**Q: What problem does Docker solve?**
A: The "works on my machine" problem — it packages an app with its dependencies
so it runs identically everywhere.

**Q: Container vs VM in one line?**
A: VMs virtualize hardware and each runs a full OS; containers share the host OS
kernel, so they're far lighter and start in seconds.

**Q: Image vs container?**
A: Image is the read-only blueprint (like a class); a container is a running
instance of it (like an object).

**Q: Can one image make many containers?**
A: Yes — that's how you scale horizontally.

**Q: What's the Docker daemon?**
A: `dockerd`, the background engine that builds images and runs containers; the
CLI just sends it commands.

**Q: What is Docker Hub?**
A: The default public registry for storing and sharing images — like GitHub for
Docker images.

**Q: What does `FROM` do in a Dockerfile?**
A: Specifies the base image everything else builds on.

**Q: Difference between `RUN` and `CMD`?**
A: `RUN` executes at *build* time (creates a layer); `CMD`/`ENTRYPOINT` run when
the *container starts*.

**Q: ENTRYPOINT vs CMD?**
A: ENTRYPOINT is the fixed command; CMD supplies default arguments you can
override at run time.

**Q: What are Docker layers?**
A: Each Dockerfile instruction creates a cached layer; unchanged layers are
reused to speed up builds.

**Q: Why copy `pom.xml` before `src`?**
A: So dependency download stays cached and isn't repeated on every code change.

**Q: What is a multi-stage build and why use it?**
A: Build in one stage (JDK/Maven), copy only the jar into a slim runtime stage
(JRE) — smaller and more secure final image.

**Q: What does `-p 8080:8080` mean?**
A: Map host port 8080 to container port 8080 (`HOST:CONTAINER`).

**Q: How do you get a shell inside a running container?**
A: `docker exec -it <name> bash`.

**Q: What is docker-compose for?**
A: Defining and running multi-container apps (e.g. Spring Boot + Postgres) from
one YAML file.

**Q: In Compose, how does the app reach the DB?**
A: By the service name as hostname (e.g. `jdbc:postgresql://db:5432/...`), since
Compose puts them on a shared network.

**Q: What is a Docker volume?**
A: Persistent storage that lives outside a container's lifecycle, so data (like
a database) survives container removal.

**Q: What's `.dockerignore` for?**
A: Excludes files (build output, `.git`, `.env`) from the build context — keeps
images small and avoids leaking secrets.

**Q: What is Kubernetes in one sentence?**
A: A container orchestrator that runs and manages many containers across many
machines — handling scaling, self-healing, and rolling updates.

**Q: What is a pod?**
A: The smallest deployable unit in Kubernetes — usually one container.

**Q: CI vs CD?**
A: CI automatically builds and tests every change; CD automatically delivers
(ready to ship) or deploys (auto-ships) it.

**Q: Continuous Delivery vs Deployment?**
A: Delivery needs a human to click "deploy"; Deployment ships automatically.

**Q: Why use CI/CD?**
A: Catch bugs early, automate manual steps, ship faster and more reliably.

**Q: Name three CI/CD tools.**
A: GitHub Actions, Jenkins, GitLab CI.

**Q: What is a build artifact?**
A: The deployable output of a build — for Spring Boot, the `.jar` or the Docker
image.

**Q: Why dev/staging/prod environments?**
A: To test changes safely before they reach real users; the same artifact is
promoted through each.

**Q: How do Docker and CI/CD work together?**
A: CI/CD builds and tests the app, packages it as a Docker image, and the exact
same image is deployed to every environment — no drift.

**Q: Where do GitHub Actions workflows live?**
A: In `.github/workflows/*.yml`.
