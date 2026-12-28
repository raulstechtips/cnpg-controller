# cnpg-controller

Helm chart that installs the CloudNativePG operator and its Barman Cloud plugin. Install it once in each Kubernetes cluster.

The `cnpg-cluster` chart (repo `cnpg`) creates the databases. This chart creates none.

## Contents

| Dependency | Purpose |
| --- | --- |
| `cloudnative-pg` | The operator, its CRDs (`Cluster`, `Backup`, `ScheduledBackup` and others) and its webhooks. |
| `plugin-barman-cloud` | The plugin that uploads WAL files and full backups to S3, and restores from them. It adds the `ObjectStore` CRD. |

The plugin does nothing to a database until its `Cluster` names the plugin.

## Before the first install

- Install cert-manager. It makes the certificates for the connection between the operator and the plugin.
- Use the release name `cnpg` and the namespace `cnpg-system`. The operator finds the plugin only in its own namespace, and the names of the running objects come from the release name.

The chart is published to GHCR, not to Harbor, because the Harbor database needs this operator.

## Values

Dev and prod use the chart defaults, so `cluster-config` has only `argo/<env>/cnpg-controller.yaml` and no values file.

| Value | Default | Function |
| --- | --- | --- |
| `cloudnative-pg.*` | 2 replicas, see `values.yaml` | Values of the upstream operator chart. |
| `plugin-barman-cloud.*` | 2 replicas, see `values.yaml` | Values of the upstream plugin chart. |

Any other top-level key fails the render. An operator value such as `replicaCount` must be below `cloudnative-pg`.

## Safety rules

- Never delete the CRDs. Kubernetes then deletes every `Cluster` and its volume claims.
- Keep `prune: false` and the annotation `argocd.argoproj.io/sync-options: Delete=false` on the Argo CD app `cnpg-controller`.
- Do not change the release name. It would create a second operator next to the running one.

## Upgrades

An upgrade of the operator or the plugin can restart the Postgres pods of the databases, one pod at a time.
Upgrade dev first, and check that each `Cluster` is healthy before you upgrade prod.

1. Change the dependency version in `charts/Chart.yaml`, and run `helm dependency update charts`. Commit `Chart.lock`, but not `charts/charts/`.
2. Read the release notes of the operator and the plugin. The plugin needs CloudNativePG 1.30 or newer.
3. Run the checks:

   ```sh
   helm lint --strict charts
   helm unittest charts
   ```
