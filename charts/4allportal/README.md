# 4allportal

![Version: 22.1.21](https://img.shields.io/badge/Version-22.1.21-informational?style=flat-square) ![AppVersion: 3.10.62](https://img.shields.io/badge/AppVersion-3.10.62-informational?style=flat-square)

A Helm chart for 4ALLPORTAL version 3.10.0 and up

**Homepage:** <https://4allportal.com>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| jpkraemer-mg | <j.kraemer@4allportal.com> |  |

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://charts.bitnami.com/bitnami | common | 2.41.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| backups.s3.image.registry | string | `"docker.io"` |  |
| backups.s3.image.repository | string | `"jess/s3cmd"` |  |
| backups.s3.image.tag | string | `"latest@sha256:7e2eb958be3819293a81f4f97823beb0761e35c1b2f0ed1685eccd7ddd558d8e"` |  |
| backups.s3.resources.limits.cpu | int | `2` |  |
| backups.s3.resources.limits.memory | string | `"1Gi"` |  |
| backups.s3.resources.requests.cpu | string | `"100m"` |  |
| backups.s3.resources.requests.memory | string | `"256Mi"` |  |
| backups.target.s3.accessKey | string | `""` |  |
| backups.target.s3.bucket | string | `""` |  |
| backups.target.s3.endpoint | string | `""` |  |
| backups.target.s3.secretKey | string | `""` |  |
| backups.volumes.enabled | bool | `false` |  |
| backups.volumes.exclude[0] | string | `"/stash-data/**/.health*.check"` |  |
| backups.volumes.exclude[1] | string | `"/stash-data/**/cefs/folder/file_system_indexer"` |  |
| backups.volumes.password | string | `""` |  |
| backups.volumes.priorityClassName | string | `""` |  |
| backups.volumes.resources.limits.memory | string | `"16Gi"` |  |
| backups.volumes.resources.requests.memory | string | `"1Gi"` |  |
| backups.volumes.retention.policy | object | `{}` |  |
| backups.volumes.retention.prune | bool | `true` |  |
| backups.volumes.schedule | string | `""` |  |
| backups.volumes.secretName | string | `""` |  |
| dreiDRenderer.affinity | object | `{}` |  |
| dreiDRenderer.containerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| dreiDRenderer.containerSecurityContext.capabilities.drop[0] | string | `"ALL"` |  |
| dreiDRenderer.containerSecurityContext.privileged | bool | `false` |  |
| dreiDRenderer.containerSecurityContext.readOnlyRootFilesystem | bool | `true` |  |
| dreiDRenderer.containerSecurityContext.runAsGroup | int | `1000` |  |
| dreiDRenderer.containerSecurityContext.runAsNonRoot | bool | `true` |  |
| dreiDRenderer.containerSecurityContext.runAsUser | int | `1000` |  |
| dreiDRenderer.enabled | bool | `false` |  |
| dreiDRenderer.hpa.enabled | bool | `false` |  |
| dreiDRenderer.hpa.maxReplicas | int | `4` |  |
| dreiDRenderer.hpa.minReplicas | int | `1` |  |
| dreiDRenderer.image.registry | string | `"registry.4allportal.net"` |  |
| dreiDRenderer.image.repository | string | `"3d-renderer"` |  |
| dreiDRenderer.image.tag | string | `"latest"` |  |
| dreiDRenderer.livenessProbe.enabled | bool | `true` |  |
| dreiDRenderer.livenessProbe.failureThreshold | int | `8` |  |
| dreiDRenderer.livenessProbe.initialDelaySeconds | int | `10` |  |
| dreiDRenderer.livenessProbe.periodSeconds | int | `10` |  |
| dreiDRenderer.livenessProbe.successThreshold | int | `1` |  |
| dreiDRenderer.livenessProbe.timeoutSeconds | int | `5` |  |
| dreiDRenderer.nodeSelector | object | `{}` |  |
| dreiDRenderer.podDisruptionBudget | bool | `true` |  |
| dreiDRenderer.readinessProbe.enabled | bool | `true` |  |
| dreiDRenderer.readinessProbe.failureThreshold | int | `3` |  |
| dreiDRenderer.readinessProbe.initialDelaySeconds | int | `0` |  |
| dreiDRenderer.readinessProbe.periodSeconds | int | `1` |  |
| dreiDRenderer.readinessProbe.successThreshold | int | `1` |  |
| dreiDRenderer.readinessProbe.timeoutSeconds | int | `1` |  |
| dreiDRenderer.replicas | int | `1` |  |
| dreiDRenderer.resources.limits.cpu | int | `2` |  |
| dreiDRenderer.resources.limits.memory | string | `"2Gi"` |  |
| dreiDRenderer.resources.requests.cpu | string | `"10m"` |  |
| dreiDRenderer.resources.requests.memory | string | `"128Mi"` |  |
| dreiDRenderer.securityContext.fsGroup | int | `1000` |  |
| dreiDRenderer.securityContext.fsGroupChangePolicy | string | `"OnRootMismatch"` |  |
| dreiDRenderer.securityContext.runAsGroup | int | `1000` |  |
| dreiDRenderer.securityContext.runAsNonRoot | bool | `true` |  |
| dreiDRenderer.securityContext.runAsUser | int | `1000` |  |
| dreiDRenderer.securityOptions.hostIPC | bool | `false` |  |
| dreiDRenderer.securityOptions.hostNetwork | bool | `false` |  |
| dreiDRenderer.securityOptions.hostPID | bool | `false` |  |
| dreiDRenderer.tolerations | list | `[]` |  |
| dreiDRenderer.tracing.enabled | bool | `false` |  |
| dreiDRenderer.tracing.jaeger.agent.useDaemonSet | bool | `true` |  |
| dreiDRenderer.tracing.jaeger.sampler.param | int | `1` |  |
| dreiDRenderer.tracing.jaeger.sampler.type | string | `"const"` |  |
| dreiDRenderer.tracing.jaeger.serviceName | string | `"4ALLPORTAL-3D-Renderer"` |  |
| fourAllPortal.affinity | object | `{}` |  |
| fourAllPortal.containerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| fourAllPortal.containerSecurityContext.capabilities.drop[0] | string | `"ALL"` |  |
| fourAllPortal.containerSecurityContext.privileged | bool | `false` |  |
| fourAllPortal.containerSecurityContext.readOnlyRootFilesystem | bool | `true` |  |
| fourAllPortal.containerSecurityContext.runAsGroup | int | `1000` |  |
| fourAllPortal.containerSecurityContext.runAsNonRoot | bool | `true` |  |
| fourAllPortal.containerSecurityContext.runAsUser | int | `1000` |  |
| fourAllPortal.database.acquireIncrement | int | `5` |  |
| fourAllPortal.database.existing | object | `{}` |  |
| fourAllPortal.database.initialPoolSize | int | `5` |  |
| fourAllPortal.database.maxIdleTime | int | `180` |  |
| fourAllPortal.database.maxPoolSize | int | `90` |  |
| fourAllPortal.database.minPoolSize | int | `5` |  |
| fourAllPortal.database.numHelperThreads | int | `5` |  |
| fourAllPortal.database.operator.databaseRef | string | `"CHANGEME"` |  |
| fourAllPortal.database.operator.enabled | bool | `false` |  |
| fourAllPortal.database.operator.secretName | string | `""` |  |
| fourAllPortal.debug | bool | `false` |  |
| fourAllPortal.env | object | `{}` |  |
| fourAllPortal.fourApps | object | `{}` |  |
| fourAllPortal.general.admin.firstName | string | `""` |  |
| fourAllPortal.general.admin.lastName | string | `""` |  |
| fourAllPortal.general.admin.password | string | `""` |  |
| fourAllPortal.general.admin.secret.key | string | `""` |  |
| fourAllPortal.general.admin.secret.name | string | `""` |  |
| fourAllPortal.general.admin.username | string | `"administrator"` |  |
| fourAllPortal.general.defaultLanguage | string | `"en_US"` |  |
| fourAllPortal.hostAliases | list | `[]` |  |
| fourAllPortal.hpa.enabled | bool | `false` |  |
| fourAllPortal.hpa.maxReplicas | int | `4` |  |
| fourAllPortal.hpa.minReplicas | int | `2` |  |
| fourAllPortal.image.registry | string | `"registry.4allportal.net"` |  |
| fourAllPortal.image.repository | string | `"4allportal"` |  |
| fourAllPortal.image.tag | string | `"6.11.5"` |  |
| fourAllPortal.ingress.additionalHosts | object | `{}` |  |
| fourAllPortal.ingress.annotations | object | `{}` |  |
| fourAllPortal.ingress.enabled | bool | `false` |  |
| fourAllPortal.ingress.endpointMonitor.enabled | bool | `false` |  |
| fourAllPortal.ingress.existingCertificate | object | `{}` |  |
| fourAllPortal.ingress.host | string | `""` |  |
| fourAllPortal.ingress.ingressClassName | string | `""` |  |
| fourAllPortal.initContainers | list | `[]` |  |
| fourAllPortal.kafka.brokers | list | `[]` |  |
| fourAllPortal.kafka.consumer.groupId | string | `""` |  |
| fourAllPortal.kafka.networkPolicy.matchLabels | object | `{}` |  |
| fourAllPortal.livenessProbe.enabled | bool | `true` |  |
| fourAllPortal.livenessProbe.failureThreshold | int | `3` |  |
| fourAllPortal.livenessProbe.initialDelaySeconds | int | `30` |  |
| fourAllPortal.livenessProbe.periodSeconds | int | `10` |  |
| fourAllPortal.livenessProbe.successThreshold | int | `1` |  |
| fourAllPortal.livenessProbe.timeoutSeconds | int | `5` |  |
| fourAllPortal.mail.enabled | bool | `false` |  |
| fourAllPortal.mail.host | string | `""` |  |
| fourAllPortal.mail.password | string | `""` |  |
| fourAllPortal.mail.port | int | `25` |  |
| fourAllPortal.mail.replyTo | bool | `false` |  |
| fourAllPortal.mail.secret.key | string | `""` |  |
| fourAllPortal.mail.secret.name | string | `""` |  |
| fourAllPortal.mail.security | string | `"SSL"` |  |
| fourAllPortal.mail.system.from.email | string | `""` |  |
| fourAllPortal.mail.system.from.name | string | `""` |  |
| fourAllPortal.mail.system.replyTo.email | string | `""` |  |
| fourAllPortal.mail.system.sender | string | `""` |  |
| fourAllPortal.mail.useAuthentication | bool | `true` |  |
| fourAllPortal.mail.user | string | `""` |  |
| fourAllPortal.metrics.enabled | bool | `true` |  |
| fourAllPortal.metrics.serviceMonitor.enabled | bool | `true` |  |
| fourAllPortal.nodeSelector | object | `{}` |  |
| fourAllPortal.persistence.assets.accessMode | string | `"ReadWriteMany"` |  |
| fourAllPortal.persistence.assets.annotations | object | `{}` |  |
| fourAllPortal.persistence.assets.enabled | bool | `false` |  |
| fourAllPortal.persistence.assets.size | string | `"5Gi"` |  |
| fourAllPortal.persistence.config.accessMode | string | `"ReadWriteMany"` |  |
| fourAllPortal.persistence.config.annotations | object | `{}` |  |
| fourAllPortal.persistence.config.enabled | bool | `false` |  |
| fourAllPortal.persistence.config.size | string | `"100Gi"` |  |
| fourAllPortal.persistence.storage.accessMode | string | `"ReadWriteMany"` |  |
| fourAllPortal.persistence.storage.annotations | object | `{}` |  |
| fourAllPortal.persistence.storage.enabled | bool | `false` |  |
| fourAllPortal.persistence.storage.size | string | `"100Gi"` |  |
| fourAllPortal.podDisruptionBudget | bool | `true` |  |
| fourAllPortal.readinessProbe.enabled | bool | `true` |  |
| fourAllPortal.readinessProbe.failureThreshold | int | `2` |  |
| fourAllPortal.readinessProbe.initialDelaySeconds | int | `0` |  |
| fourAllPortal.readinessProbe.periodSeconds | int | `5` |  |
| fourAllPortal.readinessProbe.successThreshold | int | `1` |  |
| fourAllPortal.readinessProbe.timeoutSeconds | int | `5` |  |
| fourAllPortal.replicas | int | `2` |  |
| fourAllPortal.resources.limits.cpu | int | `4` |  |
| fourAllPortal.resources.limits.ephemeral-storage | string | `"250Gi"` |  |
| fourAllPortal.resources.limits.memory | string | `"4Gi"` |  |
| fourAllPortal.resources.requests.cpu | string | `"500m"` |  |
| fourAllPortal.resources.requests.ephemeral-storage | string | `"1Mi"` |  |
| fourAllPortal.resources.requests.memory | string | `"2Gi"` |  |
| fourAllPortal.securityContext.fsGroup | int | `1000` |  |
| fourAllPortal.securityContext.fsGroupChangePolicy | string | `"OnRootMismatch"` |  |
| fourAllPortal.securityContext.runAsGroup | int | `1000` |  |
| fourAllPortal.securityContext.runAsNonRoot | bool | `true` |  |
| fourAllPortal.securityContext.runAsUser | int | `1000` |  |
| fourAllPortal.securityOptions.hostIPC | bool | `false` |  |
| fourAllPortal.securityOptions.hostNetwork | bool | `false` |  |
| fourAllPortal.securityOptions.hostPID | bool | `false` |  |
| fourAllPortal.startupProbe.enabled | bool | `true` |  |
| fourAllPortal.startupProbe.failureThreshold | int | `33` |  |
| fourAllPortal.startupProbe.initialDelaySeconds | int | `30` |  |
| fourAllPortal.startupProbe.periodSeconds | int | `10` |  |
| fourAllPortal.startupProbe.successThreshold | int | `1` |  |
| fourAllPortal.startupProbe.timeoutSeconds | int | `5` |  |
| fourAllPortal.systemApiKey | string | `""` |  |
| fourAllPortal.tolerations | list | `[]` |  |
| fourAllPortal.tracing.enabled | bool | `false` |  |
| fourAllPortal.tracing.jaeger.agent.useDaemonSet | bool | `true` |  |
| fourAllPortal.tracing.jaeger.sampler.param | int | `1` |  |
| fourAllPortal.tracing.jaeger.sampler.type | string | `"const"` |  |
| fourAllPortal.tracing.jaeger.serviceName | string | `"4ALLPORTAL"` |  |
| global.networkPolicy.applicationLabels."app.kubernetes.io/component" | string | `"backend"` |  |
| global.networkPolicy.applicationLabels."app.kubernetes.io/name" | string | `"4allportal"` |  |
| global.networkPolicy.dnsLabels."io.kubernetes.pod.namespace" | string | `"kube-system"` |  |
| global.networkPolicy.dnsLabels.k8s-app | string | `"kube-dns"` |  |
| global.networkPolicy.ingressLabels."app.kubernetes.io/name" | string | `"traefik"` |  |
| global.networkPolicy.ingressLabels."io.kubernetes.pod.namespace" | string | `"ingress"` |  |
| global.networkPolicy.metricsLabels."app.kubernetes.io/name" | string | `"prometheus"` |  |
| global.networkPolicy.metricsLabels."io.kubernetes.pod.namespace" | string | `"monitoring"` |  |
| global.networkPolicy.type | string | `"auto"` |  |
| global.persistence.enabled | bool | `true` |  |
| global.persistence.useCombinedVolumes | bool | `false` |  |
| global.tracing.enabled | bool | `false` |  |
| global.tracing.jaeger.agent.port | int | `6831` |  |
| global.tracing.jaeger.agent.useDaemonSet | bool | `true` |  |
| global.tracing.jaeger.sampler.param | int | `1` |  |
| global.tracing.jaeger.sampler.type | string | `"const"` |  |
| samba.adminPassword | string | `"CHANGEME"` |  |
| samba.affinity | object | `{}` |  |
| samba.bridge.namespace | string | `""` |  |
| samba.bridge.prefix | string | `""` |  |
| samba.enabled | bool | `false` |  |
| samba.globalOptions | object | `{}` | Additional smb.conf [global] options, overriding the chart defaults. Example for Adobe files: `{"veto oplock files": "/*.indd/*.idlk/"}`. |
| samba.image.registry | string | `"quay.io"` |  |
| samba.image.repository | string | `"samba.org/samba-server"` |  |
| samba.image.tag | string | `"v0.10"` |  |
| samba.livenessProbe.enabled | bool | `false` |  |
| samba.logLevel | int | `1` | smbd log level, written to the pod log. 0 logs almost nothing; 1 adds errors and failed operations; 3 logs every connect and file operation (noisy, for debugging only). |
| samba.mounts | object | `{}` |  |
| samba.nodeSelector | object | `{}` |  |
| samba.podDisruptionBudget | bool | `true` |  |
| samba.readinessProbe.enabled | bool | `false` |  |
| samba.resources.limits.cpu | int | `2` |  |
| samba.resources.limits.memory | string | `"1Gi"` |  |
| samba.resources.requests.cpu | string | `"10m"` |  |
| samba.resources.requests.memory | string | `"32Mi"` |  |
| samba.secret.key | string | `""` |  |
| samba.secret.name | string | `""` |  |
| samba.tolerations | list | `[]` |  |
| samba.users | list | `[]` |  |
| users | list | `[]` |  |
| webdav.affinity | object | `{}` |  |
| webdav.containerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| webdav.containerSecurityContext.capabilities.drop[0] | string | `"ALL"` |  |
| webdav.containerSecurityContext.privileged | bool | `false` |  |
| webdav.containerSecurityContext.readOnlyRootFilesystem | bool | `true` |  |
| webdav.containerSecurityContext.runAsGroup | int | `1000` |  |
| webdav.containerSecurityContext.runAsNonRoot | bool | `true` |  |
| webdav.containerSecurityContext.runAsUser | int | `1000` |  |
| webdav.enabled | bool | `false` |  |
| webdav.events.enabled | bool | `false` |  |
| webdav.events.image.registry | string | `"quay.io"` |  |
| webdav.events.image.repository | string | `"curl/curl"` |  |
| webdav.events.image.tag | string | `"latest"` |  |
| webdav.groups | object | `{}` |  |
| webdav.image.registry | string | `"docker.io"` |  |
| webdav.image.repository | string | `"httpd"` |  |
| webdav.image.tag | string | `"2.4.69"` |  |
| webdav.livenessProbe.enabled | bool | `true` |  |
| webdav.livenessProbe.failureThreshold | int | `4` |  |
| webdav.livenessProbe.initialDelaySeconds | int | `5` |  |
| webdav.livenessProbe.periodSeconds | int | `10` |  |
| webdav.livenessProbe.successThreshold | int | `1` |  |
| webdav.livenessProbe.timeoutSeconds | int | `5` |  |
| webdav.mounts | object | `{}` |  |
| webdav.nodeSelector | object | `{}` |  |
| webdav.podDisruptionBudget | bool | `true` |  |
| webdav.readinessProbe.enabled | bool | `true` |  |
| webdav.readinessProbe.failureThreshold | int | `3` |  |
| webdav.readinessProbe.initialDelaySeconds | int | `0` |  |
| webdav.readinessProbe.periodSeconds | int | `1` |  |
| webdav.readinessProbe.successThreshold | int | `1` |  |
| webdav.readinessProbe.timeoutSeconds | int | `1` |  |
| webdav.resources.limits.cpu | int | `4` |  |
| webdav.resources.limits.memory | string | `"1Gi"` |  |
| webdav.resources.requests.cpu | string | `"10m"` |  |
| webdav.resources.requests.memory | string | `"32Mi"` |  |
| webdav.secretName | string | `""` |  |
| webdav.securityContext.fsGroup | int | `1000` |  |
| webdav.securityContext.fsGroupChangePolicy | string | `"OnRootMismatch"` |  |
| webdav.securityContext.runAsGroup | int | `1000` |  |
| webdav.securityContext.runAsNonRoot | bool | `true` |  |
| webdav.securityContext.runAsUser | int | `1000` |  |
| webdav.securityOptions.hostIPC | bool | `false` |  |
| webdav.securityOptions.hostNetwork | bool | `false` |  |
| webdav.securityOptions.hostPID | bool | `false` |  |
| webdav.tolerations | list | `[]` |  |
| webdav.users | object | `{}` |  |

# Upgrading

## To 14.0.0

This version replaces the built-in maxscale deployment with a subchart.

This means that the service names and such will change.

This in turn doesn't allow for a zero-downtime update. You can circumvent this by setting `.maxscale.fullnameOverride` to `$RELEASE_NAME-4allportal-maxscale`

## To 15.0.0

The S3 configuration for the backups has been moved from `.backups.volumes.backends.s3` to `.backups.target.s3` and will be used by the mysql backups as well

## To 16.0.0

The webdav setup will change, including the configuration

## To 17.0.0

This release prepares the upgrade from the included maxscale chart from 1.x.x to 2.x.x.

During the upgrade, it deletes the mariadb statefulSet with `--cascade orphan`.

## To 18.0.0

This release concludes the upgrade from the included maxscale chart.

During the upgrade, it deletes the mariadb statefulSet with `--cascade orphan`.

## To 19.0.0

The maxscale chart sets the innodb_buffer_pool_size to 80% from requested mariadb.memory.limit. If you upgrade an existing instance to 19.0.35 you have to restart the statefulset manually in order for the changes to take effect.

## To 20.0.0

This release fixes a bug with the last Chart version for database creation, using either fourAllPortal.database.existing, fourAllPortal.database.operator or maxscale.galera.

You are no longer required or capable of using fourAllPortal.database.existing values when using *.operator. If you currently do, please remove either fourAllPortal.database.existing or fourAllPortal.database.operator before upgrading.

## To 20.10.0

This release fixes the Samba mounts. The standard mounts asset and data have been removed and must now be explicitly specified in the values.

## To 20.11.0

This release adds support for creating a single Persistent Volume Claim, combining both Assets and Data mounts
into a single volume with sub-path mounts for easier management of assigned storage to a system.

## To 20.12.0

This release adds support for MSSQL Type Databases. The JDBC URL will be built using the following values:

`.Values.fourAllPortal.database.existing.host`
`.Values.fourAllPortal.database.existing.name`

You can otherwise set the JDBC URL manually using `.Values.fourAllPortal.database.existing.jdbcUrl`

Regardless of the method, the following values are required:

`.Values.fourAllPortal.database.existing.user`
`.Values.fourAllPortal.database.existing.password`

## To 21.0.0

This release removes the bundled MariaDB chart without replacement. From now on, please use the
configuration options for an existing Database using `fourAllPortal.database.existing` or
a database operator using `fourAllPortal.database.operator`
This release also removes the embedded MySQL Backup functionality. From now on, backups need to be
handled by different tools for the database.

## To 22.0.0

This release adds support for the new **4allportal database operator**.

> **Important**
> The old database operator is **not compatible** with this release.
> If it is still in use, 4allportal will **not** be able to find the required secrets.

### Changes

The following fields are now **optional**:

- `.Values.fourAllPortal.database.operator.user`
- `.Values.fourAllPortal.database.operator.databaseName`
- `.Values.fourAllPortal.database.operator.password`

If these values are not set, the operator will **automatically generate them** and store the data in a **new Kubernetes Secret**, which is then used by 4allportal.

## To 22.0.1

This release renames the database type `mssql` to `sqlserver` to align with the correct naming convention.

The value `mssql` introduced in 20.12.0 is now **deprecated** but continues to work as an alias for `sqlserver`. Support for `mssql` will be removed in a future major release.

### Recommended Action

Update your values from:

`.Values.fourAllPortal.database.existing.type: mssql`

to:

`.Values.fourAllPortal.database.existing.type: sqlserver`

No other changes to the database configuration are required.

## To 22.0.2

This release adds an egress rule for `api.4allportal.cloud` on port 443 to the Cilium network policy.

No action required.

## To 22.0.3

This release adds support for referencing an external secret for backup credentials instead of providing plain-text values.

When `.Values.backups.volumes.secretName` is set, the chart no longer creates an internal secret from the plain-text values `.Values.backups.volumes.password`, `.Values.backups.target.s3.accessKey`, and `.Values.backups.target.s3.secretKey`. The referenced secret must contain the keys `RESTIC_PASSWORD`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY`.

No action required if you are not using `.Values.backups.volumes.secretName`.

## To 22.0.4

This release makes the 3d-renderer work under a hardened `readOnlyRootFilesystem: true` pod. A writable `emptyDir` is mounted at `/tmp` (hosting the Xvfb socket, the dbus system bus and chromium's user-data-dir) and `HOME` is set to `/tmp`. Without these the pod hung at startup and never became ready on port 8190.

No action required.

## To 22.0.5

This release makes changes to `.Values.samba.mounts` take effect. The samba pod template now carries a `checksum/config` annotation over the samba ConfigMap, so the pod is recreated whenever the generated samba configuration changes.

The samba container imports its configuration into Samba's `net conf` registry **once at container start**, and that registry (in `/var/lib/samba`, an `emptyDir`) is what `smbd` actually serves. Without the annotation the pod was never restarted when the ConfigMap changed, so edits to a share's `users` list silently never reached the running server — a user added to an existing share kept getting access denied until the pod happened to restart for an unrelated reason.

No action required. Note that the upgrade recreates the samba pod, which briefly interrupts active SMB connections.

## To 22.0.6

This release fixes the CiliumNetworkPolicy for systems using `.Values.fourAllPortal.database.operator`. The policy's egress rule for the database read `.Values.fourAllPortal.database.existing.host` unconditionally, and with the operator that value does not exist — `existing` defaults to `{}`, so `nil | splitList` aborted the render and the whole release failed to install.

The rule is only about an external database, so it is now emitted only when `existing.host` is set. An external database keeps it unchanged, including a comma-separated list of hosts.

This had gone unnoticed because the policy is only rendered where a `CiliumNetworkPolicy` CRD exists. On a cluster without Cilium the whole template is skipped, so an operator-backed system installed fine; on one with Cilium it never could.

**If you use the operator on a Cilium cluster**, the chart cannot emit an egress rule for your database — the host lives in the Secret the operator issues at runtime, not in the values. Allow that egress at cluster level.

No action required otherwise.

## To 22.0.7

This release gives the 3D renderer and webdav pods the image pull secrets from `.Values.global.imagePullSecrets`. They had none: the secrets were only ever attached to the backend's ServiceAccount, and neither of those two pods uses a service account.

It went unnoticed for as long as those images came from a registry that serves reads anonymously. On a registry that requires authentication both pods sit in `ImagePullBackOff` and the release never becomes ready — while the backend, which does have the secret, comes up fine.

No action required. If you were working around this by attaching the secret to the namespace's `default` ServiceAccount, that is no longer needed.

## To 22.0.8

This release updates the samba image from `v0.6` to `v0.9`.

No action required.

## To 22.0.9

This release adds a CiliumNetworkPolicy for the stash backup pods. They had none, so on a Cilium
cluster every backup run was blocked at the network level while the rest of the release came up
fine.

The policy allows the backup pod to reach the kube-apiserver, DNS, the stash operator in the
`stash` namespace on port 56789, and the S3 backup target. The target is derived from
`.Values.backups.target.s3.endpoint`: a bare IP becomes a `toCIDR` rule, a hostname becomes a
`toFQDNs` rule covering the host and its subdomains, and the port is taken from the endpoint or
defaults to 443 for `https://` and 80 for `http://`.

The policy is only rendered when volume backups are enabled and the cluster uses Cilium.

No action required.

## To 22.0.10

This release makes SMB shares usable from macOS. The generated samba configuration now loads the
`fruit` and `streams_xattr` VFS modules next to `fileid` and configures them for macOS clients:
resource forks and Finder metadata are stored in xattr streams, AppleDouble sidecar files are no
longer vetoed away, and empty ones are cleaned up.

Without this, macOS clients lost Finder metadata and littered shares with `._` files.

No action required. The change only affects newly written metadata; existing sidecar files stay as
they are.

## To 22.1.0

This release adds a first-class Kafka connection. The 4ALLPORTAL emits change events and UX
telemetry to Kafka, which so far had to be wired up through `.Values.fourAllPortal.env`.

List your bootstrap endpoints under `.Values.fourAllPortal.kafka.brokers`, each an address with an
optional port that defaults to 9092. The chart joins them into `SPRING_KAFKA_BOOTSTRAP_SERVERS`
and, where network policies apply, opens egress to the broker pods selected by
`.Values.fourAllPortal.kafka.networkPolicy.matchLabels` on the ports from that same list.

On a cluster with Cilium policies the labels are required alongside the brokers and the chart
refuses to render without them, rather than rendering every other egress rule and dropping Kafka.
For a Strimzi cluster use the bootstrap Service's own selector, and include
`io.kubernetes.pod.namespace`: Cilium defaults `toEndpoints` to the policy's own namespace, and the
broker usually lives in another one.

It also sets a consumer group id, defaulting to `<namespace>.<deployment>`, so that instances
sharing a broker do not end up in one group. Override it with
`.Values.fourAllPortal.kafka.consumer.groupId`.

No action required. An empty broker list leaves Kafka switched off, which is the previous
behaviour, and `.Values.fourAllPortal.env` still works as an escape hatch. Configuring the same
thing in both places is rejected at render time rather than silently resolved.

## To 22.1.10

Volume backup pods now request 1Gi of memory and are limited to 16Gi by default
(`.Values.backups.volumes.resources`). A backup that exceeds the limit is killed and the backup
session fails. If a backup needs more memory, raise or remove the limit before upgrading.

`.Values.backups.volumes.priorityClassName` sets the backup pods' priority class. It does not fall
back to `.Values.global.priorityClassName`.

## To 22.1.13

Samba now logs at level 1 (`.Values.samba.logLevel`), so failed operations show up in the samba pod's
log. Before, it ran at level 0 and wrote nothing. Raise it to 3 to see every connect and file
operation while debugging; that is noisy and not meant to stay on.

`.Values.samba.globalOptions` adds or overrides smb.conf `[global]` options. For Adobe files on a
share, `veto oplock files: "/*.indd/*.idlk/"` stops Samba from granting leases on InDesign documents
and their lock files.

The generated samba configuration changes, so the upgrade recreates the samba pod, which briefly
interrupts active SMB connections.
