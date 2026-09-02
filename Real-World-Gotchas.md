# Real World Gotchas

Every one of these was hit while actually deploying this platform on a live VM — not anticipated in advance, not staged for this page. Each is fixed in the config that's actually in the repo, not worked around by hand and left undocumented. Organized by category; see each service's own wiki page for more detail on the ones specific to it.

## DNS, TLS, and scheme mismatches

- **NXDOMAIN loops burning toward Let's Encrypt's rate limit.** Adding new subdomains and immediately restarting Traefik, before DNS had actually propagated, produced repeated failed ACME attempts against the same hostnames. `dig <host> +short` to confirm actual resolution before letting Traefik retry is cheap insurance against a real rate limit.
- **`http://` baked into app-level "public URL" settings while Traefik serves HTTPS.** Hit this twice, in two different services, for the same underlying reason: [[Forgejo]]'s `ROOT_URL` and [[Woodpecker CI]]'s `WOODPECKER_HOST` both defaulted to the base (HTTP-only) compose file's scheme. The Forgejo case produced cosmetically wrong webhook/clone URLs; the Woodpecker case actually broke login (OAuth redirect URI mismatch against what was registered in Forgejo). Fixed with explicit overrides in the TLS compose layer for both.

## Secrets and the `$` character

- **Compose re-scans a substituted `${VAR}` value for `$` the same way it scans the file itself.** A bcrypt/apr1 password hash (which is full of literal `$` characters) placed into `.env` and referenced via `${VAR}` gets silently mangled unless every `$` is doubled to `$$` in the `.env` file — verified the actual mechanism with `docker compose config`, not just guessed at a fix.
- **A second, different `$`-related bug hit Harbor specifically** — its admin/DB password broke authentication even with a harbor.yml verified correct immediately before install, via a different mechanism than the Compose one above (Harbor's own `prepare` templating, not Docker Compose's interpolation). The practical fix was avoiding `$` in those two passwords entirely rather than fully isolating which internal layer was responsible.
- **Refreshing a credential invalidates it immediately, everywhere it's used.** Regenerating a Harbor robot account's token while debugging one problem (Portainer registry auth) silently broke something unrelated that had been working (the CI pipeline's own push step), because the old token was still stored in a Woodpecker secret. The fix is procedural: update every place a credential is used, immediately, the moment it's rotated — not just the place that prompted the rotation.

## Naming assumptions that didn't hold

- **Harbor robot account names didn't match the documented convention.** Assumed `robot$<project>+<name>`; what Harbor actually created was `robot$<name>`. Every failed login using the assumed format looked like a credential problem, not a naming problem, until the exact string was copied from Harbor's UI instead of derived from the docs.
- **A wizard-generated project key didn't match a hand-written pipeline reference.** SonarQube auto-derives a project key from whatever display name you type unless overridden; the pipeline's `sonar-scanner` command assumed a different (lowercase, slug-style) format. Same lesson as the robot account: check what a tool actually generated, don't assume a naming pattern.

## State that looked reset but wasn't

- **`docker compose down -v` doesn't touch bind-mounted data.** Harbor stores its Postgres data on a host bind mount (`data_volume` in `harbor.yml`), not a Docker-managed volume, so `-v` — which only removes volumes Compose itself manages — has zero effect on it. A password change followed by `down -v` and reinstall silently kept the *original first-ever* password, because Postgres only ever applies `POSTGRES_PASSWORD` to a genuinely empty data directory. Real fix: delete the bind-mounted directory on the host directly before reinstalling.
- **A generated config file gets regenerated, wiping manual edits.** `install.sh` re-runs Harbor's `prepare` step and rebuilds `docker-compose.yml` from `harbor.yml` on every run, including reinstalls — both a manually-added Traefik network/label attachment and a manually-closed direct port exposure reverted after each reinstall, requiring both to be reapplied every time.

## Traefik-specific routing failures

- **A container with two routers and two services needs explicit linking, or both routers silently disable.** [[MinIO]] exposes API and console as separate routers/services on one container; without an explicit `traefik.http.routers.<name>.service=<name>` label per router, Traefik logs "cannot be linked automatically with multiple Services" and drops *both* routers, not just the ambiguous one.
- **A newly-attached container's router can fail to appear even with everything else confirmed correct** — labels present, network attached, no errors even at debug log level. A full cold restart of Traefik (not just waiting for its incremental Docker-event watching to catch up) resolved it every time this was hit.

## Platform limitations that looked like bugs at first

- **Portainer Community Edition has no stack webhooks** — confirmed by actually deploying against it and finding the toggle marked "Business Feature" and disabled, not assumed from documentation. This is the reason the demo app's `deploy` pipeline step is commented out rather than wired to a webhook URL.
- **Portainer's registry-auth injection for raw-YAML stacks proved unreliable** — a registry with valid, CLI-confirmed-working credentials still produced a 401 during stack deployment through the web editor. Worked around by pre-pulling images via CLI (where auth genuinely works) and setting `pull_policy: never`.
- **"Update the stack" didn't reliably recreate a container on a same-tag image change**, even with the new image confirmed cached locally. A direct `docker rm` + `docker run` via CLI was the reliable path every time this was tried, so that's the actual redeploy mechanism documented and used — not the UI action that's supposed to do the same thing.
- **A stale upstream registry** — `gcr.io/cadvisor/cadvisor` stopped receiving new tags after cadvisor moved to `ghcr.io/google/cadvisor` at v0.53.0. Looked like a typo'd image reference; was actually an upstream migration that predated this deployment.
- **A CI platform's default security posture blocked a build step outright.** Woodpecker 3.x runs plugins unprivileged by default; `woodpeckerci/plugin-docker-buildx` needs privileged execution to build images at all. The fix was explicitly allow-listing the plugin via `WOODPECKER_PLUGINS_PRIVILEGED` on the server — a deliberate security default, not a bug, but one that has to be understood and correctly scoped rather than blindly disabled.
