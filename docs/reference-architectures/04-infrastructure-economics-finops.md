# 04 · Infrastructure Economics & FinOps

## Executive decision

**How do we make cloud expenditure understandable, attributable and actionable while protecting reliability and delivery speed?**

Treat FinOps as a continuous operating discipline shared by engineering, finance, product and procurement. Establish trusted cost allocation, connect spend to business or technical units, and prioritize optimization based on materiality and service impact—not percentage savings alone.

## Business scenario

Cloud usage is distributed across teams, accounts and services. Shared networking, observability, security and platform capabilities make direct allocation difficult. Finance sees invoices; engineering sees resource metrics; product leaders need to understand the cost of serving customers and evolving the product.

## Decision brief

1. Create a consistent tagging/labeling and account ownership taxonomy.
2. Separate directly attributable costs from shared costs and explain the allocation method.
3. Move from invoice reporting to unit economics where meaningful.
4. Make engineering teams responsible for consumption decisions within agreed guardrails.
5. Evaluate optimization against reliability, performance, security and delivery outcomes.

## Cost-management operating loop

~~~mermaid
flowchart LR
    USE["Cloud Usage and Billing Data"] --> ALLOC["Allocation and Cost Context"]
    ALLOC --> VIS["Showback / Unit Economics"]
    VIS --> DEC["Prioritized Decisions"]
    DEC --> ENG["Engineering Changes"]
    ENG --> MEASURE["Validate Cost and Service Impact"]
    MEASURE --> USE
    FIN["Finance and Product Context"] --> DEC
    GOV["Budgets, Policies and Ownership"] --> ALLOC
~~~

## Cost allocation model

A useful reporting model distinguishes:

- **Direct costs:** resources clearly owned by a product, service or team.
- **Shared platform costs:** services used by multiple consumers, allocated using a declared driver.
- **Central enterprise costs:** governance, security or foundational capabilities funded centrally where attribution would create false precision.
- **Unallocated costs:** visible exceptions with an owner and remediation date, not a hidden residual bucket.

Possible allocation drivers include measured usage, request volume, provisioned capacity, user count or an agreed fixed share. Choose a driver that approximates consumption or benefit, document it and review it periodically.

## Unit economics

Examples of useful measures include:

| Unit | Example formula | What it helps answer |
|---|---|---|
| Cost per transaction | Relevant infrastructure cost / successful transactions | Is serving demand becoming more efficient? |
| Cost per active customer | Attributable service cost / active customers | How does cost scale with customer usage? |
| Cost per environment | Environment cost / active environments | Are non-production environments controlled? |
| Cost per workload-hour | Workload infrastructure cost / runtime hours | Are compute choices and utilization effective? |
| Shared-service recovery | Allocated shared cost / consuming service | Is the allocation model understandable and fair? |

Unit metrics need consistent definitions, complete usage denominators and context. A falling cost per transaction is not a success if error rates, latency or customer experience deteriorate.

## Decision framework

| Optimization lever | Typical action | Guardrail |
|---|---|---|
| Rightsizing | Match compute and memory to observed demand | Maintain peak and failure headroom |
| Commitments | Use savings plans or reservations for stable baseline demand | Model utilization, term and flexibility risk |
| Storage lifecycle | Tier, expire or archive data based on access and retention | Preserve legal, recovery and retrieval requirements |
| Architecture | Reduce unnecessary data movement or duplicate services | Validate latency, availability and operability |
| Observability | Tune retention, cardinality and ingestion | Preserve incident detection and investigation needs |
| Scheduling | Stop or scale down non-production resources | Protect test windows and developer workflows |

## Governance and operating model

| Role | Accountability |
|---|---|
| Finance | Billing integrity, forecasts, budget process and financial reporting |
| Platform/cloud team | Allocation data, shared-service cost transparency and optimization capabilities |
| Product/service owner | Business context, unit economics and prioritization |
| Engineering team | Consumption decisions, rightsizing and implementation |
| FinOps governance forum | Definitions, targets, exceptions and cross-portfolio decisions |

## Measures of effectiveness

- Percentage of spend allocated to an owner and cost category.
- Forecast variance and budget exception aging.
- Unit cost trend alongside service quality indicators.
- Idle or underutilized resource spend.
- Commitment utilization and coverage.
- Savings realized versus savings identified.
- Shared-cost allocation transparency and dispute rate.

## Implementation path

1. Establish billing-data access, taxonomy, account ownership and baseline spend.
2. Define shared-cost allocation rules and publish showback.
3. Select a small number of high-value unit economics measures.
4. Build an optimization backlog ranked by value, risk and engineering effort.
5. Add budgets, anomaly detection and policy guardrails.
6. Review realized outcomes monthly and revise assumptions.

## Evidence to add

- [ ] Cost taxonomy and allocation policy.
- [ ] Sample monthly cost and forecast review.
- [ ] Unit economics model with clearly defined denominators.
- [ ] Optimization decision record including reliability trade-offs.
- [ ] Before/after validation with cost and service metrics.

!!! warning "Savings are not the outcome"
    The goal is sustainable business value. Cost reduction that creates fragility, degrades customer experience or increases operational toil can make the total system more expensive.
