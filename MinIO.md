# MinIO — Object Storage

A high-performance, S3-API-compatible object storage server. Anything written with the AWS S3 SDK/CLI works against MinIO unmodified.

## Role in this platform

The backup target for the shared Postgres instance — a real, working `backup` service (`deploy/postgres/backup.sh`) dumps every database (Forgejo, SonarQube) and uploads each to a versioned MinIO bucket, running once immediately on start and then on an interval. Not just documented as a plan — deployed and confirmed producing actual dumps in the bucket.

## Key features used

- **S3 API compatibility** — the `mc` CLI works against it exactly like a real S3 endpoint
- **Bucket versioning** — enabled on the backup bucket, so a bad nightly dump doesn't overwrite the last-known-good one
- **Console UI** — separate from the S3 API port, reachable at its own subdomain for browsing buckets directly

## Why MinIO over the alternatives

| Option | Trade-off |
|---|---|
| AWS S3 | Recurring cost, data leaves self-hosted infrastructure |
| A shared Docker volume | No API, no versioning, no per-service access control |

## Note

MinIO's public Docker Hub image stopped receiving new tags after a 2025 licensing change — the pinned release in this platform's `docker-compose.yml` is the last publicly available one. Fine for a reference deployment; worth re-evaluating before treating this as a starting point for production.
