# Gitea

## What it does

[Gitea](https://gitea.com/) is a lightweight, self-hosted Git service. In this cluster it serves as the **GitOps source of truth**: ArgoCD pulls rendered manifests and Helm values from the Gitea repository, ensuring all cluster state is version-controlled and auditable.

Gitea also hosts the Gitea Actions runners that execute CI/CD pipelines for workloads hosted in the cluster.

## Why it was added

ArgoCD requires a Git repository to read application manifests from. Using a self-hosted Gitea instance keeps all cluster configuration internal — no dependency on external services like GitHub for day-to-day cluster operations.

## Dependencies

- **cnpg** — Gitea stores its application data in a PostgreSQL database managed by a CNPG `Cluster` (`giteaCnpgCluster.yaml`). The CNPG operator must be running before the Gitea `Application` is synced (enforced via ArgoCD sync waves).
- **reloader** — Gitea's `Deployment` is annotated with `reloader.stakater.com/auto: "true"` so it restarts automatically when its TLS certificate or database credentials are rotated.

## Dependents

- **gitea-runners** — the Gitea Actions runner `Deployment` authenticates to this Gitea instance and requires it to be running.
- **argocd** — ArgoCD's production configuration points at the Gitea repository URL. Gitea must be healthy for ArgoCD to reconcile cluster state.

## User Guide

### Accessing the Gitea UI

The Gitea web interface is exposed via a Traefik `IngressRoute` at `https://${GITEA_DOMAIN_NAME}`. DNS is managed by external-dns automatically.

### Admin credentials

The Gitea admin password is stored in a Kubernetes `Secret` in the Gitea namespace. Retrieve it with:

```bash
kubectl -n <gitea-namespace> get secret gitea-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

### Connecting to the database directly

```bash
kubectl -n <gitea-namespace> exec -it <gitea-sql-primary-pod> -- psql -U <GITEA_PSQL_USERNAME> gitea
```

### Database WAL growth and broken replicas

The CNPG cluster uses HA replication slots, so the primary keeps WAL until each replica has received it. `max_slot_wal_keep_size` caps this at 4GB. If a replica is down long enough to exceed the cap, its slot is invalidated and the replica stops replicating (`requested WAL segment ... has already been removed`). The primary keeps running instead of filling its disk. Re-clone the replica:

```bash
kubectl cnpg destroy gitea-sql <instance-number> -n <gitea-namespace>
```

`archive_timeout` is raised from the CNPG default of 5min to 1h because no WAL archive is configured. Otherwise Postgres writes a new 16MB WAL segment every 5 minutes even when the database is idle.

### Upgrading Gitea or its database

Argo CD reads every cluster-services Application from this Gitea instance. If an upgrade leaves Gitea or its database down, there is no repository left to push a fix or rollback to. Run such changes inside **Gitea Maintenance Mode** (VS Code task, `gitea-maintenance.sh <env> <action>` in the devenv workspace):

1. `enable` — starts a temporary read-only git server in the Argo CD namespace, publishes the local render to it, and points every standalone Application at it. It shows what differs from Gitea and asks before switching.
2. `publish` — after each local change (e.g. new chart/image versions); the maintenance-mode equivalent of Apply Overlay. A rollback is another `publish`.
3. `disable` — once Gitea is healthy: copies the published state to Gitea, verifies Gitea serves identical content, and points the Applications back.

While maintenance mode is on, Apply Overlay, Render and Push to Gitea and the customer bootstrap tasks refuse to run. The customer-apps ApplicationSet keeps pointing at Gitea and cannot refresh until Gitea is back. Database migrations are one-way, so take a CNPG backup before upgrading Gitea.

### Renamed or removed `GITEA__*` settings stay in app.ini

The chart (12.x) applies the `GITEA__SECTION__KEY` variables onto the existing `/data/gitea/conf/app.ini` on the Gitea volume and never deletes keys. Removing or renaming a variable in `giteaValues.yaml` therefore leaves the old key active. Gitea 28, for example, still lets a leftover `[webhook] ALLOWED_HOST_LIST` override `[security] ALLOWED_HOST_LIST`. Remove such keys once by hand, then restart Gitea:

```bash
kubectl -n <gitea-namespace> exec deploy/gitea -c gitea -- sh -c \
  'cp -p /data/gitea/conf/app.ini /data/gitea/conf/app.ini.bak-$(date +%s) &&
   sed -i "/^\[webhook\]/,/^\[/{/^ALLOWED_HOST_LIST[[:space:]]*=/d}" /data/gitea/conf/app.ini'
kubectl -n <gitea-namespace> delete pod -l app.kubernetes.io/name=gitea
```

Outgoing webhooks run in `EGRESS_MODE = strict`: only the cluster's LoadBalancer range (`CILIUM_LB_IP_CIDR`, ports 80/443) is reachable, which covers the ArgoCD webhook. Add hosts to `GITEA__SECURITY__ALLOWED_HOST_LIST` if a repository needs webhooks to other services.

### Rotating the admin password

Update the `Secret` and let Reloader restart the Gitea pod:

```bash
kubectl -n <gitea-namespace> patch secret gitea-admin-secret \
  --type='json' -p='[{"op":"replace","path":"/data/password","value":"'$(echo -n 'newpassword' | base64)'"}]'
```

Reloader will detect the change and perform a rolling restart automatically.

### Pushing code changes to the cluster's Gitea

During bootstrap, the "Apply Overlay" task's `gitea-bootstrap.sh` step (in the devenv workspace) creates the organisation, repository, and ArgoCD credentials. For subsequent pushes:

```bash
git remote add gitea https://<GITEA_DOMAIN_NAME>/<org>/<repo>.git
git push gitea main
```
