# Vendored charts

Both charts are the OpenShell project's (a CNCF project; copyright NVIDIA), Apache-2.0
(`third_party/OpenShell-LICENSE`), copied by `make vendor` (`hack/vendor-charts.sh`) from
OpenShell **v0.1.10**:

| Directory | Source |
|---|---|
| `openshell/` | `oci://quay.io/ai-openshell/charts/openshell:0.1.10`, digest `sha256:b6f9327acd42c9f4628628c76c33b4264b5b7445c34eaaf57b9256b5e0c1fa5f` |
| `openshell-workspace/` | `oci://quay.io/ai-openshell/charts/openshell-workspace:0.1.10`, digest `sha256:5dcb290ad9f771aa19da7e61ba3cdc8f06bcfd76c6a33b7e64f3ee505bbfd8e8` (README and tests left out) |

Until 0.1.8 the gateway chart was `oci://ghcr.io/nvidia/openshell/helm-chart` and the workspace
chart came from the release tag; 0.1.10 renamed the chart to `openshell` and moved both to Quay.

No template is changed. Only these default values are, by `hack/vendor-charts.sh`:

1. `openshell/values.yaml` `server.telemetryEnabled`: `true` → `false`. OpenShell's anonymous
   telemetry is off unless the `OpenShell` resource turns it on.
2. `openshell/values.yaml` `gateway.image.digest`, `supervisor.image.digest`,
   `sandboxRuntime.image.digest`, `sandbox.image.digest`: empty → the digests of the v0.1.10
   images in `quay.io/ai-openshell` (and of `nvcr.io/nvidia/base/ubuntu:24.04` for the default
   sandbox image). The chart prefers a digest to a tag, so the images are exactly the ones
   tested, and a mirror needs only `global.image.registry`.
3. `openshell-workspace/Chart.yaml`: no change. Since 0.1.10 the published chart carries the
   release's `version` and `appVersion` (the script checks; before, it set them from `0.0.0`).

4. `openshell-openshift/` is a generated copy of `openshell/` for OpenShift
   (`watches-openshift.yaml`). Its `values.yaml` drops the pinned pod IDs exactly where upstream's
   `ci/values-openshift-scc.yaml` overlay nulls them — `podSecurityContext.fsGroup`,
   `securityContext.runAsUser`, `supervisor.podSecurityContext.{runAsUser,runAsGroup,fsGroup}` —
   so the restricted-v2 SCC assigns the namespace's range. A copy rather than a value override,
   because helm-operator's `overrideValues` cannot delete a value (`"null"` arrives as a string).
   Templates are identical to `openshell/`.
5. `openshell/Chart.yaml` `name`: `openshell` → `helm-chart`, the name 0.1.8 and earlier used.
   helm-operator will not upgrade a release whose chart name changed ("duplicate release name:
   found existing release with name "openshell" for chart "helm-chart""), so without this every
   `OpenShell` installed by operator 0.1.0–0.1.2 stops reconciling after the upgrade
   (`make upgrade-e2e` caught it). Resource names come from `nameOverride: openshell`, so only
   the `helm.sh/chart` label sees the chart name.
