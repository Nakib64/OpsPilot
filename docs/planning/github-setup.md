# GitHub Repository Setup Guide

This document walks through the complete GitHub and local setup you do in Phase 0, before writing any application code.

---

## Step 1: Create the GitHub Repository

1. Go to github.com and create a new repository
2. Name: `opspilot`
3. Visibility: **Public** (portfolio projects must be visible)
4. Initialize with: `README.md` (check this box)
5. `.gitignore` template: **Node** (you'll add Python ignores manually)
6. License: MIT

---

## Step 2: Clone Locally

```bash
git clone https://github.com/YOUR_USERNAME/opspilot.git
cd opspilot
```

---

## Step 3: Configure Git Identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --global core.editor "code --wait"   # VS Code as Git editor
git config --global pull.rebase false
```

---

## Step 4: Set Up .gitignore

Replace the default `.gitignore` with this comprehensive version:

```gitignore
# Environment variables — NEVER commit these
.env
.env.local
.env.*.local

# Node.js
node_modules/
dist/
build/
.next/
*.js.map

# Python
__pycache__/
*.pyc
*.pyo
*.pyd
.venv/
venv/
env/
*.egg-info/
.pytest_cache/
.mypy_cache/
htmlcov/
.coverage

# Docker
*.log

# Database
*.sqlite
*.db

# IDE
.vscode/settings.json
.idea/
*.swp
*.swo
.DS_Store

# Secrets (extra safety)
*.pem
*.key
*.cert
secrets/
```

---

## Step 5: Set Up Branch Protection on `main`

1. Go to your repository on GitHub
2. Settings → Branches → Add branch protection rule
3. Branch name pattern: `main`
4. Enable:
   - ✅ Require a pull request before merging
   - ✅ Require status checks to pass before merging (add your CI check name after Phase 1)
   - ✅ Do not allow bypassing the above settings
5. Save

---

## Step 6: Create GitHub Issue Templates

Create these files:

**`.github/ISSUE_TEMPLATE/feature.md`**
```markdown
---
name: Feature
about: New functionality
labels: feature
---

## What
<!-- What will this feature do? -->

## Why
<!-- Why is it needed? What problem does it solve? -->

## Acceptance Criteria
<!-- What must be true for this issue to be Done? -->
- [ ] 
- [ ] 
- [ ] 

## Technical Notes
<!-- Implementation notes, relevant files, libraries to use -->

## Definition of Done
- [ ] Code written and working locally
- [ ] Tests written and passing
- [ ] PR opened and self-reviewed
- [ ] CI passing
- [ ] Merged to main
- [ ] Issue closed
```

**`.github/ISSUE_TEMPLATE/bug.md`**
```markdown
---
name: Bug
about: Something is broken
labels: bug
---

## What happened
<!-- Describe the bug -->

## Steps to reproduce
1. 
2. 
3. 

## Expected behavior
<!-- What should happen? -->

## Actual behavior
<!-- What actually happens? -->

## Root cause (if known)

## Fix
<!-- What needs to change? -->
```

**`.github/PULL_REQUEST_TEMPLATE.md`**
```markdown
## What this PR does
<!-- 1-3 sentences -->

## Why
Closes #

## Changes
- 
- 

## How to test manually
1. 
2. 

## Self-review checklist
- [ ] Read my own diff before marking ready
- [ ] Input validation on all new endpoints
- [ ] Authentication required where needed
- [ ] No hardcoded secrets
- [ ] No debug prints in production code paths
- [ ] Tests added for new behaviour
- [ ] CI passing
```

---

## Step 7: Create GitHub Milestones

Create these milestones in GitHub (Issues → Milestones → New milestone):

```
Phase 0 — Environment Setup
Phase 1 — NestJS Backend
Phase 2 — FastAPI Foundation
Phase 3 — Knowledge System (RAG)
Phase 4 — LLM Integration
Phase 5 — Agent Workflow
Phase 6 — MCP Tools
Phase 7 — Human Approval
Phase 8 — Evaluation Suite
Phase 9 — Observability
Phase 10 — Security Hardening
Phase 11 — Deployment
Phase 12 — Final Polish
```

---

## Step 8: Create Labels

Go to Issues → Labels. Add:

| Label | Colour |
|---|---|
| `feature` | `#0075ca` (blue) |
| `bug` | `#d73a4a` (red) |
| `chore` | `#cfd3d7` (grey) |
| `docs` | `#e4e669` (yellow) |
| `security` | `#e4761b` (orange) |
| `blocked` | `#8b0000` (dark red) |
| `in-progress` | `#0e8a16` (green) |

---

## Step 9: Create Your First Phase Issues

Before writing any code for Phase 1, create all Phase 1 issues with:
- Descriptive title (matches what the branch name will be)
- Acceptance criteria filled in
- Assigned to `Phase 1 — NestJS Backend` milestone
- Label: `feature`

This takes 30–45 minutes but prevents you from starting work without a clear definition of done.

---

## Step 10: CI Pipeline Skeleton

Create this file now. It will grow as phases progress:

**`.github/workflows/ci.yml`**
```yaml
name: CI

on:
  push:
    branches: ["**"]
  pull_request:
    branches: [main]

jobs:
  # Phase 1+: NestJS tests
  test-backend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: backend/package-lock.json
      - run: npm ci
      - run: npm run lint
      - run: npm test

  # Phase 2+: FastAPI tests
  test-ai-service:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ai-service
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements.txt
      - run: pip install pytest pytest-asyncio httpx
      - run: pytest tests/ -v
```

> At Phase 0, `backend/` and `ai-service/` don't exist yet. CI will fail. That is fine — the pipeline infrastructure is in place, and it will pass once Phase 1 and 2 code exists.

---

## Step 11: Initial Project Commit

```bash
# From the repo root
git checkout -b chore/phase-00-project-structure
git add .github/ .gitignore
git commit -m "chore(init): add github templates, branch protection, ci skeleton, gitignore"
git push origin chore/phase-00-project-structure
```

Then open a PR → self-review → merge.

**You are now operating like a professional engineering team.**
