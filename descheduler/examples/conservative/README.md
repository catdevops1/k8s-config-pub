# Conservative Descheduler Configuration

Minimal rebalancing: only acts when nodes are heavily imbalanced.

- **Thresholds**: 40% (a node counts as underutilized when CPU, memory, and pods are all below 40%)
- **Targets**: 70% (a node counts as overutilized when any resource exceeds 70%; evictions happen only under significant imbalance)
- **Schedule**: Every 30 minutes
- **Control plane**: excluded from rebalancing via the policy's `nodeSelector`

## Deploy
```bash
kubectl apply -k .
```

## Use Cases

- Production clusters where stability matters more than even distribution
- Stateful or latency-sensitive workloads where every restart has a cost
- Clusters with steady load, where imbalance builds slowly rather than after node churn

## How It Behaves

The higher 40% threshold means more nodes qualify as eviction destinations. The 70% target means
evictions only start once a node is close to full. In practice, the descheduler stays idle most of
the time and steps in only before a hot node becomes a scheduling or performance problem.

## Before Using in Production

- Utilization is calculated from pod **requests**, not live usage. Workloads without accurate requests won't be balanced correctly.
- Define **PodDisruptionBudgets** for your workloads. The descheduler respects them during eviction.
