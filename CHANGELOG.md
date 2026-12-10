# Changelog

Notable changes to the charts in this repository. Each chart is versioned on its own, apart from the
other one and from the application (see [versioning](docs/versioning.md)), so each entry names its
chart, and the application version the chart deploys by default.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org). While a chart is `0.x` a minor version may contain
breaking changes; they are collected under **Upgrade notes**.

## [Unreleased]

## [node-agent 0.2.0] - Unreleased

Follows `deploy/kubernetes/node-agent.yaml` of molesignal-node-agent as of 2026-12-10: the host instance
lock (in its commit `58ec5d3`) and the Kubernetes API watch for network attribution (not yet committed
there). Still deploys `molesignal/molesignal-node-agent:0.1.0`, which predates both: it ignores the new
variables and the lock directory, so the chart works with it, and the next agent release needs this
version. Neither has been installed on a real cluster yet.

### Added

- **The host instance lock** (`instanceLock.hostPath`, `/run/molesignal-node-agent` on the node, mounted
  read-write at the agent's default `MS_RUN_DIR`). Agent releases with the lock need it: on a read-only
  root they cannot create the directory and do not start. A systemd install on the same node shares the
  directory, so only one agent collects there.
- **Read-only Kubernetes API access for network attribution** (`kubernetesApi.enabled`, on by default like
  the manifest): a ClusterRole and ClusterRoleBinding (`get/list/watch` pods, `get` replicasets, jobs and
  the `kube-system` namespace), the service account token mounted into the agent's pods, and
  `MS_K8S_NODE_NAME` from `spec.nodeName`. The agent only watches while network observation
  (`MS_NPM_TCP_ENABLED`) is on. Off, the chart sets `MS_K8S_API=off` and creates no RBAC.
- `config.extra` refuses `MS_RUN_DIR`, `MS_K8S_API` and `MS_K8S_NODE_NAME`, which the chart sets.

### Upgrade notes

- The upgrade creates two cluster-scoped objects named after the release and mounts a service account
  token into the agent's pods. Set `kubernetesApi.enabled: false` to keep neither.
- A second release on the same nodes needs its own `instanceLock.hostPath` only if it is meant to run
  beside the first; with the same directory the second agent refuses to start, which is the point.

## [node-agent 0.1.0] - 2026-11-24

First release. Deploys `molesignal/molesignal-node-agent:0.1.0`, a multi-architecture image for
linux/amd64 and linux/arm64, written against `deploy/kubernetes/node-agent.yaml` and the `MS_*`
variables of molesignal-node-agent as they stood on 2026-11-24, on top of its commit `0f9bc77` and not
yet committed there. Neither the chart nor the manifest has been installed on a real cluster yet, and
CI does not install it.

### Added

- The node agent as a DaemonSet in standalone token mode, equivalent to the agent's manifest: host PID
  and network namespaces, not privileged, every capability dropped but `BPF`, `PERFMON`, `SYS_ADMIN`,
  `SYS_RESOURCE`, `SYS_PTRACE`, `DAC_READ_SEARCH`, `NET_ADMIN`, `SYSLOG` and `KILL`, a read-only root, the
  same probes, resources and host mounts, `system-node-critical`, every taint tolerated, one node at a
  time.
- `MS_*` settings from values into a ConfigMap (`endpoint`, `config.*`, `config.extra`), where `null`
  leaves a variable to the agent's default and an empty string is kept. A change rolls the pods.
- The token from an existing Secret with any key, or from `token.value`; mounted owner-only, as the
  agent requires. No default.
- Every host mount but `machine-id` can be switched off, and every host path moved.
- Optional: the namespace with the `privileged` Pod Security label, a PriorityClass of the release's
  own. `enrollment.managed` is reserved and refused until the agent supports it.
- Differences from the manifest, each for a reason given in `docs/architecture.md`: a release-scoped
  selector, `kubernetes.io/os: linux`, a config checksum, and the token mapped to its file with `items`.
- Guards against values the agent would refuse or that would break it (`fsGroup`, a grace period
  shorter than the agent's shutdown window, a collector both allowed and denied), a JSON schema,
  install notes, render tests and mutation tests.

### Upgrade notes

None: this is the first release. Coming from the manifest, delete its objects (but the token Secret)
before installing: the selector differs, and Helm does not adopt objects it did not create.

## [molesignal 0.3.0] - Unreleased

Needs an application release newer than 26.4.0.0-alpha: the first that keeps its write-ahead log in
the object store. Do not release this chart before that application release is out, since the
default image is `latest`.

### Changed

- **`intake` and `standalone` are Deployments without volumes**, like every other role. The
  application acknowledges a write only once its write-ahead log object is in the object store, and
  the other intake pods publish what a lost pod had not flushed, so a pod and its disk can go at any
  time. They roll like any Deployment, a new pod before an old one stops, and keep their 60-second
  grace period to flush and release the log.
- The chart no longer writes `wal.dir` into `config.toml`, and the install notes no longer mention a
  replay on the first start.

### Removed

- `standalone.persistence`, `standalone.persistentVolumeClaimRetentionPolicy`, `intake.persistence`,
  `intake.podManagementPolicy` and `intake.persistentVolumeClaimRetentionPolicy`. A values file that
  still sets one is refused with a message that names the key.

### Upgrade notes

1. Delete the removed keys from the values file and pin `image.tag` to an application release newer
   than 26.4.0.0-alpha.
2. `helm upgrade` replaces the `intake` (or `standalone`) StatefulSet with a Deployment of the same
   name. The old pods receive `SIGTERM` and flush their buffers; stop the senders first, or check that
   each old pod's log ends with `intake drained`. Records an old pod could not flush stay on its
   volume, which the new application does not read.
3. Once the old pods are gone, delete their claims:
   `kubectl delete pvc --selector app.kubernetes.io/instance=<release>,app.kubernetes.io/component=intake`
   (`component=standalone` for a standalone install).

## [probe-agent 0.1.1] - 2026-10-31

Deploys `ghcr.io/molesignal/probe-agent:latest`, and has the same requirements as 0.1.0.

### Changed

- The README only says which application versions the chart needs, and no longer which had been published.

### Upgrade notes

None: nothing but the README changed.

## [probe-agent 0.1.0] - 2026-10-31

First release. Deploys `ghcr.io/molesignal/probe-agent:latest`. Needs an application newer than
26.2.0.0, on the server and in the Agent image: in that release the server cannot register an Agent,
and an Agent never gets past `registered`.

### Added

- Probe Agents as a StatefulSet. Each replica registers on its own from an init container, and keeps
  its identity and its unsent results on a volume of its own, so that a new pod is the same Agent.
- The registration token comes from a Secret, yours or one the chart makes from a value, and has no
  default. It is only read until an Agent has an identity, so a new token restarts nothing and
  the Secret can go. A one-time token for more than one replica is refused when the chart can see it.
- Browser checks: `browser.maxConcurrent`, a writable `/tmp` and home directory on a read-only root,
  and `--no-sandbox` by default, because Chromium's sandbox cannot run under the `RuntimeDefault`
  seccomp profile. `browser.sandbox` turns it back on for nodes that allow it.
- The default security context passes the `restricted` Pod Security Standard. Pings work through
  `net.ipv4.ping_group_range`, without `NET_RAW`.
- `global.imageRegistry`, scheduling values, `extraEnv` for proxies, `helm test` (does the endpoint
  answer, and with the expected CA), install notes, guards and a JSON schema.
- `scripts/ci-install.sh` installs a server on kind, creates both kinds of token, installs the Agents
  and checks that they come online, run a real HTTP and browser check, and survive losing a pod.

### Upgrade notes

None: this is the first release.

## [molesignal 0.2.0] - 2026-10-31

Deploys `ghcr.io/molesignal/molesignal:latest`, which is the application's 26.2.0.0 today. Written
against that release and against the settings the application's `main` has renamed since.

### Changed

- The `bucket-init` sidecar of the bundled RustFS pulls `amazon/aws-cli` from Docker Hub, where the
  chart's other public images live. It is the same image as `public.ecr.aws/aws-cli/aws-cli`, but ECR
  Public answered anonymous pulls from CI's shared addresses with `429 Too Many Requests`, and that
  held up the whole install: MoleSignal pods wait for RustFS, and RustFS is ready only once the sidecar
  has created the bucket.
- `releaseChannel` defaults to `stable`, the channel of the default image: `latest` only moves with
  stable-channel releases.

### Fixed

- **`standalone` pods, the default, never became ready.** The readiness probe asked `/api/v1/readyz`,
  which the application's full HTTP server answers with 401 without a login. It now asks
  `/api/v1/healthz`, like the router.
- The examples and docs no longer name settings the application has removed or renamed after 26.2.0.0
  (`compactor.retention_days`, `cache.object.max_bytes`, `intake.max_buffer_memory_mb`). Most tables of
  its configuration ignore unknown keys, so those would have stopped working without a word.
  `examples/production.yaml` no longer sets the retention, which was the default of 30 days anyway.
- The README no longer says that `latest` cannot be pulled. It says which application versions the
  chart needs: 26.2.0.0 or later.

### Added

- The README, the install notes and the ingress examples explain how to get real client addresses
  behind an ingress.

### Upgrade notes

- With `global.imageRegistry`, mirror the sidecar's image as `<registry>/amazon/aws-cli` instead of
  `<registry>/aws-cli/aws-cli`, or set `rustfs.bucketInit.image.repository`.
- `RELEASE_CHANNEL` changes from `alpha` to `stable` unless you set `releaseChannel`, so the upgrade
  rolls the pods. It is metadata: `/api/v1/healthz` reports it.
- If your `config` sets `compactor.retention_days`, `cache.object.max_bytes` or
  `intake.max_buffer_memory_mb`, check them against the `conf/config.toml` of the image you run.

## [molesignal 0.1.0] - 2026-10-11

First release. Deploys MoleSignal from `ghcr.io/molesignal/molesignal:latest`, written against the
application's `main` as of 2026-10-10 (commit `4a4d46b`).

> **Compatibility.** No image published so far matches that state of the application: `26.1.0.0` and
> `alpha` (built on 2026-08-17) still call the alert role `alert_manager` and configure the metadata
> store differently, so they do not start with this chart, and there is no `latest` tag yet (the
> application publishes it only for stable-channel releases). Publish an image built from `main`
> before relying on the defaults.

### Added

- Two topologies: `standalone` (one StatefulSet running every role) and `distributed` (router,
  intake, querier, compactor and alert as separate workloads), mirroring the application's
  `deploy/k8s` manifests.
- An optional bundled PostgreSQL 17 and RustFS for evaluation. The RustFS pod creates the
  bucket through a sidecar and is ready only once it exists; MoleSignal pods wait for both.
- `config.toml` written from the chart's own values and a `config` map that is merged over them,
  with integers kept as integers.
- Secrets: the cipher key, cluster token and the bundled services' credentials are generated on
  the first install and kept on upgrade (`lookup`), or supplied through values or existing
  Secrets. The generated Secrets are kept on uninstall.
- External PostgreSQL and S3-compatible object store, with inline credentials or existing Secrets.
- Ingress for the UI and for OTLP over gRPC, HPAs for router and querier, PodDisruptionBudgets,
  scheduling, security-context and probe overrides, `global.imageRegistry` for mirrors,
  `extraObjects`.
- Every image but PostgreSQL's follows `latest` and is pulled every time (`pullPolicy: Always`).
- `values.schema.json`, `helm test`, install notes, guards that refuse contradictory values.
- Offline render tests and mutation tests, kubeconform validation and a kind install in CI.

### Upgrade notes

None: this is the first release.
