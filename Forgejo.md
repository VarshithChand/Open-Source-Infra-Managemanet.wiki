# Forgejo — Git Hosting

Forgejo is a self-hosted, lightweight Git forge — a community-governed fork of Gitea. Repository hosting, pull requests, issue tracking, webhooks: the same core experience as GitHub, running entirely on infrastructure you control.

## Role in this platform

Forgejo is the source of truth. Every pipeline starts here: a push or merged PR fires a webhook that triggers [[Woodpecker CI]]. It's also where OAuth applications are registered so other services (Woodpecker) can authenticate against it.

## Key features used

- **Branch protection** — `main` requires passing CI and review before merge
- **Webhooks** — push/PR events notify Woodpecker
- **OAuth2 provider** — Woodpecker authenticates via "Sign in with Forgejo," no separate credential store
- **Personal access tokens** — used for scripted `git push` (repo-scoped, `write:repository` permission)

## Why Forgejo over the alternatives

| Option | Trade-off |
|---|---|
| GitHub | Not self-hostable; free tier limits on private CI minutes |
| GitLab CE | Heavier resource footprint; bundles its own CI (redundant with Woodpecker here) |
| Gitea | Forgejo is Gitea's community/non-profit fork — same footprint, governance not tied to one company |

## Real gotcha hit running this

The `ROOT_URL` config value (`FORGEJO__server__ROOT_URL`) has to match the actual public scheme. It defaulted to `http://` in the base compose file; once TLS was layered on for the VM deployment, Forgejo kept generating `http://` webhook and clone URLs while the site itself served HTTPS — inconsistent, though not immediately fatal. Fixed with an explicit override in the TLS compose overlay. See [[Real World Gotchas]] for the same class of bug hitting Woodpecker's OAuth redirect too.
