# ADR 0007: Vendor Selection

## Status
Proposed — reusable decision framework

## Decision owner
Business sponsor with procurement, architecture, security, legal, finance and service operations.

## Context
Vendor selection creates long-lived technical, commercial and operational dependencies. A product that meets functional requirements may still be unsuitable if support is weak, financial viability is uncertain, exit is impractical or the provider's operating model does not meet service needs.

## Decision
Select vendors through a documented, risk-adjusted evaluation. Functional capability and price are necessary but insufficient; assess support, lock-in, provider viability, security, integration, lifecycle economics and exit strategy before commitment.

## Evaluation criteria
| Criterion | Questions and evidence |
|---|---|
| Capability fit | Does the product meet mandatory and differentiating requirements? What is proven versus roadmap? |
| Architecture and integration | Does it fit identity, network, data, observability and automation standards? |
| Security and compliance | Are assurance reports, data handling, access controls, vulnerability processes and regulatory obligations acceptable? |
| Lock-in and portability | Can data, configurations and workloads be exported? What proprietary interfaces or skills are introduced? |
| Support and service quality | Are support tiers, escalation, SLAs, incident communications and regional coverage adequate? |
| Financial viability | Is the provider financially sustainable? Are pricing, renewal and consumption models transparent? |
| Lifecycle economics | Include implementation, integration, migration, operations, upgrades, renewal and exit. |
| Exit strategy | Is there a realistic transition path, data retrieval plan, timeline and cost estimate? |

## Decision rules
1. Treat security, compliance, data handling and minimum service support as pass/fail gates where appropriate.
2. Separate generally available capability from roadmap promises.
3. Evaluate the complete lifecycle cost and sensitivity to consumption, renewal and currency changes.
4. Assess concentration risk and dependency on a single vendor or proprietary control plane.
5. Require a credible exit plan proportionate to criticality and switching cost.
6. Document accepted residual risks and contractual mitigations before approval.

## Consequences
- **Positive:** Improves transparency and reduces the chance of optimizing for feature checklists or first-year price alone.
- **Trade-off:** Due diligence extends procurement lead time and may require specialist reviews.
- **Risk:** Vendor viability and product direction can change. Define monitoring signals and contractual protections.

## Required decision evidence
Requirements and scoring rationale, proof-of-concept results where needed, security and legal reviews, lifecycle cost model, support assessment, lock-in analysis, exit plan, accountable owner and review trigger.

## Review trigger
Reassess at renewal, material pricing or ownership changes, major service incidents, security posture changes, roadmap divergence or deterioration in provider viability.
