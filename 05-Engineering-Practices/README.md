# 🛠️ Engineering Practices & Interview Process

The "everything else" pillar — the practical engineering topics and process knowledge a
**1.5-year developer** is expected to know, beyond DSA / design / core CS. These are the
questions that quietly decide interviews because most candidates under-prepare them.

> Same format as the rest of your bank: plain language, ASCII diagrams, 🎤 interview
> questions, ⭐ high-frequency, and a ⚡ Rapid-Fire Q&A at the end of each file.
> Tailored to your stack (Java/Spring, React/MERN) and your resume (security, Docker).

---

## 📁 Files

```
05-Engineering-Practices/
├── README.md                          ← you are here
├── 01-Testing.md                      JUnit, Mockito, test types, TDD, mocking
├── 02-Git-and-Version-Control.md      branching, merge vs rebase, conflicts, PRs
├── 03-Docker-and-CICD.md              ⭐ on your resume — images, containers, pipelines
├── 04-Web-Security-OWASP.md           ⭐ your domain — SQLi, XSS, CSRF, OWASP Top 10
├── 05-Microservices-and-Architecture.md   monolith vs microservices, API gateway
├── 06-Agile-and-Ways-of-Working.md    Scrum, sprints, standups, estimation
└── 07-Interview-Process-and-Rounds.md round-by-round guide + live-coding tips
```

---

## 🎯 Why these matter at your level

Interviewers assume a 1.5-year dev has *shipped real code with a team*. So they probe:
- **Do you test?** (Testing) — separates hobbyists from professionals.
- **Can you work in a team's codebase?** (Git, Agile, code review).
- **Do you understand deployment?** (Docker, CI/CD) — you list Docker, so expect it.
- **Do you write *secure* code?** (OWASP) — you build secure APIs, so they'll go deep.
- **Do you get architecture trade-offs?** (Microservices).

Plus `07-Interview-Process-and-Rounds.md` tells you exactly **what each round tests** so
nothing surprises you on the day.

---

## 📌 Priority order (given your resume)

1. **Web Security (04)** + **Docker/CI-CD (03)** — directly on your resume, highest catch-you-off-guard risk.
2. **Testing (01)** + **Git (02)** — asked in nearly every backend interview.
3. **Microservices (05)** + **Agile (06)** — round out the team/architecture picture.
4. **Interview Process (07)** — read once early, re-read before each interview.
