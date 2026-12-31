# Changelog

## 11.25.3
* Bumped `insights-api` to `19.0.50`

## 11.25.2
* Bumped `insights-api` to `19.0.49`

## 11.25.1
* Bumped `insights-api` to `19.0.47`

## 11.25.0
* Bumped `temporal` to `1.10.0`

## 11.24.0
* Bumped `rustfs` to `1.1.0`

## 11.23.0
* Bumped `agentChartTarget` to `6.44.0`

## 11.22.2
* Updated chart documentation (`README.md` and `values.yaml` comments)

## 11.22.1
* Bumped `insights-api` to `19.0.44`

## 11.22.0
* Bumped `agentChartTarget` to `6.43.0`

## 11.21.2
* Bumped `insights-api` to `19.0.42`

## 11.21.1
* Bumped `alpine/kubectl` to `1.37.4`

## 11.21.0
* Bumped `temporal` to `1.9.0`

## 11.20.0
* Bumped `agentChartTarget` to `6.42.1`

## 11.19.1
* Bumped `insights-api` to `19.0.40`

## 11.19.0
* Bumped `agentChartTarget` to `6.40.4`

## 11.18.9
* Bumped `insights-api` to `19.0.39`

## 11.18.8
* Bumped `timescale/timescaledb-ha` to `pg17.12-ts2.32.2-all`

## 11.18.7
* Bumped `insights-api` to `19.0.38`

## 11.18.6
* Bumped `insights-api` to `19.0.37`

## 11.18.5
* Bumped `timescale/timescaledb-ha` to `pg17.12-ts2.32.1-all`

## 11.18.4
* Bumped `alpine/kubectl` to `1.37.3`

## 11.18.3
* Added default `temporalSchedulers` entry `daily-exploit-risk-backlog-snapshot`

## 11.18.2
* Bumped `insights-api` to `19.0.29`

## 11.18.1
* Bumped `insights-api` to `19.0.28`

## 11.18.0
* Bumped `timescale/timescaledb-ha` to `pg17.12-ts2.32.0-all`

## 11.17.3
* Bumped `insights-api` to `19.0.27`

## 11.17.2
* Bumped `fairwinds/postgres-partman` to `18.0.3`
* Bumped `timescale/timescaledb-ha` to `pg17.9-ts2.27.0-all`

## 11.17.1
* Bumped `insights-api` to `19.0.26`

## 11.17.0
* Bumped `agentChartTarget` to `6.37.0`

## 11.16.0
* Bumped `agentChartTarget` to `6.36.0`

## 11.15.0
* Bumped `agentChartTarget` to `6.35.3`

## 11.14.3
* Bumped `insights-api` to `19.0.25`

## 11.14.2
* Bumped `insights-api` to `19.0.24`

## 11.14.1
* Bumped `rustfs` to `1.0.7`

## 11.14.0
* Bumped `agentChartTarget` to `6.34.0`

## 11.13.1
* Bumped `insights-api` to `19.0.23`

## 11.13.0
* Bumped `agentChartTarget` to `6.33.0`

## 11.12.0
* Bumped `agentChartTarget` to `6.32.0`

## 11.11.0
* Added default `temporalSchedulers` `hourly-kev-sync` and `daily-epss-sync`

## 11.10.1
* Bumped `insights-api` to `19.0.22`

## 11.10.0
* Bumped `agentChartTarget` to `6.31.0`

## 11.9.0
* Bumped `agentChartTarget` to `6.30.0`

## 11.8.4
* Bumped `insights-api` to `19.0.21`

## 11.8.3
* Bumped `alpine/kubectl` to `1.37.2`
* Bumped `swaggerapi/swagger-ui` to `v5.36.0`

## 11.8.2
* Bumped `insights-api` to `19.0.19`

## 11.8.1
* Bumped `insights-api` to `19.0.17`

## 11.8.0
* Bumped `rustfs` to `1.0.6`

## 11.7.1
* Bumped `insights-api` to `19.0.15`

## 11.7.0
* Bumped `agentChartTarget` to `6.28.0`

## 11.6.5
* Bumped `swaggerapi/swagger-ui` to `v5.35.1`

## 11.6.4
* Bumped `insights-api` to `19.0.14`

## 11.6.3
* Added `openApi.enabled` (default `true`) to enable/disable the Swagger UI workload

## 11.6.2
* Bumped `insights-api` to `19.0.13`

## 11.6.1
* Bumped `insights-api` to `19.0.12`

## 11.6.0
* Bumped `agentChartTarget` to `6.27.0`

## 11.5.1
* Bumped `insights-api` to `19.0.11`

## 11.5.0
* Bumped `agentChartTarget` to `6.25.0`

## 11.4.0
* Bumped `agentChartTarget` to `6.24.1`

## 11.3.3
* Bumped `insights-api` to `19.0.10`

## 11.3.2
* Bumped `insights-api` to `19.0.9`

## 11.3.1
* Bumped `insights-api` to `19.0.7`

## 11.3.0
* Bumped `temporal` to `1.8.0`

## 11.2.0
* Bumped `agentChartTarget` to `6.21.0`

## 11.1.3
* Bumped `insights-api` to `19.0.5`

## 11.1.2
* Bumped `insights-api` to `19.0.4`

## 11.1.1
* Bumped `insights-api` to `19.0.3`

## 11.1.0
* Bumped `agentChartTarget` to `6.19.1`

## 11.0.1
* Bumped `swaggerapi/swagger-ui` to `v5.34.1`

## 11.0.0
* Update application version to 19.0.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

# 10.9.1
* Set `appProtocol: kubernetes.io/h2c` on the API gRPC Service port so Gateway API GRPCRoutes use HTTP/2 to the backend.

## 10.9.0
* Bumped `alpine/kubectl` to `1.37.1`
* Bumped `swaggerapi/swagger-ui` to `v5.34.0`

## 10.8.0
* Add a Temporal namespace `fwinsights-audit` (395-day retention). `temporal.auditNamespace` is empty by default.

## 10.7.2
* Bumped `insights-api` to `18.4.64`

## 10.7.1
* Bumped `insights-api` to `18.4.61`

## 10.7.0
* Bumped `agentChartTarget` to `6.16.0`

## 10.6.2
* Bumped `insights-api` to `18.4.58`

## 10.6.1
* Bumped `insights-api` to `18.4.56`

## 10.6.0
* Add optional Gateway API `HTTPRoute` and `GRPCRoute` resources. See [MIGRATION-INGRESS-TO-GATEWAY-API.md](./MIGRATION-INGRESS-TO-GATEWAY-API.md).

## 10.5.1
* Bumped `insights-api` to `18.4.54`

## 10.5.0
* Bumped `swaggerapi/swagger-ui` to `v5.33.0`

## 10.4.1
* Bumped `insights-api` to `18.4.53`

## 10.4.0
* Bumped `agentChartTarget` to `6.13.0`

## 10.3.0
* Bumped `temporal` to `1.7.0`
* Removes Temporal default config for certFile and certKey because CloudNativePG rejected the chart-generated CA certificate.

## 10.2.1
* Apply the chart-wide `nodeSelector` to the MCP server, overridable with `mcp.nodeSelector`.

## 10.2.0
* Add a chart-wide `nodeSelector`, overridable per workload that runs the dashboard, API, database migration, or cronjob image.

## 10.1.11
* Bumped `swaggerapi/swagger-ui` to `v5.32.15`

## 10.1.10
* Grant `github-worker` `get` and `update` on Secrets so repo-scan jobs can adopt existing secrets, set ownerReferences, and wait for deletion.

## 10.1.9
* Remove UTMStack integration support (`cronjobs.utmstack-integration`)

## 10.1.8
* Bumped `insights-api` to `18.4.32`

## 10.1.7
* Bumped `insights-api` to `18.4.30`

## 10.1.6
* Bumped `swagger-ui` to `v5.32.14`
* Bumped `cronjobExecutor` `alpine/kubectl` to `1.36.4`

## 10.1.5
* Bumped `insights-api` to `18.4.28`
* Bumped `agentChartTarget` to `6.7.0`

## 10.1.4
* Add optional `selfHostedSecret.externalSecret` (default Secret `self-hosted-key`) and `image.externalSecret` (default Secret `pull-secret`) to provision those Secrets via External Secrets Operator. A string `selfHostedSecret` / `image.pullSecret` still names an existing Secret.

## 10.1.3
* Add optional `githubSecret.externalSecret` to provision the GitHub integration Secret (default `github-secrets`) via External Secrets Operator.

## 10.1.2
* CronJobs mount the GitHub secret when either `cronjobs.<name>.includeGitHubSecret` or `cronjobs.<name>.githubSecret.enabled` is set.
* Configurable GitHub secret name (default `github-secrets`) via `cronjobs.<name>.githubSecret.name`, `api.githubSecret.name`, `admissionApi.githubSecret.name`, and `reportjob.githubSecret.name`. Temporal workers already allow this through `volumes`.

## 10.1.1
* Bumped `insights-api` to `18.4.24`

## 10.1.0
* Bumped `agentChartTarget` to `6.3.0`

## 10.0.3
* Bumped `insights-api` to `18.4.23`

## 10.0.2
* Add optional `options.externalSecret` to provision `fwinsights-secrets` (or `options.secretName`) via External Secrets Operator. Invalid together with `options.autogenerateKeys`.

## 10.0.1
* Bumped `insights-api` to `18.4.22`

## 10.0.0
* **BREAKING:** PostgreSQL and Timescale share one secret-ownership model (Existing / External / Chart-managed). `existing*` defaults are empty; Secret keys are fixed (`password`, not `postgresql-password` / `timescale-password` / `secretKeys`); Timescale is not coupled to the PostgreSQL Secret; split migration is a second Secret (Existing, External via `migrationExternalSecret`, or Chart-managed); `timescale.password` / `superuserpassword` move under `timescale.auth`; `timescale.secrets` is removed; ExternalSecret `create: true` wires the app to `fwinsights-*`.
* Split migration External mode: `postgresql.auth.migrationExternalSecret` / `timescale.auth.migrationExternalSecret` (same exclusive rules as the app Secret; requires `migrationUsername` to differ).
* **Migration guide:** [MIGRATION-9-to-10.md](./MIGRATION-9-to-10.md)
* Align `helm.sh/resource-policy: keep` on all managed PostgreSQL credential Secrets (Timescale already had this). Uninstall does not delete them.

## 9.22.4
* Bumped `insights-api` to `18.4.21`

## 9.22.3
* Bumped `insights-api` to `18.4.20`

## 9.22.2
* Bumped `insights-api` to `18.4.19`

## 9.22.1
* `admissionApi` no longer inherits `api.port`, `api.additionalEnvVars`, or `api.securityContext`. Configure those under `admissionApi` instead.

## 9.22.0
* Bumped `agentChartTarget` to `6.2.0`

## 9.21.6
* Bumped `insights-api` to `18.4.18`

## 9.21.5
* Enable `database-maintainer-worker` by default

## 9.21.4
* Bumped `insights-api` to `18.4.17`

## 9.21.3
* Add HorizontalPodAutoscaler for `admissionApi` (`hpa-admission-api.yaml`), targeting `*-admission-api`.

## 9.21.2
* Temporal: add `database-maintainer-worker` (`database_maintainer_worker`) for owner-only DB work (on-demand image-vulnerabilities matview refresh)

## 9.21.1
* Bumped `insights-api` to `18.4.16`

## 9.21.0
* Add `admissionApi` Deployment/Service that receives admission submit traffic in a separated workload.

## 9.20.1
* Add optional `gcpPricing` for Temporal `UpdateGCPCloudPricingWorkflow` on `general-worker`. Disabled by default. `enabled` sets `ENABLE_GCP_PRICING`; `projectID` and a credentials Secret are optional (ADC when no Secret).

## 9.20.0
* Bumped `agentChartTarget` to `6.0.0`

## 9.19.0
* Bumped `agentChartTarget` to `5.33.0`

## 9.18.4
* Temporal workers: support `temporalDeployments.<name>.useMigrationCredentials`.

## 9.18.3
* Bumped `insights-api` to `18.4.12`

## 9.18.2
* Bumped `insights-api` to `18.4.10`

## 9.18.1
* CronJobs: add `cronjobs.partman-maintenance` (`partman_maintenance`) with optional `useMigrationCredentials` so new pg_partman partitions are owned by `ownerRole`. Partman was removed from `database_cleanup` for the same reason.

## 9.18.0
* Bumped `agentChartTarget` to `5.32.0`

## 9.17.1
* Bumped `insights-api` to `18.4.9`

## 9.17.0
* Bumped `agentChartTarget` to `5.31.0`

## 9.16.0
* Bumped `rustfs` to `0.12.0`

## 9.15.4
* CronJobs: optional `cronjobs.<name>.useMigrationCredentials` — uses migrator Secret + `POSTGRES_OWNER_ROLE` (same as migrate Job). Enable for matview refresh jobs after owner-role migration (`action-item-filters-refresh`, `image-vulns-refresh`, `img-vulns-on-demand-refresh`). Also `cronjobs.partman-maintenance` for pg_partman (new partitions owned by ownerRole).

## 9.15.3
* Bumped `insights-api` to `18.4.6`

## 9.15.2
* Bumped `insights-api` to `18.4.5`

## 9.15.1
* Bumped `insights-api` to `18.4.4`

## 9.15.0
* Bumped `fairwinds/postgres-partman` to `18.0`

## 9.14.5
* Bumped `insights-api` to `18.4.3`

## 9.14.4
* Bumped `insights-api` to `18.4.2`

## 9.14.3
* Bump insights-agent version to `5.30.0`

## 9.14.2
* Bumped `insights-api` to `18.4.1`

## 9.14.1
* Bumped `swaggerapi/swagger-ui` to `v5.32.11`

## 9.14.0
* Bumped `insights-api` to `18.4.0`

## 9.13.10
* Bumped `insights-api` to `18.3.77`

## 9.13.9
* Bumped `swaggerapi/swagger-ui` to `v5.32.10`

## 9.13.8
* Bumped alpine/kubectl to `1.36.2`

## 9.13.7
* Bumped `swaggerapi/swagger-ui` to `v5.32.9`

## 9.13.6
* Bumped `insights-api` to `18.3.74`

## 9.13.5
* Set CronJob job history limits to 1 successful and 1 failed (overridable per cronjob)

## 9.13.4
* Bumped `insights-api` to `18.3.73`

## 9.13.3
* Bumped `insights-api` to `18.3.72`

## 9.13.2
* Bumped `insights-api` to `18.3.70`

## 9.13.1
* Bumped `insights-api` to `18.3.69`

## 9.13.0
* Bumped `temporal` to `1.6.0`

## 9.12.7
* Bumped `insights-api` to `18.3.68`

## 9.12.6
* Bumped `insights-api` to `18.3.67`

## 9.12.5
* Bumped `insights-api` to `18.3.66`

## 9.12.4
* Soften default KEDA scale-up for temporal workers, so scale-up ramps instead of jumping to max

## 9.12.3
* Bumped `insights-api` to `18.3.65`

## 9.12.2
* Bump dependencies

## 9.12.1
* Bump dependencies

## 9.12.0
* Bump dependencies

## 9.11.2
* Bump dependencies

## 9.11.1
* Bump dependencies

## 9.11.0
* Upgrade temporal dependency from `1.2.0` to `1.4.0`

## 9.10.0
* Replace `api.grpc.ingress.hostname` with `api.grpc.ingress.hosts` to support multiple gRPC Ingress hostnames.

## 9.9.6
* Bump dependencies

## 9.9.5
* Use native gRPC ALB health checks on the gRPC Ingress. HTTP `/readyz` health checks are incompatible with GRPC target groups.

## 9.9.4
* Change `appGroupHealthForReportWorkflowEnabled` default from `false` to `true`
* Set `alb.ingress.kubernetes.io/target-type: ip` on the gRPC Ingress so it works when the API Service is `ClusterIP`.
* Set explicit HTTP health check annotations on the gRPC Ingress (`healthcheck-protocol: HTTP`, `success-codes: "200"`).

## 9.9.3
* Fix gRPC ingress ALB annotation merge order and derive a separate ingress group when the main ingress uses `alb.ingress.kubernetes.io/group.name`.

## 9.9.2
* Bump dependencies

## 9.9.1
* Drop deprecated `networking.k8s.io/v1beta1` Ingress templates; Custom `ingress.extraPaths` must use the v1 backend format.

## 9.9.0
* Add support for enabling the gRPC server in Insights API

## 9.8.3
* Bump dependencies

## 9.8.2
* Bump dependencies

## 9.8.1
* Bump dependencies

## 9.8.0
* Expand `temporalDeploymentDefaults` and temporal worker pod spec (termination grace period, scheduling, image overrides, annotations)

## 9.7.1
* Bump dependencies

## 9.7.0
* Bump `rustfs` chart dependency to 0.8.0 - set `rustfs.secret.allowInsecureDefaults: true` if you want to deploy this version on existing rustfs workload.

## 9.6.1
* Bump chart's `appVersion` to `18.3.51`

## 9.6.0
* **Backward compatible:** Move CloudNativePG operator settings from `postgresql.operator` to top-level `cnpg`. Use `cnpg.install` when provisioning ephemeral Timescale/PostgreSQL. `postgresql.operator` is still honored if set but deprecated.

## 9.5.6
* Ephemeral PostgreSQL and Timescale pre-install Secrets no longer regenerate passwords or TLS CA material on every `helm upgrade` when values are left blank

## 9.5.5
* Support dynamic deployment name for cnpg-operator
* Add `helm.sh/resource-policy: keep` to timescale secrets

## 9.5.4
* Bump `alpine/kubectl` dependency image

## 9.5.3
* Add documentation for breaking change versions

## 9.5.2
* Bump dependencies

## 9.5.1
* Remove unused `keda.query` value from `report-job-worker`

## 9.5.0
* Add `postgresql.auth.secretKeys.migrationPasswordKey` (and Timescale equivalent) so the migration Job can read a dedicated password key when app and migrator credentials share one ExternalSecret-managed Secret. Defaults to `postgresql-password` for separate migration Secrets.

## 9.4.0
* Add optional KEDA `ScaledObject` support for `temporalDeployments`. Requires KEDA in-cluster and `keda.prometheus.serverAddress` when enabled.

## 9.3.2
* Remove `Chart.lock` from `.gitignore`

## 9.3.1
* Increase `delete-org-cluster-worker` default value for `POSTGRES_MAX_OPEN_CONNS` from `2` to `4` 

## 9.3.0
* **Backward compatible:** Add optional PostgreSQL and Timescale role separation without changing default behavior. Existing installs keep `username` / `postgresqlUsername: postgres`, existing app secrets, and a single app/migration login per database — no new Secrets, CNPG `postInitSQL`, or owner-role env vars unless you opt in. New values under `postgresql.auth` and `timescale.auth`: `migrationUsername`, `migrationPassword`, `existingMigrationSecret`, and `ownerRole` for split app/migration logins and optional NOLOGIN schema ownership (`POSTGRES_OWNER_ROLE` / `TIMESCALE_OWNER_ROLE`; requires a migration image with the updated Insights `db/startup.sh` and `pkg/database` owner-role support). CNPG superuser secrets are unchanged.
* **Existing CNPG clusters:** `postInitSQL` and `managed.roles` in the Cluster spec run only at **initial** `initdb` bootstrap. Enabling role split or `ownerRole` on a cluster that already exists requires equivalent manual SQL (or a new cluster / restore). A Helm upgrade alone does not create new roles on an existing database.
* **External secrets:** `postgresql.auth.externalSecret` provisions the application secret only. When `migrationUsername` differs from `username`, provision `existingMigrationSecret` separately (manual Secret, second ExternalSecret, or your secret store).

## 9.2.3
* Add `postgresql.enablePDB` and `timescale.enablePDB` so CloudNativePG PDBs can be disabled for single-instance branch environments.

## 9.2.2
* Suffix ExternalSecret and its target Secret with `-external` so it can coexist with the existing manually-managed Secret. The application still reads from `auth.existingSecret`; the external Secret is provisioned for validation only until you cut over.

## 9.2.1
* Added pre-install for external secret

## 9.2.0
* Switch self-hosted image defaults from Quay (`quay.io/fairwinds/`) to Google Artifact Registry (`us-docker.pkg.dev/fairwinds-ops/insights/`) for `insights-dashboard`, `insights-api`, `insights-db-migration`, and `insights-cronjob`
* Pin `appVersion` to full semver (`18.3.30`) since GCR uses immutable tags — floating tags like `18.3` are only available on Quay

## 9.1.1
* Add optional ExternalSecret for `postgresql.auth.existingSecret` when using external Postgres (`postgresql.ephemeral: false`). Create via `postgresql.auth.externalSecret.create` and configure `data`, `secretStoreRef`, and `refreshInterval`.

## 9.1.0
* Add temporal deployment `report-job-worker` to be able to process worker using temporal

## 9.0.1
* Upgrade `temporalSchedulersJob` to use image `temporalio/admin-tools:1.30.4.1`

## 9.0.0
* **BREAKING (Temporal subchart):** Bumped **`temporal`** from **0.73.2** to **1.2.0**.
* **Migration guide:** [MIGRATION-8-to-9.md](./MIGRATION-8-to-9.md) (from chart 8.x when using bundled Temporal).

## 8.1.4
* Bumped image from `alpine/kubectl:1.35.3` to `alpine/kubectl:1.35.4`

## 8.1.3
* Bumped images for fixing vulnerabilities 

## 8.1.2
* Remove default values for `mcp.service.type` and `mcp.service.port`

## 8.1.1
* Update MCP service configuration

## 8.1.0
* Add optional **Insights MCP server** Deployment (`mcp`, disabled by default)

## 8.0.1
* Mount the self-hosted TLS secret (`selfHostedSecret`) on **Temporal worker** pods at `/var/run/secrets/self-hosted`, matching the API deployment. Workers use the same `env` template (`FAIRWINDS_CERTIFICATE_LOCATION`), so without this mount `current.pem` was missing at runtime.

## 8.0.0
* Add optional `outboxWorker` Deployment with configurable scheduling, resources, and extra volumes.
* **Migration guide:** [MIGRATION-7-to-8.md](./MIGRATION-7-to-8.md) (from chart 7.x).
* **BREAKING:** Ephemeral TimescaleDB is provisioned with **CloudNativePG** (`Cluster` `insights-timescale`), mirroring PostgreSQL. The **`timescaledb-single` subchart is removed** from this chart. Defaults: `timescale.postgresqlHost` is `insights-timescale-rw`, `timescale.service.primary.port` is `5432`. Install the legacy Timescale Helm chart separately if you still need Patroni/`timescaledb-single`. Ephemeral Timescale uses the same auth pattern as PostgreSQL: app credentials in `timescale.auth.existingSecret` (default `fwinsights-timescale`) and superuser in `timescale.auth.existingSuperUserSecret` (default `fwinsights-timescale-superuser`); both Secrets are created by the chart when `timescale.ephemeral` is true unless you point these keys at your own Secrets.
* **Bug fix:** The pre-install Job that applies the PostgreSQL CNPG `Cluster` manifest now sets `superuserSecret.name` to `postgresql.auth.existingSuperUserSecret`. Previously the Job incorrectly reused `postgresql.auth.existingSecret` for the superuser reference (the non-Job `Cluster` template already used `existingSuperUserSecret`). Operators who rely on distinct app vs superuser Secrets should see correct behavior on fresh installs; existing clusters are unchanged unless the `Cluster` is reapplied.

## 7.0.4
* Added flag to app groups score

## 7.0.3
* Update application version to 18.3. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 7.0.2
* Bug fix for rustfs config

## 7.0.1
* Bug fix for rustfs config

## 7.0.0
* **BREAKING:** Removed the bundled object-storage subchart in favor of **[RustFS](https://charts.rustfs.com/)** only. Defaults are `rustfs.install: true` and `reportStorage.strategy: rustfs`. `reportStorage.strategy` must be `rustfs`, `s3`, or `local` (invalid values fail template). Dropped legacy report-storage values tied to the old subchart and the optional S3 batch-delete compat toggle. For providers that need Content-MD5 on batched deletes, set the compatibility env var via `additionalEnvironmentVariables` if your Insights version supports it.

## 6.3.0
* Add optional **[RustFS](https://charts.rustfs.com/)** subchart as an in-cluster **MinIO replacement** for self-hosted installs: set `minio.install: false`, `rustfs.install: true`, and `reportStorage.strategy: rustfs` (or external RustFS via `reportStorage.s3Endpoint` and `reportStorage.s3CredentialsSecret` with `rustfs.install: false`). The chart fails if `reportStorage.strategy` is `rustfs` while `minio.install` is true. Optional create-bucket Job (`rustfs.createBucketJob`); use `helm install|upgrade --wait --wait-for-jobs` if you rely on it.

## 6.2.6
* Removed latest tag

## 6.2.5
* Bumped swagger-ui lib
* Bumped alpine/psql to 18.3

## 6.2.4
* Update insights CI version to 6.2

## 6.2.3
* Include github volume mounts and secrets configuration for temporal deployments by default

## 6.2.2
* Bumped missing kubectl reference to 1.35.2
* Pin MinIO subchart images: server RELEASE.2024-07-10T18-41-49Z.hotfix.2127e0d56, mc client RELEASE.2025-08-13T08-35-41Z (subchart 5.4.0 server default tag not found on quay.io)

## 6.2.1
* Bumped kubectl to 1.35.2
* Bumped alpine/psql to 18.2
* Bumped swaggerapi/swagger-ui to v5.32.0
* Bumped minio to 5.4.0

## 6.2.0
* Bumped Temporal sub-chart to 0.73.2

## 6.1.1
* Bumped CNPG

## 6.1.0
* Add support for `cronjobOptions.additionalEnvVars` and `cronjobs.<name>.additionalEnvVars`

## 6.0.0
* Bumped timescale to pg17.7-ts2.24.0-all

## 5.8.0
* Add `temporalSchedulers` and `temporalSchedulersJob` for codifying Temporal workflow schedules in values. A post-install/post-upgrade Job creates or updates each schedule via the Temporal CLI. Supports cron, calendar, interval, overlapPolicy, workflowId, input, TLS/mTLS, and API key auth.

## 5.7.1
* Move `config.*.js` to the correct path `/static/config.js`

## 5.7.0
* Add `reportjob.additionalEnvVars` for report job-specific environment variable overrides

## 5.6.0
* Fixed migration running before Timescale subchart when `timescale.ephemeral` is true; migration now runs post-install/post-upgrade in that case.
* Added `dbMigration.overrideHook` to control the Helm hook: `""` (default, no override), `none` (no hook, run as normal Job), or comma-separated values (post-install, post-upgrade, pre-install, pre-upgrade).
* Added `init-container` for `migrate-db-job` that tests the database connection before running the migration, this avoids backoffLimit being reached before the database is fully setup

## 5.5.0
* Add support for `ingress.className` (default: `""`)

## 5.4.7
* Remove HubSpot integration (`cronjobs.hubspot`)

## 5.4.6
* Bump insights-agent version to `5.3.0`

## 5.4.5
* Update application version to 18.2. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 5.4.4
* Bump insights-agent version to `5.2.0`

## 5.4.3
* Added `ttlSecondsAfterFinished` to `one-time-migration` and `migrate-db` jobs.

## 5.4.2
* Remove deployments that were moved to temporal workflows (`repo-scan-job` and `automated-pr-job`)

## 5.4.1
* Use the correct service-account on custom RBAC definition for temporal deployments

## 5.4.0
* Adds and enable `github-worker` temporal deployment

## 5.3.1
* Add support for `volumes` and `volumeMounts` on the `temporalDeployments`

## 5.3.0
* Add `additionalEnvVars` on the `api` and defaults for `POSTGRES_MAX_IDLE_CONNS` and `POSTGRES_MAX_OPEN_CONNS`

## 5.2.0
* Remove `cronjobs.alerts-realtime` and `cronjobs.notifications-digest` cronjobs in favor or temporal schedulers approach

## 5.1.0
* Adds and enable `one-time-migration` job to helm hook

## 5.0.3
* Adds and enable `general-worker` temporal deployment

## 5.0.2
* Update application version to 18.1. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 5.0.1
* Update application version to 18.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 5.0.0
* Enable temporal by default
* Add Temporal Workers Deployments options
* Deletes `cluster-deletion` cron job in favor of temporal worker

## 4.1.0
* Add support for `temporal.hostPort` and `temporal.namespace` 

## 4.0.5
* Fixed go 1.25 cache directory

## 4.0.4
* Fix temporal default postgres host

## 4.0.3
* Reverted hook weight

## 4.0.2
* Fixing CloudNativePG operator charts 

## 4.0.1
* Fixing CloudNativePG operator charts 

## 4.0.0
* **BREAKING CHANGE**: Migrated from Bitnami PostgreSQL chart to CloudNativePG operator

## 3.1.8
* Lower Temporal max and maxIdle default connections

## 3.1.7
* Bump Temporal chart to latest and use default log level

## 3.1.6
* Add default temporal namespace for fwinsights

## 3.1.5
* Change kubectl image from bitnami to alpine repository

## 3.1.4
* Add option to require SSO when accessing Admin API

## 3.1.3
* Update Fairwinds Insights API deployment liveness and readiness probes

## 3.1.2
* Update application version to 17.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 3.1.1
* Bumped swagger to the newest version

## 3.1.0
* Bump timescale

## 3.0.1
* Bump insights-agent version to `4.7.0`

## 3.0.0
* Add `temporal` server

## 2.10.6
* revert openapi bump

## 2.10.5
* Bumped openapi to v5.24.1

## 2.10.4
* Adds `utmstack-integration` cronjob.

## 2.10.3
* Added instruction to GKE on admission

## 2.10.2
* Add config to vulns refresher on demand

## 2.10.1
* Update insights-agent to 4.6.0 and insights CI version to 5.9

## 2.10.0
* Adds node and zone topologySpreadConstraints and sets defaults on all deployments

## 2.9.1
* Updated default cronjob for cluster deletion

## 2.9.0
* Adds `refresh-jira-webhooks` cronjob - a exclusive job to refresh jira webhooks from Insights Integrations

## 2.8.2
* Update application version to 16.4. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.8.1
* Updated insights agent target version

## 2.8.0
* Support to Rego V1

## 2.7.0
* Adds `cluster-deletion` cronjob - a exclusive job to hard delete cluster data (s3, timescale and RDS)

## 2.6.0
* Adds `cronjobs.cve-reports-email-sender` cronjob - sends monthly CVE audit log emails to configured users

## 2.5.2
* Updated insights-ci to 5.7

## 2.5.1
* Update application version to 16.3. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.5.0
* Adds `cronjobs.app-groups-cves-statistics` - inserts CVEs statistics by App Group

## 2.4.0
* Adds `cronjobs.sync-action-items-iac-files` definition - this cronjob is responsible for linking action-items and IaC Files

## 2.3.0
* Adds `useReadReplica` to cronjobs to enable `postgresql.readReplica` injection instead of primary database

## 2.2.7
* Update application version to 16.2. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.2.6
* bumped insights agent chart target version

## 2.2.5
* upgrade bitnami postgres chart dependency and postgres-partman version

## 2.2.4
* bumped insights plugins target version

## 2.2.3
* Update application version to 16.1. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.2.2
* `rbac.serviceAccount.annotations` are now applied to all Insights related service-accounts
* fix `serviceAccountName` on Insights cronjobs templates

## 2.2.1
* Update application version to 16.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.2.0
* Add `cronjobs.image-vulns-refresh` support

## 2.1.4
* Update application version to 15.6. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.1.3
* Update agent version to 4.x

## 2.1.2
* Update agent version to 3.x

## 2.1.1
* Update application version to 15.5. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.1.0
* Updated cronjob close-tickets to update-tickets

## 2.0.4
* Update application version to 15.4. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.0.3
* Update application version to 15.3. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.0.2
* Update application version to 15.2. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 2.0.1
* Bumped CI plugin to 5.4

## 2.0.0
* Bumped postgres charts to 14.0.5

## 1.0.11
* Update application version to 15.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 1.0.10
* Add `cronjobs.move-health-scores-to-ts` support

## 1.0.9
* Update application version to 14.13. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 1.0.8
* Update application version to 14.12. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 1.0.7
* Update `repoScanJob.insightsCIVersion` to `5.3` which provides a better best-effort on scanning 

## 1.0.6
* Update application version to 14.11. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 1.0.5
* Trigger rebuild with new timescale subchart

## 1.0.4
* Update timescale subchart. Timescale version is the same, but some changes were made to the chart.

## 1.0.3
* Update application version to 14.10. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 1.0.2
* Update application version to 14.9. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 1.0.1
* Fix for multiple CronJobs

## 1.0.0
* Refactor logic for creating and modifying CronJobs

## 0.21.8
* Allow additional chars in the URL prefix

## 0.21.7
* Update application version to 14.7. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.21.6
* Update application version to 14.6. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.21.5
* Update application version to 14.5. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.21.4
* Update application version to 14.4. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)
## 0.21.3
* Refine liveness and readiness probes to make them more robust

## 0.21.2
* Update application version to 14.3. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.21.1
* Update application version to 14.2. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.21.0
* Add `terminationGracePeriodSeconds` to insights report job deployment spec

## 0.20.0
* Add `slackChannelsLocalRefresherCronjob` to `stable/fairwinds-insights`.

## 0.19.8
* Update application version to 14.1. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.19.7
* Update application version to 14.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.19.6
* Update application version to 13.13. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.19.5
* Updated self hosted agent version to 2.24

## 0.19.4
* Update application version to 13.12. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.19.3
* Update application version to 13.11. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.19.2
* Update application version to 13.10. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.19.1
* Fixed Action Items Statistics schedule

## 0.19.0
* Added job for Action Items Statistics

## 0.18.15
* Update application version to 13.9. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.14
* Update application version to 13.8. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.13
* Update application version to 13.7. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.12
* Update application version to 13.6. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.11
* Updated postgres with partman

## 0.18.10
* Update application version to 13.5. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.9
* Update application version to 13.4. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.8
* Updated self hosted agent version to 2.23

## 0.18.7
* Start testing on 1.26 and 1.27

## 0.18.6
* Update application version to 13.3. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.5
* Set kubeVersion in chart manifest

## 0.18.4
* Update application version to 13.2. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.3
* Update application version to 13.1. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.2
* Update application version to 13.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.18.1
* Updated self hosted agent version to 2.21

## 0.18.0
* Bump minio subchart to 5.0.10

## 0.17.3
* Bumped Timescale charts to 0.30.1

## 0.17.2
* Update application version to 12.17. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.17.1
* Update application version to 12.16. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.17.0
* Add support for read replica to hubspot cronjob

## 0.16.0
* Removed old metrics jobs

## 0.15.2
* Update application version to 12.15. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.15.1
* Update application version to 12.14. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.15.0
* Add postMigrate option for the database

## 0.14.0
* Update `repoScanJob.insightsCIVersion` to `5.1` which will add new polaris findings 

## 0.13.0
* Added cloud costs update cron job

## 0.12.26
* Update application version to 12.13. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.25
* Updated self hosted agent version to 2.19

## 0.12.24
* Update application version to 12.12. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.23
* Update application version to 12.11. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.22
* Patch bump for charts CI update

## 0.12.21
* Update application version to 12.10. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.20
* Update application version to 12.9. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.19
* Update application version to 12.8. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.18
* Updated self hosted agent version to 2.17

## 0.12.17
* Update application version to 12.7. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.16
* Update application version to 12.6. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.15
* Update application version to 12.5. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.14
* Update application version to 12.4. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.13
* Update application version to 12.3. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.12
* Update application version to 12.2. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.11
* Update application version to 12.1. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.10
* Update application version to 12.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.9
* Update application version to 11.13. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.8
* Update application version to 11.12. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.7
* Update application version to 11.11. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.6
* Update application version to 11.10. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.5
* Update application version to 11.9. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.4
* Enable `automatedPullRequestJob` by default and update `repoScanJob.insightsCIVersion` to `5.0` which contains manifests `filename` fix 

## 0.12.3
* Update application version to 11.8. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.12.2
* Adds `CRON_JOB_IMAGE_REPOSITORY` to `stable/fairwinds-insights` deployments environment variables

## 0.12.1
* Fix service-account ref. for automated-pr-jobs deployment

## 0.12.0
* Add `automatedPullRequestJob` support to `stable/fairwinds-insights`.

## 0.11.0
* Change default timescale options to better support the default installation

## 0.10.2
* Update application version to 11.7. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.10.1
* Updated self hosted agent version to 2.10

## 0.10.0
* Add `actionItemsFiltersRefresherCronJob` to `stable/fairwinds-insights`.

## 0.9.12
* Update application version to 11.6. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.11
* Update testing versions

## 0.9.10
* Update application version to 11.5. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.9
* Update application version to 11.4. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.8
* Update application version to 11.3. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.7
* Bump CI to 4.2, for auto-scan.

## 0.9.6
* Update application version to 11.2. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.5
* Fixed Timescale pod and service name

## 0.9.4
* Bumped Timescale charts to 0.30.0

## 0.9.3
* Update application version to 11.1. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.2
* Update application version to 11.0. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.1
* Update application version to 10.12. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.9.0
* BREAKING: Upgrading minio to new charts

## 0.8.1
* Bug fix for timescale secret

## 0.8.0
* BREAKING: Bumping postgres to bitnami chart 12.1.6, and postgres version 14. See README for changes to `postgresql` Helm values, or view the [full options](https://github.com/bitnami/charts/tree/main/bitnami/postgresql) in the downstream chart.

## 0.7.11
* Update application version to 10.10. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.7.10
* Update default version of Insights Agent to 2.9.4

## 0.7.9
* Update application version to 10.9. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.7.8
* Add resource limits for overprovisioning deployment

## 0.7.7
* Add secrets RBAC capabilities (get/create/delete) to repo-scan-job service-account

## 0.7.6
* Update application version to 10.8. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.7.5
* Disable weekly digest emails

## 0.7.4
* Update application version to 10.7. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.7.3
* Update application version to 10.6. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.7.2
* Added PDB to Timescale DB

## 0.7.1
* Update application version to 10.5. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.7.0
* Update timescale subchart

## 0.6.24
* Update application version to 10.4. [See the release notes for more details](https://insights.docs.fairwinds.com/release-notes)

## 0.6.23
* Bumped cpu and memory for recommendations job

## 0.6.22
* Introduce CHANGELOG
