# Monitoring — Prometheus + Grafana

Prometheus is a time-series database and scraping engine. Grafana is the visualization layer on top: dashboards, alerting, and a query editor that speaks Prometheus's (and Loki's) query languages natively.

## Role in this platform

Every container is scraped via `cadvisor` (per-container CPU/memory/network) and `node-exporter` (host-level metrics); Prometheus is the single collection point, Grafana the single pane of glass.

## Key features used

- **`cadvisor` + `node-exporter` targets** — container and host metrics without instrumenting every app individually
- **Provisioned datasources** (`deploy/grafana/provisioning/datasources/`) — Prometheus and Loki wired in automatically on first boot, no manual clicking
- **Provisioned dashboards** (`deploy/grafana/provisioning/dashboards/`) — a live dashboard for the demo app (container status, CPU, memory, network, live logs) ships as code, not as a one-off manual import

## Verified live, not just configured

Confirmed via Grafana's Explore feature running raw PromQL (`up`, `container_memory_usage_bytes{...}`) directly against Prometheus, and the provisioned dashboard showing real CPU/memory/network history across multiple container restarts during actual deployment work — not synthetic data.

## Why Prometheus/Grafana over the alternatives

| Option | Trade-off |
|---|---|
| Datadog / New Relic | Per-host/metric SaaS pricing, data leaves your infrastructure |
| CloudWatch | Cloud-provider specific |

## Real gotcha hit running this

The Grafana admin login isn't your personal account — it's whatever `GRAFANA_ADMIN_USER`/`GRAFANA_ADMIN_PASSWORD` were set to in `.env`. An easy mix-up mid-deployment when several other services' logins *are* tied to a personal username.
