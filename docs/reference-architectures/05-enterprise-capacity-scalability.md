# 05 · Enterprise Capacity & Scalability Engineering

## Executive decision

**How do we know the infrastructure and service portfolio can absorb expected demand, peak events and failures without over-provisioning everything?**

Establish capacity governance that combines demand forecasts, observed performance, dependency constraints, provider quotas, resilience headroom and business event planning. Capacity is a portfolio discipline, not merely an autoscaling configuration.

## Business scenario

A portfolio of digital services experiences seasonal peaks, marketing campaigns, product launches and variable customer demand. Teams scale compute but overlook IP ranges, NAT connection limits, database throughput, message brokers, third-party APIs, regional quotas and operational response capacity.

## Decision brief

- Define demand scenarios and forecast horizons with product and business owners.
- Model end-to-end bottlenecks, not just CPU and memory.
- Reserve headroom for failure, maintenance and traffic imbalance.
- Track provider quotas and lead times as capacity dependencies.
- Validate capacity through representative load, soak and failure tests.
- Connect capacity decisions to cost and service-level objectives.

## Capacity model

A practical model has five layers:

| Layer | Examples | Planning signal |
|---|---|---|
| Demand | Requests/sec, users, transactions, data growth | Forecast and event calendar |
| Application | Concurrency, worker pools, queues, thread pools | Load test and saturation behavior |
| Compute | CPU, memory, nodes, accelerators | Utilization, scheduling and scaling delay |
| Data and network | Database connections/IOPS, Kafka partitions, IPs, NAT, bandwidth | Throughput, connection and quota limits |
| Operations | On-call coverage, deployment capacity, recovery staffing | Change volume, alert load and incident demand |

## Logical operating loop

~~~mermaid
flowchart TB
    DEMAND["Business Demand and Event Forecast"] --> MODEL["Workload and Dependency Capacity Model"]
    TELE["Telemetry and Historical Load"] --> MODEL
    QUOTA["Provider Quotas and Supply Lead Times"] --> MODEL
    MODEL --> GAP["Capacity Gap and Risk Assessment"]
    GAP --> PLAN["Scale, Optimize, Request Quota or Reduce Demand"]
    PLAN --> TEST["Load, Soak and Failure Validation"]
    TEST --> DECISION["Readiness Decision and Capacity Baseline"]
    DECISION --> TELE
~~~

## Capacity planning principles

### Forecast scenarios, not a single number

Model expected, peak and stress demand. Include launch events, traffic concentration, growth, seasonality and uncertainty. Make assumptions visible and update forecasts when observed demand changes.

### Include failure headroom

Capacity must be sufficient when a zone, node pool, availability zone or dependency is unavailable. A cluster or database that runs close to saturation under normal conditions may fail to absorb redistributed load.

### Track non-obvious constraints

Common examples include subnet IP exhaustion, service quotas, file descriptors, database connection pools, storage IOPS, partition counts, API rate limits, NAT capacity and regional accelerator availability. Assign an owner and alert threshold to each material constraint.

### Treat autoscaling as one control

Autoscaling reacts to signals; it does not guarantee capacity exists or arrives quickly enough. Validate metric delay, scale-up time, warm-up behavior, quota limits, scheduling constraints and downstream capacity.

## Governance and ownership

| Capability | Accountable party | Expected artifact |
|---|---|---|
| Demand assumptions | Product/business owner | Forecast and major-event calendar |
| Service capacity model | Service engineering owner | Dependency-aware capacity model |
| Shared infrastructure limits | Platform/infrastructure team | Quota, network and shared-service register |
| Load validation | Service team with performance engineering | Test plan and results |
| Capacity risk acceptance | Service/business owner | Documented exception and mitigation |
| Portfolio review | Engineering leadership | Capacity outlook, investment and risk decisions |

## Measures of effectiveness

- Forecast accuracy by service and horizon.
- Peak utilization and headroom under normal and failure conditions.
- Load-test performance against latency, throughput and error objectives.
- Time to obtain required quota or infrastructure supply.
- Number of incidents caused by capacity or quota exhaustion.
- Cost of unused headroom relative to the risk it mitigates.

## Implementation path

1. Identify critical services, expected events and service-level objectives.
2. Build an end-to-end dependency and constraint inventory.
3. Establish baseline, forecast, peak and failure capacity assumptions.
4. Request quota and supply changes before the required date.
5. Validate scale-up, scale-out, failover and sustained-load behavior.
6. Review capacity risk and investment across the portfolio on a regular cadence.

## Evidence to add

- [ ] Capacity model template with forecast assumptions.
- [ ] Quota and shared-dependency register.
- [ ] Representative load and soak-test scenarios.
- [ ] Failure-headroom validation report.
- [ ] Peak-event readiness checklist and go/no-go record.

!!! warning "Do not confuse autoscaling with capacity assurance"
    Autoscaling can only use capacity that is available, schedulable and reachable. A credible readiness review tests the full chain from demand signal to usable application capacity, including quotas and downstream systems.
