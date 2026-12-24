# ADR 0008: Federated Guardrails and Delegated Governance

## Status
Proposed — reference governance policy

## Decision owner
Platform / Infrastructure leadership with security, risk and workload-domain owners.

## Context
Centralized governance can improve consistency but become a delivery bottleneck. Fully decentralized governance can create duplicated platforms, inconsistent controls and unmanaged risk. The operating model must define which controls are mandatory centrally and which decisions remain with workload teams.

## Decision
Adopt a federated governance model:
1. Central platform and security functions own enterprise guardrails, shared capabilities, reference patterns and policy automation.
2. Workload teams own service design, delivery, day-to-day operations and compliance with applicable guardrails.
3. Architecture review is risk-based. Routine compliant changes use paved paths; material deviations and high-impact decisions receive explicit review.
4. Every control must identify an accountable owner, implementation mechanism, evidence source, exception path and review cadence.
5. Exceptions must be time-bound, risk-accepted by an authorized owner and tracked to closure.

## Governance domains
- Cloud account ownership, lifecycle and identity boundaries.
- Privileged access, network segmentation, encryption and audit.
- Resilience tiers, recovery evidence and service criticality.
- Cost allocation, forecasting and financial accountability.
- Capacity thresholds, quotas and demand management.
- Architecture review, security exceptions and risk acceptance.

## Consequences
- **Positive:** Preserves team autonomy while maintaining consistent minimum controls and clear accountability.
- **Trade-off:** Requires investment in platform automation, policy-as-code, ownership metadata and evidence collection.
- **Risk:** Guardrails can become stale or overly restrictive. Review them with workload teams and measure both risk reduction and delivery friction.

## Required operating evidence
Control catalogue, control owners, automated policy checks, service ownership records, exception register, review outcomes and evidence retention.

## Review trigger
Revisit when organizational boundaries change, audit findings recur, delivery friction increases, new regulatory obligations emerge or control ownership becomes unclear.
