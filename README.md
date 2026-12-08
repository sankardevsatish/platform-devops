# platform-devops

## Overview

This repo holds everything needed to run the `kanyakumari-tourism` website on Kubernetes. The app code and its CI pipeline live in a separate repo, [githubactionscicd](https://github.com/sankardevsatish/githubactionscicd). This one only describes how and where the app runs.

It's set up the GitOps way: Git is the source of truth. Nobody runs `kubectl apply` or `helm install` for the app. Flux, running inside a local minikube cluster, reads this repo and keeps the cluster in line with it.

What's in here:

- **Helm chart** for the website (deployment, service, security settings)
- **Flux config** that tells the cluster what to deploy and from where
- **Image automation** so new builds go live on their own

The image sits in a private Azure Container Registry (`kanyakumari.azurecr.io`). Whenever the pipeline pushes a new build, Flux notices it, commits the new tag here and rolls it out. So the git history of this repo also shows which version was deployed and when.

## End-to-end flow

```mermaid
flowchart TD
    A[Developer] --> B[Application GitHub Repository]

    subgraph CI["GitHub Actions - CI"]
        C[Build Docker Image] --> D[Automated Testing]
        D --> E[Multi-Architecture Build]
        E --> F[Push Image]
    end

    B --> C
    F --> G[Azure Container Registry]

    subgraph FluxImage["Flux Image Automation"]
        H[Image Reflector Controller]
        I[ImagePolicy]
        J[Image Automation Controller]
        H --> I --> J
    end

    G --> H
    J -->|Update tag and commit via SSH| K[GitOps Repository]

    subgraph CD["Flux Continuous Delivery"]
        L[Source Controller]
        M[Kustomize Controller]
        N[Helm Controller]
        L --> M --> N
    end

    K --> L

    subgraph K8S["Minikube"]
        O[Kubernetes Deployment]
        P[Application Pods]
        Q[ClusterIP Service]
        O --> P
        Q --> P
    end

    N --> O
    G -->|Pull image| P
    R[User Browser] -->|Port Forwarding| Q

    classDef blue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef orange fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class C,D,E,F blue
    class H,I,J,L,M,N green
    class G,K orange
```

In short:

1. A change is merged to `main` in githubactionscicd.
2. The pipeline tests it, builds it for `amd64` and `arm64`, and pushes it to ACR as `main-<timestamp>-<sha>`.
3. Flux checks ACR every minute and spots the new tag.
4. Flux writes the new tag into `clusters/minikube/apps/kanyakumari-tourism.yaml` and pushes a commit to `main` as `fluxcdbot`.
5. Flux reads that commit and upgrades the Helm release.
6. Kubernetes pulls the new image from ACR and replaces the pod.

From merge to running pod usually takes a few minutes, with no manual step.

## Repo layout

```text
charts/
  kanyakumari-tourism/
    Chart.yaml
    values.yaml                 chart defaults (image is a placeholder)
    templates/                  deployment, service, helpers, NOTES
clusters/
  minikube/
    flux-sync.yaml              connects Flux to this repo, applied once by hand
    apps/
      kustomization.yaml                 list of everything Flux deploys
      kanyakumari-tourism.yaml           namespace + HelmRelease (image and tag set here)
      kanyakumari-tourism-image.yaml     ImageRepository + ImagePolicy, watch ACR
      image-update-automation.yaml       commits new tags back to main
```

The chart is generic and the cluster folder is environment-specific. To add another environment later, add another folder under `clusters/` that reuses the same chart with its own values.

## How Flux is wired up

Flux is a set of controllers running in the `flux-system` namespace. Each one has a single job.

### Continuous delivery

| Object | File | What it does |
|---|---|---|
| GitRepository `platform-devops` | `flux-sync.yaml` | Source controller pulls `main` of this repo over HTTPS every minute. Read-only, no credentials needed since the repo is public |
| Kustomization `apps` | `flux-sync.yaml` | Kustomize controller applies everything in `clusters/minikube/apps` every 5 minutes. `prune: true` means deleting a file from Git deletes it from the cluster |
| HelmRelease `kanyakumari-tourism` | `apps/kanyakumari-tourism.yaml` | Helm controller builds the chart straight from this repo and installs or upgrades it. `reconcileStrategy: Revision` makes it upgrade on every new commit, not only when the chart version changes. Failed installs and upgrades are retried 3 times |

### Image automation

| Object | File | What it does |
|---|---|---|
| ImageRepository `kanyakumari-tourism` | `apps/kanyakumari-tourism-image.yaml` | Image reflector lists the tags in ACR every minute, using the `acr-pull` secret |
| ImagePolicy `kanyakumari-tourism` | `apps/kanyakumari-tourism-image.yaml` | Picks the newest tag matching `main-<14-digit timestamp>-<7-char sha>`. The timestamp is extracted and sorted as a number |
| GitRepository `platform-devops-write` | `flux-sync.yaml` | Same repo, but over SSH with a deploy key that has write access |
| ImageUpdateAutomation `platform-devops` | `apps/image-update-automation.yaml` | Image automation controller checks out `main`, updates the marked tag, and pushes the commit straight to `main` as `fluxcdbot` |

The line Flux updates is marked with a comment, so it knows exactly what to touch:

```yaml
tag: main-20261207064804-698842a # {"$imagepolicy": "flux-system:kanyakumari-tourism:tag"}
```

`latest` and plain commit SHA tags are ignored on purpose. `latest` has the same name on every build, so Flux can't tell when it changed, and SHAs can't be sorted by time.

## The Helm chart

The chart lives in `charts/kanyakumari-tourism` and only holds defaults. Anything environment-specific (image, tag, pull secret) is set in the HelmRelease values.

| Setting | Default | Why |
|---|---|---|
| `image.repository`, `image.tag` | empty | Placeholders. Rendering fails with a clear error if they aren't set |
| `image.pullPolicy` | `IfNotPresent` | Every tag is unique, so a cached image is safe to reuse |
| `service.type` | `ClusterIP` | Only reachable inside the cluster. Use port-forward to open it |
| `service.port` / `containerPort` | 80 / 8000 | Service listens on 80, gunicorn on 8000 |
| `resources` | 50m / 96Mi requests, 250m / 256Mi limits | Small, it's a lightweight site |

Security settings on the pod:

- runs as a non-root user (UID 10001)
- read-only root filesystem, with a small writable `/tmp` for gunicorn
- all Linux capabilities dropped, no privilege escalation
- default seccomp profile

Liveness and readiness probes both call `/health`.

## Setup

### 1. Start minikube and install Flux

I used Flux v2.9.6 because the 2.10 CLI needs Kubernetes 1.35 and minikube is on 1.34.

```bash
minikube start --driver=docker
kubectl apply -f https://github.com/fluxcd/flux2/releases/download/v2.9.6/install.yaml
kubectl -n flux-system wait --for=condition=Available deployment --all --timeout=180s
```

### 2. Give the cluster access to ACR

The registry is private and minikube isn't in Azure, so it can't use a managed identity. Instead I created a read-only ACR token (`flux-minikube-pull`) with the built-in scope map `_repositories_pull_metadata_read`. It can pull images and list tags, but can't push or delete anything.

The same token is stored in two namespaces: the app uses it to pull the image, and Flux uses it to list tags.

```bash
kubectl create namespace kanyakumari-tourism
read -rs ACR_TOKEN_PASSWORD
for ns in kanyakumari-tourism flux-system; do
  kubectl create secret docker-registry acr-pull -n $ns \
    --docker-server=kanyakumari.azurecr.io \
    --docker-username=flux-minikube-pull \
    --docker-password="$ACR_TOKEN_PASSWORD"
done
unset ACR_TOKEN_PASSWORD
```

### 3. Give Flux write access to this repo

Flux needs to push the new tag back here, so it uses an SSH deploy key. This command generates the key pair, stores it in the cluster and prints the public key:

```bash
flux create secret git flux-git-deploy-key -n flux-system \
  --url=ssh://git@github.com/sankardevsatish/platform-devops --ssh-key-algorithm=ed25519
```

Add the printed public key in GitHub under **Settings > Deploy keys**, with **Allow write access** ticked.

### 4. Connect Flux to this repo

```bash
kubectl apply -f clusters/minikube/flux-sync.yaml
```

That's the only manual apply. From here on Flux takes over.

### Secrets summary

| Secret | Namespace | Used by | Holds |
|---|---|---|---|
| `acr-pull` | `kanyakumari-tourism` | the pod, to pull the image | read-only ACR token |
| `acr-pull` | `flux-system` | ImageRepository, to list tags | same token |
| `flux-git-deploy-key` | `flux-system` | ImageUpdateAutomation, to push tag commits | SSH deploy key |

All three are created by hand directly in the cluster. None of them are stored in this repo.

## Check it

```bash
kubectl get gitrepository,kustomization -n flux-system
kubectl get imagerepository,imagepolicy,imageupdateautomation -n flux-system
kubectl get helmrelease,pods,svc -n kanyakumari-tourism
```

Which tag Flux picked, and its commits:

```bash
kubectl get imagepolicy kanyakumari-tourism -n flux-system -o jsonpath='{.status.latestRef.tag}'
git log --author=fluxcdbot --oneline
```

Open the site (the service is ClusterIP):

```bash
kubectl port-forward -n kanyakumari-tourism svc/kanyakumari-tourism 8080:80
```

Then go to http://localhost:8080. The port-forward breaks whenever the pod is replaced, so restart it after a new deploy.

## Useful commands

Sync right away instead of waiting for the interval:

```bash
flux reconcile kustomization apps -n flux-system --with-source
flux reconcile image repository kanyakumari-tourism -n flux-system
flux reconcile image update platform-devops -n flux-system
```

Pause automatic image updates (e.g. during a demo): set `suspend: true` on the ImageUpdateAutomation and commit.

Roll back to an older image: set the `tag:` line to an older `main-…` tag and suspend the automation, otherwise Flux moves it forward again.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| Pod `ErrImagePull` / `401` | `acr-pull` secret missing or wrong in `kanyakumari-tourism` |
| Pod `no matching manifest for linux/arm64` | Image was built for amd64 only. The pipeline must build both platforms |
| ImageRepository `401` | `acr-pull` missing in `flux-system`, or the token can't list tags (needs `_repositories_pull_metadata_read`) |
| ImagePolicy finds no tag | No `main-<timestamp>-<sha>` tag in ACR yet |
| ImageUpdateAutomation can't push | Deploy key missing or doesn't have write access |
| HelmRelease not ready | `kubectl describe helmrelease kanyakumari-tourism -n kanyakumari-tourism` shows the Helm error |
