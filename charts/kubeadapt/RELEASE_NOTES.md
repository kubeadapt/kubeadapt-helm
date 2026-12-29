## 1.1.1

- Promotes 1.1.0 to the stable channel. Templates, default values and images are those of 1.1.0: agent `v3.2.0` and the network monitor chart `kubeadapt-k8s-pulse` 1.1.0. Read the 1.1.0 notes below when you come from 1.0.9.
- Auto-upgrade reaches 1.1.1 from 1.1.0 and 1.0.9. Installs on 1.0.8 auto-upgrade to 1.0.9 first; installs on 1.0.0 to 1.0.7 need one manual `helm upgrade` (see 1.0.9). An install with `agent.autoUpgrade.policy=patch` stays on its minor release.

## 1.1.0

- Deploys agent `v3.2.0` and the network monitor chart `kubeadapt-k8s-pulse` 1.1.0, which runs network monitor `v3.2.0`. Earlier network monitor images attach to each pod's network interface by replacing the classic tc filter at priority 1, handle 1, the slot where some CNI plugins and network policy agents keep their own filter; `v3.2.0` adds its own filter instead. The chart refuses network monitor image tags older than `v3.2.0`.
- Added: with `kubeadapt-k8s-pulse.enabled=true`, the network monitor sends its traffic records to the agent. The agent's listener runs behind the `<name>-agent-pulse` ClusterIP Service on port 9091 (`global.pulse.listenPort`). Both sides read the same token from a file: a Secret the chart creates on first install and keeps across upgrades, or your own Secret named in `global.pulse.existingSecret` (key `token`). Use your own Secret when a tool renders the chart without cluster access, such as Argo CD; otherwise each render generates a new token.
- Added: the agent may `list` and `watch` EndpointSlices. Agent `v3.2.0` reads them to name addresses that belong to no pod or node, such as the API server's.
- Changed: the upgrader holds every rule of the network monitor's ClusterRole, and may manage its ResourceQuota and PriorityClass when the network monitor chart creates them (both off by default), so an auto-upgrade with the network monitor enabled can create and update its binding.
- Added: `global.imagePullSecrets` for the agent, the network monitor and the upgrade Job; `agent.podAnnotations` and `agent.podLabels`; `agent.networkPolicy`, an optional NetworkPolicy that admits the network monitor, which connects from node addresses, to the agent in a namespace that denies ingress by default.
- Changed: the chart stops rendering without an agent token (`agent.config.token` or `agent.config.existingSecret`), and when the network monitor is turned on with values written for an earlier release (`helm upgrade --reuse-values`). Use `--reset-then-reuse-values` (Helm 3.14 or newer) or `--reset-values -f <your values file>`. Auto-upgrade already uses `--reset-then-reuse-values`.
- Removed: `agent.config.bufferMaxBytes` (`KUBEADAPT_BUFFER_MAX_BYTES`); agent `v3.2.0` does not read it.
- Auto-upgrade reaches 1.1.0 only from 1.0.9. Installs on 1.0.8 auto-upgrade to 1.0.9 first; installs on 1.0.0 to 1.0.7 need one manual `helm upgrade` (see 1.0.9). 1.1.0 is on the fast channel only.

## 1.0.9

- Upgrading from 1.0.0 to 1.0.7: run `helm upgrade` to 1.0.9 once by hand. The upgrader those releases deploy, `kubeadapt-k8s-upgrader:v3.0.1`, starts the upgrade Job under the service account `kubeadapt-k8s-upgrader`, which the chart does not create (it creates `kubeadapt-upgrader`), so their upgrade Jobs never start. Auto-upgrade works from 1.0.9 on.
- Fixed: auto-upgrade failed on every release from 1.0.8. 1.0.8 gave the agent `get` on `nodes/proxy` and `nodes/stats`, but not the upgrader, and Kubernetes lets the upgrader update the agent's ClusterRoleBinding only if it holds every rule of the agent's ClusterRole. The upgrade Job stopped with "attempting to grant RBAC permissions not currently held" and rolled back. The upgrader now holds those two rules too. The upgrader of a 1.0.8 install takes this release on its own: it updates its own ClusterRole first, then the binding.
- Changed: with the network monitor enabled (`kubeadapt-k8s-pulse.enabled`), the upgrader may also get, update and delete the network monitor's ClusterRole and ClusterRoleBinding. Later releases add these two objects. Helm reads each object before it creates it, and an auto-upgrade runs with the permissions of the installed release's upgrader. Without this change, every auto-upgrade from 1.0.9 to those releases would stop before it changes anything on a cluster that runs the network monitor.
- Changed: the network monitor subchart (`kubeadapt-k8s-pulse`) moves from 1.0.1 to 1.0.2, which was released on its own in September and never pinned here. 1.0.2 sets `EBPF_RETRY_BUFFER_SIZE` to 120; the pulse image this chart deploys, `v3.0.1`, does not read it, so the network monitor runs as before.

## 1.0.8

- The agent pod meets the Kubernetes **restricted** Pod Security Standard by default: non-root (UID/GID 65532, the image's own user), RuntimeDefault seccomp, no privilege escalation, all capabilities dropped, read-only root filesystem. The agent writes only to its emptyDir volumes (the spool/state directory and a new 64Mi `/tmp`). Configure with `agent.podSecurityContext`, `agent.securityContext` and `agent.autoUpgrade.securityContext`.
- **OpenShift:** the restricted-v2 SCC assigns UIDs from the namespace range. Install with `--set agent.podSecurityContext.runAsUser=null --set agent.podSecurityContext.runAsGroup=null --set agent.podSecurityContext.fsGroup=null`.
- No longer marked as a pre-release; `appVersion` reports the deployed agent release (`v3.0.1`).
- The auto-upgrade sidecar moves to `kubeadapt-k8s-upgrader:v3.0.2`: its upgrade Job now meets the restricted standard too and runs under the chart's upgrader service account (earlier releases referenced a service account the chart does not create, so upgrade Jobs could not start).
- Documentation: one compatibility matrix, uninstall notes, and `existingSecret` as the recommended way to provide the agent token.

## 1.0.1

- Fix install failure when deploying the chart into a non-default namespace alongside an existing install. Cluster-scoped resources (`ClusterRole`, `ClusterRoleBinding`) for the agent and upgrader are now suffixed with the release namespace when it differs from the chart's default namespace (`kubeadapt`), so multiple installs across namespaces no longer collide on cluster-wide resource names.
- Existing installs in the `kubeadapt` namespace are unaffected — resource names are preserved and `helm upgrade` performs no renames.

## 1.0.0

**BREAKING CHANGES — manual upgrade required from 0.18.x.**

- **Image registry alias migrated.** The previous registry will become unavailable.
- **Image binaries renamed:**
  - `kubeadapt-agent` → `kubeadapt-k8s-agent`
  - `kubeadapt-upgrader` → `kubeadapt-k8s-upgrader`
- **Subchart renamed:** `ebpf-agent` → `kubeadapt-k8s-pulse`. If you were overriding subchart values under the `ebpf-agent:` key in your `values.yaml`, **rename it to `kubeadapt-k8s-pulse:`** before upgrading. Otherwise, your overrides will be silently ignored and defaults will apply.
- Bumped images:
  - `kubeadapt-k8s-agent:v3.0.1`
  - `kubeadapt-k8s-upgrader:v3.0.1`
  - `kubeadapt-k8s-pulse:v3.0.1` (was `ebpf-agent:v0.2.0`)

Auto-upgrade from 0.18.x is blocked. Customers must run `helm upgrade` manually after reviewing values overrides.

## 0.18.6

- Support `existingSecret` for agent token (skip chart-managed Secret when set)
- Fix missing liveness and readiness probes on agent container
