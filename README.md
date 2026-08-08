# url-shortener-config

GitOps configuration for [`url-shortener`](https://github.com/sudhamshrama/url-shortener).
ArgoCD watches this repository and reconciles the cluster to match it.

**Nothing here is deployed by hand.** What is committed to `main` is what runs.

---

## Why this is a separate repository

The application code lives in the other repo. This one holds only the desired
state of the cluster. Two reasons that separation matters:

1. **CI writing to the repo that triggers CI is a loop.** The build pipeline
   commits a new image tag on every push. If that commit landed in the app repo,
   it would trigger another build, which would commit again. A separate repo
   breaks the cycle cleanly.
2. **Different access, different review.** Someone who can merge application
   code does not automatically get to change production infrastructure. The
   deploy PR is a separate, reviewable event.

The cost is that a change spanning both — say, a new env var — needs two PRs.
That is a real trade-off, and the loop is worse.

## How a change reaches the cluster

```mermaid
flowchart LR
    push["push to url-shortener"] --> ci["CI: test, scan, publish"]
    ci -->|opens PR here with new image tag| pr["PR in this repo"]
    pr -->|merge| main["main"]
    main --> argo["ArgoCD reconciles"]
    argo -->|auto-sync| dev["dev"]
    argo -->|manual approval| prod["prod"]
```

The open pull requests in this repo are automated deployment PRs. Each pins the
image to one exact commit SHA, so every deployment is traceable to the code that
produced it.

> **Merge the newest, close the rest.** These PRs are not cumulative — each pins
> a specific image. Merging an older one deploys an older image.

## Layout

```
base/           Shared manifests: Deployments, Services, StatefulSet,
                Ingress, migration Job, ServiceMonitor, alert rules
overlays/
  dev/          1 replica, debug endpoints on, generated dev credentials
  staging/      2 replicas, production-shaped, SealedSecret
  prod/         3 replicas, PodDisruptionBudgets, TLS, SealedSecret
argocd/         AppProject (blast-radius boundary) + one Application per env
local/          kind cluster and observability stack — local development only,
                not part of any overlay
```

`base/` is never applied directly — it has no namespace and its image tags are
`latest`. The overlays are the deployable units.

## Environments

| | dev | staging | prod |
|---|---|---|---|
| Replicas (backend) | 1 | 2 | 3 |
| Sync policy | auto + self-heal | auto | **manual approval** |
| Debug endpoints | on | off | off |
| Secrets | generated | SealedSecret | SealedSecret |
| PodDisruptionBudget | no | no | yes |

Staging is deliberately *not* more permissive than production. A staging
environment with debug endpoints enabled and plaintext secrets proves nothing
about whether prod will work.

## Secrets

Encrypted with [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets).

This resolves the central GitOps contradiction — "everything lives in Git" versus
"never commit a password." The controller in the cluster holds a private key and
publishes the public one; `kubeseal` encrypts with the public key, and only that
specific controller, in that specific namespace, can decrypt the result. The
ciphertext in this repository is therefore safe to be public.

Regenerating (needed after a cluster rebuild, since the key changes):

```bash
kubectl create secret generic postgres-credentials \
  --namespace url-shortener-prod \
  --from-literal=username=shortener \
  --from-literal=password="$(openssl rand -base64 24)" \
  --from-literal=database=shortener \
  --from-literal=database-url="postgresql+psycopg://shortener:PASSWORD@postgres:5432/shortener" \
  --dry-run=client -o yaml \
| kubeseal --format yaml --controller-name sealed-secrets-controller \
           --controller-namespace kube-system \
> overlays/prod/sealed-secret.yaml
```

`--dry-run=client` matters: the plaintext Secret is never created in the cluster
and never written to disk. It exists only inside that pipe.

## Sync waves

Ordering within a sync, set by the `argocd.argoproj.io/sync-wave` annotation:

| Wave | Resources |
|---|---|
| 0 | Namespace, SealedSecret, ConfigMap, Services, Postgres |
| 1 | Migration Job |
| 2 | backend and frontend Deployments |

This exists because of a real bug. The migration originally ran as a `PreSync`
hook, which executes *before* the sync phase — but its database credentials come
from a SealedSecret applied *during* that phase. On a from-scratch deploy the Job
waited forever for a Secret that could not yet exist, and the Application hung on
`waiting for completion of hook batch/Job/migrate`.

It never reproduced locally, because there the Secret was already applied by
hand. Only a genuine clean deploy exposed it.

## Running locally

```bash
kind create cluster --name shrt --config local/kind-config.yaml
```

Then install ingress-nginx, sealed-secrets, and the monitoring stack from
`local/`, and apply the dev overlay:

```bash
kubectl apply -k overlays/dev
```

The app is served at <http://shrt.localhost>. `*.localhost` resolves to
127.0.0.1 in every major browser, so no `/etc/hosts` editing is required.

## Validating a change before pushing

```bash
kustomize build overlays/dev
kustomize build overlays/staging
kustomize build overlays/prod
```

If it does not render, it will not deploy — and rendering is free.
