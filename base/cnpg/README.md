# CloudNativePG (CNPG)

## What it does

[CloudNativePG](https://cloudnative-pg.io/) is a Kubernetes operator that manages the full lifecycle of PostgreSQL database clusters. It handles provisioning, high availability, streaming replication, automated failover, backup, and restore — all expressed as Kubernetes custom resources (`Cluster`, `ScheduledBackup`, etc.).

This directory contains the ArgoCD `Application` that deploys the **CNPG operator itself** (the controller), plus a cluster-wide backup cleanup CronJob (see [Backup retention and cleanup](#backup-retention-and-cleanup)). Individual database clusters (e.g. the Gitea database) are defined in their own component directories.

## Why it was added

Gitea (and potentially other future stateful services) require a PostgreSQL database. CNPG was chosen as the standard database operator because it integrates natively with Kubernetes, supports cert-manager for mTLS, and uses Longhorn VolumeSnapshots for backups.

## Dependencies

- **csi-snapshot-controller** — required for `ScheduledBackup` resources that use `volumeSnapshot` as the backup method.
- **reloader** — database clusters annotate their pods so that Reloader restarts them when TLS certificates are rotated.

## Dependents

- **gitea** — the Gitea Git server uses a CNPG-managed PostgreSQL cluster (`giteaCnpgCluster.yaml`) for its database.

## User Guide

### Connecting to a database cluster

Each CNPG cluster exposes three Kubernetes services:

| Service | Purpose |
|---------|---------|
| `<cluster>-rw` | Read-write (primary only) |
| `<cluster>-r` | Read (any instance) |
| `<cluster>-ro` | Read-only (replicas only) |

Application connection strings should target `<cluster>-rw.<namespace>.svc` for writes.

### Checking cluster health

```bash
kubectl -n <namespace> get cluster <cluster-name>
kubectl -n <namespace> describe cluster <cluster-name>
```

### Triggering a manual backup

```bash
kubectl -n <namespace> apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: manual-backup
spec:
  method: volumeSnapshot
  cluster:
    name: <cluster-name>
EOF
```

### Listing backups

```bash
kubectl -n <namespace> get backup
kubectl -n <namespace> get scheduledbackup
```

### Backup retention and cleanup

`volumeSnapshot` backups use the `longhorn-snapshot` class (`type: snap`). The snapshot is stored inside the instance's Longhorn volume, so a Backup can only be restored while that Longhorn snapshot and volume exist. CNPG has no retention for volume-snapshot backups. **Longhorn decides what is kept**: the `delete-excessive-snapshots-daily` recurring job, attached through the storage class, keeps the newest snapshots on each volume. This count includes Longhorn's own snapshots. Re-creating an instance (`kubectl cnpg destroy`) deletes its volume, and with it all backups taken on that instance.

The `cnpg-backup-cleanup` CronJob (`cnpgBackupCleanup.yaml`, `cnpg-system`, hourly) makes the Backup list match what is restorable, across all namespaces. It deletes a Backup and its VolumeSnapshots when:

- the Longhorn snapshot or volume behind a completed backup no longer exists, or
- the backup failed more than 24 hours ago.

It never deletes a backup whose snapshot still exists. Backups with non-Longhorn or ambiguous snapshots are logged as `WARN` and left alone, as are backups younger than 1 hour.

```bash
# Run now
kubectl -n cnpg-system create job --from=cronjob/cnpg-backup-cleanup cnpg-backup-cleanup-manual
# Dry run from a workstation (lists what would be deleted)
yq 'select(.kind=="ConfigMap").data["cleanup.sh"]' <env>/_rendered/cnpg/cnpgBackupCleanup.yaml > /tmp/cnpg-cleanup.sh
CLEANUP_DRY_RUN=true bash /tmp/cnpg-cleanup.sh
```

### Performing a failover

```bash
kubectl cnpg promote <cluster-name> <target-pod-name> -n <namespace>
```

### Certificate rotation

Server and client TLS certificates are managed by cert-manager and rotated automatically. Because the CNPG operator monitors its own certificates via the `cnpg.io/reload: ""` label on cert-manager secrets, no manual restart is required.
