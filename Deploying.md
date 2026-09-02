# Deploying

Real, working configuration lives in [`deploy/`](https://github.com/VarshithChand/Open-Source-Infra-Managemanet/tree/main/deploy) in the main repo — not illustrative snippets. Full step-by-step: [`deploy/README.md`](https://github.com/VarshithChand/Open-Source-Infra-Managemanet/blob/main/deploy/README.md).

## Quickstart

```bash
cd deploy
./setup.sh <your-domain>   # or ./setup.sh localhost for a no-DNS local test
```

That's genuinely "clone it, run it": the script generates every credential (alphanumeric only, deliberately — see [[Real World Gotchas]] for why a literal `$` in a password is worth avoiding entirely), sets `vm.max_map_count`, and brings up Traefik, Postgres, Forgejo, SonarQube, Portainer, MinIO, the full observability stack, and the backup job — waiting for each to actually be healthy, not just started. Works as-is with `DOMAIN=localhost` for a local test, or a real domain plus DNS already pointed at the host for a VM deployment with automatic HTTPS.

What it can't do — because it's inherent to five tools' own first-run flows, not a gap in the script — is the bootstrap order below. The script prints these same steps at the end, in order.

## Bootstrap order

1. **Traefik + Postgres** — nothing else is reachable, or has anywhere to store data, until these exist
2. **[[Forgejo]]** — complete its first-run install screen before continuing
3. **[[Woodpecker CI]]** — needs an OAuth2 application registered in Forgejo first (manual, one-time)
4. **[[SonarQube]]** — generate a token once logged in, store it as a Woodpecker secret
5. **[[Harbor]]** — installed separately (its own installer, not part of the main compose file), then registered as a push target via a robot account
6. **[[Portainer]]** — deploys the application stack; Community Edition has no stack-webhook auto-redeploy, confirmed by hitting it directly — see [[Real World Gotchas]]
7. **Prometheus / node-exporter / cadvisor / Loki / Promtail / Grafana** — no dependency on anything above
8. **MinIO + backup job** — nightly Postgres dump target

## What's actually in `deploy/`

```
deploy/
├── README.md                    quickstart, bootstrap steps, access URLs
├── setup.sh                     one-command bootstrap
├── docker-compose.yml           base stack (HTTP, DOMAIN=localhost-ready)
├── docker-compose.tls.yml       overlay for a VM deployment (HTTPS via Let's Encrypt)
├── .env.example
├── postgres/backup.sh           real nightly Postgres -> MinIO backup job
├── prometheus/prometheus.yml
├── loki/loki-config.yaml
├── promtail/promtail-config.yaml
├── grafana/provisioning/        datasources + a live dashboard, both auto-loaded
├── apps/demo-app/               the demo app's own Portainer deployment stack
└── harbor/README.md             Harbor's separate installer + real gotchas hit running it
```

## Backups

The `backup` service dumps every database on the shared Postgres instance (Forgejo, SonarQube) and uploads each to a versioned MinIO bucket. It runs once immediately on container start, then on a fixed interval (default 24h) — a sleep loop, not wall-clock-pinned like real cron, which is a known simplification worth revisiting for anything beyond a reference deployment.

Harbor's own database and Grafana's state aren't covered by this job — see [[Harbor]] for how Harbor manages its own data.
