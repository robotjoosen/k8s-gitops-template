# Kubernetes GitOps Template

ArgoCD-driven GitOps for two environments: `development` (a local cluster) and `acceptance`.

## Use this template

1. Create a repo from this template.
2. Point acceptance at your repo: `grep -rl robotjoosen/k8s-gitops-template . | xargs sed -i '' 's#https://github.com/robotjoosen/k8s-gitops-template.git#<your repo URL>#'` (drop `''` on Linux).
3. Replace the example service `podinfo` with your own (see [Add a service](#add-a-service)).

## Layout

| Path                                 | Purpose                                                                                                                  |
|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| `bin/bootstrap`                      | One-time install of every chart in `environments/<env>/cluster/config/` (ArgoCD, Traefik, ...); afterwards ArgoCD manages them |
| `app-of-apps/`                       | One root `Application` per environment, pointing at `environments/<env>/cluster`                                         |
| `environments/<env>/cluster/`        | ArgoCD resources for that environment: an `ApplicationSet` for services, one for Helm charts (`config/*.yaml`, ArgoCD itself lives here) |
| `environments/<env>/apps/<service>/` | Kustomize overlay per service: references `manifests/<service>` and applies env-specific config                          |
| `changes/<service>/<change>/`        | A kustomize `Component` that overlays can opt into; this is how a change is promoted between environments                |
| `manifests/`                         | Environment-agnostic base manifests, one directory per service                                                           |

## Bootstrap

Each environment runs on its own cluster (switch `kubectl` context first; requires `helm`, `kubectl`, `yq`, `jq`). Re-running bootstrap is safe; it skips charts that ArgoCD installed itself. A private repo needs credentials registered in ArgoCD before the first sync.

```shell
bin/bootstrap development
bin/bootstrap acceptance
```

## Add a service

1. Add base manifests in `manifests/<service>/` with a `kustomization.yaml`.
2. Add `environments/<env>/apps/<service>/kustomization.yaml` for each environment that should run it. The directory name is the namespace.
3. Commit (and `bin/push-dev` for development, merge to `main` for acceptance); the ApplicationSet picks it up.

## Development on Docker Desktop

Development runs Traefik (`environments/development/cluster/config/traefik.yaml`) as a `LoadBalancer`, which Docker Desktop publishes on `localhost:80/443`. Browsers resolve `*.localhost` to 127.0.0.1, so no hosts entries are needed:

- ArgoCD: http://argocd.localhost (`bin/argocd-password` prints the `admin` password)
- podinfo: http://podinfo.localhost
- Gitea: http://gitea.localhost (`gitea_admin` / `dev-only-password`)

Development ArgoCD reads this repo from an in-cluster Gitea, so you can test without pushing anywhere. `bin/bootstrap development` seeds it; afterwards run `bin/push-dev` after each **commit** to publish `HEAD` to it (force-pushed to `main`; uncommitted changes are not seen). `bin/dev-dns` makes `*.localhost` resolve to Traefik inside the cluster too, and cert-manager with the `local-ca` ClusterIssuer (`manifests/cert-issuer`) issues TLS certificates for them.

## Promote a change

Put the change in `changes/<service>/<date>-<description>/` as a `Component`, and reference it from the overlay under `components:` in `development` first. To promote, add the same reference to `acceptance`. Example: `changes/podinfo/2026-11-10-bump-6.8.0` runs in development only.

## Upgrading ArgoCD

Bump `targetRevision` in `environments/<env>/cluster/config/argocd.yaml` and commit. `bin/bootstrap` is only for a fresh cluster and reads the same file.
