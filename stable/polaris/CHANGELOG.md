# Changelog

All notable changes to this Helm chart will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this chart adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## 6.0.3
* Use `webhook.mutatingConfigurationAnnotations` on the mutating webhook configuration. It got `webhook.validatingConfigurationAnnotations` before.

## 6.0.2
* Update Polaris to 10.2.9.

## 6.0.1
* Update Polaris to 10.2.4.

## 6.0.0
* **Breaking:** Default container image is now `us-docker.pkg.dev/fairwinds-ops/oss/polaris`; `quay.io/fairwinds/polaris` is deprecated upstream as of Polaris [v10.2.0](https://github.com/FairwindsOps/polaris/releases/tag/v10.2.0). Set `image.repository` (and `image.tag` if needed) to remain on Quay while you migrate.
* Update Polaris to 10.2.0.
* Add support for `appVersion` be written with or without a leading `v` when `image.tag` is unset.

## 5.17.0
* Removed the switch for networking apiVersion and default to networking/v1

## 5.16.0
* Added default PDBs for both the webhook and the dashboard

## 5.15.0

* Support `string` type of `config` value

## 5.13.0
* Update Polaris to 8.5.0

## 5.11.1
* set kubeVersion in the chart manifest

## 5.9.0
* Update Polaris version to 8.0

## 5.8.2
* Fix webhook annotations reference

## 5.8.1
* Fix cert manager apiVersion override

## 5.7.6
* Patch bump for updating charts CI
## 5.7.4
Added addition exemptions
* https://github.com/FairwindsOps/charts/issues/1059

## 5.5.1
### Added
RBAC permission to get and list ClusterRoles, ClusterRoleBindings, Roles, and RoleBindings. These permissions are required by new RBAC related checks:
* https://github.com/FairwindsOps/polaris/pull/820
* https://github.com/FairwindsOps/polaris/pull/823

## 5.5.0
### Added
Refactor container securityContext into `values.yaml` for added flexibility (i.e seccomp profiles).

## 4.2.1

### Added
Support `ingressClassName` in Ingress object.

## 1.0.0
Updated to Polaris 1.0.

In addition to changes needed for Polaris 1.0, there are some chart changes:
* RBAC has been simplified to remove duplication
* `config` now uses the built-in Polaris config by default
* `ingress` is now attached to the dashboard values
* only a single `image` is specified for the entire chart

## 0.6.0

### Fixed

* The validating webhook pod no longer crashes when using  a Helm release name other than _polaris_ ([Polaris issue #211](https://github.com/FairwindsOps/polaris/issues/211)) Note that upgrading the Helm release will return the error:

   ```
   UPGRADE FAILED
   Error: kind Secret with the name "polaris-webhook" already exists in the cluster and wasn't defined in the previous release. Before upgrading, please either delete the resource from the cluster or remove it from the chart
   ```
Delete the _polaris-webhook_ secret from the namespace where Polaris is installed, and the Helm upgrade will succeed. When the Polaris webhook pod restarts it will populate the _polaris-webhook_ secret.
* The Polaris dashboard and webhook pods now restart when the ConfigMap has been changed.

### Changed

* The Secret used by the Polaris webhook is now named _polaris-webhook_ instead of using the Helm release name. This has been done to match the static secret name that the Polaris webhook pod populates.

### Added

* This changelog has been added to help track updates to this Helm chart.
