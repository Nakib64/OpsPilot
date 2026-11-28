# Engineering Working Structure

> You are one developer. But you will work like you are on a team.

This document defines how you will operate on this project: how code is branched, committed, reviewed, tracked, and released. Following these practices does two things simultaneously — it teaches you how professional engineering teams actually operate, and it makes your GitHub repository look like serious engineering work, not a weekend hack.

---

## Why Follow Company Structure as a Solo Developer?

When you join an engineering team at a real company, they will expect you to:

- Create a branch for every piece of work
- Write a clear commit message
- Open a pull request and have it reviewed before merging
- Track work as issues with acceptance criteria
- Never push directly to `main`
- Write a description of what changed and why

If you have never practiced this, your first weeks on the job will be spent learning process instead of contributing. If you have already practiced it on your own project, you will be immediately productive.

There is also a portfolio benefit: a repository with real branching history, well-written commit messages, closed issues, and merged pull requests looks like a professional project. A repository with a single branch and "fix stuff" commit messages does not.

---

## 1. Repository Structure

```
opspilot/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml               ← Runs tests on every PR
│   │   └── deploy.yml           ← Deploys on merge to main
│   ├── PULL_REQUEST_TEMPLATE.md ← Checklist every PR must complete
│   └── ISSUE_TEMPLATE/
│       ├── feature.md           ← Template for new feature issues
│       ├── bug.md               ← Template for bug report issues
│       └── task.md              ← Template for task issues
├── docs/                        ← All documentation
├── frontend/                    ← Next.js app
├── backend/                     ← NestJS app
├── ai-service/                  ← FastAPI app
├── mcp-server/                  ← MCP diagnostic server
├── evaluation/                  ← Test cases and evaluation runner
├── infrastructure/              ← Docker, Kubernetes, CI/CD config
├── .env.example                 ← All env vars documented
├── docker-compose.yml           ← Local development
├── docker-compose.prod.yml      ← Production configuration
├── CHANGELOG.md                 ← What changed in each version
└── README.md                    ← The project face
```

---

## 2. Branching Strategy — GitHub Flow (Simplified GitFlow)

Large companies use different strategies. You will use a simplified version of **GitHub Flow** — the same strategy used by GitHub itself and most modern engineering teams.

### The Rules

```
main          ← Production-ready code ONLY. Never push here directly.
  │
  └─ feature/phase-01-nestjs-auth         ← Feature branches
  └─ feature/phase-03-pgvector-setup
  └─ fix/approval-status-not-updating
  └─ chore/update-dependencies
  └─ docs/add-rag-architecture-diagram
```

### Branch Naming Convention

```
feature/<short-description>      New functionality
fix/<short-description>          Bug fix
chore/<short-description>        Maintenance (deps, config, tooling)
docs/<short-description>         Documentation only
refactor/<short-description>     Code restructure, no behavior change
test/<short-description>         Adding or fixing tests
```

**Examples:**
```
feature/phase-01-nestjs-auth
feature/phase-02-fastapi-setup
feature/phase-03-pgvector-rag
feature/phase-04-llm-classification
fix/jwt-token-expiry-not-enforced
fix/agent-state-not-persisting-after-restart
chore/add-eslint-config
chore/upgrade-langchain-0.3
docs/update-database-schema-diagram
refactor/split-agent-nodes-into-separate-files
test/add-approval-security-tests
```

### Why Never Directly Commit to `main`?

In a real company, `main` has branch protection rules:
- Direct pushes are blocked
- At least one review is required (or CI must pass for solo)
- Status checks must pass before merging

You will set up the same rules on GitHub. This forces you to work through the proper process, even when you are the only person.

### Branch Protection Setup (GitHub)

Go to your repository → Settings → Branches → Add rule:
- Branch pattern: `main`
- ☑ Require status checks to pass before merging (select your CI workflow)
- ☑ Require branches to be up to date before merging
- ☑ Do not allow bypassing the above settings

This means even you cannot push to `main` directly. You must open a PR, wait for CI to pass, then merge.

---

## 3. Issue Tracking — GitHub Issues as Your Jira

Every piece of work starts as an issue. You do not start coding until there is an issue describing what you are going to build.

### Issue Types

**Feature Issue** (for new functionality):
```markdown
## What
Implement JWT authentication in the NestJS backend.

## Why
Users need to authenticate before accessing any incident data.
The API should return 401 for unauthenticated requests.

## Acceptance Criteria
- [ ] POST /auth/login with valid credentials returns a JWT
- [ ] POST /auth/login with invalid credentials returns 401
- [ ] GET /incidents without token returns 401
- [ ] GET /incidents with expired token returns 401
- [ ] JWT contains: userId, email, role, exp

## Technical Notes
- Use @nestjs/jwt and passport-jwt
- Hash passwords with bcrypt (12 rounds)
- JWT expiry: 24h (configurable via env var)

## Definition of Done
- [ ] Code written and working locally
- [ ] Tests written and passing
- [ ] PR opened and self-reviewed
- [ ] CI passing
- [ ] Merged to main
```

**Bug Issue** (for defects):
```markdown
## What happened
When a user submits an empty ticket description, the API returns 500 instead of 400.

## Steps to reproduce
1. POST /incidents with { "title": "Test", "description": "" }
2. Response: 500 Internal Server Error

## Expected behavior
Response: 400 Bad Request with validation error message.

## Root cause (if known)
class-validator @IsNotEmpty() may not be applied to description field.

## Fix
Add @IsNotEmpty() @MinLength(20) to description in CreateIncidentDto.
```

### Labels to Use

| Label | Colour | Meaning |
|---|---|---|
| `feature` | Blue | New functionality |
| `bug` | Red | Something broken |
| `chore` | Grey | Maintenance work |
| `docs` | Yellow | Documentation |
| `phase-00` through `phase-12` | Purple | Which phase this belongs to |
| `security` | Orange | Security-related |
| `blocked` | Dark red | Cannot proceed, waiting on something |
| `in-progress` | Green | Currently being worked on |

### Milestones = Phases

Create one GitHub Milestone per phase:
- Milestone: `Phase 0 — Environment Setup`
- Milestone: `Phase 1 — NestJS Backend`
- Milestone: `Phase 2 — FastAPI Foundation`
- Milestone: `Phase 3 — Knowledge System (RAG)`
- ... through `Phase 12 — Final Polish`

Every issue belongs to a milestone. This lets you see: "Phase 3 is 7/10 issues closed."

---

## 4. Commit Message Convention — Conventional Commits

This is the standard used at Google, Shopify, and most large engineering organizations.

### Format

```
<type>(<scope>): <short description>

[optional body]

[optional footer — references issue, breaking changes]
```

### Types

| Type | When to use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `chore` | Dependency updates, config, tooling |
| `docs` | Documentation changes |
| `refactor` | Code restructure with no behavior change |
| `test` | Adding or modifying tests |
| `style` | Formatting, whitespace (no logic change) |
| `perf` | Performance improvement |
| `ci` | CI/CD pipeline changes |

### Scopes (for OpsPilot)

| Scope | Covers |
|---|---|
| `auth` | Authentication and authorization |
| `incidents` | Incident and ticket management |
| `approvals` | Approval workflow |
| `audit` | Audit logging |
| `agent` | LangGraph agent workflow |
| `rag` | RAG system (chunking, embedding, retrieval) |
| `llm` | LLM client and prompts |
| `mcp` | MCP server and tools |
| `db` | Database schema, migrations |
| `api` | API endpoints |
| `frontend` | Next.js UI |
| `infra` | Docker, CI/CD, Kubernetes |
| `eval` | Evaluation suite |
| `security` | Security-related changes |
| `config` | Configuration and environment variables |

### Examples

```
feat(auth): implement JWT login endpoint with bcrypt password verification

fix(agent): handle LLM timeout error with exponential backoff retry

chore(deps): upgrade langchain to 0.3.1

docs(rag): add chunking strategy diagram to architecture doc

refactor(agent): split nodes.py into separate files per node

test(approvals): add security test for approval bypass attempt

feat(mcp): implement get_service_health tool with permission enforcement

fix(db): correct pgvector cosine similarity query operator

feat(agent): add human approval interrupt to propose_action node

ci: add evaluation threshold check to CI pipeline
```

### How to Write a Good Commit Message

**Bad:**
```
fix stuff
update
wip
```

**Good:**
```
fix(approvals): return 400 when attempting to decide an already-resolved approval

Previously the endpoint returned 500 (unhandled exception). Added explicit
check in ApprovalsService.decide() that throws BadRequestException when
approval.status is not PENDING.

Closes #47
```

The body explains *why*, not just *what*. The footer references the issue.

---

## 5. Pull Request Process

Even as a solo developer, you open a PR for every branch before merging to `main`.

### Why Solo PRs Are Worth It

1. The PR description forces you to articulate what you built and why
2. The diff review catches mistakes you missed while writing
3. The CI pipeline runs and must pass before you merge
4. The commit history stays clean (no "wip" commits in main)
5. The PR history documents the project's evolution

### PR Template (`.github/PULL_REQUEST_TEMPLATE.md`)

```markdown
## What this PR does
<!-- 1-3 sentences describing the change -->

## Why
<!-- Why was this change needed? Link to the issue it closes -->

Closes #

## Changes
<!-- List the main changes -->
- 
- 
- 

## How to test
<!-- Steps to manually verify the feature works -->
1. 
2. 
3. 

## Self-review checklist
- [ ] I read my own diff carefully before marking ready
- [ ] All new code has appropriate comments where non-obvious
- [ ] New endpoints have input validation
- [ ] Sensitive data is not logged
- [ ] No hardcoded secrets or credentials
- [ ] Tests are added for new functionality
- [ ] CI is passing
- [ ] Documentation is updated if needed

## Notes for reviewer
<!-- Anything a reviewer should pay particular attention to -->
```

### PR Merge Strategy

Use **Squash and merge** for most PRs. This takes all commits on a branch and squashes them into one clean commit on `main`, with the PR title as the commit message.

This keeps `main`'s history clean and readable:
```
feat(auth): implement JWT login endpoint (#12)
feat(rag): add document chunking and pgvector storage (#18)
feat(agent): implement LangGraph investigation workflow (#31)
fix(approvals): block execution when approval not confirmed (#35)
```

---

## 6. Sprint Structure — 2-Week Sprints

Large companies run work in sprints (usually 1–2 weeks). Each sprint has:
- A goal (what will be accomplished)
- A set of issues committed to the sprint
- A review at the end (what was done, what wasn't, why)

### For Solo Development: Weekly Sprints

2-week sprints are for teams. For solo work, use **1-week sprints**. Every Monday morning:

1. **Sprint Review (15 minutes):** Look at last week. What was planned? What was done? What was not done and why?
2. **Sprint Planning (30 minutes):** Select issues for this week from the current phase milestone. Be realistic — 3–5 issues per week is a good pace.
3. **Update issue labels:** Mark in-progress issues, unblock blocked ones.

### Sprint Retrospective (Solo Version)

At the end of each sprint, write 3 things in a scratch file:

```markdown
# Sprint N Retrospective — Week of [date]

## What went well
- 

## What didn't go well
- 

## What I will do differently next sprint
- 
```

This is not bureaucracy. It is the fastest way to notice patterns in what slows you down.

---

## 7. Code Review — Self-Review Process

You have no teammate to review your code. Your alternative is a **structured self-review**:

### The Self-Review Checklist

After writing code, before opening the PR, do this:

1. **Close your editor and take a break** (minimum 30 minutes). Fresh eyes catch mistakes tired eyes miss.

2. **Read the diff from top to bottom** in GitHub's PR view, not in your editor. The different formatting reveals different things.

3. For every function:
   - What happens if the input is null or empty?
   - What happens if the database is down?
   - What happens if the LLM returns invalid JSON?
   - What happens if the user has the wrong role?

4. For every new API endpoint:
   - Is input validated?
   - Is authentication required?
   - Is authorization checked?
   - Are errors handled gracefully (not leaking stack traces)?

5. For every database change:
   - Is there a migration?
   - Are indexes defined where needed?
   - Are constraints enforced at the database level, not just the application level?

---

## 8. Definition of Done

A piece of work is **done** when ALL of the following are true:

| Criterion | Description |
|---|---|
| Code works | Feature functions as described in the issue |
| Tests pass | All existing tests still pass; new tests cover the new feature |
| CI passes | GitHub Actions pipeline runs green |
| Self-reviewed | PR diff has been read carefully |
| No secrets | No credentials, API keys, or passwords in source code |
| Documented | If a new concept was introduced, it's documented (at minimum in code comments) |
| Merged | The PR is merged to `main` via squash merge |
| Issue closed | The GitHub issue is closed with a reference to the merge commit |

Work is **not done** when:
- It works on your machine but CI fails
- Tests are skipped
- The PR hasn't been merged
- You are "just going to clean it up later"

---

## 9. Git Commands You Need to Know

```bash
# Start a new feature
git checkout main
git pull origin main
git checkout -b feature/phase-01-nestjs-auth

# Daily workflow
git status                          # See what changed
git add <file>                      # Stage specific files (never: git add .)
git commit -m "feat(auth): ..."    # Commit with conventional message

# Before opening a PR
git fetch origin main
git rebase origin/main              # Bring your branch up to date with main

# Push your branch
git push origin feature/phase-01-nestjs-auth

# After PR is merged, clean up
git checkout main
git pull origin main
git branch -d feature/phase-01-nestjs-auth
```

**Why `git add <file>` instead of `git add .`?**
`git add .` stages everything, including files you didn't intend to commit (temporary files, debug prints, `.env`). Always stage explicitly. If you have many files in one logical change, that's fine — but choose each one consciously.

---

## 10. Architecture Decision Records (ADRs)

Large companies document *why* significant technical decisions were made, not just *what* was decided. This is an Architecture Decision Record (ADR).

You already have `docs/planning/decisions.md` which serves this purpose. As you build and discover new decisions, add them there.

Format for new decisions:

```markdown
## Decision N: [Short Title]

**Date:** YYYY-MM-DD
**Status:** Accepted

**Decision:** [What was decided]

**Alternatives considered:**
- Option A: [pros/cons]
- Option B: [pros/cons]

**Why this:**
[Reasoning]

**Consequences:**
[What this decision means for the project going forward]
```

---

## 11. Versioning and CHANGELOG

Use **Semantic Versioning**: `MAJOR.MINOR.PATCH`

For this project, the approach is:
- `0.1.0` — Phase 1 complete (NestJS incident API + auth working)
- `0.2.0` — Phase 2 complete (FastAPI + pgvector DB + internal comms)
- `0.3.0` — Phase 3 complete (RAG ingestion and search working)
- `0.4.0` — Phase 4 complete (LLM structured classification & analysis)
- `0.5.0` — Phase 5 complete (LangGraph agent workflow working)
- `0.6.0` — Phase 6 complete (MCP tools integrated)
- `0.7.0` — Phase 7 complete (Human approval workflow & worker)
- `0.8.0` — Phase 8 complete (Evaluation suite with 50+ cases)
- `0.9.0` — Phase 9–10 complete (Observability & security hardening)
- `1.0.0` — Phase 11–12 complete (Deployed platform, local inference, polished UI & docs)

Create a GitHub Release for each version. Tag it (`git tag v0.1.0`).

**CHANGELOG.md** (keep this updated):
```markdown
# Changelog

## [0.3.0] - 2027-01-15
### Added
- Document ingestion script with chunking and embedding
- POST /knowledge/search endpoint
- 10+ seed documents for the knowledge base

## [0.1.0] - 2026-12-15
### Added
- NestJS backend with JWT authentication and RBAC
- PostgreSQL with initial schema migration
- Docker Compose for local development
- Incident CRUD API
```

---

## 12. Daily Work Rhythm

This is what a professional engineering day looks like:

```
Morning (start of session)
  1. git pull origin main — are there any changes?
  2. Open GitHub Issues — what is in-progress?
  3. Write down in plain text: what will I accomplish today?

During work
  4. Work on ONE issue at a time (not three half-finished things)
  5. Commit regularly — not at the end of the day
     Every time you finish a coherent unit of work, commit
  6. When you get stuck: read the official documentation first
     Then look at examples. Then ask for help. Never ask first.

End of session
  7. Commit everything that works (even if incomplete)
  8. Push your branch
  9. Write one line in a scratch note: what did I do? what blocked me?
  10. If the day was bad: document the blocker as a note in the issue
```

The daily note is for you, not for anyone else. It takes 2 minutes and prevents you from spending the next session trying to remember where you left off.
