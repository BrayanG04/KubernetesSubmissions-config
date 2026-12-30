# Todo GitOps configuration

This repository contains the Kubernetes configuration for the Todo project. The application source and image build workflows remain in `BrayanG04/KubernetesSubmissions`.

## Layout

- `base/`: shared application resources and the PostgreSQL PVC template.
- `overlays/staging/`: staging namespace and log-only NATS broadcaster.
- `overlays/production/`: production namespace and backup CronJob.
- `production-extra/`: production-only backup resources.
- `argocd/`: Argo CD Application resources that track this repository's `main` branch.

The PostgreSQL and webhook Secrets are intentionally not stored here. Create them separately in both namespaces before syncing the applications.

## Install Argo CD applications

After this repository exists on GitHub and contains these files, apply the Applications from the code checkout:

```powershell
kubectl apply -f KubernetesSubmissions-config/argocd/todo-staging.yaml
kubectl apply -f KubernetesSubmissions-config/argocd/todo-production.yaml
```

## Image update flow

Commits to `main` in the code repository build and publish images, then commit their tags to `overlays/staging/kustomization.yaml` here. A `4.*` source tag builds release images and commits their tags to the production overlay. Argo CD watches this repository's `main` branch and applies each overlay.
