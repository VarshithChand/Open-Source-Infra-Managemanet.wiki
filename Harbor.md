# Harbor — Container Registry

Harbor is a CNCF-graduated container registry that goes beyond a bare OCI registry: RBAC, image vulnerability scanning (via Trivy), image signing, replication, and retention policy.

## Role in this platform

Where every built image lands and where deployable images are gated. [[Woodpecker CI]] pushes here after a successful build; Harbor scans each image for known CVEs before it's pullable — 79 found in the demo app's `node:20-alpine` base image on first scan, 0 in the app itself (zero dependencies), a genuinely useful result rather than a staged demo.

## Real gotchas hit running this — the big ones

Harbor produced more real debugging than any other service in this stack. In order encountered:

1. **`gcr.io/cadvisor/cadvisor` is stale.** Unrelated to Harbor itself, but discovered while wiring up the observability stack — cadvisor moved to `ghcr.io/google/cadvisor` at v0.53.0; the old registry never got newer tags, causing a "not found" pull error that looked like a typo but was a genuine upstream registry migration.

2. **Robot account naming didn't match the documented convention.** Harbor's docs describe robot account names as `robot$<project>+<name>`. What actually got created was `robot$<name>` — no project prefix. Every `docker login` and Portainer registry-auth attempt using the assumed format failed with a generic 401, which looked like a credential problem, not a naming problem, until the exact string was copied directly from Harbor's UI instead of assumed.

3. **`docker compose down -v` doesn't reset Harbor's database.** Harbor stores Postgres data on a host bind mount (`data_volume` in `harbor.yml`), not a Docker-managed volume — `-v` only removes volumes Compose itself manages. A password change in `harbor.yml`, followed by `down -v` and reinstall, silently kept the *original first-ever* password, because Postgres only applies `POSTGRES_PASSWORD` on a genuinely empty data directory. The actual fix required deleting the bind-mounted directory on the host directly.

4. **A `$` in the admin/DB password broke authentication in a way distinct from the well-known Compose `$$`-escaping issue.** Even with a harbor.yml verified correct via `grep` immediately before install, login failed. Root cause wasn't fully isolated (some layer of Harbor's own `prepare` templating mangling it); the practical fix was simply not using `$` in these two specific passwords.

5. **`install.sh` regenerates `docker-compose.yml` from `harbor.yml` on every run** — including reinstalls. Both the Traefik network/label attachment and a manually-closed direct port exposure (`8081:8080` bypassing Traefik) silently reverted on the next reinstall, requiring both fixes to be reapplied.

Full narrative and exact commands: see the main repo's [`deploy/harbor/README.md`](https://github.com/VarshithChand/Open-Source-Infra-Managemanet/blob/main/deploy/harbor/README.md).

## Why Harbor over the alternatives

| Option | Trade-off |
|---|---|
| Docker Hub | Rate limits, private repos are paid, no self-hosted option |
| Bare `registry:2` | No scanning, no RBAC, no UI |
| AWS ECR/GCR | Ties the platform to a specific cloud provider |
