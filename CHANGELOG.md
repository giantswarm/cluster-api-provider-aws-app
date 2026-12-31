# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.45.3] - 2026-12-31

### Changed

- This release aggregates all changes from release candidate 2.45.3-rc.1.

### Fixed

- Request assumed-role sessions of at least 30 minutes and renew them 20 minutes before they expire. The token in the kubeconfig of EKS clusters could stop working early, which led to `Unauthorized` errors.

## [2.45.3-rc.1] - 2026-12-31

### Fixed

- Request assumed-role sessions of at least 30 minutes and renew them 20 minutes before they expire. The token in the kubeconfig of EKS clusters could stop working early, which led to `Unauthorized` errors.

## [2.45.2] - 2026-12-22

### Fixed

- EKS: Don't update access entries that aren't `STANDARD`. EKS rejects that, so CAPA failed to reconcile clusters with an `EC2_LINUX` entry in their spec.
- EKS: Adopt existing access entries listed in the spec, like the one EKS creates for the cluster creator. CAPA failed to reconcile clusters with such an entry.
- EKS: Don't block for 30 minutes after changing the authentication mode. The kubeconfig's token expired in the meantime.

## [2.45.1] - 2026-12-22

### Fixed

- EKS: Cherry-pick fix: stop deleting and recreating access entries without a username on every reconcile.

## [2.45.0] - 2026-12-09

### Added

- EKS: support multiple OIDC identity providers

## [2.44.0] - 2026-12-02

### Changed

- Upgrade to CAPA v2.13.1 + fork changes

### Fixed

- Cherry-pick fix: awsmachinetemplate: use cluster-scoped credentials for ec2 clients

### Removed

- Remove ROSA CRDs, RBAC rules, and webhooks from the chart. We don't support it and installing fewer CRDs leads to reduced memory usage of the Kubernetes API server.

## [2.43.2] - 2026-11-16

### Fixed

- Stop defaulting `spec.ignition` on AWSMachines when generating Ignition user data.

## [2.43.1] - 2026-11-05

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Fix wrong use of object kind in update predicates, leading to reconciliation when it could be skipped
- Persist the AWSMachine ProviderID immediately after EC2 instance creation to prevent duplicate instances.
- CRD install job runs `kubectl` directly, as the `giantswarm/kubectl` image no longer ships a shell.

## [2.43.0] - 2026-07-30

### Removed

- Remove the watch filter label. It had been used for distinguishing controlled objects of vintage vs. CAPI clusters.

## [2.42.0] - 2026-05-04

### Fixed

- Temporarily rip out dynamic host allocation validation code on Create since the upstream code still fails on creation of new AWSMachine objects from a template

## [2.41.0] - 2026-05-04

### Fixed

- Only apply new or changed tags to EC2 and EKS objects

## [2.40.0] - 2026-04-27

### Changed

- Bump CAPI to v1.12.2, k8s to v1.34 and controller-runtime to v0.22.5 (backport of not yet merged upstream PR; needed for Kubernetes v1.35 support)
- Switch to upstream fix for bug in "Changed dedicated host validation logic to require tenancy = host"

## [2.39.1] - 2026-04-22

### Fixed

- Revert "Changed dedicated host validation logic to require tenancy = host" (bug that was introduced upstream and hinders reconciliation)

## [2.39.0] - 2026-04-22

### Changed

- Upgrade to CAPA v2.11.0 + fork changes

## [2.38.0] - 2026-04-20

### Fixed

- Fix GC not covering all resources by using API response paging
- Ignore release drift while deleting MachinePool and AWSMachinePool [giantswarm/cluster-api-provider-aws#652](https://github.com/giantswarm/cluster-api-provider-aws/pull/652)

## [2.37.0] - 2026-04-08

### Fixed

- Fix AWS SDK request metrics not being captured

### Removed

- Removed `PodSecurityPolicy`.
- Removed `global.podSecurityStandards.enforced` helm value.
- Removed `push-to-app-collection` job from CircleCI config.

## [2.36.0] - 2026-01-15

### Changed

- Upgrade to CAPA v2.10.0 + fork changes

## [2.35.1] - 2025-12-09

### Fixed

- Fix use of non-existing field `Job.spec.template.spec.securityContext.readOnlyRootFilesystem` (only containers have that field)

## [2.35.0] - 2025-12-02

### Changed

- Bump CAPA version to `v2.9.2-gs-*`. This bumps CAPA to `v2.9.2` and applies the customizations we already had in our fork.
  - On top: fix constant instance refreshes for AWSMachinePool by considering SSHKeyName nil and empty string the same. This was a bug introduced with CAPA v2.9.x, so it did not affect older versions of this app.

### Fixed

- Fix constant re-applying of tags if `AWSMachine.metadata.annotations` is nil. This applied to reconciliation of machine pool machines.

## [2.34.1] - 2025-11-27

### Fixed

- Fix constant re-applying of tags if `.metadata.annotations` is nil. This would likely apply to AWSMachinePool `AWSMachine` objects as they initially get created without any annotations. The fix means a strong reduction of unnecessary AWS requests, avoiding a full and slow work queue of the reconciler.

## [2.34.0] - 2025-11-21

### Changed

- Bump CAPA version to `v2.8.4-gs-*`. This bumps CAPA to `v2.8.4` and applies the customizations we already had in our fork.

## [2.33.5] - 2025-11-04

### Fixed

- Add update permission for `AWSManagedControlPlanes` finalizers as needed by `OwnerReferencesPermissionEnforcement` for setting `BlockOwnerDeletion: true` on EKS kubeconfig Secrets

## [2.33.4] - 2025-10-21

### Fixed

- Add update permission for `AWSMachinePool` finalizers as needed by `OwnerReferencesPermissionEnforcement` for setting `BlockOwnerDeletion: true` on AWSMachinePool Machines

## [2.33.3] - 2025-09-17

### Added

- Giant Swarm specific, temporary hack: allow fine-grained control which workload clusters get reconciled with the MachinePool Machines feature

## [2.33.2] - 2025-09-10

### Fixed

- Fix cluster upgrade version skew: https://github.com/giantswarm/cluster-api-provider-aws/pull/631

## [2.33.1] - 2025-08-07

### Fixed

- Only try to delete AWSMachine bootstrap data for non-machine pool machines

## [2.33.0] - 2025-07-31

### Added

- Add AWSMachines to back the EC2 instances in AWSMachinePools and AWSManagedMachinePools, add feature gate for this feature (defaults to off)

### Changed

- Remove unused values

## [2.32.0] - 2025-07-15

### Changed

- Drop dummy `caBundle` field to support Kubernetes 1.31

## [2.31.0] - 2025-06-23

### Added

- Check control plane version skew before creating new launch template version.

## [2.30.2] - 2025-05-29

### Added

- Configure renovate

## [2.30.1] - 2025-05-26

### Fixed

- Launchtemplate needs to be updated if spot options are changed.

## [2.30.0] - 2025-05-15

### Fixed

- Wire logger into machine scope.
- Avoid reconciling AWSMachinePools when only the status field has changed.
- Don't overwrite subnet spec tags with AWS tags.

## [2.29.0] - 2025-02-20

### Changed

- Add karpenter IAM Roles to the S3 bucket policy so that karpenter nodes can read userdata.

## [2.28.0] - 2025-01-30

### Added

- Support additional security group ingress rules for all nodes.

### Fixed

- Only manage security groups for ENIs tagged by CAPA.

## [2.27.0] - 2025-01-21

### Fixed

- Tags defined in subnet spec should be applied to the subnet resource on AWS.

## [2.26.0] - 2024-12-05

### Added

- Support EC2 lifecycle hooks for machine pools

### Changed

- Build: ensure using the correct variant of yq

## [2.25.0] - 2024-11-15

### Changed

- Bump CAPA version `v2.7.1-gs-*`. This bumps CAPA to `v2.7.1` and applies the customizations we already had in our fork.

### Fixed

- Filter out AWS internal tags from subnet tags

## [2.24.0] - 2024-10-17

### Added

- Expose the `maxHealthyPercentage` property to allow setting the maximum percentage of healthy machines in the Auto Scaling Group during upgrades.

## [2.23.0] - 2024-09-16

### Changed

- Bump CAPA version v2.5.2-gs-11cb106a4. This bumps CAPA to `v2.5.2` and applies the customizations we already had in our fork.

## [2.22.0] - 2024-09-02

### Changed

- Bump CAPA version v2.4.2-gs-70b4664c1. This bumps CAPA to `v2.4.2` and apply the customizations we already had in our fork.

## [2.21.0] - 2024-07-24

### Changed

- Reduce sync-period to 2 minutes to improve scale-up taint removal.

## [2.20.0] - 2024-07-16

### Changed

- Cancel instance refresh on any relevant change to ASG instead of blocking until previous one is finished (which may have led to failing nodes due to outdated join token)
- Try deleting machine pool user data file from S3 when pruning an old launch template version

## [2.19.1] - 2024-06-25

### Fixed

- Fix for the new feature of writing user data to S3 bucket for `AWSMachinePool`: on cluster deletion, delete machine pool user data files that did not get deleted yet by the S3 bucket lifecycle policy. Otherwise, CAPA would have left the S3 bucket behind on deletion since it was not empty.

## [2.19.0] - 2024-06-06

### Added

- Support for writing user data to S3 bucket for `AWSMachinePool`

## [2.18.1] - 2024-05-24

### Changed

- Make ServiceMonitor optional through `serviceMonitor.enabled` helm value (useful in mc-bootstrap).

## [2.18.0] - 2024-05-02

### Added

- Support adding custom secondary VPC CIDR blocks in `AWSCluster` (backport)

## [2.17.0] - 2024-04-25

### Added

- Bump CAPA version v2.3.0-gs-16d1f6ed4. Introduces the `NonRootVolumes` field to AWSMachinePools and AWSManagedMachinePools.

## [2.16.0] - 2024-04-17

### Fixed

- Bump CAPA version v2.3.0-gs-784b17920. This fixes controller not adding ID to secondary subnet when updating AWSCluster.

### Changed

- Add toleration for `node.cluster.x-k8s.io/uninitialized` taint.
- Remove toleration for old `node-role.kubernetes.io/master` taint.

## [2.15.2] - 2024-04-02

### Fixed

- Fix CRD installation job's settings so it can get admitted by Kyverno policies

## [2.15.1] - 2024-04-02

### Added

- Add ServiceMonitor for monitoring.

### Changed

- Change container image registry values name to use values from `config` repo.

## [2.15.0] - 2024-02-20

### Changed

- Bump version to `v2.3.0-gs-e9c5ab62c`. This version prevents EKS nodes from landing in the CNI subnets.

## [2.14.0] - 2024-02-07

### Changed

- Use `app-build-suite` to build the app
- Bump version to `v2.3.0-gs-3e18e8bef`. This version adds the `DefaultInstanceWarmup` field to AWSMachinePools.

## [2.13.0] - 2024-01-23

### Changed

- Backport feature: expose new field to secure VPC default security group)[https://github.com/kubernetes-sigs/cluster-api-provider-aws/pull/4707].

## [2.12.0] - 2024-01-18

### Changed

- Delete aws-node resources even when they have `Helm` labels when `AWSManagedControlPlane.spec.VpcCni.disabled` is set to `true`.

## [2.11.0] - 2024-01-15

### Changed

- Update CRDs to make the subnet `id` field required again

## [2.10.1] - 2024-01-10

### Changed

- Switch to image hosted on gsoci.azurecr.io

## [2.10.0] - 2024-01-10

### Changed

- Backported fixes and features for CAPA v2.3.x
  - Use go 1.21.5, fix kubectl version detection after `--short` parameter was removed
  - Make VPC creation idempotent to avoid indefinite creation of new VPCs if storage of the ID fails
  - Log full ARN in GC error messages
  - Fix deregistering of deleted CAPI Machines
  - ASG: do not set desired value for machinepool which have externally managed replicas

## [2.9.0] - 2023-12-21

### Changed

- Backported fixes and features for CAPA v2.3.x
  - Enable transit encryption to S3 bucket
  - Trigger machine pool instance refresh (node rollout) if bootstrap config reference changes
  - Skip instance refresh attempt if ASG does not yet exist

## [2.8.1] - 2023-12-14

### Fixed

- Revert CRDs upgrade since CAPA creates unlimited VPCs for EKS clusters because the subnet `id` field cannot be set ([bug](https://github.com/giantswarm/roadmap/issues/3048))

## [2.8.0] - 2023-12-13

### Changed

- Upgrade CAPA CRDs to v2.3.0 including required subnet `id` field

## [2.7.1] - 2023-12-07

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.

## [2.7.0] - 2023-11-30

### Changed

- Upgrade CAPA to v2.3.0 but comment out CRD upgrade so existing clusters reconcile fine without having the newly-required subnet `id` field yet

## [2.6.1] - 2023-11-13

### Added

- Bump to CAPA version with the backported feature "Use `AdditionalTags` for S3 buckets"

## [2.6.0] - 2023-11-08

### Added

- Add `global.podSecurityStandards.enforced` value for PSS migration.
- Bump to CAPA version with the backported feature "Tag S3 bucket as owned by cluster"

## [2.5.0] - 2023-10-09

### Changed

- Upgraded to CAPA v2.2.4.

## [2.4.0] - 2023-09-19

### Added

- Add network policies (`CiliumNetworkPolicy` objects depend on `ciliumNetworkPolicy.enabled`)

### Changed

- Upgrade to cluster-api-provider-aws v2.2.1
- Switch to using Giant Swarm cluster-api-provider-aws fork's GitHub releases to make things consistent with the cluster-api fork

## [2.3.0] - 2023-07-14

### Fixed

- Add necessary values for PSS policy warnings

### Added

- Add common labels to pods so that Hubble shows the app name

## [2.2.0] - 2023-04-19

### Changed

- Change default registry in Helm chart from quay.io to docker.io.

## [2.1.0] - 2023-03-31

### Added

- Enabled Flatcar ignition bootstrap feature gate.

## [2.0.2] - 2023-03-22

### Added

- Added `node-role.kubernetes.io/control-plane` to crd install jobs toleration

## [2.0.1] - 2023-03-17

### Added

- Add psp and seccomp profile.

## [2.0.0] - 2023-03-02

### Changed

- Change `kubectl` image source to `giantswarm/kubectl`
- Bump `kubectl` version to `v1.24.10`
- Upgrade image and CRDs to a version newer than v2.0.2 (still including our `LoadBalancerReadyCondition` patch)

## [1.9.2] - 2023-01-19

### Changed

- Set Helm chart ownership to team hydra.
- Bumped controller to latest changes from upstream `release-1.5` branch

## [1.9.1] - 2022-11-30

### Changed

- Generation of Helm chart will fail if we get a 404 from Github.

### Fixed

- Re-generate helm chart after adading feature gate.

## [1.9.0] - 2022-11-30

### Changed

- Enabled external resource gc feature gate.

## [1.8.3] - 2022-11-22

## Fixed

- Switched to using fork-built image for `v1.5.2`. The fork contains a fix setting the LoadBalancerReadyCondition to Deleted

## [1.8.2] - 2022-11-21

### Fixed

- Switched to using upstream-built image for `v1.5.2`

## [1.8.1] - 2022-11-11

### Changed

- Upgraded image used to `v1.5.2-gs` (fork until upstream `1.5.2` release is available)

## [1.8.0] - 2022-11-03

### Added

- Add clusterctl labels to CRDs to support `clusterctl move`.

## [1.7.0] - 2022-10-18

### Changed

- Don't delete crd-install job when the `Job` fails so that we can inspect what happened.

## [1.6.0] - 2022-10-04

### Changed

- `PodSecurityPolicy` are removed on newer k8s versions, so only apply it in the `crd-install` job if object is registered in the k8s API.

## [1.5.0] - 2022-08-11

### Changed

- Bumped to cluster-api-provider-aws v1.5.0

## [1.2.3] - 2022-08-06

### Removed

- Remove ssh SSO public key value from the repository as its no longer used.

## [1.2.2] - 2022-08-05

## [1.2.1] - 2022-07-07

### Added

- Add VerticalPodAutoscaler CR.
- Value to set image registry domain

### Fixed

- Fix CRD path on `make` target.

## [1.2.0] - 2022-03-09

### Added

- Installing CRDs via crd-install job.
- Generating all manifests with kustomize by using upstream manifests a base and applying custom overlays.

### Removed

- Push to aws-app-collection.

## [0.6.8-gs10-crd] - 2021-11-24

## [0.6.8-gs10] - 2021-11-24

### Fixed

- Fix selector labels for EKS webhook.

## [0.6.8-gs9] - 2021-11-24

### Fixed

- Fix match labels to be unique for all deployments and services.

## [0.6.8-gs8] - 2021-10-11

## [0.6.8-gs7] - 2021-10-11

## [0.6.8-gs6] - 2021-10-11

### Changed

- Fix chart uniqueness.
- Enable EKS in CAPA webhook

## [0.6.8-gs5] - 2021-09-09

### Changed

- Fix labels for all deployment and services.

## [0.6.8-gs4] - 2021-09-02

### Changed

- Moving helm templating to new config management.

## [0.6.8-gs3] - 2021-08-31

### Changed

- Deactivate eks flag only for core aws webhook

## [0.6.8-gs2] - 2021-08-25

### Changed

- Activated eks feature flags

## [0.6.8-gs1] - 2021-08-02

- Updated CAPA to v0.6.8.

## [0.6.6-gs2] - 2021-07-28

### Added

- Add secret to store ssh sso public key for later use.

## [0.6.6-gs1] - 2021-06-25

### Changed

- Updated CAPA to version to 0.6.6

### Removed

- Remove kube-rbac-proxy for the metrics endpoint.

## [0.6.5-gs3] - 2021-05-27

### Changed

- Changed watch-filter value to `capi`.

## [0.6.5-gs2] - 2021-05-24

## [0.6.5-gs1] - 2021-05-12

## [0.0.1] - 2021-03-18

[Unreleased]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.45.3...HEAD
[2.45.3]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.45.3-rc.1...v2.45.3
[2.45.3-rc.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.45.2...v2.45.3-rc.1
[2.45.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.45.1...v2.45.2
[2.45.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.45.0...v2.45.1
[2.45.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.44.0...v2.45.0
[2.44.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.43.2...v2.44.0
[2.43.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.43.1...v2.43.2
[2.43.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.43.0...v2.43.1
[2.43.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.42.0...v2.43.0
[2.42.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.41.0...v2.42.0
[2.41.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.40.0...v2.41.0
[2.40.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.39.1...v2.40.0
[2.39.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.39.0...v2.39.1
[2.39.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.38.0...v2.39.0
[2.38.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.37.0...v2.38.0
[2.37.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.36.0...v2.37.0
[2.36.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.35.1...v2.36.0
[2.35.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.35.0...v2.35.1
[2.35.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.34.1...v2.35.0
[2.34.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.34.0...v2.34.1
[2.34.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.33.5...v2.34.0
[2.33.5]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.33.4...v2.33.5
[2.33.4]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.33.3...v2.33.4
[2.33.3]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.33.2...v2.33.3
[2.33.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.33.1...v2.33.2
[2.33.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.33.0...v2.33.1
[2.33.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.32.0...v2.33.0
[2.32.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.31.0...v2.32.0
[2.31.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.30.2...v2.31.0
[2.30.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.30.1...v2.30.2
[2.30.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.30.0...v2.30.1
[2.30.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.29.0...v2.30.0
[2.29.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.28.0...v2.29.0
[2.28.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.27.0...v2.28.0
[2.27.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.26.0...v2.27.0
[2.26.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.25.0...v2.26.0
[2.25.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.24.0...v2.25.0
[2.24.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.23.0...v2.24.0
[2.23.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.22.0...v2.23.0
[2.22.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.21.0...v2.22.0
[2.21.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.20.0...v2.21.0
[2.20.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.19.1...v2.20.0
[2.19.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.19.0...v2.19.1
[2.19.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.18.1...v2.19.0
[2.18.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.18.0...v2.18.1
[2.18.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.17.0...v2.18.0
[2.17.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.16.0...v2.17.0
[2.16.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.15.2...v2.16.0
[2.15.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.15.1...v2.15.2
[2.15.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.15.0...v2.15.1
[2.15.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.14.0...v2.15.0
[2.14.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.13.0...v2.14.0
[2.13.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.12.0...v2.13.0
[2.12.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.11.0...v2.12.0
[2.11.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.10.1...v2.11.0
[2.10.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.10.0...v2.10.1
[2.10.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.9.0...v2.10.0
[2.9.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.8.1...v2.9.0
[2.8.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.8.0...v2.8.1
[2.8.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.7.1...v2.8.0
[2.7.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.7.0...v2.7.1
[2.7.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.6.1...v2.7.0
[2.6.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.9.2...v2.0.0
[1.9.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.8.3...v1.9.0
[1.8.3]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.2.3...v1.5.0
[1.2.3]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs10...v1.2.0
[0.6.8-gs10-crd]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs10...v0.6.8-gs10-crd
[0.6.8-gs10]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs9...v0.6.8-gs10
[0.6.8-gs9]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs8...v0.6.8-gs9
[0.6.8-gs8]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs7...v0.6.8-gs8
[0.6.8-gs7]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs6...v0.6.8-gs7
[0.6.8-gs6]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs5...v0.6.8-gs6
[0.6.8-gs5]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs4...v0.6.8-gs5
[0.6.8-gs4]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs3...v0.6.8-gs4
[0.6.8-gs3]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs2...v0.6.8-gs3
[0.6.8-gs2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.8-gs1...v0.6.8-gs2
[0.6.8-gs1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.6-gs2...v0.6.8-gs1
[0.6.6-gs2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.9-gs1...v0.6.6-gs2
[0.6.5-gs3]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.5-gs2...v0.6.5-gs3
[0.6.5-gs2]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.6.5-gs1...v0.6.5-gs2
[0.6.5-gs1]: https://github.com/giantswarm/cluster-api-provider-aws-app/compare/v0.0.1...v0.6.5-gs1
[0.0.1]: https://github.com/giantswarm/cluster-api-provider-aws-app/releases/tag/v0.0.1
