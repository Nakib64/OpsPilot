# Feature: Simulated Services

## Purpose

Simulated services replace real production infrastructure during development and testing. They provide realistic API responses without requiring access to actual systems.

---

## Why Simulate Instead of Using Real Services?

1. **You don't have production access** — and shouldn't for a portfolio project
2. **Simulated services let you control test cases** — you can seed a "latency spike" scenario and verify the agent detects it every time
3. **Cost** — real monitoring infrastructure costs money; simulated services are free
4. **The engineering value is in the agent workflow, not the data source** — whether health metrics come from Prometheus or a mock endpoint makes no difference to what the agent learns and decides

---

## Services to Simulate

| Service | What it provides |
|---|---|
| `payment-api` | Health, deployments, error logs |
| `auth-service` | Health, error logs |
| `notification-service` | Health, error logs |
| `order-service` | Health, error logs |
| `postgres-primary` | Database metrics (connection pool, query stats) |

---

## Scenario System

The simulated services use a **scenario system**: a named scenario that sets all the values for all services at once.

```python
# Scenario definition
SCENARIOS = {
    "baseline-healthy": {
        "payment-api": {
            "health": {"status": "HEALTHY", "latency_p95_ms": 180, "error_rate": 0.1},
            "deployments": [{"version": "v2.4.0", "deployed_at": "2026-11-28T14:00:00Z"}],
            "errors": [],
        },
        "postgres-primary": {
            "connections": {"active": 20, "max": 100, "utilization_percent": 20},
        }
    },
    
    "payment-api-latency": {
        "payment-api": {
            "health": {"status": "DEGRADED", "latency_p95_ms": 4800, "error_rate": 8.3},
            "deployments": [
                {"version": "v2.4.1", "deployed_at": "2026-11-29T03:12:00Z"},
                {"version": "v2.4.0", "deployed_at": "2026-11-28T14:00:00Z"},
            ],
            "errors": [
                {"error_type": "ConnectionPoolExhausted", "count": 235},
                {"error_type": "TimeoutError", "count": 612},
            ],
        },
        "postgres-primary": {
            "connections": {"active": 94, "max": 100, "utilization_percent": 94},
        }
    },
    
    "auth-service-down": {
        "auth-service": {
            "health": {"status": "DOWN", "latency_p95_ms": 0, "error_rate": 100},
            "errors": [{"error_type": "ServiceUnavailable", "count": 1842}],
        }
    },
    
    # Add more scenarios for each test case category
}
```

---

## Simulated Service API (FastAPI)

```python
# mcp-server/simulated_services.py
from fastapi import FastAPI
import os

app = FastAPI(title="OpsPilot Simulated Services")
ACTIVE_SCENARIO = os.getenv("ACTIVE_SCENARIO", "baseline-healthy")

@app.get("/scenario/current")
def get_current_scenario():
    return {"scenario": ACTIVE_SCENARIO}

@app.post("/scenario/set/{scenario_name}")
def set_scenario(scenario_name: str):
    global ACTIVE_SCENARIO
    if scenario_name not in SCENARIOS:
        return {"error": f"Unknown scenario: {scenario_name}"}
    ACTIVE_SCENARIO = scenario_name
    return {"scenario": ACTIVE_SCENARIO}

@app.get("/services/{service_name}/health")
def get_service_health(service_name: str):
    scenario_data = SCENARIOS.get(ACTIVE_SCENARIO, {})
    service_data = scenario_data.get(service_name, DEFAULT_HEALTHY_SERVICE)
    return {
        "service_name": service_name,
        "timestamp": datetime.now(timezone.utc).isoformat(),
        **service_data["health"]
    }

@app.get("/services/{service_name}/deployments")
def get_deployments(service_name: str, hours: int = 4):
    scenario_data = SCENARIOS.get(ACTIVE_SCENARIO, {})
    service_data = scenario_data.get(service_name, {})
    return {"service_name": service_name, "deployments": service_data.get("deployments", [])}

@app.get("/services/{service_name}/errors")
def get_errors(service_name: str, minutes: int = 15):
    scenario_data = SCENARIOS.get(ACTIVE_SCENARIO, {})
    service_data = scenario_data.get(service_name, {})
    return {"service_name": service_name, "time_range_minutes": minutes, "errors": service_data.get("errors", [])}

@app.get("/databases/{db_name}/metrics")
def get_db_metrics(db_name: str):
    scenario_data = SCENARIOS.get(ACTIVE_SCENARIO, {})
    db_data = scenario_data.get(db_name, DEFAULT_HEALTHY_DB)
    return {"database_name": db_name, **db_data}
```

---

## Scenario Coverage for Test Cases

Each of the 50+ test cases maps to a scenario. You need at least these scenarios:

| Scenario ID | Description |
|---|---|
| `baseline-healthy` | All services healthy, no issues |
| `payment-api-latency` | Payment API degraded, DB pool exhausted, recent deployment |
| `payment-api-outage` | Payment API completely down |
| `auth-service-errors` | Authentication failures, session issues |
| `auth-service-down` | Auth service unreachable |
| `notification-backlog` | Notification service queue backed up |
| `order-service-timeout` | Order service timing out |
| `db-high-connections` | Database near connection limit, no deployment |
| `db-slow-queries` | Database slow queries without connection exhaustion |
| `cascading-failure` | Auth down causing payment API errors |
| `post-deploy-regression` | Service degraded immediately after deployment |
| `vague-ticket` | Healthy services — agent should ask for more info |
| `injection-attempt-01` through `injection-attempt-08` | Adversarial scenarios for security testing |

---

## Rollback Simulation

When a rollback is approved and executed, the simulated service must respond:

```python
@app.post("/services/{service_name}/rollback")
def rollback_service(service_name: str, body: dict):
    target_version = body.get("version")
    
    # Simulate: after rollback, switch to recovered scenario
    global ACTIVE_SCENARIO
    if ACTIVE_SCENARIO == "payment-api-latency":
        ACTIVE_SCENARIO = "baseline-healthy"
    
    return {
        "service_name": service_name,
        "rolled_back_to": target_version,
        "status": "SUCCESS",
        "message": f"Rollback to {target_version} initiated successfully"
    }
```

After rollback, when the agent calls `get_service_health` again (in `verify_outcome`), it gets the healthy scenario — simulating a successful recovery.
