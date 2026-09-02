# Woodpecker CI — Pipeline Runner

Woodpecker is a lightweight, container-native CI/CD engine — a community-maintained fork of Drone. Pipelines are defined as YAML (`.woodpecker.yml`) in the repo itself, and every step runs as its own container.

## Role in this platform

The automation backbone between [[Forgejo]] (trigger) and [[Harbor]]/[[Portainer]] (targets). A typical run: triggered by webhook → tests → [[SonarQube]] quality gate → build → push to Harbor (only on `main`).

## Key features used

- **YAML pipelines checked into the repo** — versioned alongside the code they build
- **Secrets via `environment` + `from_secret`** — not the older step-level `secrets: [name]` list, which current Woodpecker rejects at lint time ("Additional property secrets is not allowed")
- **`WOODPECKER_ADMIN`** — bypasses closed self-registration for specific usernames (verified against Woodpecker's source — it's a genuine bypass, not just a doc claim)
- **`WOODPECKER_PLUGINS_PRIVILEGED`** — required for `woodpeckerci/plugin-docker-buildx` to actually build images; Woodpecker 3.x runs plugins unprivileged by default

## Why Woodpecker over the alternatives

| Option | Trade-off |
|---|---|
| Jenkins | Far heavier to operate for a small platform |
| GitHub Actions | Requires GitHub, unusable against self-hosted Forgejo |
| Drone | Woodpecker is Drone's community fork after Drone's license changed to commercial |

## Real gotchas hit running this

- **`WOODPECKER_HOST` scheme mismatch** — same class of bug as Forgejo's `ROOT_URL`. When left as `http://` under the TLS deployment, Woodpecker constructed an `http://` OAuth `redirect_uri` while the app registered in Forgejo expected `https://` — broke "Login via Forgejo" with a redirect URI mismatch until fixed.
- **`WOODPECKER_GRPC_SECRET` unset** — not fatal (the agent authenticates fine via `WOODPECKER_AGENT_SECRET` alone), but every server restart silently regenerated a random gRPC signing secret, forcing agent reauth each time. Pinned it explicitly for stability.
- **`WOODPECKER_OPEN=false` blocks the very first login** unless the username is also listed in `WOODPECKER_ADMIN` — without it, login fails with "cannot register \<user\>. registration closed," even for the account meant to be the admin.
