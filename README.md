# argocd-applications

Personal GitOps repository for managing Kubernetes cluster state and ArgoCD application configurations. Holds the declarative state of workloads and platform services across my clusters.

## Branching Strategy

Currently the repository uses a single branch:

- **main** - stores state configurations for all currently available clusters and environments

Additional branches (e.g. `develop`, `uat`, `production`) may be introduced later if environment separation is needed.

## Structure

### Section A: Cluster workload configurations

The `clusters/` directory holds the Kubernetes resources for each cluster, grouped by workspace/namespace. Every workspace directory contains:

- `<workspace>-namespace.yaml` - namespace definition for the workspace
- `<workspace>-resource-quota.yaml` - (optional) resource quota limiting CPU / memory / GPU for the namespace
- `apps/` - reserved for higher-level application manifests (e.g. Helm-rendered output, ArgoCD ApplicationSets)
- `resources/` - namespace-scoped resources
  - `configmaps/` - ConfigMap manifests
  - `secrets/` - Secret manifests (typically empty; use External Secrets or sealed-secrets in practice)
  - `storages/` - PersistentVolume / PersistentVolumeClaim manifests
  - `custom/` - any custom manifests (Deployments, Services, Ingresses, CRs, etc.)

Currently `dev-services-amer` is the only available cluster and hosts a single sample workspace (`sample-apps`) running an nginx demo.

```
.
├── clusters
│   └── dev-services-amer
│       └── sample-apps
│           ├── sample-apps-namespace.yaml
│           └── resources
│               └── custom
│                   └── nginx-sample.yaml
```

### Section B: Cluster platform services

The `clusters-services/` directory holds ArgoCD `Application` manifests for platform-level components running on each cluster (ingress controllers, cert-manager, monitoring, IAM, custom Helm-packaged apps, etc.). Each subdirectory is named after the cluster it targets, and each file inside is one ArgoCD Application.

Charts themselves live in a separate repository ([`JiwooL0920/helm-charts`](https://github.com/JiwooL0920/helm-charts)) — the manifests here only reference them.

```
.
└── clusters-services
    └── dev-services-amer
        └── test.yaml
```

`test.yaml` is a smoke-test Application that syncs the [`hello-world`](https://github.com/JiwooL0920/helm-charts/tree/main/charts/hello-world) chart into the `hello-world` namespace. Add one file per platform component as they are onboarded.

### Section C: ArgoCD application configurations

The `metadata/` directory contains ArgoCD `Application` (and optionally `AppProject`) manifests. Each cluster has its own subdirectory, and each workspace inside that cluster has its own directory containing the ArgoCD Application manifest that points to the corresponding folder under `clusters/`.

```
.
└── metadata
    └── dev-services-amer
        └── sample-apps
            └── argocd-clusters-application.yaml
```

The `argocd-clusters-application.yaml` file inside each workspace directory is what ArgoCD consumes; it syncs the referenced path under `clusters/` into the target cluster.

## Adding a new workspace

1. Create the workload files under `clusters/<cluster-name>/<workspace-name>/`.
2. Create the ArgoCD `Application` manifest under `metadata/<cluster-name>/<workspace-name>/argocd-clusters-application.yaml` pointing to the folder from step 1.
3. Apply the ArgoCD Application (or let a root app-of-apps pick it up).

## Adding a new platform service

1. Add (or reuse) a chart under [`JiwooL0920/helm-charts`](https://github.com/JiwooL0920/helm-charts) at `charts/<chart-name>/`.
2. Create an ArgoCD `Application` manifest under `clusters-services/<cluster-name>/<component>.yaml` pointing to that chart (see [test.yaml](clusters-services/dev-services-amer/test.yaml) as a reference).
3. Apply the ArgoCD Application (or let a root app-of-apps pick it up).

## TODO

- Introduce a branch-per-environment strategy if `uat` / `prod` clusters are added
- Add an ApplicationSet or root app-of-apps to auto-discover new workspaces
- Grow `clusters-services/` with real platform components (ingress, monitoring, etc.)
