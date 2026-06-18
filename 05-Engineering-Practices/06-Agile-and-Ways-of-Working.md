# Agile & Ways of Working

> Goal: Be able to describe **how your team actually works** day-to-day, and answer
> HR/behavioral questions about process. This is asked in almost every interview —
> it's easy marks if you can speak about it naturally.

---

## 1. What is Agile?

**Agile** is a *mindset* for building software in **small steps**, getting
**feedback often**, and **adapting** as you learn — instead of planning everything
up front and hoping you got it right.

It comes from the **Agile Manifesto (2001)** — 4 simple values:

| We value...                          | over...                       |
|--------------------------------------|-------------------------------|
| **Individuals & interactions**       | processes & tools             |
| **Working software**                 | comprehensive documentation   |
| **Customer collaboration**           | contract negotiation          |
| **Responding to change**             | following a fixed plan        |

> "That is, the things on the right have value, but we value the things on the
> left **more**." It's not "no documentation" — it's "working software matters more
> than a perfect document."

Analogy: Agile is like **cooking while tasting** — you adjust the salt as you go,
instead of following a recipe blindly and serving a salty dish at the end.

### Agile vs Waterfall (ASCII)

**Waterfall** = do each phase fully, in order, then hand off. Like building a
bridge — you can't test it until it's done.

```
   WATERFALL  (one big sequence, feedback only at the end)
   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
   │ Requirements│ Design   │  │  Build   │  │  Test    │  │ Release  │
   └──────────┘─►└──────────┘─►└──────────┘─►└──────────┘─►└──────────┘
        (months pass before anyone sees working software)
```

```
   AGILE  (many small loops, feedback every sprint)
   ┌── Plan → Build → Test → Review ──┐   ┌── Plan → Build → Test → Review ──┐
   │          Sprint 1                │ ► │          Sprint 2               │ ► ...
   └──────────────────────────────────┘   └─────────────────────────────────┘
        (working software every 1-2 weeks)
```

| Aspect | Waterfall | Agile |
|--------|-----------|-------|
| Approach | Big upfront plan, fixed | Iterative, adaptive |
| Feedback | At the end | Every sprint |
| Change | Expensive, resisted | Expected, welcomed |
| Delivery | One big release | Small, frequent releases |
| Risk | High (surprises at end) | Lower (catch issues early) |

> **Agile is the umbrella. Scrum and Kanban are specific ways to *do* Agile.**

---

## 2. ⭐ Scrum

**Scrum** is the most popular Agile framework. Work is done in fixed-length
**sprints** (usually 1-2 weeks). It defines **3 roles**, **3 artifacts**, and
**5 events**.

### The 3 Roles

| Role | What they do | Analogy |
|------|--------------|---------|
| **Product Owner (PO)** | Owns the *what & why*. Manages and prioritizes the backlog, decides what's most valuable. Voice of the customer. | The "client's representative" |
| **Scrum Master (SM)** | Owns the *process*. Removes blockers, facilitates the meetings, protects the team from distractions. A coach, **not a boss**. | The "referee/coach" |
| **Development Team** | Owns the *how*. Designs, codes, tests, and delivers the work. Cross-functional & self-organizing. | The "players" |

> Note: the SM is **not** the manager and the PO is **not** the SM. The dev team
> is empowered to decide *how* to build.

### The 3 Artifacts

| Artifact | What it is |
|----------|------------|
| **Product Backlog** | The master to-do list for the whole product — all features, fixes, ideas, prioritized by the PO. Always evolving. |
| **Sprint Backlog** | The subset of items the team commits to **this sprint**, broken into tasks. |
| **Increment** | The "done", working, potentially-shippable piece of product produced by the sprint. |

### The 5 Events (and WHY each exists)

```
        ┌──────────────── SPRINT (1-2 weeks) ─────────────────┐
        │                                                     │
   Sprint        Daily      Daily      Daily   ...   Sprint   Sprint
   Planning  ──► Standup ──► Standup ──► Standup ──► Review ──► Retro
   (decide       (15-min sync each day)            (show work) (improve
    the work)                                                   process)
```

1. **Sprint Planning** (start of sprint)
   - *What:* Team picks items from the product backlog into the sprint backlog and
     plans the work.
   - *Why:* Everyone agrees on a clear, achievable goal for the sprint.

2. **Daily Standup / Daily Scrum** (every day, ~15 min)
   - *What:* Quick sync where each person answers the **3 questions** (below).
   - *Why:* Surface blockers fast and keep everyone aligned. Not a status report
     to the boss — it's for the team.

3. **Sprint Review** (end of sprint)
   - *What:* Team **demos** the working increment to the PO/stakeholders and gets
     feedback.
   - *Why:* Validate that what was built is actually what's wanted, early.

4. **Sprint Retrospective** (end of sprint, after review)
   - *What:* Team reflects: *What went well? What didn't? What will we improve?*
   - *Why:* **Continuous improvement** — fix the *process*, not just the product.

5. **The Sprint itself** is technically the container event holding the others.

> Easy way to remember: **Plan it → do it (with daily syncs) → show it → improve.**

### Sprint Cycle Diagram

```
   ┌──────────────────┐
   │  PRODUCT BACKLOG │  (PO prioritizes everything)
   └────────┬─────────┘
            │  Sprint Planning picks top items
            ▼
   ┌──────────────────┐        Daily Standups
   │  SPRINT BACKLOG  │  ◄──── keep team in sync ────┐
   └────────┬─────────┘                              │
            │   team builds for 1-2 weeks ───────────┘
            ▼
   ┌──────────────────┐   Sprint Review   ┌──────────────┐
   │    INCREMENT     │ ────(demo)──────► │ Stakeholders │
   │ (working, "done")│ ◄───(feedback)─── └──────────────┘
   └────────┬─────────┘
            ▼
      Retrospective  ──►  improvements feed into next sprint  ──► (repeat)
```

---

## 3. Kanban

**Kanban** is another Agile method. **No fixed sprints** — work flows continuously.
You visualize everything on a **board** and limit how much is in progress.

```
   ┌──────────┬──────────────┬──────────────┬──────────┐
   │  TO DO   │ IN PROGRESS  │   REVIEW     │   DONE   │
   │          │   (WIP ≤ 3)  │  (WIP ≤ 2)   │          │
   ├──────────┼──────────────┼──────────────┼──────────┤
   │ [card]   │ [card]       │ [card]       │ [card]   │
   │ [card]   │ [card]       │              │ [card]   │
   │ [card]   │ [card]       │              │ [card]   │
   └──────────┴──────────────┴──────────────┴──────────┘
```

- **WIP limits** = max cards allowed in a column at once. *Why?* To stop everyone
  starting things and finishing nothing. **"Stop starting, start finishing."**
- Work is **pulled** into the next column when there's capacity.

### Kanban vs Scrum

| | Scrum | Kanban |
|--|-------|--------|
| Cadence | Fixed sprints (1-2 wks) | Continuous flow |
| Roles | PO, SM, Dev Team | No required roles |
| Change mid-cycle | Discouraged during a sprint | Add anytime |
| Best for | Planned feature work | Support, ops, steady streams of tasks |

> Many real teams do a hybrid (**Scrumban**): sprints for planning + a Kanban
> board to track flow. Mention this if your team isn't strictly one or the other.

---

## 4. ⭐ User Stories & Acceptance Criteria

A **user story** is a small, plain-English description of a feature **from the
user's point of view**. The classic format:

```
   As a   <type of user>,
   I want  <some goal>,
   so that <some benefit/reason>.
```

**Example (from Om's pharma world):**

> *As a* warehouse operator, *I want* to scan a product barcode, *so that* I can
> update stock levels without typing the product code manually.

The "so that" part matters — it captures the **why**, so the team builds the right
thing.

### Acceptance Criteria

Conditions that must be true for the story to be **accepted as done**. Often written
in **Given / When / Then**:

```
   Given a product with a valid barcode,
   When  the operator scans it,
   Then  the stock count for that product increases by one,
   And   the scan is logged with a timestamp.
```

> *Why:* Removes ambiguity. Everyone agrees up front what "done" means, so there's
> no argument later.

---

## 5. Story Points, Estimation & Velocity

### Story Points (relative estimation)

Instead of estimating in **hours**, teams estimate **effort/complexity** using
**story points** — usually a Fibonacci-ish scale: **1, 2, 3, 5, 8, 13...**

> *Why relative, not hours?* Humans are bad at absolute time estimates but good at
> **comparison**. "Is this harder than that 3-point story we did?" is easier to
> answer than "exactly how many hours?" Points also remove pressure — a slow day
> doesn't make a 3-point task suddenly bigger.

Analogy: ranking T-shirt sizes — **S / M / L / XL** — is easier and more reliable
than guessing exact measurements.

### Planning Poker

A team estimation game. Everyone privately picks a point value, then reveals at
once. Big differences (one says 2, one says 13) spark a **discussion** that
surfaces hidden complexity or misunderstandings. Then re-vote. *Why:* avoids
anchoring on the loudest voice and shares knowledge.

### Velocity

The **average number of story points** a team completes per sprint.

```
   Sprint 1: 20 pts   Sprint 2: 24 pts   Sprint 3: 22 pts
   ───────────────────────────────────────────────────────
   Velocity ≈ 22 pts / sprint  → use it to forecast future sprints
```

> *Why:* Helps **planning/forecasting**, not judging people. It's a team metric,
> not an individual KPI, and you don't compare velocity across teams.

---

## 6. The Daily Standup — the 3 Questions

Each person answers:

```
   1. What did I do  yesterday?
   2. What will I do  today?
   3. Any blockers /  impediments?
```

> *Why these three:* keep the team synced and **surface blockers fast** so the
> Scrum Master (or a teammate) can help. Keep it short — deep discussions go
> "offline" after the standup. It's a sync **for the team**, not a status report
> to a manager.

---

## 7. Definition of Done (DoD)

A **shared checklist** that says when a story is truly "done" — not just "code
written." A typical DoD:

```
   ☑ Code written & follows standards
   ☑ Unit tests written and passing
   ☑ Code reviewed (PR approved)
   ☑ Merged to main branch
   ☑ Acceptance criteria met
   ☑ Deployed to test/staging
   ☑ No known critical bugs
```

> *Why:* Prevents "it works on my machine" and half-finished work being called
> complete. Everyone agrees on the same bar of quality.

> **DoD vs Acceptance Criteria:** Acceptance criteria are **specific to one story**
> (does this feature behave right?). DoD is a **general quality bar for every
> story** (tested, reviewed, merged).

---

## 8. Epics vs Stories vs Tasks

A way to break big work into small pieces:

```
   EPIC: "Barcode-based warehouse management"
     │
     ├── STORY: "As an operator, I can scan to add stock"
     │      ├── TASK: build barcode parsing endpoint
     │      ├── TASK: update stock service logic
     │      └── TASK: add React scan screen
     │
     └── STORY: "As an operator, I can scan to remove stock"
            ├── TASK: ...
            └── TASK: ...
```

| Level | Size | Who thinks in it |
|-------|------|------------------|
| **Epic** | Large body of work, many stories, spans sprints | PO / product |
| **Story** | One user-facing feature, fits in a sprint | Whole team |
| **Task** | A technical sub-step of a story | Developers |

---

## 9. How a Feature Flows: Backlog → Done

```
   Idea / request
        │
        ▼
   ┌─────────────┐   PO writes & prioritizes a user story
   │ Product     │   (with acceptance criteria)
   │ Backlog     │
   └─────┬───────┘
         │  Sprint Planning + estimation (story points)
         ▼
   ┌─────────────┐
   │ Sprint      │   pulled into "To Do"
   │ Backlog     │
   └─────┬───────┘
         │  Dev picks it up → In Progress
         ▼
   Code  ─►  Pull Request  ─►  Code Review  ─►  Tests pass (CI)
         │
         ▼
   Merged  ─►  Deployed to test  ─►  meets Definition of Done
         │
         ▼
   Demoed at Sprint Review  ─►  ✅ DONE
```

> This is a great thing to walk through in an interview — it shows you understand
> the *whole lifecycle*, not just coding.

---

## 10. Common Interview / HR Questions (with sample answers for Om)

> 🎤 **"How does your team work / what's your development process?"**
> "We follow Scrum with two-week sprints. We have a product owner who maintains and
> prioritizes the backlog, and a scrum master who runs the ceremonies. Each sprint
> we do planning to pick and estimate stories, a daily standup to stay in sync and
> raise blockers, and at the end a review to demo our work plus a retrospective to
> improve. We track everything in Jira and follow a Definition of Done — code
> reviewed via PR, tests passing, merged, and deployed to our test environment."

> 🎤 **"What is a sprint retrospective?"**
> "It's a short meeting at the end of each sprint where the team reflects on what
> went well, what didn't, and what we'll improve next time. The point is continuous
> improvement of how we work — for example, in one retro we agreed to write clearer
> acceptance criteria because a few stories had been ambiguous."

> 🎤 **"How do you handle changing requirements?"**
> "That's expected in Agile — responding to change is one of its core values.
> Because we work in short sprints, changes get reprioritized in the backlog by the
> product owner and pulled into a future sprint rather than disrupting the current
> one. If something urgent comes mid-sprint, we discuss the trade-off with the PO
> and scrum master about what to swap out, since the team has a committed sprint
> goal."

> 🎤 **"What's a user story?"**
> "A short description of a feature from the user's perspective — 'As a [user], I
> want [goal], so that [benefit]' — with acceptance criteria that define when it's
> done. For example, 'As a warehouse operator, I want to scan a barcode so that I
> can update stock without manual entry.'"

> 🎤 **"What do you do in a daily standup?"**
> "We each say what we did yesterday, what we'll do today, and any blockers. It's
> a quick 15-minute sync — anything that needs a deep dive we take offline after."

> 🎤 **"How do you estimate work?"**
> "We use story points for relative effort, often with planning poker. We compare a
> new story to ones we've done before rather than guessing exact hours, which tends
> to be more reliable and less stressful."

> 🎤 **"What was a challenge with your process and how did you handle it?"**
> (Pick a real one.) "Early on our stories were sometimes too big to finish in a
> sprint. In a retro we decided to break them into smaller stories with clear
> acceptance criteria, which made our velocity steadier and reviews smoother."

> **Tip:** Always end process answers by tying back to *your* work at Liquify — it
> sounds genuine and specific.

---

## 11. Tools (brief)

| Tool | What it's for |
|------|---------------|
| **Jira** | The industry-standard tool for backlogs, sprints, boards, story points, and reporting (burndown charts, velocity). Most likely what Om's team uses. |
| **Trello** | Simpler, lightweight Kanban boards (cards in columns). Good for small teams/personal use. |
| **Confluence** | Documentation wiki, often paired with Jira. |
| **Azure DevOps / GitHub Projects** | Alternatives that combine boards with code/CI. |

> In an interview: "We manage our sprints and backlog in Jira — stories, story
> points, the sprint board, and burndown charts."

---

## ⚡ Rapid-Fire Q&A

1. **Q: What is Agile in one sentence?**
   A: A mindset of building software in small iterations with frequent feedback and adapting to change.

2. **Q: Name the 4 Agile Manifesto values.**
   A: Individuals & interactions over processes; working software over documentation; customer collaboration over contracts; responding to change over following a plan.

3. **Q: Agile vs Waterfall?**
   A: Waterfall is one big sequential plan with feedback at the end; Agile is iterative with feedback every sprint and welcomes change.

4. **Q: Is Agile the same as Scrum?**
   A: No. Agile is the mindset/umbrella; Scrum and Kanban are specific frameworks for doing Agile.

5. **Q: What are the 3 Scrum roles?**
   A: Product Owner (what/why), Scrum Master (process/facilitation), Development Team (how/build).

6. **Q: What does the Scrum Master do?**
   A: Facilitates ceremonies and removes blockers; a coach for the process, not a manager.

7. **Q: What does the Product Owner do?**
   A: Owns and prioritizes the product backlog and represents the customer's needs.

8. **Q: What are the 3 Scrum artifacts?**
   A: Product backlog, sprint backlog, and the increment.

9. **Q: Name the Scrum events.**
   A: Sprint planning, daily standup, sprint review, sprint retrospective (inside the sprint itself).

10. **Q: What is a sprint?**
    A: A fixed time-box (usually 1-2 weeks) in which the team delivers a working increment.

11. **Q: What is the sprint review vs retrospective?**
    A: Review demos the product to stakeholders for feedback; retrospective improves the team's process.

12. **Q: What are the 3 standup questions?**
    A: What I did yesterday, what I'll do today, any blockers.

13. **Q: What is Kanban?**
    A: A continuous-flow Agile method using a board with columns and WIP limits, no fixed sprints.

14. **Q: What are WIP limits and why?**
    A: A cap on items in progress per column, to stop starting too much and force finishing work.

15. **Q: Scrum vs Kanban?**
    A: Scrum uses fixed sprints and roles; Kanban is continuous flow with no required roles and changes anytime.

16. **Q: What is a user story?**
    A: A feature from the user's view: "As a [user], I want [goal], so that [benefit]."

17. **Q: What are acceptance criteria?**
    A: Conditions that must be true for a story to be accepted as done, often Given/When/Then.

18. **Q: What are story points?**
    A: A relative measure of effort/complexity (1,2,3,5,8...) instead of hours.

19. **Q: Why estimate in points, not hours?**
    A: People compare better than they predict absolute time; points are more reliable and less pressured.

20. **Q: What is planning poker?**
    A: A team estimation game where everyone reveals a point estimate at once, then discusses differences.

21. **Q: What is velocity?**
    A: The average story points a team completes per sprint, used for forecasting — not for judging individuals.

22. **Q: What is the Definition of Done?**
    A: A shared quality checklist (tested, reviewed, merged, deployed) that applies to every story.

23. **Q: DoD vs acceptance criteria?**
    A: Acceptance criteria are specific to one story; DoD is a general quality bar for all stories.

24. **Q: Epic vs story vs task?**
    A: Epic = large work spanning sprints; story = one user-facing feature in a sprint; task = a technical sub-step.

25. **Q: How do you handle changing requirements?**
    A: Agile welcomes change — the PO reprioritizes the backlog and changes go into a future sprint, protecting the current sprint goal.

26. **Q: What tool does your team use?**
    A: Jira for backlog, sprints, story points, the board, and burndown/velocity reports.
