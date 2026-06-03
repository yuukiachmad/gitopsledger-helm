# GitOpsLedger Helm

Kubernetes deployment configuration for the OpsLedger application.

This repository contains a Helm chart for deploying OpsLedger and supporting
Kubernetes manifests used by the GitOps project.

## Repository Layout

```text
helm/opsledger/        Helm chart for the OpsLedger application stack
kubedefs/              Standalone Kubernetes manifests
argocd/                Argo CD AppProject and Application manifests
docs/                  GitOps deployment notes and screenshot evidence
```

The Helm chart is the preferred deployment path. The `kubedefs/` manifests are
kept as standalone Kubernetes definitions for reference or manual deployment.

## Documentation

Additional deployment notes and screenshot evidence is available in
[`docs/`](docs/):

- [`docs/gitops-deployment.md`](docs/gitops-deployment.md) - Helm values, Argo CD bootstrap, image update flow, and verification steps
- [`docs/screenshots/`](docs/screenshots/) - Helm values update and Argo CD screenshot evidence

## What the Helm Chart Deploys

The chart in `helm/opsledger` deploys:

- OpsLedger web application
- MySQL database with persistent storage
- Memcached primary and standby deployments
- RabbitMQ queue service
- ClusterIP services for internal communication
- Optional AWS ALB ingress with HTTPS redirect
- Kubernetes secrets generated from chart values

## Prerequisites

- Kubernetes cluster access through `kubectl`
- Helm 3
- Container registry access for the configured application and database images
- AWS Load Balancer Controller, if `ingress.enabled` is set to `true`
- A valid ACM certificate ARN, if HTTPS ingress is enabled

## Configuration

Default chart values are defined in:

```text
helm/opsledger/values.yaml
```

Common settings to review before deploying:

- `app.image` and `app.tag`
- `db.image` and `db.tag`
- `ingress.host`
- `ingress.certificateArn`
- `db.storageClass`
- `db.storageSize`
- `secrets.*`

Do not use committed sample secrets for production. Override secret values from
a private values file, CI/CD secrets, or an external secret management system.

## Deploy with Helm

Render the chart locally:

```sh
helm template opsledger helm/opsledger
```

Install or upgrade the release:

```sh
helm upgrade --install opsledger helm/opsledger \
  --namespace opsledger \
  --create-namespace
```

Install with environment-specific overrides:

```sh
helm upgrade --install opsledger helm/opsledger \
  --namespace opsledger \
  --create-namespace \
  -f values-prod.yaml
```

## Deploy with Argo CD

Apply the Argo CD project and application manifests after Argo CD is installed
in the EKS cluster:

```sh
kubectl apply -f argocd/projects/opsledger-project.yaml
kubectl apply -f argocd/apps/opsledger-app.yaml
```

The Argo CD application tracks `helm/opsledger` from the `main` branch and
syncs into the `opsledger` namespace.

## Verify the Deployment

```sh
kubectl get pods -n opsledger
kubectl get svc -n opsledger
kubectl get ingress -n opsledger
```

If ingress is enabled, confirm that the DNS record for `ingress.host` points to
the AWS ALB created by the ingress controller.

## Uninstall

```sh
helm uninstall opsledger -n opsledger
```

PersistentVolumeClaims may remain after uninstalling the release, depending on
cluster storage policies. Review and delete retained storage only when the data
is no longer needed.
