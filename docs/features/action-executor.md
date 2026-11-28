# Feature: Action Executor

## Summary

The action executor is the component that actually performs approved remediation actions against the simulated infrastructure. It is a restricted subsystem with the smallest possible set of permissions.

## Allowed Actions

| Action | Description | Parameters |
|---|---|---|
| `rollback_deployment` | Rolls back a service to the previous version | `service_name`, `target_version` |
| `restart_service` | Restarts a service | `service_name` |
| `scale_service` | Scales service replicas | `service_name`, `replicas` |
| `clear_cache` | Clears service cache | `service_name`, `cache_type` |

Any action not in this list is rejected with a `PermissionError` before execution.

## Security Properties

- **Non-root execution** inside the Docker container
- **Explicit allowlist** — not a shell, not `eval`, not arbitrary code
- **Network restricted** to known simulated service endpoints only
- **Resource limits** — CPU 0.5 cores, memory 512 MB
- **Filesystem read-only** except `/tmp`
- **Cannot write to the database** directly
- **Cannot call the LLM API**

## Verification After Execution

After every action, the agent runs `verify_outcome`:
- Polls the service health endpoint 3 times (every 30 seconds)
- Compares latency, error rate, and other metrics to pre-action values
- Reports: success (significant improvement), partial (some improvement), or failure (no change or worse)

## Phase

Built in Phase 7 (hardened in Phase 10).
