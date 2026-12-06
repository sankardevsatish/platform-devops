# platform-devops

## Overview

This repo holds everything needed to run the Kanyakumari tourism website on Kubernetes. The app code lives in a separate repo, [githubactionscicd](https://github.com/sankardevsatish/githubactionscicd). This one only describes how and where it runs.

It's set up the GitOps way: Git is the source of truth. Nobody runs `kubectl apply` or `helm install` for the app. Flux, running inside a local minikube cluster, reads this repo and makes the cluster match it.

What's in here:

- **Helm chart** for the website (deployment, service, security settings)
- **Flux config** that tells the cluster what to deploy and from where
- **Image automation** so new builds go live on their own

The image sits in a private Azure Container Registry (`kanyakumari.azurecr.io`). Whenever the pipeline pushes a new build, Flux notices it, commits the new tag here, and rolls it out. So the git history of this repo also shows which version was deployed and when.

## Flow

```text
code merged to main (githubactionscicd)
   -> pipeline builds image, pushes main-<timestamp>-<sha> to ACR
   -> Flux sees the new tag
   -> Flux commits the tag to main in this repo
   -> Flux upgrades the HelmRelease, new pod comes up
```

## Repo layout

```text
charts/kanyakumari-tourism/     Helm chart (image left as a placeholder)
clusters/minikube/
  flux-sync.yaml                points Flux at this repo, applied once by hand
  apps/
    kanyakumari-tourism.yaml          namespace + HelmRelease (image and tag set here)
    kanyakumari-tourism-image.yaml    watches ACR for new tags
    image-update-automation.yaml      commits the new tag back to main
```

## Setup

Start minikube and install Flux. I used Flux v2.9.6 because the 2.10 CLI needs Kubernetes 1.35 and minikube is on 1.34.

```bash
minikube start --driver=docker
kubectl apply -f https://github.com/fluxcd/flux2/releases/download/v2.9.6/install.yaml
```

### ACR access

The registry is private, so I created a read-only ACR token (`flux-minikube-pull`, scope map `_repositories_pull_metadata_read`) and stored it as a secret. It's needed in two namespaces: the app uses it to pull the image, Flux uses it to list tags.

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

### Git write access

Flux needs to push the new tag back to this repo, so it uses an SSH deploy key.

```bash
flux create secret git flux-git-deploy-key -n flux-system \
  --url=ssh://git@github.com/sankardevsatish/platform-devops --ssh-key-algorithm=ed25519
```

Add the printed public key under **Settings > Deploy keys** with write access.

### Connect Flux

```bash
kubectl apply -f clusters/minikube/flux-sync.yaml
```

## Check it

```bash
kubectl get gitrepository,kustomization,imagepolicy -n flux-system
kubectl get helmrelease,pods -n kanyakumari-tourism
```

The service is ClusterIP, so use a port-forward to open the site:

```bash
kubectl port-forward -n kanyakumari-tourism svc/kanyakumari-tourism 8080:80
```

Then go to http://localhost:8080.

## Notes

- Flux only picks tags like `main-20261205101500-abc1234`. The timestamp makes them sortable, `latest` is ignored.
- Every tag update shows up in the git history as a commit from `fluxcdbot`.
- Secrets are created by hand and never committed.
