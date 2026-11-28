# Feature: Security Sandboxing

See `docs/architecture/security-model.md` for the full security design.
See `docs/explanations/prompt-injection-explained.md` for prompt injection explained.

## Summary

Security sandboxing in OpsPilot refers to the set of restrictions placed on the diagnostic worker — the component that actually executes approved actions.

## Why Sandboxing Is Necessary

If the diagnostic worker had unrestricted access:
- A prompt injection attack causing the agent to propose a malicious action could lead to that action executing against real (or even simulated) infrastructure
- An engineer might approve an action that the agent phrased harmlessly but that executes something harmful
- There would be no limit on the blast radius of a failure

Sandboxing limits the blast radius to a predefined set of safe operations.

## Sandbox Properties

```
Diagnostic Worker Container:
  User:        uid=1000 (non-root)
  Filesystem:  read-only (except /tmp)
  CPU:         0.5 cores max
  Memory:      512 MB max
  Network:     whitelist of simulated service endpoints only
  Operations:  explicit allowlist (Python functions, not shell commands)
```

## What Sandboxing Is Not

Docker alone is NOT a complete security boundary for arbitrary code execution. The diagnostic worker is safe because:
1. It runs as a non-root user
2. It has an explicit allowlist of operations
3. It never executes shell commands
4. It never evaluates arbitrary strings as code

The Docker container provides process isolation. The allowlist provides operational isolation. Both are needed.

## Phase

Initial allowlist built in Phase 7; container sandboxing hardened in Phase 10.
