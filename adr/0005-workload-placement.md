# ADR 0005: Workload Placement

## Status
Proposed — reusable decision framework

## Decision owner
Workload owner with platform, security, data, networking, finance and enterprise architecture stakeholders.

## Context
Workloads may run in public cloud, private cloud, colocation, on-premises infrastructure, edge locations or a combination. Placement decisions affect user experience, data sovereignty, resilience, operational skills, portability and total cost. Choosing a location based only on compute price or current hosting footprint can create hidden constraints.

## Decision
Select workload placement through a documented, workload-specific assessment. Evaluate the workload's requirements against viable environments and choose the placement that meets mandatory constraints while optimizing lifecycle outcomes. Do not assume one hosting environment is the default for every workload.

## Evaluation criteria
| Criterion | Questions and evidence |
|---|---|
| Latency and locality | Where are users, systems and data? What are end-to-end latency budgets and data gravity effects? |
| Sovereignty and compliance | Where may data be stored, processed, accessed and backed up? Which jurisdictional controls apply? |
| Resilience | Which failure domains must be survived? What are the required RTO/RPO and dependency constraints? |
| Skills and operations | Can the organization securely operate the environment, including 24x7 support and incident response? |
| Portability | Which dependencies create lock-in? Is portability a real requirement or an avoidable abstraction cost? |
| Total cost | Include compute, storage, network egress, licensing, facilities, support, migration and exit costs. |
| Integration | What connectivity, identity, security and data-platform dependencies must be maintained? |

## Decision rules
1. Treat legal, regulatory, data-residency and security requirements as constraints, not weighted preferences.
2. Compare viable placements over a common lifecycle horizon and demand profile.
3. Make network and data-transfer costs explicit, including cross-zone, cross-region and egress charges.
4. Avoid portability work that has no credible consumer or business value; document accepted platform dependencies.
5. Record workload-specific exceptions and the conditions under which placement should be reconsidered.

## Consequences
- **Positive:** Makes placement decisions explainable and reduces avoidable migration, latency and compliance risk.
- **Trade-off:** Requires workload discovery and realistic lifecycle cost estimates.
- **Risk:** A placement optimized for today's demand may become suboptimal as traffic, regulation, provider capabilities or organizational skills change.

## Required decision evidence
Workload profile, data classification and residency constraints, dependency map, latency and recovery objectives, candidate environments, lifecycle cost comparison, operational owner, selected placement and review trigger.

## Review trigger
Reassess after material changes to data classification, regulation, traffic patterns, service criticality, provider economics, network topology or operating capability.
