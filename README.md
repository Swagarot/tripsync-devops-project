# TripSync: a DevOps final project

My final project for the **DevOps Professional** course at the Technion (Azrieli
School of Continuing Studies, 2026). It's a real web app, **TripSync**, plus all
the infrastructure around it:
- CI pipelines
- GitOps delivery
- infrastructure as code
- a self-hosted Kubernetes cluster
- an AWS environment
- secrets management
- monitoring and alerts
- tested backups

The app is the vehicle. The point is the path from a commit to a running,
monitored, backed-up service, with every step automated and kept in git.

> **Full documentation:** [TripSync-Documentation.pdf](devops/docs/final/TripSync-Documentation.pdf)
> (23 pages: architecture, pipelines, GitOps, Kubernetes, Terraform, storage,
> security, testing).

<p align="center">
  <img src="docs/screenshots/argocd-app-tree.png" alt="The app in Argo CD: Synced and Healthy" width="900">
</p>

## At a glance

| | |
|---|---|
| **2** independent Jenkins pipelines | one per app, lint → test → build → push → deploy |
| **~90 s** | from a deploy commit to new pods serving traffic |
| **301** automated tests | 235 backend (pytest, real Postgres), 66 frontend (Vitest) |
| **57** AWS resources | VPC + EKS, created and destroyed by Terraform |

## Architecture

```mermaid
flowchart LR
  dev([git push]) --> gh[GitHub]
  gh -- polls --> jenkins[Jenkins<br/>lint · test · build]
  jenkins -- "image tagged with the commit SHA" --> hub[(Docker Hub)]
  jenkins -- "commit new image tag" --> devops[devops/ Helm values]
  devops -- polls --> argo[Argo CD]
  argo -- syncs --> k3s

  subgraph k3s [k3s cluster: homelab, 1 control + 2 workers]
    ingress[ingress-nginx] --> fe[frontend<br/>nginx, React build]
    ingress -- /api --> be[backend<br/>Flask, Gunicorn]
    be --> pg[(PostgreSQL)]
    be --> garage[(Garage<br/>photos, S3 API)]
  end

  user([Browser]) -- HTTPS --> cf[Cloudflare] -- tunnel --> cfd[cloudflared] --> ingress
  hub -. pull .-> k3s
  vault[HashiCorp Vault<br/>outside the cluster] -- External Secrets --> k3s
```

- **Hybrid.** The same images and Helm chart also deploy to **AWS EKS**. Terraform builds it from nothing: its own VPC module, S3 for photos through EKS Pod Identity (no stored keys). Jenkins deploys there with a `TARGET=eks` parameter.
- **Storage.** Longhorn keeps every volume on both workers, and a nightly CronJob backs up the database and photos to an NFS server. A full restore was tested and the row counts matched.
- **Observability.** Prometheus, Grafana, Loki + Alloy for logs, and Alertmanager sending to Discord, with custom alerts and a TripSync dashboard.
- **Security.** No secrets in git, non-root containers, admin UIs reachable only over Tailscale, and no open router ports: the public site comes in through an outbound Cloudflare Tunnel.

## Tech stack

| Area | Tools |
|---|---|
| App | Python (Flask, SQLAlchemy, Alembic), React (Vite, PWA), PostgreSQL, Garage (S3) |
| Containers | Docker (multi-stage builds, non-root), docker compose |
| Kubernetes | k3s, Helm, ingress-nginx, Longhorn, StatefulSets, CronJobs, probes |
| CI/CD | Jenkins (two pipelines), Docker Hub, Argo CD (GitOps) |
| Infrastructure as code | Terraform (k3s add-ons, AWS VPC + EKS, Vault config) |
| Cloud | AWS EKS, VPC, S3, IAM, KMS |
| Secrets | HashiCorp Vault, External Secrets Operator |
| Monitoring | Prometheus, Grafana, Loki, Alloy, Alertmanager → Discord |
| Networking | Cloudflare Tunnel, Tailscale |

## How a change reaches production

1. A push to the backend or frontend is picked up by its **Jenkins** pipeline.
2. Lint (`helm lint` plus flake8 or ESLint) and unit tests run. The backend tests use a throwaway PostgreSQL with every migration applied.
3. The image is built, tagged with the commit SHA, and pushed to Docker Hub.
4. Jenkins **commits the new tag** to `devops/k8s-helm/tripsync/values-k3s.yaml`. On k3s it never touches the cluster; on EKS it runs `helm upgrade` instead.
5. **Argo CD** sees the commit and rolls it out. The new pod starts and passes its readiness probe, and only then is the old one removed.

Every deploy is a git commit, so a rollback is a `git revert`. I did that live during the final presentation.

## Screenshots

| | |
|---|---|
| ![Trip list](docs/screenshots/app-trip-list.png) | ![Trip page](docs/screenshots/app-trip-page.png) |
| The app: your trips | A trip: stays, places, transit, route on the map |
| ![Jenkins pipeline](docs/screenshots/jenkins-backend-pipeline.png) | ![Argo CD history](docs/screenshots/argocd-history.png) |
| Backend pipeline in Jenkins | Deploy history in Argo CD |
| ![Grafana](docs/screenshots/grafana-dashboard.png) | ![Pods](docs/screenshots/kubectl-get-pods.png) |
| TripSync dashboard in Grafana | Every pod in the cluster |
| ![Longhorn](docs/screenshots/longhorn-volumes.png) | ![Vault](docs/screenshots/vault-secret-paths.png) |
| Replicated volumes in Longhorn | Secrets in Vault (paths only) |

## Repository layout

The project was built as three repositories, as the course required. They're
combined here with their full git history:

| Folder | Was | Contents |
|---|---|---|
| [`backend/`](backend) | tripsync-backend | Flask API, migrations, tests, Dockerfile, Jenkinsfile |
| [`frontend/`](frontend) | tripsync-frontend | React PWA, tests, nginx config, Dockerfile, Jenkinsfile |
| [`devops/`](devops) | tripsync-devops | Helm chart, Argo CD, Terraform (k3s + AWS), monitoring, Vault, docs |

## Run it locally

Needs Docker:

```sh
cd devops
docker compose up --build      # then open http://localhost:8080
```

To deploy to a Kubernetes cluster, follow [devops/docs/deploy-yourself.md](devops/docs/deploy-yourself.md).
It was tested on a fresh k3s with no keys.

## Status

The project is finished. The homelab cluster has been shut down, so the public
address no longer answers, and the EKS environment is destroyed between uses
(it's all in Terraform). The original three repositories are archived.
