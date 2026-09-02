# Logging — Loki + Promtail

Loki is Grafana Labs' log aggregation system — it indexes only metadata labels, not full log text, storing the raw content compressed. Promtail is the agent that tails container logs and ships them to Loki with the right labels attached.

## Role in this platform

Every container's stdout/stderr is picked up by Promtail and shipped to Loki, labeled the same way Prometheus labels metrics — a metrics panel and its corresponding logs use the same labels, so pivoting from "CPU spiked" to "here's what it logged" is one click in Grafana.

## Key features used

- **Docker service discovery** — Promtail auto-discovers containers via the Docker socket, no manual log-path config per service
- **LogQL** — close enough to PromQL that switching between metrics and log queries doesn't require a second mental model

## A note on Promtail's status

Promtail reached end-of-life in March 2026 — Grafana Labs stopped shipping updates and now points new deployments at **Grafana Alloy** instead. This platform still runs Promtail (pinned to its last release) because it's the piece the project set out to demonstrate and it continues to function correctly — verified working via live queries in Grafana Explore, not assumed. Migrating to Alloy is a config-format change, not an architecture change, since Loki stays the log store either way.

## Verified live

`{compose_service=~".+"}` run directly in Grafana's Explore (Loki datasource) returned real log lines during actual deployment work.

## Why Loki over the alternatives

| Option | Trade-off |
|---|---|
| ELK/OpenSearch | Full-text indexing is powerful but resource-heavy for a single-host platform |
| Cloud logging | Per-GB ingestion pricing, vendor tie-in |
