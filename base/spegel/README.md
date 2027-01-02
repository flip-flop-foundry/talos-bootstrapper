# Spegel

## What it does

[Spegel](https://spegel.dev/) (Swedish for "mirror") is a peer-to-peer OCI image mirror. It runs as a DaemonSet on every node and allows nodes to pull container images directly from each other rather than always fetching from external registries. When a node has already pulled an image, other nodes in the cluster can retrieve it locally, significantly reducing image pull times — especially for new nodes joining an existing cluster.

Containerd transparently routes image pulls through the local Spegel mirror first, falling back to the upstream registry on cache miss. The mirror is declared by Talos (`base/talos/spegelRegistryMirrorConfig.yaml`), not written by Spegel — see [Talos owns the containerd hosts directory](#talos-owns-the-containerd-hosts-directory).

## Why it was added

Adding new nodes to the cluster was slow because every container image had to be downloaded from external registries on each node independently. Spegel enables P2P image distribution within the cluster so that a new node can pull most images from its peers rather than the internet.

See: [Speed up deployment of new nodes with spegel](https://github.com/flip-flop-foundry/talos-bootstraper/issues).

## Talos-specific configuration

Per the [official Spegel documentation](https://spegel.dev/docs/getting-started/#talos), Talos requires one `machine.files` patch in `base/talos/talosPatchConfig.yaml`:

- **`/etc/cri/conf.d/20-customization.part`** — disables `discard_unpacked_layers` (Talos enables this by default, which prevents Spegel from serving cached image layers to peers).

Spegel's `containerdRegistryConfigPath` is `/etc/cri/conf.d/hosts`, containerd's registry config path on Talos.

Additionally, the Spegel namespace has `pod-security.kubernetes.io/enforce: privileged` because Talos's default Pod Security Admission profile is too restrictive for Spegel (it requires `hostPort` and host filesystem mounts).

### Talos owns the containerd hosts directory

Spegel normally writes its own mirror config (`containerdMirrorAdd`). On Talos that breaks the Gitea registry, so it is disabled (`containerdMirrorAdd: false`) and Talos declares the mirror instead, as Spegel documents for Bottlerocket:

- Talos (1.14) generates `/etc/cri/conf.d/hosts` from its registry documents and, on every CRI reconcile (boot, registry config changes), deletes any directory it did not generate.
- Spegel's init container moves everything it finds there into `_backup/` and writes only `_default/`. Talos's `<gitea-domain>/` directory (the `RegistryTLSConfig` CA) ended up in `_backup/`, so Gitea image pulls failed with `x509: certificate signed by unknown authority`. `prependExisting` cannot help: it only keeps `[host.…]` entries, while Talos writes the CA as a root-level `server`/`ca`.

`cluster-initialSetup.sh` merges `base/talos/spegelRegistryMirrorConfig.yaml` into every node config (unless `spegel` is in `EXCLUDED_BASE`): a `RegistryMirrorConfig` for `*` pointing at `http://<node-fqdn>:30020` (hostPort) and `:30021` (nodePort), the chart defaults. Talos maps each node's own FQDN to its node IP in `/etc/hosts`. Registries with a `RegistryTLSConfig` (Gitea) get their own hosts directory and are pulled directly, bypassing Spegel. The cluster CA is also a `TrustedRootsConfig`, so a direct pull from Gitea works even without that directory.

Rollout on an existing cluster: run **Apply Overlay** first (so Spegel stops rewriting the directory), then **Apply Talos configs** (Talos regenerates it and removes Spegel's `_default/` and `_backup/`). Then reboot the nodes one at a time, because containerd only loads the new trusted root at startup.

## Security

Access to the Spegel registry is restricted at two layers:

1. **Containerd mirror config** — the mirror endpoints are node-local (`<node-fqdn>:30020/30021`), so no external client is pointed at the registry.
2. **CiliumNetworkPolicy** (`spegelNetworkPolicy.yaml`) — restricts all ingress to Spegel pods (registry 5000, router 5001, cleanup probe 8080) to `fromEntities: cluster` only. Metrics port 9090 is intentionally excluded (no Prometheus stack deployed). Egress allows `world` (upstream registries for cache misses) and `cluster` (DNS, API server).

## Dependencies

- **nidhogg** — gates general pod scheduling on new nodes until Spegel is ready, ensuring the image cache is available before workloads attempt to pull images.
- **talos** — requires one containerd CRI config patch (`talosPatchConfig.yaml`) to disable layer discarding (`/etc/cri/conf.d/20-customization.part`), and the per-node mirror document `spegelRegistryMirrorConfig.yaml`.

## Dependents

- **nidhogg** — watches the Spegel DaemonSet and removes the node taint only once Spegel is ready on that node.

## User Guide

### Checking Spegel status

```bash
# Check DaemonSet rollout
kubectl -n spegel get daemonset spegel

# View logs on a specific node's Spegel pod
kubectl -n spegel logs -l app.kubernetes.io/name=spegel --tail=50
```

### Verifying mirror configuration on a node

Talos nodes do not support SSH. Use `talosctl` to inspect files directly on the node:

```bash
# Verify the CRI config fragment is in place
talosctl read /etc/cri/conf.d/20-customization.part --nodes <node-ip>

# List the per-registry mirror configs generated by Talos (expect _default/ and the Gitea host, no _backup/)
talosctl ls /etc/cri/conf.d/hosts/ --nodes <node-ip>
```

Replace `<node-ip>` with the IP of the node you want to inspect.

### Metrics

Metrics are currently disabled. `serviceMonitor.enabled` and `grafanaDashboard.enabled` are both set to `false` in `spegelHelmValues.yaml`, and port 9090 is not exposed by the CiliumNetworkPolicy. To enable metrics scraping in future, set `serviceMonitor.enabled: true` in the Helm values and add port 9090 back to `spegelNetworkPolicy.yaml`.
