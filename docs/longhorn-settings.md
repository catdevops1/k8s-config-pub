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
| `defaultReplicaCount` | `3` | Every volume keeps 3 copies, so one node can fail without data loss. |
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
