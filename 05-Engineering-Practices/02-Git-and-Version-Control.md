# Git & Version Control — A Beginner-Friendly Guide

> Goal: understand **why** version control exists and master the Git concepts interviewers love — branching, merge vs rebase, conflicts, reset vs revert, and how to describe your workflow.

---

## 1. What Is Version Control & Why?

**Version control** is a system that records changes to your code over time so you can:
- See **who** changed **what** and **when**,
- Go **back** to any earlier version,
- Let **many people** work on the same project without overwriting each other.

**Analogy:** It's like infinite "Save Game" slots plus a time machine. Mess up? Load an earlier save. Want to try something risky? Save first.

Without version control:
```
project_final.zip
project_final_v2.zip
project_final_REAL.zip
project_final_USE_THIS_ONE.zip   ← chaos
```

**Git** is the most popular version control tool. It's **distributed** — every developer has the *full* history on their own machine, not just a central copy. So you can commit, view history, and branch even offline.

---

## 2. Git Basics — The Three Areas

Git moves your changes through three stages before they're shared:

```
 Working Directory     Staging Area (Index)     Local Repo        Remote (GitHub)
 ┌──────────────┐       ┌──────────────┐       ┌──────────┐      ┌──────────────┐
 │ your edited  │  add  │  changes you │ commit│ snapshot │ push │  shared repo │
 │   files      │ ────► │  marked to   │ ────► │  saved   │ ───► │  for the team│
 │              │       │   save       │       │ w/ message│      │              │
 └──────────────┘       └──────────────┘       └──────────┘      └──────────────┘
        ▲                                                                │
        └──────────────────────── pull / fetch ◄─────────────────────────┘
```

- **Working directory** — your actual files where you edit.
- **Staging area** — a "shopping cart" of changes you've chosen to include in the next commit.
- **Local repository** — committed snapshots saved on your machine.
- **Remote** — the shared copy on GitHub/GitLab everyone syncs with.

**Why staging?** It lets you commit *selectively*. Maybe you changed 5 files but only 2 belong together logically — stage just those, commit, then handle the rest.

---

## 3. Core Commands

```bash
git clone <url>          # copy a remote repo to your machine (first time)
git status               # what's changed / staged / untracked
git add <file>           # stage a file   (git add .  stages everything)
git commit -m "message"  # save staged changes as a snapshot
git push                 # send your commits to the remote
git pull                 # fetch + merge remote changes into your branch
git fetch                # download remote changes WITHOUT merging
git log                  # view commit history
git log --oneline --graph# compact, visual history
git diff                 # show unstaged changes (line by line)
git diff --staged        # show staged changes
```

**`pull` vs `fetch` — important difference:**
- `git fetch` = "go check what's new on the remote, but don't touch my files." Safe, just downloads.
- `git pull` = `fetch` **+** `merge` = download AND combine into your branch right now.

```
fetch:  remote ──► your local repo (history updated, working files untouched)
pull:   remote ──► your local repo ──► merged into your working branch
```

Use `fetch` when you want to *look before you leap*.

---

## 4. Branching ⭐

A **branch** is an independent line of work. The default branch is usually `main`.

**Why branch?** So you can build a feature without breaking the stable `main` code. Everyone gets their own sandbox.

**Analogy:** `main` is the published book. A branch is a draft chapter you write separately, then merge in once it's good.

```
main:     A───B───C────────────F   (F = merge of feature)
                   \           /
feature:            D───E─────/
```

Commands:
```bash
git branch                       # list branches
git branch feature/add-login     # create a branch
git checkout feature/add-login   # switch to it
git switch feature/add-login     # newer way to switch
git checkout -b feature/add-login# create AND switch (shortcut)
git switch -c feature/add-login  # same, newer syntax
git merge feature/add-login      # merge that branch into current one
git branch -d feature/add-login  # delete a merged branch
```

Typical naming: `feature/...`, `bugfix/...`, `hotfix/...`.

---

## 5. Merge vs Rebase ⭐⭐ (The Classic Question)

Both combine work from one branch into another. The **difference is history shape**.

### Merge — keeps both histories, adds a "merge commit"

```
Before:                          After git merge:

main:     A───B───C              main:     A───B───C───────M
                   \                                 \     /
feature:            D───E         feature:            D───E
                                  (M = merge commit, ties them together)
```

- Preserves exactly what happened (true history).
- Creates an extra **merge commit**.
- History can look like a tangled subway map with many branches.

```bash
git checkout main
git merge feature
```

### Rebase — moves your commits to sit *on top* of the latest main

```
Before:                          After git rebase main (on feature):

main:     A───B───C              main:     A───B───C
                   \                                 \
feature:            D───E         feature:            D'───E'
                                  (D,E replayed as new commits D',E' on top of C)
```

- Produces a **clean, straight, linear history** (no merge commits).
- **Rewrites commit history** — D and E become *new* commits D' and E'.

```bash
git checkout feature
git rebase main
```

### When to use which

| Use **merge** when... | Use **rebase** when... |
|-----------------------|------------------------|
| The branch is **shared/public** | Cleaning up **your own local** commits before sharing |
| You want to preserve true history | You want a clean, linear history |
| Merging a feature into main (team) | Updating your feature branch with latest main |

### ⚠️ The golden rule
> **Don't rebase commits that others have already pulled (shared/public branches).**

Why? Rebase *rewrites* commit IDs. If a teammate already has the old commits and you rewrite them, their history and yours diverge — causing painful conflicts and confusion. Rebase only **local, unpushed** work.

🎤 **Q: Merge or rebase — which is better?**
Neither is universally better. Merge preserves real history and is safe for shared branches. Rebase gives clean linear history, great for tidying local commits — but never rebase public/shared branches because it rewrites history.

---

## 6. Merge Conflicts ⭐

### Why they happen
A conflict occurs when **two branches change the same lines** of the same file differently. Git can auto-merge most things, but here it can't decide — *you* must choose.

```
main changed line 10 →  price = 100;
feature changed line 10 → price = 150;
                          ↑ Git: "I don't know which one you want!"
```

### What it looks like
Git marks the conflict right in the file:

```java
<<<<<<< HEAD
price = 100;          // version on your current branch
=======
price = 150;          // version coming from the other branch
>>>>>>> feature
```

### How to resolve — step by step
1. Run `git status` to see which files conflict.
2. Open each file, find the `<<<<<<<`, `=======`, `>>>>>>>` markers.
3. **Edit** the file to the correct final result — delete the markers and keep what you want (maybe a mix of both).
4. `git add <file>` to mark it resolved.
5. `git commit` (for a merge) or `git rebase --continue` (if rebasing).

```bash
git status                  # see conflicted files
# ...edit files, remove markers...
git add resolved_file.java
git commit                  # finish the merge
```

**Tip:** Conflicts aren't errors or failures — they're Git asking a smart question. Pull/rebase often to keep conflicts small.

---

## 7. Fast-Forward vs 3-Way Merge

### Fast-forward merge
If `main` has **no new commits** since you branched, Git just slides `main`'s pointer forward. No merge commit needed.

```
Before:   main: A───B        feature: A───B───C───D
After FF: main: A───B───C───D   (just moved the pointer)
```

### 3-way merge
If **both** branches moved on, Git can't fast-forward. It uses three points — the two branch tips and their **common ancestor** — to create a **merge commit**.

```
main:     A───B───C
                   \
                    M   ← merge commit (3-way)
                   /
feature:  A───B───D
```

So: fast-forward = simple pointer move (linear). 3-way = both sides changed, needs a merge commit.

---

## 8. Common Workflows (brief)

| Workflow | Idea | Good for |
|----------|------|----------|
| **Feature Branch** | Each feature on its own branch, merged via PR | Almost everyone |
| **Git Flow** | Strict branches: `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Big projects, scheduled releases |
| **GitHub Flow** | Just `main` + short-lived feature branches, deploy from `main` | Web apps, continuous deployment |
| **Trunk-Based** | Everyone commits to `main` (trunk) often, tiny branches | Fast teams with strong CI |

```
GitHub Flow (simple, common):

main: ────●────────●─────────●──►
           \      /  \      /
   feature: ●────●    ●────●   (short-lived branches, merged via PR)
```

**For Om:** Feature-branch + GitHub Flow is the most common in modern teams — branch off `main`, open a PR, get review, merge.

---

## 9. Pull Requests & Code Review Etiquette

A **Pull Request (PR)** asks the team to review and merge your branch into `main`.

Good PR habits:
- **Small & focused** — easier to review than a 2,000-line monster.
- **Clear title + description** — what changed and *why*.
- **Link the ticket/issue.**
- **Self-review first** — read your own diff before requesting review.
- **Ensure tests pass** (CI green) before asking.

As a **reviewer**:
- Be kind and specific — critique the code, not the person.
- Ask questions ("Could this be null here?") rather than commands.
- Approve when good; don't nitpick endlessly (avoid bikeshedding).
- Distinguish "must fix" from "nice to have" (use "nit:" for minor).

---

## 10. Useful Commands

### Stash — shelve work temporarily
You're mid-feature and need to switch branches *now*, but don't want to commit half-done work.

```bash
git stash            # save changes away, clean working dir
git stash list       # see stashes
git stash pop        # bring the latest stash back (and remove it)
git stash apply      # bring it back but keep it in the stash list
```

### Reset vs Revert vs Checkout ⭐ (the big one)

| Command | What it does | Rewrites history? | Use when |
|---------|-------------|-------------------|----------|
| **reset** | Moves the branch pointer back; can unstage or delete commits | **Yes** | Undo *local, unpushed* commits |
| **revert** | Creates a **new** commit that undoes a previous one | No (safe) | Undo a commit that's **already pushed/shared** |
| **checkout** | Switches branches OR restores files to a past state | No | Move around / discard file changes |

```bash
# RESET — three flavors:
git reset --soft  HEAD~1   # undo last commit, KEEP changes staged
git reset --mixed HEAD~1   # undo last commit, keep changes unstaged (default)
git reset --hard  HEAD~1   # undo last commit AND DISCARD changes (dangerous!)

# REVERT — safe undo for shared history:
git revert <commit>        # makes a new commit that reverses it

# CHECKOUT / RESTORE a file:
git checkout -- file.java  # discard unstaged changes to a file
git restore file.java      # newer equivalent
```

**The rule:** Pushed already? Use **revert** (it doesn't rewrite shared history). Only local? **reset** is fine.

```
reset:  history: A─B─C─D   →   A─B   (C,D gone — rewrites history)
revert: history: A─B─C─D   →   A─B─C─D─D'  (D' undoes D — history preserved)
```

### Cherry-pick — grab one commit from another branch
```bash
git cherry-pick <commit>   # apply just that one commit here
```
Useful for porting a single bug fix without merging the whole branch.

### Squash — combine many commits into one
Cleans up "wip", "fix typo", "oops" commits into one tidy commit (often done when merging a PR — "Squash and merge").
```bash
git rebase -i HEAD~3       # interactively squash last 3 commits
```

---

## 11. .gitignore

A `.gitignore` file lists files/folders Git should **not** track (don't commit secrets, build output, or huge dependency folders).

```gitignore
# Java / Spring
target/
*.class
application-secret.properties

# Node / React
node_modules/
build/
.env

# OS / IDE
.DS_Store
.idea/
*.log
```

**Why?** `node_modules/` is huge and re-installable; `.env` holds secrets (API keys, DB passwords) that must **never** go into Git history.

---

## 12. HEAD & Detached HEAD

**HEAD** is a pointer to "where you are right now" — usually the tip of your current branch.

```
HEAD → main → commit C
```

**Detached HEAD** happens when you check out a *specific commit* instead of a branch:
```bash
git checkout a1b2c3d   # HEAD now points directly at a commit, not a branch
```
```
HEAD → commit a1b2c3d   (no branch attached — "detached")
```
You can look around, but **new commits here can get lost** because no branch tracks them. To save work, create a branch: `git switch -c new-branch`.

---

## 13. The "I Messed Up" Cheat Table 🆘

| Situation | Fix |
|-----------|-----|
| Wrong commit message (last commit) | `git commit --amend -m "new msg"` |
| Forgot to add a file to last commit | `git add file; git commit --amend --no-edit` |
| Want to undo last local commit, keep changes | `git reset --soft HEAD~1` |
| Want to throw away last local commit + changes | `git reset --hard HEAD~1` |
| Undo a commit that's already pushed | `git revert <commit>` |
| Discard changes to one file | `git restore file` (or `git checkout -- file`) |
| Switched branch but had uncommitted work | `git stash` then `git stash pop` later |
| Committed to wrong branch | stash/`reset` it, switch branch, re-apply |
| Recover "lost" commits after a bad reset | `git reflog` then `git checkout <hash>` |

**`git reflog` is your safety net** — it records *everywhere* HEAD has been, so you can usually recover work even after a `reset --hard`.

---

## 14. Tags & Releases

A **tag** marks a specific commit, usually a release version.

```bash
git tag v1.0.0                    # lightweight tag
git tag -a v1.0.0 -m "Release 1"  # annotated tag (recommended, has metadata)
git push origin v1.0.0            # push the tag to remote
git tag                           # list tags
```

Tags don't move (unlike branches) — `v1.0.0` always points to the same commit. GitHub turns tags into **Releases** with notes and downloadable assets.

---

## 15. How to Describe Your Git Workflow in an Interview 🎤⭐

A strong, concrete answer:

> "I use a feature-branch workflow with GitHub Flow. I branch off `main` (e.g. `feature/order-dispatch`), commit small focused changes with clear messages, and keep my branch up to date by rebasing onto `main` locally for a clean history — but I never rebase shared branches. When ready I open a **pull request**, make sure CI and tests pass, and request review. After approval we squash-and-merge to keep `main` tidy. For conflicts I resolve them manually by editing the marked sections. If I push a bad change I use `git revert` since it's already shared, and for local mistakes I use `git reset` or `git reflog` to recover."

Why it works: shows a **real branch name**, the **merge-vs-rebase rule**, **PR/review**, **conflict handling**, and **reset-vs-revert judgment** — all the things interviewers probe.

---

## ⚡ Rapid-Fire Q&A

1. **Q: What is version control?** A: A system that tracks code changes over time, allowing rollback and team collaboration.
2. **Q: Why is Git "distributed"?** A: Every clone has the full history; you can commit/branch offline.
3. **Q: Three Git areas?** A: Working directory, staging area, repository (local), then remote.
4. **Q: What does staging do?** A: Lets you choose exactly which changes go into the next commit.
5. **Q: `git fetch` vs `git pull`?** A: Fetch only downloads; pull = fetch + merge into your branch.
6. **Q: What is a branch?** A: An independent line of development, isolated from `main`.
7. **Q: Create and switch to a branch in one command?** A: `git checkout -b name` or `git switch -c name`.
8. **Q: Merge vs rebase?** A: Merge keeps history + adds a merge commit; rebase rewrites commits onto the target for linear history.
9. **Q: Golden rule of rebase?** A: Never rebase shared/public branches — it rewrites history.
10. **Q: What causes a merge conflict?** A: Two branches changing the same lines differently.
11. **Q: How do you resolve a conflict?** A: Edit the marked sections to the desired result, remove markers, `git add`, then commit.
12. **Q: What's a fast-forward merge?** A: When the target hasn't moved, Git just advances the pointer — no merge commit.
13. **Q: What's a 3-way merge?** A: Both branches moved; Git uses the common ancestor to create a merge commit.
14. **Q: reset vs revert?** A: Reset rewrites history (local use); revert adds a new undo commit (safe for pushed code).
15. **Q: Difference between `reset --soft`, `--mixed`, `--hard`?** A: Soft keeps changes staged, mixed keeps them unstaged, hard discards them.
16. **Q: What does `git stash` do?** A: Temporarily shelves uncommitted changes so you can switch context.
17. **Q: What is cherry-pick?** A: Applies a single commit from another branch onto the current one.
18. **Q: What is squashing?** A: Combining multiple commits into one cleaner commit.
19. **Q: What is `.gitignore` for?** A: Listing files Git should not track (secrets, build output, node_modules).
20. **Q: What is HEAD?** A: A pointer to your current location, usually the tip of the current branch.
21. **Q: What is detached HEAD?** A: HEAD points at a commit (not a branch); new commits there can be lost.
22. **Q: How do you recover lost commits?** A: `git reflog` to find them, then checkout the hash.
23. **Q: Lightweight vs annotated tag?** A: Annotated has metadata (author, message, date); preferred for releases.
24. **Q: What is a pull request?** A: A request to review and merge your branch into another, the basis for code review.
25. **Q: Good commit message style?** A: Short imperative summary ("Add order validation") plus why, if needed.
26. **Q: What is GitHub Flow?** A: `main` plus short-lived feature branches merged via PR, deploy from `main`.
27. **Q: How do you undo a pushed commit safely?** A: `git revert <commit>` — it doesn't rewrite shared history.
