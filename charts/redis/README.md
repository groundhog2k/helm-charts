# Redis

![Version: 2.5.6](https://img.shields.io/badge/Version-2.5.6-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 8.12.2](https://img.shields.io/badge/AppVersion-8.12.2-informational?style=flat-square)

## Changelog

see [RELEASENOTES.md](RELEASENOTES.md)

A Helm chart for Redis on Kubernetes

## TL;DR

```bash
helm repo add groundhog2k https://groundhog2k.github.io/helm-charts/
helm install my-release groundhog2k/redis
```

### Basic setup without high availability

`haMode.enabled: false`

This will create one standalone Redis instance which can be reached based on the `service:` configuration (ClusterIP & Port 6379 by default)

```draw
+-------------------+
| Redis standalone  |
+-------------------+
```

### Advanced setup with high availability support

`haMode.enabled: true`

This will create 3 pods by default, with 1 Redis master (M1) and 2 Redis replications (R1/R2). Every pod has 2 containers, one for the Redis server and one for the Redis sentinel (S1/S2/S3).
The default quorom to decide for a new master is set to 2. Have a look at all configurable parameters in values section `haMode:`

A Sentinal instance can be reached based on the `service:` configuration (ClusterIP & Sentinel port 26379 by default).

```draw
       +----+
       | M1 |
       | S1 |
       +----+
          |
+----+    |    +----+
| R2 |----+----| R3 |
| S2 |         | S3 |
+----+         +----+
```

#### Spreading the pods across failure domains

Each pod in HA mode runs a Redis server and a Sentinel. The chart does not set pod spread constraints by default, so Kubernetes may place multiple pods in the same failure domain. With the default three pods and `haMode.quorum: 2`, tolerating the loss of any one zone requires placing one pod in each of three independent zones.

Pod placement is cluster-specific. If zone-level spreading is appropriate for your cluster, a hard constraint can require three eligible zones for the default HA setup. For example:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    minDomains: 3
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: redis
        app.kubernetes.io/instance: my-release
```

This example assumes nodes have the `topology.kubernetes.io/zone` label and that the cluster supports `minDomains`. It leaves a pod Pending if three eligible zones are unavailable, which can prevent the release from becoming ready. Replace `my-release` with the Helm release name and `redis` with the `nameOverride` value if set. Adapt or omit the constraint to suit your cluster; fewer than three failure domains cannot provide the same single-zone failure tolerance with the default HA configuration.

#### Failover on shutdown

With `haMode.failoverOnShutdown: true` (default) the Redis server container gets a preStop hook. When the master pod is stopped (f.e. during a rolling update or node drain), the hook asks a sentinel of another pod for a failover and waits until another pod is master (max. `haMode.failoverOnShutdownTimeout` seconds) before the server is shut down. Clients therefore don't have to wait until the master is detected as down (`haMode.downAfterMilliseconds`). Replicas shut down without delay. The hook output is logged to the Valkey server container (`preStop[<pod>]: ...`).

Note: the first upgrade from a chart version without this feature triggers a rollout, but the existing pods do not yet have the preStop hook; that rollout can therefore still incur the normal Sentinel detection delay when the master stops. The hook applies only to pods created from the updated pod template. Changing `haMode.failoverOnShutdown` on an existing release likewise does not affect the rollout that applies the change. When disabling it, the hook script is removed from the scripts ConfigMap before the old pods are stopped. A custom `lifecycle` replaces the built-in hook.

## Introduction

This chart uses the original [Redis image from Docker Hub](https://hub.docker.com/_/redis/) to deploy a stateful Redis instance in a Kubernetes cluster.

It fully supports deployment of the multi-architecture docker image.

## Prerequisites

- Kubernetes 1.12+
- Helm 3.x
- PV provisioner support in the underlying infrastructure

## Installing the Chart

To install the chart with the release name `my-release`:

```bash
helm install my-release groundhog2k/redis
```

## Uninstalling the Chart

To uninstall/delete the `my-release` deployment:

```bash
helm uninstall my-release
```

## Common parameters

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| fullnameOverride | string | `""` | Fully override the deployment name |
| nameOverride | string | `""` | Partially override the deployment name |

## Deployment parameters

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| image.pullPolicy | string | `"IfNotPresent"` | Image pull policy |
| image.registry | string | `"docker.io"` | Image registry |
| image.repository | string | `"redis"` | Image name |
| image.tag | string | `""` | Image tag |
| imagePullSecrets | list | `[]` | Image pull secrets |
| extraInitContainers | list | `[]` | Extra init containers |
| extaContainers | list | `[]` | Extra containers for usage as sidecars |
| livenessProbe | object | `see values.yaml` | Liveness probe configuration |
| startupProbe | object | `see values.yaml` | Startup probe configuration |
| readinessProbe | object | `see values.yaml` | Readiness probe configuration |
| customLivenessProbe | object | `{}` | Custom liveness probe (overwrites default liveness probe configuration) |
| customStartupProbe | object | `{}` | Custom startup probe (overwrites default startup probe configuration) |
| customReadinessProbe | object | `{}` | Custom readiness probe (overwrites default readiness probe configuration) |
| initResources | object | `{}` | Resource limits and requests for the default init container |
| resources | object | `{}` | Resource limits and requests |
| sentinelResources | object | `{}` | Resource limits and requests (for Redis Sentinel - only when haMode is enabled) |
| priorityClassName | string | `""` | Deployment priority class name |
| terminationGracePeriodSeconds | int | `nil` | Pod termination grace period in seconds (Kubernetes default 30 when not set) |
| lifecycle | object | `{}` | Lifecycle hooks for the Redis server container (f.e. preStop) |
| sentinelLifecycle | object | `{}` | Lifecycle hooks for the Valkey Sentinel container (only when haMode is enabled) |
| nodeSelector | object | `{}` | Deployment node selector |
| customLabels | object | `{}` | Additional labels for Deployment or StatefulSet |
| customAnnotations | object | `{}` | Additional annotations for Deployment or StatefulSet |
| podAnnotations | object | `{}` | Additional pod annotations |
| podLabels | object | `{}` | Additional pod labels |
| podSecurityContext | object | `see values.yaml` | Pod security context |
| securityContext | object | `see values.yaml` | Container security context |
| env | list | `[]` | Additional container environmment variables (Redis server, Sentinel and Init container) |
| args | list | `[]` | Additional container command arguments (Redis server) |
| sentinelArgs | list | `[]` | Arguments for the container entrypoint process (Sentinel) |
| serviceAccount.automountServiceAccountToken | bool | unset | Controls automatic token mounting in Redis Pods. Leave unset to inherit the ServiceAccount setting. Applies whether the chart creates the ServiceAccount or uses an existing one. |
| serviceAccount.annotations | object | `{}` | Additional service account annotations |
| serviceAccount.create | bool | `false` | Enable service account creation |
| serviceAccount.name | string | `""` | Name of the service account |
| affinity | object | `{}` | Affinity for pod assignment |
| tolerations | list | `[]` | Tolerations for pod assignment |
| topologySpreadConstraints | object | `{}` | Topology spread constraints for pods |
| dnsConfig | object | `{}` | DNS config for the pod |
| podManagementPolicy | string | `"OrderedReady"` | Pod management policy |
| updateStrategyType | string | `"RollingUpdate"` | Pod update strategy |
| revisionHistoryLimit | int | `nil` | Maximum number of revisions maintained in revision history |
| podDisruptionBudget | object | `{}` | Pod disruption budget |
| podDisruptionBudget.minAvailable | int | `nil` | Minimum number of pods that must be available after eviction |
| podDisruptionBudget.maxUnavailable | int | `nil` | Maximum number of pods that can be unavailable after eviction |

## Metrics support parameters

To scrape Redis pods directly, set `metrics.enabled` and `metrics.podMonitor.enabled` to `true`. A Prometheus Operator-compatible PodMonitor CRD is required. The PodMonitor does not require the metrics Service; disable `metrics.service.enabled` and `metrics.serviceMonitor.enabled` if they are not needed. Enabling both monitors can cause duplicate scraping.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| metrics.enabled | bool | `false` | Enable metrics support |
| metrics.exporter.image.pullPolicy | string | `"IfNotPresent"` | Image pull policy |
| metrics.exporter.image.registry | string | `"docker.io"` | Image registry |
| metrics.exporter.image.repository | string | `"oliver006/redis_exporter"` | Image name |
| metrics.exporter.image.tag | string | `"v1.100.0"` | Image tag |
| metrics.exporter.resources | object | `{}` | Resource limits and requests |
| metrics.exporter.livenessProbe | object | `see values.yaml` | Liveness probe configuration |
| metrics.exporter.startupProbe | object | `see values.yaml` | Startup probe configuration |
| metrics.exporter.readinessProbe | object | `see values.yaml` | Readiness probe configuration |
| metrics.exporter.customLivenessProbe | object | `{}` | Custom liveness probe (overwrites default liveness probe configuration) |
| metrics.exporter.customStartupProbe | object | `{}` | Custom startup probe (overwrites default startup probe configuration) |
| metrics.exporter.customReadinessProbe | object | `{}` | Custom readiness probe (overwrites default readiness probe configuration) |
| metrics.exporter.env | list | `[]` | Additional container environmment variables (Exporter only) |
| metrics.exporter.args | list | `[]` | Additional container command arguments (Exporter only) |
| metrics.exporter.extraExporterEnvSecrets | list | `[]` | A list of existing secrets that will be mounted into the exporter container as environment variables |
| metrics.exporter.extraExporterSecrets | list | `[]` | A list of additional existing secrets that will be mounted into the exporter container |
| metrics.exporter.extraExporterSecrets[].name | string | `nil` | Name of the existing K8s secret |
| metrics.exporter.extraExporterSecrets[].defaultMode | int | `0440` | Mount default access mode |
| metrics.exporter.extraExporterSecrets[].mountPath | string | `nil` | Mount path where the secret should be mounted into the container (f.e. /mysecretfolder) |
| metrics.exporter.extraExporterConfigs[].name | string | `nil` | Name of the existing K8s configMap |
| metrics.exporter.extraExporterConfigs[].defaultMode | int | `0440` | Mount default access mode |
| metrics.exporter.extraExporterConfigs[].mountPath | string | `nil` | Mount path where the configMap should be mounted into the container (f.e. /myconfigfolder) |
| metrics.service.type | string | `"ClusterIP"` | Service type (not available when haMode is enabled) |
| metrics.service.servicePort | int | `9121` | Redis metrics exporter service port |
| metrics.service.containerPort | int | `9121` | Redis metrics exporter container port |
| metrics.service.nodePort | int | `nil` | The node port (only relevant for type LoadBalancer or NodePort - not available when haMode is enabled) |
| metrics.service.clusterIP | string | `nil` | The cluster ip address (only relevant for type LoadBalancer or NodePort) |
| metrics.service.loadBalancerIP | string | `nil` | The load balancer ip address (only relevant for type LoadBalancer - not available when haMode is enabled) |
| metrics.service.loadBalancerSourceRanges | list | `[]` | The list of IP CIDR ranges that are allowed to access the load balancer (only relevent for type LoadBalancer) |
| metrics.service.annotations | object | `{}` | Additional service annotations |
| metrics.service.lables | object | `{}` | Additional service labels |
| metrics.serviceMonitor.additionalLabels | object | `{}` | Additional labels for the service monitor object |
| metrics.serviceMonitor.annotations | object | `{}` | Annotations for the service monitor object |
| metrics.serviceMonitor.interval | Duration | `nil` | Scrape interval for prometheus |
| metrics.serviceMonitor.scrapeTimeout | Duration | `nil` | Scrape timeout value |
| metrics.serviceMonitor.extraEndpointParameters | object | `nil` | Extra parameters rendered to the [service monitor endpoint](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api.md#endpoint) |
| metrics.serviceMonitor.extraParameters | object | `nil` | Extra parameters rendered to the [service monitor object](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api.md#servicemonitorspec) |
| metrics.podMonitor.enabled | bool | `false` | Enable the pod monitor when metrics are enabled |
| metrics.podMonitor.additionalLabels | object | `{}` | Additional labels for the pod monitor |
| metrics.podMonitor.annotations | object | `{}` | Annotations for the pod monitor |
| metrics.podMonitor.interval | Duration | `nil` | Scrape interval |
| metrics.podMonitor.scrapeTimeout | Duration | `nil` | Scrape timeout |
| metrics.podMonitor.relabelings | list | `[]` | Target relabeling rules |
| metrics.podMonitor.metricRelabelings | list | `[]` | Metric relabeling rules |
| metrics.podMonitor.honorLabels | bool | `nil` | Whether to honor labels from scraped metrics |
| metrics.podMonitor.path | string | `"/metrics"` | Metrics endpoint path |
| metrics.podMonitor.scheme | string | `"http"` | Metrics endpoint scheme |
| metrics.podMonitor.extraEndpointParameters | object | `{}` | Extra parameters rendered to the [pod monitor endpoint](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api.md#podmetricsendpoint) |
| metrics.podMonitor.extraParameters | object | `{}` | Extra parameters rendered to the [pod monitor spec](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/api.md#podmonitorspec) |

## Service parameters

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| service.type | string | `"ClusterIP"` | Service type (not available when haMode is enabled) |
| service.serverPort | int | `6379` | Redis server service port |
| service.sentinelPort | int | `26379` | Redis sentinel service port |
| service.nodePort | int | `nil` | The node port (only relevant for type LoadBalancer or NodePort - not available when haMode is enabled) |
| service.clusterIP | string | `nil` | The cluster ip address (only relevant for type LoadBalancer or NodePort) |
| service.loadBalancerIP | string | `nil` | The load balancer ip address (only relevant for type LoadBalancer - not available when haMode is enabled) |
| service.loadBalancerSourceRanges | list | `[]` | The list of IP CIDR ranges that are allowed to access the load balancer (only relevent for type LoadBalancer) |
| service.annotations | object | `{}` | Additional service annotations |
| service.lables | object | `{}` | Additional service labels |

## Storage parameters

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| storage.accessModes[0] | string | `"ReadWriteOnce"` | Storage access mode |
| storage.persistentVolumeClaimName | string | `nil` | PVC name when existing storage volume should be used |
| storage.volumeName | string | `"redis-data"` | Internal volume name and prefix of a created PVC |
| storage.requestedSize | string | `nil` | Size for new PVC, when no existing PVC is used |
| storage.className | string | `nil` | Storage class name |
| storage.keepPvc | bool | `false` | Keep a created Persistent volume claim when uninstalling the helm chart (only for `useDeploymentWhenNonHA`) |
| storage.persistentVolumeClaimRetentionPolicy.whenDeleted | string | `nil` | Persistent volume claim retention policy when StatefulSet is deleted - Valid values: `Retain` or `Delete` (only applies when `useDeployment: false`) |
| storage.persistentVolumeClaimRetentionPolicy.whenScaled | string | `nil` | Persistent volume claim retention policy when StatefulSet is scaled down - Valid values: `Retain` or `Delete` (only applies when `useDeployment: false`) |
| storage.annotations | object | `{}` | Additional storage annotations |
| storage.labels | object | `{}` | Additional storage labels |
| extraStorage | list | `[]` | A list of additional existing PVC that will be mounted into the container |
| extraStorage[].name | string | `nil` | Internal name of the volume |
| extraStorage[].pvcName | string | `nil` | Name of the existing PVC |
| extraStorage[].mountPath | string | `nil` | Mount path where the PVC should be mounted into the container |

## Network policies

Allows to define optional network policies for [ingress and egress](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
The policyTypes will be automatically set

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| networkPolicy.annotations | object | `{}` | Additional network policy annotations |
| networkPolicy.labels | object | `{}` | Additional network policy labels |
| networkPolicy.ingress | object | `{}` | Ingress network policies |
| networkPolicy.egress | object | `{}` | Egress network policies |

## Redis parameters

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| extraInitEnvSecrets | list | `[]` | A list of existing secrets that will be mounted into the default init container as environment variables |
| extraRedisEnvSecrets | list | `[]` | A list of existing secrets that will be mounted into the redis container as environment variables |
| redisConfig | string | `nil` | Additional redis.conf |
| extraSecretRedisConfigs | string | `nil` | An existing secret with files that will be added to the `redis.conf` |
| extraRedisSecrets | list | `[]` | A list of additional existing secrets that will be mounted into the redis container |
| extraRedisSecrets[].name | string | `nil` | Name of the existing K8s secret |
| extraRedisSecrets[].defaultMode | int | `0440` | Mount default access mode |
| extraRedisSecrets[].mountPath | string | `nil` | Mount path where the secret should be mounted into the container (f.e. /mysecretfolder) |
| extraRedisConfigs[].name | string | `nil` | Name of the existing K8s configMap |
| extraRedisConfigs[].defaultMode | int | `0440` | Mount default access mode |
| extraRedisConfigs[].mountPath | string | `nil` | Mount path where the configMap should be mounted into the container (f.e. /myconfigfolder) |
| extraSentinelEnvSecrets | list | `[]` | A list of existing secrets that will be mounted into the sentinel container as environment variables |
| sentinelConfig | string | `nil` | Additional sentinel.conf (only when haMode is enabled) |
| extraSecretSentinelConfigs | string | `nil` | An existing secret with files that will be added to the `sentinel.conf` |
| extraSentinelSecrets | list | `[]` | A list of additional existing secrets that will be mounted into the sentinel container |
| extraSentinelSecrets[].name | string | `nil` | Name of the existing K8s secret |
| extraSentinelSecrets[].defaultMode | int | `0440` | Mount default access mode |
| extraSentinelSecrets[].mountPath | string | `nil` | Mount path where the secret should be mounted into the container (f.e. /mysecretfolder) |
| extraSentinelConfigs[].name | string | `nil` | Name of the existing K8s configMap |
| extraSentinelConfigs[].defaultMode | int | `0440` | Mount default access mode |
| extraSentinelConfigs[].mountPath | string | `nil` | Mount path where the configMap should be mounted into the container (f.e. /myconfigfolder) |
| useDeploymentWhenNonHA | bool | `true` | Use Deployment instead of StatefulSet for Non-HA deployments |
| haMode.enabled | bool | `false` | Enable Redis high availibility mode with master-slave replication and sentinel |
| haMode.useDnsNames | bool | `false` | Use DNS names instead of Pod IPs to build the cluster |
| haMode.masterGroupName | string | `"redisha"` | Mandatory redis HA-master group name |
| haMode.replicas | int | `3` | Number of replicas (minimum should be 3) |
| haMode.quorum | int | `2` | Quorum of sentinels that need to agree that a master node is not available |
| haMode.downAfterMilliseconds | int | `30000` | Number of milliseconds after the master should be declared as unavailable |
| haMode.failoverTimeout | int | `180000` | Timeout for a failover in milliseoncds |
| haMode.parallelSyncs | int | `1` | Number of parallel reconfigurations |
| haMode.masterAliveTestTimeout | int | `2` | Timeout in seconds to detect if Redis master is alive |
| haMode.failoverWait | int | `35` | Assumed wait time in seconds until failover should be finished and before failover will be forced (should be greater than value of downAfterMilliseconds) |
| haMode.dnsFailureWait | int | `15` | Wait time in seconds before restart will be forced after a DNS failure during initialization |
| haMode.keepOldLogs | bool | `false` | Keep old init logs in /data/init.log after a successful initialization (use only for debugging) |
| haMode.failoverOnShutdown | bool | `true` | Trigger a sentinel failover in a preStop hook when the master pod shuts down (ignored when a custom `lifecycle` is configured) |
| haMode.failoverOnShutdownTimeout | int | `20` | Maximum time in seconds the preStop hook waits for the failover to finish (`terminationGracePeriodSeconds` defaults to this value + 30) |