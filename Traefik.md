# Traefik — Reverse Proxy & Edge Router

A reverse proxy designed around dynamic service discovery — it watches the Docker API directly and builds its routing table from container labels, no static config file to edit per service.

## Role in this platform

The single entry point for every web-facing service. Nothing is exposed directly on its own host port; every service joins the shared `forge-edge` network and gets a few labels, and Traefik does the rest.

## Key features used

- **Docker provider** — routing rules live as labels on each service's own compose definition
- **Automatic TLS via ACME/Let's Encrypt** — every subdomain gets a valid certificate issued and renewed automatically
- **`traefik.docker.network`** — required when a container sits on multiple Docker networks, to tell Traefik which one to route through

## Real gotchas hit running this

- **Multi-router, multi-service ambiguity.** MinIO exposes two routers (API and console) on one container, backed by two different services. Without an explicit `traefik.http.routers.<name>.service=<name>` label on each router, Traefik logs "Router X cannot be linked automatically with multiple Services" and disables *both* routers entirely — not a partial failure, a total one, until the disambiguating label was added.
- **A newly-attached container's router can silently not appear** even with confirmed-correct labels and network membership — happened with Harbor's proxy container after a Portainer-driven network attachment. A full `docker compose restart traefik` (a cold restart, which forces a complete re-scan rather than relying on incremental Docker event watching) resolved it every time this was hit; the router just wasn't showing up from the incremental watch path.
- **Let's Encrypt rate limits are a real constraint during iterative debugging** — repeated failed certificate attempts against unresolved DNS records (before records had actually propagated) burn toward Let's Encrypt's per-hostname failure rate limit. Worth checking `dig <host> +short` actually resolves before letting Traefik retry ACME challenges against it.
