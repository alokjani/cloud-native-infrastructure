# ADR 0006: Capacity Investment

## Status
Proposed — reusable decision framework

## Decision owner
Service or product owner with engineering, SRE, platform, finance and commercial stakeholders.

## Context
Capacity decisions balance customer demand, reliability, performance, cost and commercial commitments. Under-provisioning risks service degradation and lost revenue; over-provisioning creates idle spend. Elasticity does not remove the need for forecasting, quota planning, dependency analysis or reserved headroom.

## Decision
Base material capacity investments on a demand forecast, explicit service objectives, safety headroom, tested elasticity and commercial constraints. Capacity must be sufficient for expected demand and credible failure or burst scenarios, not only the average observed load.

## Evaluation criteria
| Criterion | Questions and evidence |
|---|---|
| Demand forecast | What are baseline, peak, seasonal and event-driven demand scenarios? What evidence supports growth assumptions? |
| Safety headroom | What N+1, failover, AZ evacuation or burst headroom is required? |
| Elasticity | Which layers scale automatically? What are their scaling signals, limits and warm-up times? |
| Bottlenecks | Are quotas, IP space, connection pools, storage IOPS, partitions, downstream services or licenses limiting throughput? |
| Performance | What throughput, latency and error-rate objectives must hold under normal and degraded conditions? |
| Commercial constraints | What commitments, quotas, reservation terms, rate limits or supplier lead times constrain capacity? |
| Economics | What is the marginal cost per unit of demand, including idle headroom and failure capacity? |

## Decision rules
1. Forecast demand using observed trends and explicit growth scenarios; distinguish measured demand from assumptions.
2. Define minimum safe headroom for normal peaks and credible failure scenarios.
3. Validate scaling behavior through load, stress and resilience testing. Autoscaling is not evidence of sufficient capacity by itself.
4. Include upstream and downstream dependencies, quotas and non-compute bottlenecks in the capacity model.
5. Compare elastic, reserved and pre-provisioned capacity using total cost and risk.
6. Define thresholds that trigger investment, throttling, demand shaping or commercial escalation.

## Consequences
- **Positive:** Connects capacity spend to demand, service objectives and measurable risk reduction.
- **Trade-off:** Forecasts are uncertain and require periodic recalibration.
- **Risk:** Averages can hide short-lived peaks or correlated failure demand. Scenario analysis and telemetry are required.

## Required decision evidence
Demand baseline and forecast, assumptions, load-test results, headroom model, quota and dependency register, cost scenarios, trigger thresholds, accountable owner and review cadence.

## Review trigger
Revisit when demand deviates from forecast, service objectives are missed, utilization or headroom crosses agreed thresholds, quotas change, or a major launch or commercial event is planned.
