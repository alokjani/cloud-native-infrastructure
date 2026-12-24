# ADR 0001: Multi-AZ Default vs. Multi-Region Topology

## Status
Accepted

## Context
Running full active-active multi-region infrastructure multiplies compute, data-transfer, and operational complexity. Most services need resilience against single-AZ failures immediately, while only a subset justifies active-active multi-region costs.

## Decision
1. **Default all production workloads to Multi-AZ** within a primary region.
2. **Require an explicit ADR for Multi-Region**, choosing between:
   - *Backup & Restore* for non-critical systems.
   - *Pilot Light / Warm Standby* for critical services with strict RTO/RPO.
   - *Active-Active* only when latency, data residency, or near-zero RTO justifies solving distributed write conflicts and home-region partitioning.

## Consequences
- **Positive:** Lower steady-state spend, simpler consistency semantics, and faster onboarding.
- **Trade-off:** True regional outages require executing documented failover runbooks rather than relying on invisible global failover.