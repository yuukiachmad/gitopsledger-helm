# GitOpsLedger Helm Docs

This folder captures Helm chart deployment notes and screenshot evidence for the
GitOpsLedger Helm repository.

## Contents

- [GitOps Deployment](gitops-deployment.md) - Helm chart, Argo CD project, Argo CD application, and sync workflow.
- [screenshots/](screenshots/) - Copied evidence images with markdown-friendly filenames.

## Repository Role

This repo owns the Kubernetes deployment layer:

- Helm chart for OpsLedger and supporting services
- Standalone Kubernetes manifests kept under `kubedefs/`
- Argo CD AppProject and Application manifests
- Image tag values updated by the application repository pipeline
