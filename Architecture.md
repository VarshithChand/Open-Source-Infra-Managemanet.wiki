# Architecture

The platform is organized into four layers. Every web-facing service sits behind a single reverse proxy ([[Traefik]]), so there is one entry point, one place TLS is terminated, and one place routing rules live.

```mermaid
flowchart TB
    subgraph Edge["Edge Layer"]
        Traefik[Traefik]
    end

    subgraph Delivery["Delivery Layer"]
        Forgejo[Forgejo]
        Woodpecker[Woodpecker CI]
        Sonar[SonarQube]
        Harbor[Harbor]
    end

    subgraph Runtime["Runtime Layer"]
        Portainer[Portainer]
        Apps[[Deployed Containers]]
        MinIO[(MinIO)]
    end

    subgraph Observability["Observability Layer"]
        Prometheus[Prometheus]
        Loki[Loki]
        Promtail[Promtail]
        Grafana[Grafana]
    end

    Traefik --> Delivery
    Traefik --> Runtime
    Traefik --> Grafana

    Forgejo -->|webhook| Woodpecker
    Woodpecker --> Sonar
    Woodpecker --> Harbor
    Woodpecker --> MinIO
    Harbor -->|deploy trigger| Portainer
    Portainer --> Apps

    Apps --> Prometheus
    Apps --> Promtail
    Promtail --> Loki
    Prometheus --> Grafana
    Loki --> Grafana
```

## Layer by layer

### 1. Edge layer — Traefik

The single ingress point for the whole platform. It watches the Docker socket, auto-discovers services via container labels, and handles:

- Routing each subdomain (`forgejo.`, `ci.`, `registry.`, etc.) to the right container
- Automatic TLS certificate issuance and renewal (Let's Encrypt / ACME)
- Middleware: basic auth on internal-only dashboards, HTTP→HTTPS redirect

See [[Traefik]] for the router/service label patterns and a real bug (ambiguous router-to-service linking on a multi-router container) hit running this.

### 2. Delivery layer — Forgejo → Woodpecker → SonarQube → Harbor

The CI/CD path:

1. A developer pushes a commit or opens a PR against a repo hosted on [[Forgejo]].
2. Forgejo fires a webhook to [[Woodpecker CI]], which picks up the pipeline defined in `.woodpecker.yml`.
3. The pipeline runs: tests, a [[SonarQube]] quality gate (blocking), build, and a push to [[Harbor]], which scans the image for CVEs via Trivy before it's pullable.
4. On success, a deploy step redeploys the target application.

### 3. Runtime layer — Portainer, deployed apps, MinIO

[[Portainer]] is the operational control plane for containers on the host. [[MinIO]] provides S3-compatible object storage — used here as the target for a real nightly database backup job, not just a documented placeholder.

### 4. Observability layer — Prometheus, Grafana, Loki, Promtail

[[Monitoring]] (Prometheus scraping every container, Grafana visualizing it) and [[Logging]] (Promtail shipping logs to Loki) share Grafana as the single pane of glass — a dashboard panel and its underlying logs are one click apart.

## Network topology

All services share one Docker bridge network (`forge-edge`) that Traefik is attached to; back-end-only dependencies (databases) sit on a second, internal-only network (`forge-internal`) that Traefik never touches.

## Design decisions worth calling out

- **Woodpecker over Jenkins/Drone** — Woodpecker is Drone's community-maintained fork; lightweight, YAML-native pipelines appropriate for a self-hosted box rather than a dedicated CI cluster.
- **Forgejo over Gitea** — Forgejo is Gitea's community fork, governed as a non-profit, avoiding dependency on a single commercial entity's roadmap.
- **Harbor over a bare registry** — adds RBAC, image signing, replication, and vulnerability scanning on top of the OCI registry spec.
- **Loki instead of the ELK stack** — Loki only indexes metadata (labels), not full log text, dramatically cheaper to run at small scale while integrating natively with Grafana and Prometheus's label model.
- **A shared Postgres instance** for Forgejo + SonarQube, each with its own database and role — one fewer container to operate than a database-per-service layout.
