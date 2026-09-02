# Forge Stack

A self-hosted DevOps platform built from nine open-source tools — Git hosting, CI/CD, container registry, deployment management, code quality, and observability — with zero dependency on proprietary SaaS.

**This isn't a diagram.** Every service listed here is deployed, running, and has processed a real `git push` through the full pipeline: Forgejo → Woodpecker → SonarQube → Harbor → deployed application. See [[Real World Gotchas]] for the honest account of what broke along the way and how it got fixed — that's as much the point of this project as the architecture itself.

## Start here

- **[[Architecture]]** — how the nine services connect, the request path, network topology
- **[[Deploying]]** — the actual bring-up steps, in dependency order
- **[[Demo App]]** — the sample application that proves the CI/CD path, and the real bugs hit deploying it
- **[[Real World Gotchas]]** — every failure encountered running this for real, and the fix

## Per-service pages

| Tool | Role | Replaces |
|---|---|---|
| [[Forgejo]] | Git hosting, PRs, issues, webhooks | GitHub / GitLab |
| [[Woodpecker CI]] | CI/CD pipeline runner | GitHub Actions / CircleCI |
| [[SonarQube]] | Static analysis & quality gates | SonarCloud / CodeClimate |
| [[Harbor]] | Container registry + vulnerability scanning | Docker Hub / ECR |
| [[Portainer]] | Container & stack management | — |
| [[Traefik]] | Reverse proxy, automatic TLS | NGINX + Certbot |
| [[Monitoring]] | Metrics & dashboards (Prometheus + Grafana) | Datadog / New Relic |
| [[Logging]] | Log aggregation (Loki + Promtail) | Datadog Logs / Splunk |
| [[MinIO]] | S3-compatible object storage | AWS S3 |

## The pipeline, in one sentence

Code is pushed to Forgejo, Woodpecker CI tests it and gates it on a SonarQube quality check, builds a container image, and pushes it to Harbor where Trivy scans it for CVEs — Traefik fronts every service with real TLS, and Prometheus/Grafana/Loki give full visibility into what's running.

## Source

- [Main repository](https://github.com/VarshithChand/Open-Source-Infra-Managemanet) — docs, deployable `docker-compose` config, and this wiki's source of truth
- [`demo-app/`](https://github.com/VarshithChand/Open-Source-Infra-Managemanet/tree/main/demo-app) — the sample application (canonical copy lives on the platform's own self-hosted Forgejo)
