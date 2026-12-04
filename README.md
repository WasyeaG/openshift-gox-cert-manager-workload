# Cert Manager Workload

This repository demonstrates how the reusable GOX GitOps
architecture supports OpenShift operator installations.

Cert Manager is installed through standard OpenShift Operator
Lifecycle Manager (OLM) resources rendered by Helm and
reconciled by Argo CD.

## Repository Structure

```text
.github/workflows/
├── pr-cd.yaml
└── push-cd.yaml

applicationset/
├── values-common.yaml
├── values-sbx.yaml
├── values-stg.yaml
└── values-prd.yaml

charts/
└── cert-manager/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── namespace.yaml
        ├── operatorgroup.yaml
        └── subscription.yaml

README.md
```

## Operator Configuration

| Parameter | Default |
|---|---|
| Namespace | cert-manager-operator |
| Subscription | openshift-cert-manager-operator |
| Package | openshift-cert-manager-operator |
| Channel | stable-v1 |
| Catalog source | redhat-operators |
| Catalog namespace | openshift-marketplace |
| Install plan approval | Automatic |

Operator configuration is parameterized through
`charts/cert-manager/values.yaml`.

## Operator Installation Model

```text
Helm chart
    |
    v
Namespace + OperatorGroup + Subscription
    |
    v
Operator Lifecycle Manager (OLM)
    |
    v
InstallPlan and ClusterServiceVersion
    |
    v
Cert Manager Operator
```

The chart defines the resources required for OLM to install
the operator. OLM manages the operator installation and
upgrades according to the Subscription configuration.

## Environment Configuration

| Environment | Branch | ApplicationSet |
|---|---|---|
| Sandbox | sbx | gox-sbx-cert-manager |
| Staging | stg | gox-stg-cert-manager |
| Production | main | gox-prd-cert-manager |

Common ApplicationSet configuration is stored in
`applicationset/values-common.yaml`.

Environment-specific files define the ApplicationSet name,
target revision and cluster selector value.

The workload chart currently uses the same default operator
configuration across all three environments.

## GitOps Integration

This repository consumes two shared repositories:

- [Reusable GitOps Workflows](https://github.com/WasyeaG/openshift-gox-reusable-gitops-workflows)
- [Reusable ApplicationSet Template](https://github.com/WasyeaG/openshift-gox-applicationset-template)

The workload repository contains thin GitHub Actions callers.
Environment and revision resolution, chart validation and
ApplicationSet rendering are handled centrally.

The reusable ApplicationSet selects registered Argo CD clusters
using the label:

```text
gox.li9.com/environment
```

For Sandbox, the selector value is `sbx`.

## Deployment Flow

```text
Workload repository
        |
        v
Reusable GitHub Actions workflows
        |
        v
Validate and render ApplicationSet
        |
        v
Separate authorized deployment step
        |
        v
Argo CD ApplicationSet
        |
        v
Generated Argo CD Application
        |
        v
Namespace + OperatorGroup + Subscription
        |
        v
OLM installs Cert Manager Operator
```

Pull request and push workflows validate and render manifests.
They do not automatically apply the ApplicationSet to a cluster.

Once the ApplicationSet is deployed, Argo CD continuously
reconciles the workload against its configured Git revision.

## Local Validation

Validate the workload chart:

```bash
helm lint charts/cert-manager
```

Render the workload resources:

```bash
helm template cert-manager charts/cert-manager
```

The expected resources are:

- Namespace
- OperatorGroup
- Subscription

## Deployment Verification

After deploying the Sandbox ApplicationSet, verify the
generated Application:

```bash
oc get applicationset gox-sbx-cert-manager \
  -n openshift-gitops

oc get application cert-manager-gox-sbx \
  -n openshift-gitops
```

Verify the operator installation:

```bash
oc get subscription -n cert-manager-operator

oc get csv -n cert-manager-operator

oc get pods -n cert-manager-operator
```

Expected results:

- Argo CD Application is Synced and Healthy.
- Cert Manager ClusterServiceVersion is Succeeded.
- Cert Manager operator controller pod is Running.

## Validation Evidence

The Cert Manager workload has been deployed successfully
through the reusable ApplicationSet architecture on GOX-SBX.

The Sandbox deployment was verified with a Synced and Healthy
Argo CD Application, a Succeeded Cert Manager CSV and a
Running operator controller pod.

Staging and Production configurations are provided but
live deployment validation is not claimed for those environments.

## Design Principles

- One workload Helm chart per repository.
- Separation of workload configuration and reusable logic.
- Environment-specific ApplicationSet configuration.
- Centralized GitOps validation and rendering.
- Declarative operator installation through OLM.
- Git as the source of truth.
- Reusable architecture without workload-specific pipeline logic.

This repository is an independent reference implementation
created for the GOX GitOps learning path.
