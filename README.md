# platform-devops

Flux deployment of microservices. Flux runs on a local minikube cluster, watches this repository and deploys each service with Helm. Images come from the private Azure Container Registry `kanyakumari.azurecr.io`, built by the [githubactionscicd](https://github.com/sankardevsatish/githubactionscicd) pipeline.

```text
githubactionscicd (merge to main)
  └─ builds and pushes kanyakumari.azurecr.io/kanyakumari-tourism:<tags>
                                   │
platform-devops (this repo)        │ pulled with a pull-only ACR token
  ├─ charts/kanyakumari-tourism    │
  └─ clusters/minikube/apps ──┐    │
                              ▼    ▼
minikube ── Flux ── GitRepository → Kustomization → HelmRelease → Deployment + Service
```

## Repository layout

```text
.
├── charts/
│   └── kanyakumari-tourism/          Helm chart for the site
│       ├── Chart.yaml
│       ├── values.yaml               Defaults: image, ACR pull secret, NodePort service, security settings
│       └── templates/                Deployment, Service, helpers, NOTES
└── clusters/
    └── minikube/
        ├── flux-sync.yaml            Connects Flux to this repo (applied once by hand)
        └── apps/
            ├── kustomization.yaml    List of apps Flux runs on minikube
            └── kanyakumari-tourism.yaml   Namespace + HelmRelease
```

## How it works

1. `flux-sync.yaml` creates a **GitRepository** that reads this public repository every minute (no Git credentials needed) and a **Kustomization** that applies `clusters/minikube/apps`.
2. `apps/kanyakumari-tourism.yaml` creates the namespace and a **HelmRelease**. Flux's helm-controller builds the chart from `charts/kanyakumari-tourism` in this repository and installs it.
3. Any change merged to `main` (chart, values, image tag) is applied by Flux within a few minutes. Removing a file removes its resources (`prune: true`).

## ACR authentication

The registry is private, so the cluster needs credentials to pull the image. minikube isn't in Azure, so it can't use a managed identity like AKS can. Instead it uses an **ACR token with pull-only access**:

- The token can only **read** images, so a leak can't push or delete anything.
- It's stored as a Kubernetes `docker-registry` secret named `acr-pull` in the `kanyakumari-tourism` namespace.
- The Deployment references it through `imagePullSecrets` (set in `values.yaml`).
- The secret is created by hand and **never committed to Git**.

### Create the token (once)

In the Azure portal, open **Container registries → kanyakumari → Repository permissions → Tokens → + Add**:

| Field | Value |
|---|---|
| Name | `flux-minikube-pull` |
| Scope map | `_repositories_pull` (built-in, pull only) |

Click **Create**, open the token, click **Generate** next to **password1**, and copy the password. It's shown only once.

Or with the Azure CLI:

```bash
az acr token create --registry kanyakumari --name flux-minikube-pull \
  --scope-map _repositories_pull --query "credentials.passwords[0].value" -o tsv
```

### Store it in the cluster

```bash
kubectl create namespace kanyakumari-tourism --dry-run=client -o yaml | kubectl apply -f -
read -rs ACR_TOKEN_PASSWORD   # paste the password, press Enter (nothing is shown)
kubectl create secret docker-registry acr-pull -n kanyakumari-tourism \
  --docker-server=kanyakumari.azurecr.io \
  --docker-username=flux-minikube-pull \
  --docker-password="$ACR_TOKEN_PASSWORD"
unset ACR_TOKEN_PASSWORD
```

To rotate it, generate a new password for the token and re-create the secret.

## Setup on minikube

```bash
minikube start --driver=docker --cpus=2 --memory=4096
```

Install Flux. The Flux 2.10 CLI requires Kubernetes 1.35+, and minikube's newest Kubernetes is 1.34, so install Flux v2.9.6 from its release manifest:

```bash
kubectl apply -f https://github.com/fluxcd/flux2/releases/download/v2.9.6/install.yaml
kubectl -n flux-system wait --for=condition=Available deployment --all --timeout=180s
```

Create the ACR pull secret (above), then connect Flux to this repository:

```bash
kubectl apply -f clusters/minikube/flux-sync.yaml
```

## Check the deployment

```bash
kubectl get gitrepository,kustomization -n flux-system
kubectl get helmrelease,pods,svc -n kanyakumari-tourism
minikube service kanyakumari-tourism -n kanyakumari-tourism   # opens the site
```

Force an immediate sync instead of waiting for the interval:

```bash
kubectl annotate --overwrite gitrepository/platform-devops -n flux-system reconcile.fluxcd.io/requestedAt="$(date +%s)"
```

## Deploying a new image

githubactionscicd pushes three tags per build: `main-<timestamp>-<sha>`, the commit SHA and `latest`.

- **Pinned (recommended):** set `values.image.tag` in `clusters/minikube/apps/kanyakumari-tourism.yaml` to the new `main-…` tag and merge. Flux upgrades the release, and Git shows exactly which build is running.
- **latest:** the default. `pullPolicy: Always` pulls the newest `latest` whenever a pod starts; restart to pick it up: `kubectl rollout restart deployment/kanyakumari-tourism -n kanyakumari-tourism`.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Pod `ErrImagePull` / `401 Unauthorized` | The `acr-pull` secret is missing, in the wrong namespace, or has a wrong password. Re-create it. |
| Pod `ErrImagePull` / `not found` | The tag doesn't exist in ACR. Check the tags under the repository in the portal. |
| HelmRelease not ready | `kubectl describe helmrelease kanyakumari-tourism -n kanyakumari-tourism` shows the Helm error. |
| Nothing deployed | `kubectl get gitrepository platform-devops -n flux-system` must be Ready, and `clusters/minikube` must exist on `main`. |
