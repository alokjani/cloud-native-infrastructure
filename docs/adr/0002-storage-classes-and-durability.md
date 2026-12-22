# ADR 0002: Storage Classes, Lifecycle Rules, and Backup Semantics

## Status
Accepted

## Context
Unbounded object storage growth drives silent cloud spend, and live cross-region replication is frequently mistaken for a backup strategy.

## Decision
1. Standardize object storage on **versioning + encryption + public-access blocking** by default.
2. Enforce **lifecycle transitions** (hot -> infrequent access -> archive/expire) at bucket creation rather than as a post-hoc cleanup.
3. Treat **replication != backup**: pair live replication with immutable snapshots/object locks for accidental deletion or corruption recovery.

## Consequences
- **Positive:** Predictable unit economics and real protection against logical corruption.
- **Trade-off:** Teams must explicitly declare retention requirements when provisioning new buckets.