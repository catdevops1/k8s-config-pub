# Descheduler Use Cases

All profiles use `LowNodeUtilization`, which calculates utilization from pod **requests**
and evicts only when at least one node is underutilized (below the threshold on all
resources) **and** at least one node is overutilized (above the target on any resource).
The control plane is excluded in every profile.

## Scenario 1: Node Churn (Spot Instances, Maintenance, Hardware Failures)

**Problem**: Nodes are regularly lost, drained, or replaced. Their pods move to the
remaining nodes and stay there after capacity comes back.

**Solution**: Use the `aggressive` profile.
```bash
kubectl apply -k descheduler/examples/aggressive/
```

**How it works**:
1. A node is drained or lost; its pods reschedule onto the remaining nodes
2. The node returns, or a replacement joins, nearly empty
3. The descheduler runs every 5 minutes
4. If any node is above the 50% target, pods are evicted from it
5. The scheduler places them on the underutilized node

If no node exceeds the target, nothing is evicted. The returning node fills up
gradually as new pods are scheduled.

**Optional node labels** (used by your workloads' nodeSelectors/affinity, not by the descheduler itself):
```bash
kubectl label nodes node-a node-lifecycle=on-demand
kubectl label nodes node-b node-lifecycle=spot
```

## Scenario 2: Mixed Hardware

**Problem**: Nodes have different sizes, and load drifts onto some of them.

**Solution**: Use the `basic` profile, and steer heavy workloads with labels and affinity.
```bash
kubectl apply -k descheduler/examples/basic/

kubectl label nodes large-node-1 workload-type=heavy-compute
kubectl label nodes small-node-1 small-node-2 workload-type=light-tasks
```

Utilization is a percentage of each node's allocatable capacity, so large and small
nodes are compared fairly. To evict pods that no longer match their node affinity after
labels change, enable the `RemovePodsViolatingNodeAffinity` plugin.

## Scenario 3: Development or Frequently Changing Clusters

**Problem**: Constant deploys and scaling; stability matters more than even distribution.

**Solution**: Use the `conservative` profile.
```bash
kubectl apply -k descheduler/examples/conservative/
```

Runs every 30 minutes and acts only when a node exceeds 70% on any resource.

## Scenario 4: Spreading Across Zones or Racks

**Problem**: Nodes sit in different failure domains (zones, racks, rooms), and replicas
should be spread across them.

**Solution**: Topology spread constraints on the workloads, plus the descheduler's
topology spread plugin to correct skew that builds up over time.

Add to your Deployments:
```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: ScheduleAnyway
  labelSelector:
    matchLabels:
      app: my-app
```

Label nodes with their failure domain (cloud providers set this label automatically):
```bash
kubectl label nodes node-a topology.kubernetes.io/zone=zone-a
kubectl label nodes node-b topology.kubernetes.io/zone=zone-b
```

Enable the plugin in your profile's policy. By default it only acts on `DoNotSchedule`
constraints, so include `ScheduleAnyway` explicitly:
```yaml
pluginConfig:
- name: RemovePodsViolatingTopologySpreadConstraint
  args:
    constraints:
    - DoNotSchedule
    - ScheduleAnyway
plugins:
  balance:
    enabled:
    - LowNodeUtilization
    - RemovePodsViolatingTopologySpreadConstraint
```

## Resource Requests Are Required

⚠️ The descheduler calculates utilization from resource **requests**, not actual usage.

Pods must have requests defined:
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
```

Pods without requests count as 0% CPU and memory. Nodes running them look underutilized,
and the descheduler won't balance them correctly.

## PodDisruptionBudgets

The descheduler respects PDBs. Define one for every service that must stay available
during evictions; otherwise all replicas of a Deployment can be evicted in the same run.
