# Basic Descheduler Configuration

Default configuration: a balanced middle ground between the aggressive and conservative profiles.

- **Thresholds**: 30% (a node counts as underutilized when CPU, memory, and pods are all below 30%)
- **Targets**: 60% (a node counts as overutilized when any resource exceeds 60%)
- **Schedule**: Every 10 minutes
- **Control plane**: excluded from rebalancing via the policy's `nodeSelector`

## Deploy
```bash
kubectl apply -k .
```

## Use Cases

- General-purpose clusters with stable nodes and similar hardware
- A starting point: run it, watch the descheduler logs, then move to the aggressive or conservative profile if needed

## Before Using in Production

- Utilization is calculated from pod **requests**, not live usage. Workloads without accurate requests won't be balanced correctly.
- If no node exceeds the 60% target, nothing is evicted, even with an underutilized node available.
- Define **PodDisruptionBudgets** for your workloads. The descheduler respects them during eviction.
