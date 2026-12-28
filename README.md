# Cert Manager Workload

## Overview

This repository demonstrates how the reusable GOX GitOps
architecture supports OpenShift operator installations.

Cert Manager is installed through standard OpenShift Operator
Lifecycle Manager (OLM) resources rendered by Helm and
reconciled by Argo CD.

The implementation is covered by LI9INFRA-227 and
demonstrates the reusability of the Chapter 3 GitOps architecture.

ConsoleNotification introduced environment-specific OpenShift
infrastructure configuration. Cert Manager extends the same
architecture to declarative OpenShift operator installation.

Both workloads consume the same reusable GitHub Actions
workflows and ApplicationSet template.

## Objectives

- Deploy an OpenShift operator declaratively through GitOps.
- Understand the role of Operator Lifecycle Manager (OLM).
- Package operator installation resources using Helm.
- Reuse centralized workflows and ApplicationSet templates.
- Validate operator installation and Argo CD reconciliation.
- Demonstrate reusability across infrastructure workloads.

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

```mermaid
flowchart TD
    A["Cert Manager Helm Chart"]
    B["Namespace"]
    C["OperatorGroup"]
    D["Subscription"]
    E["Operator Lifecycle Manager - OLM"]
    F["InstallPlan"]
    G["ClusterServiceVersion - CSV"]
    H["Cert Manager Operator"]

    A --> B
    A --> C
    A --> D
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H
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

```mermaid
flowchart TD
    A["Cert Manager Workload"]
    B["Reusable GitHub Actions Workflows"]
    C["Reusable ApplicationSet Template"]
    D["Rendered ApplicationSet"]
    E["Separate Authorized Deployment"]
    F["Argo CD ApplicationSet Controller"]
    G["Generated Argo CD Application"]
    H["Namespace + OperatorGroup + Subscription"]
    I["Operator Lifecycle Manager"]
    J["Cert Manager Operator"]

    A --> B --> C --> D
    D -.-> E
    E --> F --> G --> H --> I --> J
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

### Historical Deployment Evidence

The following evidence was retrieved from GOX-SBX
on December 28, 2026.

Both Cert Manager and ConsoleNotification reported
Synced and Healthy, with their last recorded
reconciliation on December 9, 2026.

The Cert Manager operator version 1.21.0 reported
Succeeded, and its controller pod reported Running.

![Cert Manager Historical Deployment Validation](docs/images/01-cert-manager-historical-validation.png)

This screenshot represents historical deployment
results rather than current workload health.
Fresh reconciliation and live deployment validation
remain pending following cluster certificate recovery.

## Multi-Workload Reusability

The same GitOps architecture supports two different
infrastructure workload types.

| Component | ConsoleNotification | Cert Manager |
|---|---|---|
| Jira | LI9INFRA-226 | LI9INFRA-227 |
| Workload type | OpenShift configuration | Operator installation |
| Helm chart | Workload-specific | Workload-specific |
| GitHub Actions workflows | Shared | Shared |
| ApplicationSet template | Shared | Shared |
| Cluster selection | Environment labels | Environment labels |
| GOX-SBX validation | Synced and Healthy | Synced and Healthy |

```mermaid
flowchart TD
    A["ConsoleNotification Workload"]
    B["Cert Manager Workload"]
    C["Shared GitHub Actions Workflows"]
    D["Shared ApplicationSet Template"]
    E["Rendered ApplicationSets"]
    F["Separate Authorized Deployment"]
    G["Argo CD - GOX-SBX"]
    H["ConsoleNotification"]
    I["Cert Manager Operator"]

    A --> C
    B --> C
    C --> D --> E
    E -.-> F
    F --> G
    G --> H
    G --> I
```

Each workload owns its Helm chart and integration values.

The shared workflows and ApplicationSet template remain
independent of workload-specific implementation details.

Multi-workload validation is covered by LI9INFRA-228.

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

## GitOps Learning Path - Conclusion

The Chapter 3 implementation progresses from foundational
GitOps concepts to reusable infrastructure delivery.

| Jira | Implementation | Repository |
|---|---|---|
| LI9INFRA-159 | GitOps fundamentals | [NGINX GitOps Demo](https://gitlab.com/wasyea.gul/wasyea-nginx-gitops-demo) |
| LI9INFRA-224 | Centralized GitOps automation | [Reusable GitOps Workflows](https://github.com/WasyeaG/openshift-gox-reusable-gitops-workflows) |
| LI9INFRA-225 | Generic ApplicationSet generation | [Reusable ApplicationSet Template](https://github.com/WasyeaG/openshift-gox-applicationset-template) |
| LI9INFRA-226 | Environment-specific configuration | [ConsoleNotification Workload](https://github.com/WasyeaG/openshift-gox-console-notification-workload/tree/sbx) |
| LI9INFRA-227 | Declarative operator installation | Cert Manager Workload |
| LI9INFRA-228 | Multi-workload validation | ConsoleNotification and Cert Manager |
| LI9INFRA-229 | Consolidated learning path documentation | Confluence |

The implementation demonstrates:

- Declarative application and infrastructure delivery.
- Reusable Helm charts and ApplicationSet generation.
- Centralized GitOps pipeline logic.
- Branch-based environment selection.
- Label-based cluster selection.
- Continuous reconciliation through Argo CD.
- Reusability across different infrastructure workloads.

GOX-SBX serves as the live validated reference implementation.

Staging and Production configurations support the intended
promotion strategy. Promotion of the current implementation
and live validation remain pending.

Consolidated learning path documentation is tracked
under LI9INFRA-229.
