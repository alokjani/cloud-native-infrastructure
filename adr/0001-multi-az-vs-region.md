# ADR 0001: Multi-AZ Default vs. Multi-Region Topology

## Status
Accepted

## Decision owner
Platform / Infrastructure Architecture

## Context
Regional resilience is a business and economic decision, not a default topology setting. Running full active-active multi-region infrastructure multiplies compute, data-transfer, data-management and operational complexity. Most production services need resilience against single-AZ failures; only a subset justifies the cost and complexity of regional recovery.

A topology must be selected against business impact, service criticality, RTO, RPO, consistency requirements, data residency, traffic locality, operational readiness and lifecycle cost.

## Decision
1. **Use Multi-AZ within a primary region as the production baseline.** Design for AZ failure without depending on manual intervention for routine zonal disruption.
2. **Require an explicit, service-specific decision before adopting multi-region.** Select the least complex pattern that meets the approved recovery objectives:
   - **Backup & Restore:** suitable where longer recovery times and data restore windows are acceptable.
   - **Pilot Light / Warm Standby:** suitable for critical services where a pre-established regional foundation and controlled scale-up meet the recovery objective.
   - **Active-Active:** reserve for cases where business impact, latency, sovereignty or near-zero recovery objectives justify distributed operation and conflict-resolution complexity.
3. **Do not infer RTO/RPO from topology names.** Define and test recovery objectives with service owners and business stakeholders.
4. **Validate the full recovery path**, including identity, network, DNS, secrets, data consistency, capacity, dependencies, failback and operator access.

## Evaluation criteria
| Criterion | Questions |
|---|---|
| Business impact | What is the cost and consequence of regional unavailability? |
| RTO / RPO | What recovery time and data-loss window are approved? |
| Consistency | Can the application tolerate asynchronous replication, split-brain risk or write conflicts? |
| Data residency | Are there legal, contractual or sovereignty constraints? |
| Traffic and latency | Is regional proximity a business requirement? |
| Operations | Can teams execute and support failover and failback at any hour? |
| Economics | Can the business justify duplicated capacity, replication and testing costs? |

## Consequences
- **Positive:** Multi-AZ provides a consistent baseline while avoiding unnecessary multi-region complexity and steady-state spend.
- **Trade-off:** Regional outages require a documented and rehearsed recovery process; they are not solved automatically by the baseline.
- **Operational requirement:** Recovery objectives, dependencies, runbooks and test evidence must be maintained for each service.

## Review trigger
Revisit when service criticality changes, business-approved RTO/RPO changes, data residency requirements change, regional dependency patterns change, or recovery exercises fail to meet objectives.
