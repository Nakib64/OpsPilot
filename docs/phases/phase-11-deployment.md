# Phase 11: Deployment (Docker, CI/CD & Kubernetes)

**Duration:** Weeks 23–24 (10 working days)  
**GitHub Milestone:** `Phase 11 — Deployment`  
**Label:** `phase-11`  
**Goal:** Containerize every service with production multi-stage Dockerfiles, build a full `docker-compose.prod.yml` stack with health checks, automate testing + container builds in GitHub Actions CI/CD, and deploy/verify the core services on local Kubernetes (Minikube or k3s).

---

## Scope & Boundaries

**In this phase:**
- Multi-stage production `Dockerfile`s for `backend`, `ai-service`, `mcp-server`, and `frontend` (non-root users, small image sizes)
- Production `docker-compose.prod.yml` bringing up the entire platform with one command
- Full GitHub Actions CI/CD workflow (`.github/workflows/ci.yml`: lint, unit tests, integration tests with Postgres/pgvector service container, Docker image builds)
- Kubernetes manifests in `infrastructure/k8s/` (`Namespace`, `ConfigMap`, `Secret` template, `Deployment`, `Service`, readiness/liveness probes)
- Local Kubernetes deployment & verification using Minikube (or Docker Desktop Kubernetes / k3s)

**Explicitly NOT in this phase:**
- No paid cloud cluster provisioning required unless you explicitly choose to deploy to one
- No Ollama local inference integration yet (that is Phase 12)

---

## Read Before Writing Code

1. Docker Docs: *Multi-stage builds* & *Dockerfile best practices* (`docs.docker.com`)
2. GitHub Actions Docs: *Creating service containers (PostgreSQL)* & *Building and testing Node.js / Python*
3. Kubernetes Official Tutorial: *Deploy an app*, *Pods*, *Deployments*, *Services*, *ConfigMaps & Secrets*, *Configure Liveness, Readiness and Startup Probes* (`kubernetes.io/docs`)

---

## Company Workflow: Sprint Issues & Branch Plan

### Week 23 (Sprint 22): Production Docker & CI/CD Pipeline
1. **Issue #1 — Multi-Stage Production Dockerfiles** (`feat/phase-11-prod-dockerfiles`)
   - Write multi-stage Dockerfiles for `backend` (build TS → slim Node runtime), `ai-service` (builder venv → slim Python runtime), `mcp-server`, and `frontend` (`next build` standalone). Run containers as non-root users.
2. **Issue #2 — Production `docker-compose.prod.yml` + Health Checks** (`feat/phase-11-prod-compose`)
   - Configure `postgres`, `backend`, `ai-service`, `mcp-server`, `simulated-services`, `diagnostic-worker`, `langfuse`, and `frontend` with `depends_on: condition: service_healthy` and restart policies.
3. **Issue #3 — Full GitHub Actions CI Pipeline** (`ci/phase-11-full-ci`)
   - Upgrade `.github/workflows/ci.yml` to run: NestJS lint + unit + e2e (against PG16 service container), FastAPI pytest unit + integration (against `pgvector/pgvector:pg16` service container), and `docker build` verification on every PR to `main`.

### Week 24 (Sprint 23): Kubernetes Fundamentals (Minikube)
4. **Issue #4 — Kubernetes Manifests (`infrastructure/k8s/`)** (`feat/phase-11-k8s-manifests`)
   - Write YAML manifests manually for `postgres` (or StatefulSet/PVC), `backend`, `ai-service`, `ConfigMap`, `Secret.example.yaml`, `Service`s, and `/health` readiness/liveness probes.
5. **Issue #5 — Verify Deployment on Local Kubernetes** (`test/phase-11-minikube-verify`)
   - Deploy manifests to Minikube, verify pods become `Ready`, port-forward `ai-service` and `backend`, run smoke test requests, and document exact commands in `infrastructure/k8s/README.md`.

---

## Engineering Specifications (Write the Code Yourself)

### Folder Layout to Build
```
infrastructure/
├── k8s/
│   ├── README.md                 # How to run locally on Minikube
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.example.yaml       # Template ONLY — never commit real secrets!
│   ├── postgres.yaml
│   ├── backend-deployment.yaml
│   ├── ai-service-deployment.yaml
│   └── frontend-deployment.yaml
```

### Multi-Stage Dockerfile Rules (Implement Manually)
- **Never copy `.env`, `node_modules/`, `.venv/`, or `.git/` into images** — write a `.dockerignore` in each service folder!
- **Separate `pip install` / `npm ci` layer from source `COPY`** so Docker build cache works properly when you edit source code.
- **Health checks:** Every service exposes `/health` (returns `200` only when dependencies like DB are reachable for readiness, and `200` when event loop is alive for liveness).

---

## Manual Verification & Debugging Playbook

1. Test full production Compose from a clean state:
   - `docker compose -f docker-compose.prod.yml build`
   - `docker compose -f docker-compose.prod.yml up -d`
   - Run migrations & seed script → hit endpoints → verify healthy containers (`docker compose ps`).
2. Check image sizes with `docker images` (multi-stage NestJS/Next.js images should be drastically smaller than single-stage dev images).
3. Test Kubernetes locally:
   - `minikube start`
   - `kubectl apply -f infrastructure/k8s/`
   - `kubectl get pods -n opspilot` → wait for `Running` & `1/1 Ready`
   - `kubectl logs -n opspilot deployment/ai-service`
   - `kubectl port-forward -n opspilot svc/ai-service 8000:8000` → `curl http://localhost:8000/health`

**Common Manual-Coding Pitfalls:**
- **`CrashLoopBackOff` in Kubernetes:** Almost always missing env vars in `ConfigMap`/`Secret`, wrong DB hostname (`postgres` vs `postgres-service`), or readiness probe failing before DB finishes starting. Use `kubectl describe pod` and `kubectl logs --previous`.
- **Committing real secrets in `secret.yaml`:** Only commit `secret.example.yaml` with placeholder values; add `*secret*.yaml` (except `.example.yaml`) to `.gitignore`.

---

## End-of-Phase Definition of Done

- [ ] All 5 Phase 11 issues closed and merged via PRs
- [ ] `docker compose -f docker-compose.prod.yml up` brings up the full system cleanly
- [ ] GitHub Actions runs lint, unit tests, integration tests, and Docker builds green on PRs
- [ ] Kubernetes manifests deploy and pass readiness probes in Minikube
- [ ] Zero secrets stored in Dockerfiles, Compose files, or K8s manifests
