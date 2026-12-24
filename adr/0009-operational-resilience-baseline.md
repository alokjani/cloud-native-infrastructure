# ADR 0009: Operational Resilience Baseline

## Status
Proposed — reference operating policy

## Decision owner
Service owners with SRE / Operations, business continuity, platform and risk stakeholders.

## Context
Resilience policies are only useful when they translate business impact into service-specific recovery objectives, tested procedures and accountable ownership. A single RTO/RPO target is not appropriate for every workload. The following values are illustrative starting points for architecture discussions, not universal service commitments.

## Decision
1. Classify services by business impact and dependency criticality.
2. Approve RTO and RPO with business and service owners; validate that the architecture and operating model can meet them.
3. Use the least complex recovery pattern that meets the approved objectives, consistent with [ADR 0001](0001-multi-az-vs-region.md).
4. Maintain tested backup, restore, failover and failback procedures for critical services.
5. Measure recovery outcomes through exercises and retain evidence, including gaps and remediation owners.

## Illustrative recovery profiles
| Scenario / tier | Example topology | Illustrative RTO | Illustrative RPO | Notes |
|---|---|---:|---:|---|
| Single-AZ degradation | Multi-AZ active-active | Under 5 minutes | Near-zero for synchronously replicated state | Requires automated health checks and sufficient surviving capacity. |
| Regional outage — critical | Pilot Light / Warm Standby | 15–60 minutes | 5–15 minutes | Requires pre-established network and data foundations, tested access and controlled scale-up. |
| Regional outage — standard | Backup & Restore | 4–24 hours | 1–24 hours | Lower steady-state cost; recovery depends on restore and rebuild duration. |

Actual targets must be based on business impact analysis, data semantics, service dependencies and demonstrated recovery capability.

## Validation cadence
- Conduct periodic AZ evacuation or equivalent zonal resilience exercises for representative services.
- Conduct at least semi-annual regional DR tabletop or game-day exercises for services with regional recovery requirements.
- Validate backup integrity, DNS behavior, identity and access in the recovery region, dependency availability, capacity, data consistency and failback.
- Track test results, recovery time, data loss, gaps and corrective actions.

## Consequences
- **Positive:** Connects resilience investment to business impact and makes recovery capability measurable.
- **Trade-off:** Testing consumes engineering capacity and may require duplicate or reserved infrastructure.
- **Risk:** A documented plan can create false confidence if dependencies, credentials, data or capacity are not exercised.

## Required operating evidence
Service tier, approved RTO/RPO, dependency map, backup policy, recovery procedures, latest exercise results, exceptions, remediation actions and accountable service owner.

## Review trigger
Revisit after business impact changes, recovery tests miss targets, major architecture or dependency changes, material data changes or changes to regulatory and contractual obligations.
