# ADR 0003: Local Cloud Emulation vs. Real Cloud Sandboxes

## Status
Accepted

## Context
Spinning up real AWS accounts for every developer inner loop and CI pull request adds cost, slow feedback, and credential sprawl. However, local emulators do not replicate cloud IAM, networking, or regional failure modes with 100% fidelity.

## Decision
1. Use **`examples/aws-emulator-local/`** (`:9297`) for fast inner-loop development and basic SDK integration tests.
2. **Require real cloud staging/sandbox accounts** for IAM policy verification, multi-AZ/region failover drills, KMS/networking boundaries, and production readiness sign-off.

## Consequences
- **Positive:** Zero-cost local dev loop, deterministic CI tests, and fewer lingering sandbox resources.
- **Trade-off:** Teams must maintain parity awareness and never treat a green emulator test as a security or DR gate.