# Demo App

A minimal, zero-dependency Node.js app whose only job is proving the platform's CI/CD path works end to end — not a real application. Source mirrored at [`demo-app/`](https://github.com/VarshithChand/Open-Source-Infra-Managemanet/tree/main/demo-app) in the main repo (the canonical, actively-built copy lives on the platform's own self-hosted Forgejo, not publicly browsable without login).

## What actually happens on a push

```
git push  →  Forgejo  →  Woodpecker
                             ├─ test            node --test, 3 cases
                             ├─ code-quality     SonarQube quality gate (blocking)
                             └─ build-and-push   image → Harbor, Trivy-scanned
                                                       ↓
                                              manual: docker pull + redeploy
```

The first three stages are fully automatic. The last hop — getting a new image actually running — is manual, and that's a confirmed platform limitation, not an oversight: see [[Portainer]] for why.

## Redeploying, once a build lands in Harbor

```bash
docker pull registry.<domain>/demo/forge-stack-demo-app:latest
docker rm -f forge-stack-demo-app-demo-app-1
docker run -d \
  --name forge-stack-demo-app-demo-app-1 \
  --network forge-edge \
  --restart unless-stopped \
  --label traefik.enable=true \
  --label 'traefik.http.routers.demo-app.rule=Host(`demo.<domain>`)' \
  --label traefik.http.routers.demo-app.entrypoints=websecure \
  --label traefik.http.routers.demo-app.tls.certresolver=le \
  --label traefik.http.services.demo-app.loadbalancer.server.port=3000 \
  registry.<domain>/demo/forge-stack-demo-app:latest
```

This deliberately bypasses Portainer's own stack tracking — its "Update the stack" action didn't reliably recreate the container even after a fresh pull confirmed a new image was cached locally, where a direct `docker rm` + `docker run` worked every time it was tried.

## What the running page actually shows

The live landing page (an SVG pipeline diagram, live-ticking uptime/clock, a "what this proves" breakdown, a tech stack chip row) is server-rendered from a single template string — zero frontend dependencies, matching the app's own zero-runtime-dependency philosophy. `GET /healthz` stays plain JSON for machine health checks.

## Results that are real, not staged

- **SonarQube quality gate**: passed, with real analysis output (32 lines of code, a genuine security rating)
- **Harbor's Trivy scan**: 79 vulnerabilities found in the `node:20-alpine` base image, 0 in the app's own code (zero dependencies to have vulnerabilities in) — a legitimate result illustrating exactly why base-image scanning matters even for trivial apps
- **Grafana dashboard**: real CPU/memory/network history across several actual container restarts during deployment, not synthetic data

See [[Real World Gotchas]] for the full list of what broke building this and how each was actually fixed.
