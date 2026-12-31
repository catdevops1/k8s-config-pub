# Longhorn settings

Longhorn is installed by the ArgoCD Application in `argocd/applications/longhorn-app.yaml`.
Its settings are set in the Helm `defaultSettings` block:

```yaml
defaultSettings:
  defaultReplicaCount: 3
  defaultDataLocality: disabled
  replicaAutoBalance: best-effort
```

| Setting | Value | Why |
|---|---|---|
| `defaultReplicaCount` | `3` | Volumes keep 3 copies by default, so one node can fail without data loss. |
| `defaultDataLocality` | `disabled` | Replicas can live on any node; pods read over the network. Can be overridden per volume. |
| `replicaAutoBalance` | `best-effort` | Keeps each volume's replicas spread across different nodes. |

## Why `replicaAutoBalance: best-effort`

When a node goes down, Longhorn rebuilds its replicas on the remaining nodes. When the node
comes back (or a new node joins), those replicas stay where they were rebuilt, so some nodes
end up holding more copies of a volume than others.

With `best-effort`, Longhorn moves replicas back out so each volume's copies are spread
evenly across the available nodes. It does this in the background, one rebuild at a time,
with no downtime.

Note: this balances **each volume** across nodes. It does not even out the total number of
replicas per node. A volume whose 3 replicas are already on 3 different nodes is considered
balanced, even if another node holds none.

## Changing a setting

Settings listed in `defaultSettings` become the `longhorn-default-setting` ConfigMap, and
Longhorn treats them as the source of truth. Change these in Git, not in the Longhorn UI —
a UI change to a setting listed here can be overwritten on the next chart sync.

1. Edit `argocd/applications/longhorn-app.yaml`.
2. Apply the Application (it is not synced from Git by an app-of-apps):
   ```bash
   kubectl apply -f argocd/applications/longhorn-app.yaml
   ```
3. ArgoCD re-renders the chart and updates the ConfigMap. Confirm:
   ```bash
   kubectl -n longhorn-system get settings.longhorn.io replica-auto-balance -o jsonpath='{.value}{"\n"}'
   ```
4. Commit and push.

## Keeping etcd on fast disks with disk tags

One of my nodes has a slow 5400 rpm hard disk, and I don't want etcd data on it.
Longhorn handles this with disk tags: tag the fast disks `ssd`, then ask for that
tag in a StorageClass.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn-etcd
provisioner: driver.longhorn.io
allowVolumeExpansion: true
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
parameters:
  numberOfReplicas: "2"
  diskSelector: "ssd"
  dataLocality: "best-effort"
```

It keeps 2 copies instead of the default 3, because only two nodes had SSDs when I
set it up. `best-effort` locality keeps one copy on the node where etcd runs.

Disk tags belong to each Longhorn node, not to `defaultSettings`, so the Helm chart
doesn't manage them. Set them in the UI (Node > Edit Node and Disks) or with kubectl.
This example is for a node with one disk, and it replaces any tags already there:

```bash
NODE=node03
DISK=$(kubectl -n longhorn-system get nodes.longhorn.io $NODE -o json | jq -r '.spec.disks | keys[0]')
kubectl -n longhorn-system patch nodes.longhorn.io $NODE --type merge \
  -p "{\"spec\":{\"disks\":{\"$DISK\":{\"tags\":[\"ssd\"]}}}}"
```

### What it looks like when you forget the tag

I moved etcd to a node with an NVMe drive and forgot to tag it. Nothing broke and
the volume stayed `healthy`, but etcd had no local copy of its data. The only hint
was an extra replica, `stopped`, with no node assigned:

```bash
kubectl -n longhorn-system get replicas.longhorn.io -o json \
  | jq -r '.items[] | "\(.spec.volumeName)  \(.spec.nodeID)  \(.status.currentState)"'
```

Once I tagged the disk, Longhorn built a replica there and removed one of the old
ones, with no restart.
