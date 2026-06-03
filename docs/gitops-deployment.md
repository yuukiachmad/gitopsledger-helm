# GitOps Deployment Runbook

This runbook documents how the Helm repository deploys OpsLedger through Argo
CD.

## Repository Layout

```text
helm/opsledger/                  Helm chart for the OpsLedger application stack
helm/opsledger/values.yaml       Default chart values and image tags
kubedefs/                        Standalone Kubernetes manifests
argocd/projects/                 Argo CD AppProject manifest
argocd/apps/                     Argo CD Application manifest
```

## 1. Review Helm Values

Before deploying, review `helm/opsledger/values.yaml`.

Important fields:

| Field | Purpose |
| --- | --- |
| `app.image` | ECR image URI for the OpsLedger web app |
| `app.tag` | Git commit SHA image tag written by the app pipeline |
| `db.image` | ECR image URI for the database image |
| `db.storageClass` | EBS-backed storage class, currently `gp2` |
| `ingress.enabled` | Enables the AWS ALB ingress template |
| `ingress.host` | Public hostname for the OpsLedger app |
| `ingress.certificateArn` | ACM certificate ARN for HTTPS |
| `dockerregistry.enabled` | Enables image pull secret rendering when needed |

Do not use committed sample secrets for production. Override secret values from a
private values file, CI/CD secrets, or an external secret management system.

## 2. Render the Chart Locally

Render templates before applying them to a cluster:

```sh
helm template opsledger helm/opsledger
```

Install or upgrade manually if Argo CD is not being used:

```sh
helm upgrade --install opsledger helm/opsledger \
  --namespace opsledger \
  --create-namespace
```

## 3. Bootstrap Argo CD Objects

After Argo CD is installed in the EKS cluster, apply the project and application
manifests:

```sh
kubectl apply -f argocd/projects/opsledger-project.yaml
kubectl apply -f argocd/apps/opsledger-app.yaml
```

The application manifest points Argo CD at:

```text
Repository: git@github.com:yuukiachmad/gitopsledger-helm.git
Revision: main
Path: helm/opsledger
Namespace: opsledger
```

Automated sync is enabled with prune and self-heal, so Argo CD reconciles the
cluster when `main` changes.

## 4. CI/CD Image Update Flow

The application repository pipeline updates this file after a successful push to
the app repo `main` branch:

```text
helm/opsledger/values.yaml
```

The workflow sets:

```yaml
app:
  image: <ecr-registry>/opsledgerappimg
  tag: <git-commit-sha>
```

After the values update is committed to this repo, Argo CD detects the commit and
syncs the new application image to the cluster.

## 5. Verify the Deployment

Use kubectl:

```sh
kubectl get pods -n opsledger
kubectl get svc -n opsledger
kubectl get ingress -n opsledger
```

Use Argo CD:

```sh
argocd app get opsledger
argocd app sync opsledger
```

Expected state:

```text
Sync Status: Synced
Health Status: Healthy or Progressing while rollout is still starting
```

If ingress is enabled, verify that the DNS record for `ingress.host` points to
the AWS ALB created by the AWS Load Balancer Controller.
