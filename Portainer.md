# Portainer — Deployment & Container Management

A web UI for managing Docker containers, stacks, images, volumes, and networks without needing to SSH into the host for routine operations.

## Role in this platform

The runtime control plane. In principle, the last stop in the CI/CD path: once [[Harbor]] has a scanned, tagged image, a webhook call to Portainer would redeploy the relevant stack. In practice, on Community Edition, it isn't — see the gotcha below.

## Real gotcha hit running this — a genuine platform limitation, not a misconfiguration

**Portainer Community Edition does not support stack webhooks.** The "Create a Stack webhook" toggle is present in the UI but marked **Business Feature** and disabled — confirmed by actually deploying against it, not assumed from reading docs. This means there is no built-in way for "a new image landed in Harbor" to automatically trigger a redeploy on CE. The `deploy` step in the demo app's pipeline is deliberately commented out for this reason; redeploying currently means pulling the new image and recreating the container manually (or scripting an API-token-based call to Portainer's regular REST endpoints instead of relying on a webhook).

**A second, separate issue**: even with a registry correctly configured in Portainer (Registries → Add registry → Custom registry) and valid credentials confirmed via a direct `docker login`, stack deployment through the web editor still failed to pull with a 401 — Portainer's registry-auth injection for raw-YAML stacks proved unreliable in practice. Worked around by pre-pulling the image via CLI (where auth genuinely works) and setting `pull_policy: never` in the stack so Compose never attempts its own pull.

**A third**: "Update the stack" in Portainer's UI didn't reliably pick up a same-tag image change even after a fresh `docker pull` confirmed the new image was cached locally — a plain `docker rm` + `docker run` via CLI worked every time it was tried, where the UI action didn't. The reliable redeploy path ended up bypassing Portainer's stack tracking entirely for this reason.

See [[Demo App]] for the exact commands used.
