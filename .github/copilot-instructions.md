# Talos Kubernetes Bootstrapper — AI Context Instructions

> **SYNC NOTICE**: This file is mirrored in `CLAUDE.md` (for Claude Code) and `.github/copilot-instructions.md` (for GitHub Copilot).
> If you modify either file, you **must** apply the same changes to the other file to keep them in sync.

## Project Overview

GitOps-based Talos Kubernetes cluster bootstrapper. Automates provisioning of production-grade K8s clusters from bare metal to fully operational, using a three-tier templating system and ArgoCD for ongoing management.

**Owner**: flip-flop-foundry | **Repo**: talos-bootstraper

## Usage Modes

The tooling lives in a separate **devenv** workspace ([talos-bootstrapper-devenv](https://github.com/flip-flop-foundry/talos-bootstrapper-devenv)). This repo (`talos-bootstraper`) provides the `base/` component templates + docs only. Each environment (a cluster) is a **private git repo** imported into the devenv workspace at runtime.

### Layout at runtime

Inside the devcontainer, the mounted data volume looks like:

```
$TALOS_BOOTSTRAPPER_DATA_DIR/                     # default: /workspaces/talos-bootstrapper-data
├── talos-bootstraper/                            # this repo, cloned once
│   └── base/                                     # component templates
└── environments/                                 # one dir per imported env
    └── <env>/                                    # imported via the "Import environment" task
        ├── <env>.env                             # all cluster config
        ├── talos/                                # generated machine configs + secrets
        ├── <component>/                          # per-env overlay files
        └── _rendered/                            # output of render-overlay.sh
```

Every bootstrap script lives at `<devenv>/.vscode/tasks/*.sh` and is invoked either via the matching VS Code task or directly with `<env-name>` as the first arg:

```bash
$devenv/.vscode/tasks/render-overlay.sh $env/<env>.env
$devenv/.vscode/tasks/cluster-initialSetup.sh <env-name>
$devenv/.vscode/tasks/cluster-bootstrap.sh <env-name>
```

See [talos-bootstraper-cluster-repo-example](https://github.com/flip-flop-foundry/talos-bootstraper-cluster-repo-example) for a working env-repo template.


## Directory Structure

In **this repo** (`talos-bootstraper`):

```
base/                    # Component templates with ${VAR} placeholders (cluster-agnostic)
overlays/                # Example overlays only — see the cluster-repo-example for real usage
```

In each **imported env** (under `$TALOS_BOOTSTRAPPER_DATA_DIR/environments/<env>/`):

```
<env>.env                # All cluster config: versions, CIDRs, domains, node lists
talos/                   # Generated Talos machine configs + secrets
  nodes/                 # Optional per-node YAML patches (merged by hostname)
<component>/             # Per-env overlay files
_rendered/               # OUTPUT — final manifests after envsubst + yq merge
```

In the **devenv workspace** (a separate repo):

```
.vscode/tasks/           # All bootstrap and rendering scripts
  lib/                   # Shared shell libraries (logging, k8s helpers, API clients)
pxe/                     # iPXE network boot infrastructure (Docker-based)
```

### Base Components (base/)

Each subdirectory is a self-contained component:
argocd, cert-manager, cilium, cluster-wide, cnpg, csi-snapshot-controller, external-dns,
gitea, gitea-runners, kubevirt,kubevirt-manager, cdi, longhorn, metrics-server, nidhogg, reloader, spegel, talos, traefik

## Templating System

- **Engine**: `envsubst` (GNU gettext) for `${VARIABLE}` substitution
- **Merging**: `yq` deep-merge — overlay files override base files of the same name (overlay wins)
- **Safety**: A variable whitelist prevents accidental substitution of placeholders not defined in the .env
- **Exclusions**: The `EXCLUDED_BASE` array in .env can skip entire components or individual files

### Rendering Pipeline

```
base/<component>/*.yaml  ──┐
                            ├──> yq merge (overlay wins) ──> envsubst ──> $env/_rendered/<component>/
$env/<component>/*.yaml ─┘
```

Run via the **Render Overlay** VS Code task, or directly:

```bash
$devenv/.vscode/tasks/render-overlay.sh $env/<env>.env
```

## File Naming Conventions

### Deployment hooks

`base/deploymentHooks/beforeArgo/*.sh` contains trusted Bash-compatible hooks.
Overlay files replace base scripts by exact relative path; `EXCLUDED_BASE`
matches either `deploymentHooks` or an exact component/path, applying to both
sources. Scripts are copied verbatim without envsubst; rendering never executes
them. Devenv's runner discovers current sources and gives hooks a fresh isolated
render plus validated Kubernetes context. Dry runs skip execution; hook failure
blocks normal/temporary bootstrap Argo publication. Hook scripts and Talos
configs must never enter Argo-watched Git publication directories.
Apps may declare `bootstrapper.talos.dev/required-before-argo-hook`; publication
blocks if that exact hook is missing/excluded while the dependent app is included.
Overlay replacement is trusted code and must preserve equivalent safety checks.
`beforeTalos` is reserved, **not wired**; do not modify Talos entrypoints.
Authoring workflow: `.github/skills/create-deployment-hook/SKILL.md`.
Gateway API CRDs are separately managed by `gateway-api`, sourced from upstream git
(standard channel) at `GATEWAY_API_VERSION` from the env file — nothing vendored;
Traefik defaults to chart 42.3.1 / app v3.7.17. The legacy handover asks for
admin approval, disables auto-sync on the Traefik Application only (waiting for
Argo's refresh acknowledgment and any running sync), and protects the CRDs before
publication; Apply Overlay re-enables it. See `base/gatewayApi/README.md`. Do not disable the gate or downgrade experimental
installations to make an upgrade proceed.

- ArgoCD Application: `<component>ArgoApp.yaml`
- Helm values: `<component>HelmValues.yaml`
- Bootstrap secrets: `<component>SecretsBootstrap.yaml`
- Certificates/issuers: `<component>Certificate.yaml`, `<component>Issuer.yaml`
- Overlay env file: `overlays/<cluster>/<cluster>.env`

## ArgoCD Patterns

### Multi-Source Applications

Every ArgoCD app uses two sources:
1. **Helm chart source** — external chart repo, pinned version via `${COMPONENT_HELM_VERSION}`
2. **Git values source** — this repo (Gitea), with `ref: values` so helm can reference `$values/_rendered/...`

```yaml
sources:
  - chart: <name>
    repoURL: <helm-repo-url>
    targetRevision: ${COMPONENT_HELM_VERSION}
    helm:
      valueFiles:
        - $values/_rendered/<component>/<component>HelmValues.yaml
  - repoURL: ${GITEA_CLUSTER_SERVICES_REPO_URL}
    targetRevision: ${GITEA_CLUSTER_SERVICES_REPO_BRANCH}
    path: _rendered/<component>
    ref: values
```

### Sync Waves (Deployment Order)

- `-50`: Cilium (networking — must be first)
- `-10`: AppProject definitions
- `0`: Most components (default)
- `5`: Gitea (depends on CNPG database)

### Projects

- **cluster-services** (privileged): Can deploy cluster-wide resources (CRDs, namespaces, PriorityClasses)
- **default** (restricted): Blocked from system namespaces and cluster-scoped resources

### Special Labels

- `initial-deploy-with-kubectl: "true"` — deployed via kubectl before ArgoCD takes over

## Bootstrap Workflow

```
1. cluster-initialSetup.sh  → Install prerequisites, generate Talos machine configs
2. [Manual]                  → Install Talos OS on nodes
3. cluster-bootstrap.sh      → Full bootstrap ceremony:
   ├─ Setup kubeconfig + helm repos
   ├─ Install Cilium (helm template | kubectl apply)
   ├─ Install ArgoCD with bootstrap values
   ├─ Deploy git-bootstrap-server pod (temporary Alpine Git)
   ├─ kubectl apply manifests with initial-deploy-with-kubectl label
   ├─ Deploy all ArgoCD Applications
   ├─ gitea-bootstrap.sh → Create Gitea org/repo, push code, create ArgoCD credentials
   ├─ Re-render with production Gitea URL
   └─ Upgrade ArgoCD to final config pointing at Gitea
4. ArgoCD manages everything → auto-sync, self-heal, prune
```

## Overlay .env File Structure

Each cluster has one `.env` file exporting all configuration. Key variable groups:

| Group | Example Variables |
|-------|-------------------|
| Talos | `OVERLAY_NAME`, `CLUSTER_EXTERNAL_DOMAIN`, `POD_CIDR`, `SERVICE_CIDR`, `KUBERNETES_VERSION`, `TALOS_CONTROL_NODES`, `TALOS_WORKER_NODES`, `TALOS_INSTALL_VERSION`, `TALOS_INSTALLER_TYPE`, `TALOS_SCHEMATIC_EXTENSIONS`, `TALOS_SCHEMATIC_EXTRA_KERNEL_ARGS` |
| Helm versions | `CILIUM_HELM_VERSION`, `TRAEFIK_HELM_VERSION`, `GATEWAY_API_VERSION`, `ARGOCD_HELM_VERSION`, `CERT_MGR_HELM_VERSION`, `LONGHORN_CHART_VERSION`, `CNPG_HELM_VERSION`, `EXTERNAL_DNS_HELM_VERSION`, `METRICS_SERVER_HELM_VERSION`, `RELOADER_HELM_VERSION`, `GITEA_HELM_VERSION` |
| Networking | `CILIUM_LB_IP_CIDR` (LoadBalancer IP pool), `CILIUM_BGP_LOCAL_ASN`, `CILIUM_BGP_PEER_ASN`, `CILIUM_BGP_PEER_ADDRESS` (BGP only) |
| Storage | `LONGHORN_BACKUP_TARGET`, `LONGHORN_BACKUP_CRON_SCHEDULE`, `LONGHORN_BACKUP_RETAIN` |
| DNS | `EXTERNAL_DNS_BINDSERVER_IP`, `EXTERNAL_DNS_TSIG_KEYNAME`, `EXTERNAL_DNS_DOMAIN_FILTERS` |
| Gitea | `GITEA_DOMAIN_NAME`, `GITEA_CLUSTER_SERVICES_REPO_URL`, `GITEA_HELM_VERSION` |
| ArgoCD | `ARGOCD_DOMAIN`, `ARGOCD_HELM_VERSION` |
| PXE Boot | `TALOS_PXE_ENABLED`, `TALOS_PXE_SERVER_IP`, `TALOS_PXE_SERVER_PORT`, `TALOS_PXE_PROXY_DHCP_ENABLED`, `TALOS_PXE_DHCP_RANGE` |
| Exclusions | `EXCLUDED_BASE` array — skip components or files from rendering |

## Key Scripts Reference

All scripts live in the devenv workspace at `<devenv>/.vscode/tasks/`. Each corresponds to a VS Code task (label in parentheses).

| Script | VS Code task | Purpose |
|--------|--------------|---------|
| `render-overlay.sh` | Render Overlay | Template renderer: envsubst + yq merge → `$env/_rendered/` |
| `push-to-gitea.sh` | Render and Push to Gitea | Push `$env/_rendered/` to Gitea (non-force, scoped) |
| `cluster-initialSetup.sh` | Apply Talos configs | Install prerequisites, generate + apply Talos machine configs |
| `cluster-bootstrap.sh` | Apply Overlay | Full cluster bootstrap orchestrator |
| `gitea-maintenance.sh` | Gitea Maintenance Mode | `status`/`enable`/`publish`/`disable`: move standalone Argo CD Applications to a temporary in-cluster git server while Gitea is upgraded or down |
| `gitea-bootstrap.sh` | (called by Apply Overlay) | Create Gitea org/repo, push code, set up ArgoCD creds |
| `pxe-setup.sh` | Setup PXE Server | iPXE network boot setup: schematic, assets, firmware, Docker |
| `apply-node-registry-config.sh` | Apply Node Registry Config | Apply RegistryTLSConfig + RegistryAuthConfig to all nodes |
| `bootstrap-customer.sh` | Bootstrap Customer | Provision a new customer (Gitea org + repo + AppProject) |
| `reset-talos-nodes.sh` | Reset Talos Node System Volumes | Interactive node reset (STATE + EPHEMERAL) |
| `talos-upgrade.sh` | Talos Upgrade Planner | Plan (read-only) or run a one-hop Talos upgrade node by node with etcd/Longhorn/CNPG health gates and an optional encrypted etcd snapshot |
| `k8s-upgrade.sh` | Kubernetes Upgrade Planner | Plan (read-only) or run a one-hop `talosctl upgrade-k8s` with health gates, an optional encrypted etcd snapshot and a reviewed dry-run, then offer to bump `KUBERNETES_VERSION` |
| `prepare-node-for-downtime.sh` | Prepare Node for Downtime | Cordon + drain a node safely (KubeVirt, CNPG, Longhorn aware) |
| `restore-longhorn-volume.sh` | Restore Files from Longhorn Volume | Mount a restored (encrypted) Longhorn volume at /source and a PVC at /dest in a helper pod for manual copying (RWO only) |
| `mount-pvc-volumes.sh` | Mount Workload Volumes | Mount existing PVCs (LUKS handled via their PV secret) at /mnt/<pvc> in a helper pod while the workload is scaled down (RWO only) |
| `set-active-talos-kube-context.sh` | Set Active Talos/Kube Context | Point `TALOSCONFIG`/`KUBECONFIG` at the chosen env |
| `generate-image-urls.sh` | Generate Talos Image URLs | Print Talos Image Factory URLs for the chosen env |
| `import-environment.sh` | Import environment | Clone a private env repo into the devenv workspace |
| `lib/logging.sh` | — | Colored output (INFO, SUCCESS, WARN, ERROR) |
| `lib/kubernetes.sh` | — | kubectl/secret/credential utilities |
| `lib/gitea-api.sh` | — | Gitea REST API operations |
| `lib/gitea-maintenance.sh` | — | Maintenance-mode marker check and guard (`require_no_gitea_maintenance`), Application repoint patch |
| `lib/upgrade-common.sh` | — | Shared upgrade-planner helpers: prompts, etcd/node/Longhorn/CNPG health gates, version hops, talosctl version check, encrypted etcd snapshots |
| `lib/argocd-api.sh` | — | ArgoCD pod access and login |
| `lib/disk-detection.sh` | — | Longhorn disk auto-discovery |
| `lib/image-factory.sh` | — | Talos Image Factory API: schematics, asset downloads, iPXE build |
| `lib/talos.sh` | — | Talos node config/apply/wait helpers |
| `lib/pvc-helper-pod.sh` | — | Prompts, wait-for-PVC-detach (scale-down hints), root helper pod with PVC mounts + shell |

## Helm Charts & Repos

| Component | Chart Repo | Version Env Var |
|-----------|-----------|-----------------|
| Cilium | `https://helm.cilium.io/` | `CILIUM_HELM_VERSION` |
| Traefik | `https://traefik.github.io/charts` | `TRAEFIK_HELM_VERSION` |
| cert-manager | `https://charts.jetstack.io` | `CERT_MGR_HELM_VERSION` |
| ArgoCD | `https://argoproj.github.io/argo-helm` | `ARGOCD_HELM_VERSION` |
| Gitea | `https://dl.gitea.com/charts/` | `GITEA_HELM_VERSION` |
| Longhorn | `https://charts.longhorn.io/` | `LONGHORN_CHART_VERSION` |
| CNPG | CloudNativePG | `CNPG_HELM_VERSION` |
| External-DNS | `https://kubernetes-sigs.github.io/external-dns/` | `EXTERNAL_DNS_HELM_VERSION` |
| Metrics Server | `https://kubernetes-sigs.github.io/metrics-server/` | `METRICS_SERVER_HELM_VERSION` |
| Reloader | `https://stakater.github.io/stakater-helm-charts/` | `RELOADER_HELM_VERSION` |
| Spegel | `https://spegel-org.github.io/spegel` | `SPEGEL_HELM_VERSION` |
| Nidhogg | `oci://ghcr.io/pelotech/charts` | `NIDHOGG_HELM_VERSION` |

## LoadBalancer Mode (L2 vs BGP)

Cilium provides LoadBalancer IP advertisement via two modes, toggled through `EXCLUDED_BASE`:

### L2 Mode (default)

Uses ARP announcements on the node network. IPs must be from the node subnet and excluded from DHCP.

- `CILIUM_LB_IP_CIDR`: Range on node subnet (e.g. `192.168.1.200/28`)
- `EXCLUDED_BASE` must include the three BGP CRD files:
  ```
  "cilium/ciliumBGPClusterConfig.yaml"
  "cilium/ciliumBGPPeerConfig.yaml"
  "cilium/ciliumBGPAdvertisement.yaml"
  ```

### BGP Mode

Advertises LoadBalancer IPs via eBGP to an external router. IPs can be any routable CIDR.

- `CILIUM_LB_IP_CIDR`: Any routable CIDR not overlapping Pod/Service CIDRs
- `CILIUM_BGP_LOCAL_ASN`: Cluster BGP ASN (e.g. `64513`)
- `CILIUM_BGP_PEER_ASN`: Router BGP ASN (e.g. `64512`)
- `CILIUM_BGP_PEER_ADDRESS`: Router IP address
- `EXCLUDED_BASE` must include the L2 policy file:
  ```
  "cilium/ciliumL2AnnouncementPolicy.yaml"
  ```
- Overlay must add `talos/talosPatchConfig.yaml` with a `KubeNodeConfig` document setting `labels.bgpPeer: "true"` (the v1alpha1 `machine.nodeLabels` conflicts with `KubeNodeConfig` at the Talos 1.14 contract)

### Key Design

- `CiliumLoadBalancerIPPool` is common to both modes
- Services (Traefik, ArgoCD) are mode-agnostic — no `loadBalancerClass` needed since Cilium is the sole LB controller
- Mode selection is purely which Cilium CRDs get rendered, controlled by `EXCLUDED_BASE`


## iPXE Network Boot

Optional PXE boot infrastructure for automated Talos OS installation on bare metal nodes.

**Setup**: run the **Setup PXE Server** VS Code task (or `$devenv/.vscode/tasks/pxe-setup.sh <env-name>` directly).

This creates a Talos Image Factory schematic, downloads kernel/initramfs assets, generates boot scripts, and starts Docker containers for serving the boot environment.

### Two Modes

| Mode | When to Use | How It Works |
|------|-------------|-------------|
| **Manual DHCP** (`TALOS_PXE_PROXY_DHCP_ENABLED=false`) | PXE server on different subnet from nodes, or router supports DHCP options | Builds custom iPXE firmware with embedded chainload script. Router DHCP options 66 (next-server) + 67 (boot file) point to TFTP server. TFTP serves `ipxe.efi` → chains to HTTP boot script → loads kernel + initramfs |
| **ProxyDHCP** (`TALOS_PXE_PROXY_DHCP_ENABLED=true`) | PXE server on same subnet as nodes, no router config needed | dnsmasq runs as proxyDHCP alongside existing DHCP. Broadcasts boot info (next-server + boot script URL) without assigning IPs |

### PXE Infrastructure (`devenv/pxe/`)

```
pxe/
  docker-compose.yml       # 3 services: pxe-server (nginx), dnsmasq (proxyDHCP), tftp
  Dockerfile.ipxe          # Two-stage cached iPXE UEFI firmware build
  dnsmasq.conf.template    # proxyDHCP config template
  ipxe-boot.ipxe.template  # Boot script template (kernel + initramfs URLs)
  nginx.conf               # Static file server config
  .gitignore               # Excludes assets/, dnsmasq.conf, tftp/, embed.ipxe
```

### Key Implementation Details

- **Image Factory API** returns HTTP 302 redirects to S3-signed URLs — `curl -L` is required
- **TFTP in Docker** requires `--tftp-single-port` flag because Docker UDP NAT only forwards the initial port (69), not ephemeral response ports
- **poseidon/dnsmasq** (`quay.io/poseidon/dnsmasq:v0.5.0`) needs `-k` flag for foreground mode in Docker
- **iPXE build** uses two-stage Docker build: stage 1 caches full compilation, stage 2 only re-links with new embedded script (~10s)

## How to Add a New Cluster

Create the env repo, then import it into the devenv workspace:

1. Fork or clone [talos-bootstraper-cluster-repo-example](https://github.com/flip-flop-foundry/talos-bootstraper-cluster-repo-example) as your private env repo.
2. Edit `<env>.env` at the root: `OVERLAY_NAME`, `CLUSTER_EXTERNAL_DOMAIN`, CIDRs, node hostnames, versions.
3. Choose LoadBalancer mode and configure `EXCLUDED_BASE` accordingly (see above).
4. Push the env repo to a git host reachable from the devenv container.
5. In the devenv workspace, run the **Import environment** VS Code task and paste the git URL.
6. Run the **Apply Talos configs** task (or `$devenv/.vscode/tasks/cluster-initialSetup.sh <env-name>`) — it renders, generates machine configs, applies them, and chains into **Apply Overlay** which brings up Cilium/ArgoCD/Gitea.

For detailed instructions, see the README.md in the example repo and this repo's `.github/copilot-instructions.md`.

For detailed instructions, see the README.md in the example repo and this repo's `.github/copilot-instructions.md`.


## Per-Node Talos Patches

Individual nodes can be customised by placing a YAML patch file at:

```
overlays/<cluster>/talos/nodes/<hostname>.yaml
```

The hostname is the short name (first label of the FQDN, e.g. `brew-10` for `brew-10.example.com`).

These patches are merged during `cluster-initialSetup.sh` with Talos' strategic merge (`talosctl machineconfig patch`): documents are matched by `kind` + `name`, and unmatched documents are appended. A per-node patch wins over every role-level patch, but **not** over the all-node manifests merged after it (`systemVolumes.yaml`, `filesystemTrimConfig.yaml`, `securityProfileConfig.yaml`) — settings in those cannot be changed per node.

### Patch Precedence (lowest to highest)

1. Talos built-in defaults (`talosctl gen config`)
2. `base/talos/talosPatchConfig.yaml` — common to all nodes
3. `overlays/<cluster>/talos/talosPatchConfig.yaml` — cluster override (wins over #2)
4. `base/talos/talosPatchConfigControlplane.yaml` — controlplane-only (or worker equivalent)
5. `overlays/<cluster>/talos/talosPatchConfigControlplane.yaml` — cluster override (wins over #4)
6. **`overlays/<cluster>/talos/nodes/<hostname>.yaml`** — per-node patch (wins over #1–#5)
7. Per-node customisation (disk-detection `UserVolumeConfig`s, hostname, certSANs)
8. All-node manifests from `base/talos/` (`systemVolumes.yaml` when a KMS URL is set, `filesystemTrimConfig.yaml`, `securityProfileConfig.yaml`) — **win over all above**
9. Volume-encryption reconcile — keeps an already-provisioned unencrypted STATE/EPHEMERAL as-is

### Example — Disable hugepages on Raspberry Pi nodes

```yaml
# overlays/${SOME_OVERLAY}/talos/nodes/brew-10.yaml
machine:
  sysctls:
    vm.nr_hugepages: "0"
```

## How to Add a New Component

1. Create `base/<component>/` directory
2. Add `<component>ArgoApp.yaml` (follow multi-source pattern above)
3. Add `<component>HelmValues.yaml` with `${VAR}` placeholders
4. Add `export COMPONENT_HELM_VERSION="x.y.z"` to each overlay's .env file
5. Optional: Add overlay-specific overrides in `overlays/<cluster>/<component>/`
6. Re-render via the **Render Overlay** VS Code task (or `$devenv/.vscode/tasks/render-overlay.sh $env/<env>.env`).

## Workload Deployment Standards

These standards apply whenever adding new workloads or components to the cluster.

### ArgoCD — Everything as Applications

**Every workload must be deployed as an ArgoCD `Application`**, never as raw `kubectl apply` manifests (except for objects that explicitly need `initial-deploy-with-kubectl: "true"` during bootstrap).

#### Choosing the Right ArgoCD Project

| Project | When to Use | Capabilities |
|---------|-------------|--------------|
| `cluster-services` | Cluster-wide infrastructure (networking, storage, monitoring, ingress, databases, CI/CD) | Can deploy CRDs, Namespaces, ClusterRoles, PriorityClasses, and resources in any namespace |
| `default` | Normal application workloads that are not cluster infrastructure | Restricted from system namespaces; cannot deploy cluster-scoped resources |

Use `cluster-services` for: Cilium, cert-manager, Traefik, Longhorn, CNPG, ArgoCD itself, Gitea, external-dns, monitoring stacks, etc.

Use `default` for: user-facing applications, services that don't need cluster-wide access.

#### Keeping `argocdProjects.yaml` Up To Date

Whenever a new component introduces a **new namespace**, update `base/argocd/argocdProjects.yaml`:

1. Add the namespace to `cluster-services.spec.sourceNamespaces` (allows ArgoCD apps in that namespace to be sources for other apps).
2. Add a `- namespace: "!<new-namespace>"` entry to `default.spec.destinations` (blocks the `default` project from deploying into cluster infrastructure namespaces).
3. Use `${VAR}` placeholders if the namespace is configurable.

Example — adding a new `monitoring` namespace:
```yaml
# In cluster-services.spec.sourceNamespaces:
- "monitoring"

# In default.spec.destinations:
- namespace: "!monitoring"
  server: '*'
```

### Helm over Raw Manifests

**Prefer Helm charts over raw Kubernetes YAML** for all deployments:
- Use the existing [multi-source ArgoCD pattern](#multi-source-applications): one Helm chart source + one Git values source.
- If no Helm chart exists for a workload, use Kustomize or plain YAML as a last resort, but document why.
- Pin chart versions via env var: `export COMPONENT_HELM_VERSION="x.y.z"` in every overlay `.env` file.
- Store Helm value overrides in `base/<component>/<component>HelmValues.yaml` using `${VAR}` placeholders.

### Security Best Practices

Apply the following to every new workload. Where a Helm chart does not support a setting, note it in a comment.

#### Pod and Container Security

```yaml
# Always set on Deployments/StatefulSets/DaemonSets
spec:
  template:
    spec:
      hostUsers: false          # Use user namespace isolation (Kubernetes 1.25+)
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534        # Use a high non-root UID (e.g. nobody)
        runAsGroup: 65534
        fsGroup: 65534
        seccompProfile:
          type: RuntimeDefault  # Enable seccomp filtering
      automountServiceAccountToken: false  # Disable unless the workload needs it
      containers:
        - name: app
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true  # Mount a tmpfs for writable dirs if needed
            capabilities:
              drop:
                - ALL            # Drop all Linux capabilities
              add: []            # Only add back what is strictly required
```

> **Note**: The cluster is assumed to support user namespaces. If the upstream Helm chart does not expose a values key for `hostUsers`, note it in a comment in the values file and set it manually in any raw YAML you control. Do **not** set up a post-renderer just for this.

When writing Helm values for a new component:
- **Always use the latest chart version** available at the time of writing. Set `export COMPONENT_HELM_VERSION="<latest>"` in every overlay `.env` file.
- **Only include non-default values.** Do not copy default chart values into the values file unless you have a specific reason to override them (e.g. performance tuning, security hardening, or Talos-specific paths). When overriding a default for a non-obvious reason, add a brief comment explaining why.
- After writing the values, **render the final manifests** via the **Render Overlay** task and inspect every generated resource to confirm it meets the security guidelines above.

#### Least-Privilege Service Accounts

- Create a dedicated `ServiceAccount` per workload. Do not share service accounts across components.
- Set `automountServiceAccountToken: false` on the `ServiceAccount` and on pods unless the workload explicitly needs Kubernetes API access.
- Scope `ClusterRole` / `Role` bindings to the minimum required verbs and resources.

#### Image Security

- If the upstream Helm chart pins images to an explicit version tag, use that tag. If the chart references `latest` or no tag, research the actual latest stable release and pin the image to that specific version (e.g. `image.tag: "1.2.3"`). Never leave `latest` in place.
- Prefer minimal/distroless base images where the upstream chart supports it.
- Enable image pull policy `IfNotPresent` (default) for pinned tags.

### mTLS

**Enable mTLS wherever the application stack supports it.** Cilium provides transparent mTLS via WireGuard node-to-node encryption, but application-level mTLS offers stronger identity guarantees.

- For CNPG databases: always configure mTLS (see [CNPG Database Cluster Pattern](#cnpg-database-cluster-pattern)).
- For internal gRPC/HTTP services: consider Cilium's `CiliumNetworkPolicy` with mutual authentication, or sidecar-based mTLS if a service mesh is deployed.
- Document the mTLS approach (cert-manager, CNPG-native, or mesh) in a comment near the relevant resource when mTLS is actively configured.
- **Do not** add comments to Helm values files stating that mTLS is not applicable or not used by a component. Security notes belong in the component's `README.md`, not in values files.

### Certificates — Use cert-manager ClusterIssuer

**All TLS certificates must be issued by cert-manager using the cluster's `ClusterIssuer`**, not self-signed ad-hoc certs.

The cluster CA issuer is: `${TALOS_CLUSTER_NAME}-ca-issuer` (kind: `ClusterIssuer`)

Standard patterns:

```yaml
# Ingress — annotation-driven (preferred)
annotations:
  cert-manager.io/cluster-issuer: ${TALOS_CLUSTER_NAME}-ca-issuer
  cert-manager.io/common-name: service.${CLUSTER_EXTERNAL_DOMAIN}

# Explicit Certificate resource (for non-ingress TLS, e.g. database server certs)
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: <component>-server-cert
spec:
  secretName: <component>-server-cert
  usages:
    - server auth
  dnsNames:
    - <service>.<namespace>
    - <service>.<namespace>.svc
    - <service>.<namespace>.svc.cluster.local
  issuerRef:
    name: ${TALOS_CLUSTER_NAME}-ca-issuer
    kind: ClusterIssuer
    group: cert-manager.io
  secretTemplate:
    labels:
      cnpg.io/reload: ""  # Add reload labels as needed by the consuming component
```

Always add the `cnpg.io/reload: ""` label (or equivalent) so that cert rotation is handled automatically by the consuming component's reload controller.

### Resource Sizing — Small to Medium Clusters

Scale deployments conservatively. The cluster runs on small/medium bare-metal nodes:

| Tier | CPU Request | CPU Limit | Memory Request | Memory Limit |
|------|-------------|-----------|----------------|--------------|
| Critical infra (Cilium, ArgoCD) | 100–200m | 1000–2000m | 128–256Mi | 512Mi–1Gi |
| Standard services (Gitea, Traefik) | 100–500m | 1000–2000m | 128–512Mi | 512Mi–1Gi |
| Background/lightweight | 10–50m | 200–500m | 32–64Mi | 128–256Mi |

- Always set **both** `requests` and `limits`.
- **Replicas**: If the Helm chart exposes a `replicas` value, research the impact of running the workload with 1 vs multiple replicas (availability, leader-election behaviour, resource cost) and explain the trade-off to the user before proceeding. Default to `replicas: 1` for stateful or leader-only workloads and document the reasoning.
- Use `PriorityClass` — assign `cluster-services` priority class to infrastructure workloads.
- Add `tolerations` for control-plane nodes if the workload needs to schedule there.

### Additional Best Practices

- **Health probes**: Always add `livenessProbe`, `readinessProbe`, and ideally `startupProbe`. Use `httpGet` over `exec` where possible.
- **Pod Disruption Budgets**: Add a `PodDisruptionBudget` for any workload with `replicas >= 2`.
- **Horizontal Pod Autoscaler**: Add an `HorizontalPodAutoscaler` for stateless workloads that may scale, setting conservative min/max replicas.
- **Ingress via Traefik**: All workloads must be exposed over **HTTPS only** using the cluster's Traefik ingress with a cert-manager annotation. Never use plain HTTP. Never expose services directly via `NodePort` or `LoadBalancer` unless there is a specific networking reason.
- **DNS via external-dns**: Annotate Ingress resources with `external-dns.alpha.kubernetes.io/hostname` so DNS records are automatically managed.
- **Secret hygiene**: Store sensitive values in Kubernetes `Secret` objects. Never embed credentials in `ConfigMap`, Helm values files, or `.env` files committed to the repo.
- **Reloader**: Annotate `Deployment`/`StatefulSet` resources with `reloader.stakater.com/auto: "true"` so they restart automatically when referenced `ConfigMap`/`Secret` objects change.

---

## CNPG Database Cluster Pattern

Use this pattern whenever a new PostgreSQL database is needed. CNPG (CloudNativePG) is the cluster's standard database operator.

### Overview

CNPG clusters should:
- Use cert-manager certificates for both server TLS and client mTLS
- Enforce `hostssl` with `clientcert=verify-full` (mTLS) in `pg_hba`
- Have scheduled VolumeSnapshot backups
- Use the cluster's Longhorn snapshot storage class
- Set resource requests/limits appropriate for the workload

### Required Files

For a new CNPG cluster named `<app>-sql`:

| File | Purpose |
|------|---------|
| `<component>CnpgCluster.yaml` | The `Cluster`, `ScheduledBackup`, cert-manager `Certificate`/`Issuer` resources |
| `<component>CnpgArgoApp.yaml` | ArgoCD `Application` that deploys the cluster (project: `cluster-services`) |

### Certificate Setup

CNPG requires three certificate types. Use the following pattern:

```yaml
# 1. Server TLS cert (issued by cluster CA)
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: <app>-sql-server-cert
spec:
  secretName: <app>-sql-server-cert
  usages:
    - server auth
  dnsNames:
    - <app>-sql-rw
    - <app>-sql-rw.<namespace>
    - <app>-sql-rw.<namespace>.svc
    - <app>-sql-r
    - <app>-sql-r.<namespace>
    - <app>-sql-r.<namespace>.svc
    - <app>-sql-ro
    - <app>-sql-ro.<namespace>
    - <app>-sql-ro.<namespace>.svc
  issuerRef:
    name: ${TALOS_CLUSTER_NAME}-ca-issuer
    kind: ClusterIssuer
    group: cert-manager.io
  secretTemplate:
    labels:
      cnpg.io/reload: ""
---
# 2. Client CA (self-signed, because CNPG manages its own client cert chain)
#    Note: CNPG cannot use the cluster CA for client certs due to how it validates
#    client identity. A dedicated self-signed CA is required.
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: <app>-cnpg-selfsigned-issuer
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: <app>-cnpg-client-ca
spec:
  isCA: true
  commonName: <app>-cnpg-client-ca
  secretName: <app>-cnpg-client-ca-key-pair
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: <app>-cnpg-selfsigned-issuer
    kind: Issuer
    group: cert-manager.io
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: <app>-cnpg-client-ca-issuer
spec:
  ca:
    secretName: <app>-cnpg-client-ca-key-pair
---
# 3. Application client cert (issued by the client CA above)
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: <app>-cnpg-client-cert
spec:
  secretName: <app>-cnpg-client-cert
  usages:
    - client auth
  commonName: ${APP_PSQL_USERNAME}
  issuerRef:
    name: <app>-cnpg-client-ca-issuer
    kind: Issuer
    group: cert-manager.io
---
# 4. Streaming replica cert (issued by the client CA)
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: <app>-cnpg-streaming-replica-cert
spec:
  secretName: <app>-cnpg-streaming-replica-cert
  usages:
    - client auth
  commonName: streaming_replica
  issuerRef:
    name: <app>-cnpg-client-ca-issuer
    kind: Issuer
    group: cert-manager.io
```

> **Important**: The `clientCASecret` in the CNPG `Cluster` spec must reference the **CA secret** (`<app>-cnpg-client-ca-key-pair`), not the client leaf certificate. The CA secret is what CNPG uses to verify incoming client certs.

### Cluster Spec

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: <app>-sql
  annotations:
    argocd.argoproj.io/sync-wave: "2"  # Deploy after certificates (sync wave 1)
spec:
  instances: 2          # Minimum for HA; use 3+ for zero-downtime failover
  imageName: ghcr.io/cloudnative-pg/postgresql:${APP_PSQL_VERSION}

  # Resource sizing (adjust per workload)
  resources:
    requests:
      memory: "256Mi"
      cpu: "100m"
    limits:
      memory: "1Gi"
      cpu: "1000m"

  storage:
    size: ${APP_PSQL_SIZE}
    storageClass: pvckey-2replica-retained-backedup-ssd-cp

  backup:
    volumeSnapshot:
      className: longhorn-snapshot
      snapshotOwnerReference: backup

  certificates:
    serverTLSSecret: <app>-sql-server-cert
    serverCASecret: <app>-sql-server-cert
    clientCASecret: <app>-cnpg-client-ca-key-pair    # Must be the CA secret, not leaf cert
    replicationTLSSecret: <app>-cnpg-streaming-replica-cert

  # Enable monitoring (if Prometheus is deployed)
  # monitoring:
  #   enablePodMonitor: true

  affinity:
    tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule

  postgresql:
    pg_hba:
      - hostssl app ${APP_PSQL_USERNAME} all scram-sha-256 clientcert=verify-full
      # Note: use md5 if the client application does not support scram-sha-256 over mTLS
      # e.g. Gitea < 10.2.0 requires: hostssl app <user> all md5 clientcert=verify-full
```

### Backup Schedule

Always pair a `ScheduledBackup` with every CNPG cluster:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: <app>-sql-backup
  annotations:
    argocd.argoproj.io/sync-wave: "50"  # Deploy late so CSI Snapshot CRDs are available
spec:
  schedule: "0 0 22 * * *"  # Daily at 22:00 — choose a time between 22:00–06:00, offset by ±20 min from any other CNPG ScheduledBackup already in the project
  method: volumeSnapshot
  backupOwnerReference: cluster
  cluster:
    name: <app>-sql
```

### Sync Wave Order

For CNPG-backed applications, use these sync waves to ensure correct ordering:

| Wave | Resource |
|------|---------|
| `0` (default) | Namespace, cert-manager `Issuer`/`Certificate` resources |
| `2` | CNPG `Cluster` (depends on certificates) |
| `5` | Application that consumes the database |
| `50` | `ScheduledBackup` (depends on CSI Snapshot CRDs) |

---

## Important Notes

- `_rendered/` is generated inside each overlay directory — always regenerate via render-overlay.sh
- The bootstrap uses a temporary git-bootstrap-server pod before Gitea is ready
- Argo CD reads cluster-services from Gitea, so a Gitea or Gitea-database change can leave no GitOps path to roll back. Run such changes inside **Gitea Maintenance Mode** (`enable` → `publish` → `disable`). While it is on, Apply Overlay, Render and Push to Gitea and the customer bootstrap tasks refuse to run; the customer-apps ApplicationSet stays on Gitea
- Shell scripts use `set -euo pipefail` — strict error handling
- All env vars use `export` for shell sourcing and envsubst compatibility
- render-overlay.sh is zsh, cluster-bootstrap.sh is bash

## Copilot Coding Agent — Working Instructions

These instructions apply whenever the Copilot Coding Agent picks up an issue in this repository.

### How to Trigger Copilot

There are two ways to start the Copilot Coding Agent:

1. **Assign the issue to `copilot[bot]`** — a repository admin assigns the issue directly.
2. **Mention `@copilot` in an issue or PR comment** — a repository admin posts a comment containing `@copilot`. The **Copilot Mention Trigger** workflow automatically assigns the issue to `copilot[bot]`, which kicks off the normal workflow. Non-admins who mention `@copilot` will receive an explanatory reply and no action will be taken.

When you are working on a task via either trigger, respond to the comment or issue thread with a planning message before writing any code (see [Before Writing Any Code](#before-writing-any-code)).

### Issue Labels

The following labels are managed automatically by the **Copilot Label Management** workflow and must not be applied or removed manually:

| Label | Meaning |
|-------|---------|
| `ai-working` | Copilot has been assigned and is actively working on the issue |
| `needs-human-review` | Copilot has opened a PR — a human must review before merging |

When you are assigned to an issue the `ai-working` label is added automatically. When you open the pull request, `ai-working` is removed and `needs-human-review` is added to the linked issue automatically.

### Before Writing Any Code

1. **Read the issue carefully.** Identify every explicit requirement and any implicit constraints (e.g. "don't break existing clusters").
2. **Post a planning comment first.** Before writing any code, post a comment on the issue that outlines:
   - Your understanding of the problem
   - The files you plan to change and why
   - Any assumptions you are making
   - Any questions or ambiguities you need resolved
   Wait for at least one response/approval before proceeding. Do not guess on ambiguous requirements.
3. **Iterate with comments.** For larger tasks, post progress comments at key decision points (e.g. after choosing an approach, before implementing a complex change). This is the equivalent of "planning mode" in editors.
4. If possible without adding a lot of complexity, avoid breaking existing clusters. Breaking existing clusters/deployments can be acceptable, if **stated very clearly** and **explained why** this is needed.

### Making Changes

- **Minimal changes only.** Solve exactly what the issue asks. Do not refactor unrelated code, update unrelated versions, or add unrequested features.
- **Follow existing patterns.** Match the style of the file you are editing:
  - Shell scripts: `set -euo pipefail`, use `lib/logging.sh` helpers (`log_info`, `log_success`, `log_warn`, `log_error`), `readonly` for constants.
  - YAML templates: use `${VARIABLE}` placeholders consistent with the existing whitelist; follow the ArgoCD multi-source pattern for new ArgoApps.
  - Env files: `export VAR="value"` format.
- **Keep `CLAUDE.md` and `.github/copilot-instructions.md` in sync.** If you modify either file, apply the identical change to the other.
- **Do not commit secrets.** Never write real credentials, tokens, or private keys into any file.
- **Add a `README.md` for every new component.** Whenever you add a new directory under `base/`, create a `README.md` in that directory. See [Component README Standard](#component-readme-standard) below.

### Component README Standard

Every directory under `base/<component>/` must contain a `README.md` with the following sections:

```markdown
# <Component Name>

## What it does
A brief description of what the component is and why it exists in this cluster.

## Why it was added
The motivation for including this component (e.g. the issue or requirement that drove it).

## Dependencies
List the other components in this repo that this component depends on (ignore widely-used
infrastructure like Cilium, Longhorn, cert-manager, and Traefik unless there is a specific
non-obvious dependency).

Example:
- **cnpg** — provides the PostgreSQL database used by this component
- **reloader** — watches for Secret/ConfigMap changes and restarts this component's pods

## Dependents
List the other components in this repo that depend on this component.

Example:
- **gitea** — consumes the database managed by this CNPG cluster

## User Guide
Key operational information for someone running this component:
- How to trigger a restart when a certificate or secret changes (if using Reloader)
- How to connect to the service
- Any common administrative tasks
```

Keep the dependency lists up to date whenever components are added or removed. You may omit a section if it does not apply (e.g. a component with no dependents).

### Validating Changes

Before raising a pull request, run the following checks inside the agent environment:

```bash
# Lint all shell scripts (they live in the devenv workspace, not this repo)
shellcheck $devenv/.vscode/tasks/*.sh $devenv/.vscode/tasks/lib/*.sh

# Verify the render pipeline is not broken (using an imported example env)
$devenv/.vscode/tasks/render-overlay.sh \
  $TALOS_BOOTSTRAPPER_DATA_DIR/environments/<env>/<env>.env
```

When creating or editing a Helm-based component, also run `helm template` to verify the rendered manifests meet the security guidelines:

```bash
# Add the chart repo (use the appropriate repo URL and chart name)
helm repo add <repo-name> <repo-url>
helm repo update

# Render with your values file and inspect every resource
helm template <release-name> <repo-name>/<chart-name> \
  --version <CHART_VERSION> \
  -f overlays/<overlay>/_rendered/<component>/<component>HelmValues.yaml \
  | grep -E 'runAsNonRoot|allowPrivilegeEscalation|readOnlyRootFilesystem|capabilities|seccompProfile|automountServiceAccountToken'
```

Check the output to confirm the security settings from the [Security Best Practices](#security-best-practices) section are present. If the chart does not expose these values, document why in the values file as a comment.

### Pull Request Guidelines

- **Title**: short, imperative, describes the change (e.g. `feat: add NTP server config to Talos patch`).
- **Description**: explain *what* changed, *why*, and list every file modified.
- **One concern per PR.** If an issue covers multiple unrelated concerns, raise separate PRs or ask the requester how to proceed.
- **Do not self-merge.** Always request a human review.
