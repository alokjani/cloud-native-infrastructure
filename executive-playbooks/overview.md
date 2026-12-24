# Executive Playbooks

The reference architectures explain design patterns. These playbooks support the leadership decisions that shape investment, governance and execution across an infrastructure portfolio.

## Playbooks

### Cloud strategy and investment
Frame infrastructure strategy around business capabilities, workload demand, risk appetite, target operating model and investment horizon. Compare options using total cost of ownership, resilience, delivery speed and organizational readiness.

### Build vs buy vs partner
Evaluate differentiation, time to value, lifecycle cost, operational burden, skills, vendor dependency, data control and exit paths. Record who owns the capability after the initial implementation. See [ADR 0004](../adr/0004-build-buy-or-partner.md).

### Infrastructure investment
Build an investment case with the current baseline, options, one-time transition costs, steady-state operating costs, expected benefits, risks, sensitivities and measurable checkpoints. Separate cash savings from avoided cost and capacity released.

### Governance and operating models
Define decision rights, policy ownership, service ownership, exception paths, service expectations and escalation. Use federated governance where central teams provide paved paths and guardrails while product teams retain delivery accountability. See [ADR 0008](../adr/0008-federated-guardrails-and-delegated-governance.md).

### Resilience governance
Translate business impact analysis into service tiers, approved RTO/RPO, funding decisions, testing cadence and risk acceptance. Track actual recovery evidence rather than policy completion alone. See [ADR 0009](../adr/0009-operational-resilience-baseline.md).

## Reusable decision brief

Use the [decision brief template](../templates/decision-brief.md) for material architecture or investment decisions. A durable record should capture the decision required, business context, constraints, options, recommendation, lifecycle economics, risks, operating model, measures and revisit trigger.

See the [Architecture Decision Records](../adr/README.md) for the decision catalogue and recording conventions.
