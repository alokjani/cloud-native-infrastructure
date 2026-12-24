# ADR 0010: Infrastructure Change and State Isolation

## Status
Proposed — reference engineering and governance policy

## Decision owner
Infrastructure / Platform Engineering with service owners and change governance.

## Context
Shared infrastructure changes can create broad blast radius. Unisolated infrastructure state, manual production changes and global rollouts make failures difficult to contain and recover. Change controls should reduce blast radius without creating unnecessary manual process.

## Decision
1. **Isolate infrastructure state** by environment and region, and separate foundational network/platform state from application workload state.
2. **Treat infrastructure as code as the source of truth.** Production console changes must be exceptional, recorded and reconciled back into version-controlled configuration.
3. **Use progressive rollout for material changes:** validate in a representative non-production environment, then canary or limited scope, then expand by region or service cohort.
4. **Automate preventive checks** for formatting, policy, security, plan review and drift where practical.
5. **Define rollback and recovery before execution**, including state backup, dependency sequencing and a clear abort condition.
6. **Apply risk-based approvals.** Routine changes that satisfy automated controls should not require heavyweight review; high-impact or irreversible changes require explicit approval.

## Consequences
- **Positive:** Limits blast radius, improves traceability and makes changes repeatable.
- **Trade-off:** State boundaries and progressive rollout add pipeline and module design work.
- **Risk:** Excessive fragmentation can increase operational overhead; choose state boundaries around ownership, lifecycle and failure domains rather than creating a state file for every resource.

## Required implementation evidence
State boundary map, version-controlled configuration, pipeline checks, plan/apply approval policy, drift detection, rollout stages, rollback procedure and change ownership.

## Review trigger
Revisit after a high-impact change failure, repeated drift, ownership or account-boundary changes, tooling changes or evidence that state boundaries create excessive coupling or operational overhead.
