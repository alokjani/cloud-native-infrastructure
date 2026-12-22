# Operational Model

## Reliability Targets (Reference Baseline)
| Scenario | Topology | Target RTO | Target RPO | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Single AZ degradation** | Multi-AZ (Active-Active) | < 5 min | ~0 | Automated health-check draining; keep N+1 capacity headroom |
| **Regional outage (Critical tier)** | Pilot Light / Warm Standby | 15–60 min | 5–15 min | Pre-provisioned network/data baseline; scale compute on failover |
| **Regional outage (Standard tier)** | Backup & Restore | 4–24 hrs | 1–24 hrs | Lower steady-state cost; documented rebuild steps |

## Failover & Drill Cadence
- **Quarterly AZ evacuation drill:** Drain one AZ in staging/production-like environment and verify latency, error rate, and NAT egress stability.
- **Semi-annual regional DR tabletop / game day:** Verify cross-region backup integrity, DNS TTL behavior, IAM access in the secondary region, and failback sequence.

## Blast-Radius Guardrails
- **Isolated state:** Never share a single Terraform state file across regions or between network substrate and application workloads.
- **Progressive rollouts:** Roll substrate changes to one canary/staging environment, then one region at a time before global adoption.
- **Fail closed on drift:** Treat manual console changes in production VPCs/buckets as incidents; reconcile back into IaC.