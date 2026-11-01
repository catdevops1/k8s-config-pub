# Aggressive Descheduler Configuration

Rebalances quickly after node churn: nodes rejoining, new nodes added,
or workloads piling onto a subset of nodes.

- **Thresholds**: 20% (a node counts as underutilized when CPU, memory, and pods are all below 20%)
- **Targets**: 50% (a node counts as overutilized when any resource exceeds 50%; lower than the base's 60%, so rebalancing triggers sooner)
- **Schedule**: Every 5 minutes
- **Control plane**: excluded from rebalancing via the policy's `nodeSelector`

## Deploy
```bash
kubectl apply -k .
```

## Use Cases

- Nodes are replaced or rejoin frequently (spot/preemptible instances, node upgrades, maintenance)
- The cluster scales up and new nodes should take load without waiting for redeploys
- Node sizes are mixed and load drifts onto the larger or older nodes

## Example Scenario

Node is drained or lost → its pods move to other nodes → node returns (or a new node joins) nearly empty
→ within 5 minutes the descheduler evicts pods from any node above 50% utilization
→ the scheduler places them on the underutilized node.

## Before Using in Production

- Utilization is calculated from pod **requests**, not live usage. Workloads without accurate requests won't be balanced correctly.
- If no node exceeds the 50% target, nothing is evicted, even with an empty node available.
- Define **PodDisruptionBudgets** for your workloads. The descheduler respects them, and without them it may evict all replicas of a service at once.
- More frequent rebalancing means more pod restarts. Use the conservative profile for latency-sensitive or stateful workloads.`:
