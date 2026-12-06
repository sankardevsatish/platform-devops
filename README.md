# platform-devops

Flux deployment of microservices. Flux runs on a local minikube cluster, watches this repository and deploys each service with Helm. Flux also watches the registry: when a newer image is pushed, it updates the tag in this repository and deploys it. Images come from the private Azure Container Registry `kanyakumari.azurecr.io`, built by the [githubactionscicd](https://github.com/sankardevsatish/githubactionscicd) pipeline.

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
│       ├── values.yaml               Defaults: image placeholders, ClusterIP service, security settings
│       └── templates/                Deployment, Service, helpers, NOTES
└── clusters/
    └── minikube/
        ├── flux-sync.yaml            Connects Flux to this repo (applied once by hand)
        └── apps/
            ├── kustomization.yaml               List of everything Flux runs on minikube
            ├── kanyakumari-tourism.yaml         Namespace + HelmRelease: image, pull secret (tag updated by Flux)
            ├── kanyakumari-tourism-image.yaml   ImageRepository + ImagePolicy: watch ACR for new tags
            └── image-update-automation.yaml     Commit new tags to Git
```

## How it works

1. `flux-sync.yaml` creates a **GitRepository** that reads this public repository every minute (no Git credentials needed) and a **Kustomization** that applies `clusters/minikube/apps`.
2. `apps/kanyakumari-tourism.yaml` creates the namespace and a **HelmRelease**. Flux's helm-controller builds the chart from `charts/kanyakumari-tourism` in this repository and installs it.
3. Any change merged to `main` (chart, values, image tag) is applied by Flux within a few minutes. Removing a file removes its resources (`prune: true`).

## ACR authentication

The registry is private, so the cluster needs credentials to pull the image. minikube isn't in Azure, so it can't use a managed identity like AKS can. Instead it uses an **ACR token with pull-only access**:

- The token can only **read** images, so a leak can't push or delete anything.
- It's stored as a Kubernetes `docker-registry` secret named `acr-pull` in the `kanyakumari-tourism` namespace.
- The Deployment references it through `imagePullSecrets` (set in the HelmRelease values in `clusters/minikube/apps/kanyakumari-tourism.yaml`).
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
```

The service is ClusterIP (inside the cluster only). To open the site from your Mac:

```bash
kubectl port-forward -n kanyakumari-tourism svc/kanyakumari-tourism 8080:80
# then browse to http://localhost:8080
```

Force an immediate sync instead of waiting for the interval:

```bash
kubectl annotate --overwrite gitrepository/platform-devops -n flux-system reconcile.fluxcd.io/requestedAt="$(date +%s)"
```

## Image automation: new images deploy themselves

Flux watches ACR. When githubactionscicd pushes a newer image, Flux updates the tag in this repository and deploys it, with no manual step:

```text
githubactionscicd merge to main
  └─ pushes kanyakumari-tourism:main-20261205101500-abc1234 (plus the commit SHA and latest)
        │  ImageRepository lists ACR tags every minute (acr-pull secret)
        ▼
     ImagePolicy: newest main-<timestamp>-<sha> tag = main-20261205101500-abc1234
        │  ImageUpdateAutomation rewrites the marked line in
        │  clusters/minikube/apps/kanyakumari-tourism.yaml and pushes a commit
        ▼
     commit by fluxcdbot: "Update kanyakumari-tourism image to main-20261205101500-abc1234"
        │  Flux reads the commit (GitRepository → Kustomization)
        ▼
     HelmRelease upgrade → new pod with the new image
```

The line Flux edits is marked with a comment:

```yaml
tag: main-20261205101500-abc1234 # {"$imagepolicy": "flux-system:kanyakumari-tourism:tag"}
```

Only `main-<14-digit timestamp>-<7-char sha>` tags are considered, because the timestamp puts them in build order. `latest` and full commit SHA tags are ignored: `latest` is the same name on every build, so Flux can't tell it is newer. Until the first `main-…` tag is found, the release runs `latest`.

### What image automation needs

| Secret (namespace `flux-system`) | Used by | Holds |
|---|---|---|
| `acr-pull` | ImageRepository, to list tags in ACR | Pull-only ACR token (same as the app's secret) |
| `flux-git-deploy-key` | ImageUpdateAutomation, to push the tag commit | SSH key whose public half is a **write** deploy key on this repository |

Create the deploy key secret and print its public key:

```bash
flux create secret git flux-git-deploy-key -n flux-system \
  --url=ssh://git@github.com/sankardevsatish/platform-devops --ssh-key-algorithm=ed25519
```

In GitHub, open **platform-devops → Settings → Deploy keys → Add deploy key**, paste the printed `ssh-ed25519 …` key, tick **Allow write access**, and click **Add key**.

Create the ACR secret in `flux-system` as well (same token as the app):

```bash
read -rs ACR_TOKEN_PASSWORD
kubectl create secret docker-registry acr-pull -n flux-system \
  --docker-server=kanyakumari.azurecr.io \
  --docker-username=flux-minikube-pull \
  --docker-password="$ACR_TOKEN_PASSWORD"
unset ACR_TOKEN_PASSWORD
```

If `main` has branch protection that blocks direct pushes, allow the deploy key to bypass it, or Flux can't push.

### Check it

```bash
kubectl get imagerepository,imagepolicy,imageupdateautomation -n flux-system
kubectl get imagepolicy kanyakumari-tourism -n flux-system -o jsonpath='{.status.latestRef.tag}'   # tag Flux picked
git log --author=fluxcdbot --oneline                                                           # Flux's tag commits
```

To pause automatic updates, set `suspend: true` on the ImageUpdateAutomation and commit.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Pod `ErrImagePull` / `401 Unauthorized` | The `acr-pull` secret is missing, in the wrong namespace, or has a wrong password. Re-create it. |
| Pod `ErrImagePull` / `not found` | The tag doesn't exist in ACR. Check the tags under the repository in the portal. |
| HelmRelease not ready | `kubectl describe helmrelease kanyakumari-tourism -n kanyakumari-tourism` shows the Helm error. |
| Nothing deployed | `kubectl get gitrepository platform-devops -n flux-system` must be Ready, and `clusters/minikube` must exist on `main`. |
| ImageRepository `401` | The `acr-pull` secret is missing in `flux-system`. |
| ImagePolicy finds no tag | No `main-<timestamp>-<sha>` tag in ACR yet. Run the githubactionscicd pipeline on `main`. |
| ImageUpdateAutomation can't push | Deploy key missing, not marked **Allow write access**, or `main` is protected. |
