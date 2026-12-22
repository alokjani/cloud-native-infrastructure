# Architecture Overview

## Design Goals
1. **Predictable failure domains:** Isolate workloads across multiple Availability Zones (AZs) by default; make regional failover an explicit, costed decision.
2. **Minimal blast radius:** Separate shared account/global primitives (state backends, audit logs, backups) from regional compute and network stacks.
3. **Fast inner loop:** Support local emulation for non-production API/SDK testing without spinning up persistent cloud sandboxes.

## Network & VPC Topology
- **Single-region baseline (`reference-multi-az`):** Three AZs with distinct public (load balancers/NAT) and private (application/data) subnets.
- **Ingress / Egress:** External traffic terminates at managed load balancers/ingress in public subnets. Private workloads egress through AZ-local NAT gateways to avoid cross-AZ single points of failure.
- **Cross-AZ cost control:** Prefer AZ-local routing where latency or data-transfer economics matter, while preserving multi-AZ failover capacity.

| Layer | Scope | Failure Domain | Primary Controls |
| :--- | :--- | :--- | :--- |
| **Global / Account** | IAM boundaries, DNS, backup vaults | Account / Global | Least privilege, immutable backups, versioned state |
| **Regional Substrate** | VPC, subnets, NAT, ingress, KMS | Single Region | Isolated Terraform state per region |
| **Zonal Compute / Data** | Private/public subnets, endpoints | Single AZ | Automated draining and capacity headroom |

## Storage Durability Tiers
| Tier | Use Case | Target Profile | Replication |
| :--- | :--- | :--- | :--- |
| **Hot / Transactional** | Active app state, primary objects | Low latency, frequent reads | Multi-AZ within region |
| **Warm / Artifacts** | Build artifacts, checkpoints, caches | Moderate access, lifecycle rules | Multi-AZ + optional cross-region copy |
| **Cold / Compliance** | Audit logs, long-term snapshots | Rare access, immutable retention | Object lock + cross-region replication |