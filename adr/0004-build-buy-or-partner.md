# ADR 0004: Build, Buy, or Partner

## Status
Proposed — reusable decision framework

## Decision owner
Capability sponsor with architecture, product, security, finance and operations stakeholders.

## Context
Organizations must decide whether to build a capability internally, acquire a product or managed service, or partner with another organization. The cheapest initial option may create the highest lifecycle cost; the fastest option may constrain differentiation, control or exit.

This record defines the evaluation policy. It does not declare one option universally preferable.

## Decision
For material capability investments, evaluate **Build, Buy and Partner** using the same business case and lifecycle horizon. Select the option that best balances strategic differentiation, time to value, total lifecycle cost, control, risk and the organization's ability to operate the outcome.

## Evaluation criteria
| Criterion | Build | Buy | Partner |
|---|---|---|---|
| Strategic differentiation | Is the capability a source of competitive advantage? | Is differentiation available through configuration or integration? | Can the partner contribute unique expertise or assets? |
| Time to value | Can internal teams deliver within the required window? | Is the product mature and deployable? | Can a partner accelerate delivery? |
| Lifecycle cost | Include engineering, hosting, support and evolution. | Include license, consumption, integration and renewal costs. | Include fees, dependency and ongoing coordination. |
| Control and flexibility | Can the organization control roadmap, data and architecture? | Are product boundaries and vendor roadmap acceptable? | Are responsibilities and decision rights explicit? |
| Operating burden | Does the organization have skills and capacity to own it? | What operational work remains with the buyer? | Who owns service quality, incidents and upgrades? |
| Exit and reversibility | Can the capability be maintained or replaced? | Can data and workloads be exported? | Can knowledge and delivery be transitioned? |

## Decision rules
- Prefer **Build** when the capability is strategically differentiating, requirements are distinctive, and the organization can sustainably own its lifecycle.
- Prefer **Buy** when the capability is broadly commoditized, the product meets requirements, and commercial and exit terms are acceptable.
- Prefer **Partner** when specialist capability, speed or shared risk is important and accountability, knowledge transfer and exit are contractually clear.
- Treat hybrid choices as valid, but explicitly identify the system of record, integration boundaries and retained ownership.

## Consequences
- **Positive:** Creates a transparent basis for investment and reduces decisions driven only by initial price or delivery urgency.
- **Trade-off:** Comparable lifecycle estimates require assumptions and sensitivity analysis; evaluation takes more effort than selecting the most familiar option.
- **Risk:** A partner or vendor may become a critical dependency. Mitigate through architecture boundaries, contractual protections, knowledge transfer and exit planning.

## Required decision evidence
Record the business outcome, options, weighted criteria where useful, lifecycle cost assumptions, security and compliance review, operating model, recommendation, accountable owner and review trigger.

## Review trigger
Revisit when strategic differentiation changes, costs materially deviate, capability requirements change, the provider's roadmap or viability changes, or exit assumptions are no longer credible.
