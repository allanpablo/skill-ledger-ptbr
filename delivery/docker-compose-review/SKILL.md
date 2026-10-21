---
name: docker-compose-review
description: Use when writing or reviewing Docker Compose files and Dockerfiles: checks healthchecks and startup order, networks and exposed ports, volumes, secrets, resource limits, image hygiene, and parity between development and production.
---

# Docker Compose Review

Compose files often start as a developer convenience and quietly become the closest thing to a production spec. The review checks that services start in the right order, expose only what they must, keep data where it belongs, and behave in development the way they will in production.

The default output is a **findings table and a parity matrix**. Edit files only when the user asks for it.

## Conventions

- Scope: `compose.yaml` / `docker-compose*.yml`, override files, the Dockerfiles they build, `.env.example`, and whatever describes production (Kubernetes manifests, a prod compose, the deploy docs).
- Compose Specification syntax (no top-level `version:`).
- Every finding cites `file:line` and a reason.
- Unknown production setup goes to **Open questions**; parity can't be judged without it.

## Checklist

**Startup and health**
- Each long-running service has a `healthcheck` that tests readiness (e.g. `pg_isready`, an HTTP `/healthz`), with `interval`, `timeout`, `retries` and `start_period`.
- `depends_on` uses `condition: service_healthy` (or `service_completed_successfully` for migration jobs). Plain `depends_on` only orders start, it doesn't wait.
- Migrations run as a one-shot service or step, not inside the app's entrypoint on every replica.
- The app still retries connections: healthchecks don't replace resilience.
- `restart:` policy stated.

**Networks and ports**
- Only entry points publish ports. Databases and caches stay on internal networks.
- Published ports bound to `127.0.0.1` in development when exposure isn't needed.
- Separate networks when groups of services shouldn't talk.

**Volumes and data**
- Named volumes for data (databases); bind mounts only for source code in development.
- No data written into the container layer.
- Init scripts and seed data are idempotent.

**Configuration and secrets**
- Config through environment, with `.env.example` documenting every variable. Real `.env` is git-ignored.
- Secrets via `secrets:` or the platform's secret store, never baked into images, `ARG`s or committed files.
- No production credentials in development files.

**Images**
- Base images pinned to a version (and digest for production). No `latest`.
- Multi-stage builds; final image minimal (distroless or slim); for Node, only the built output and production dependencies (`npm ci --omit=dev`), never the dev toolchain or source maps you don't ship.
- Runs as a non-root `USER`. Read-only root filesystem where possible.
- `.dockerignore` excludes `.git`, local env files and build outputs.
- Layer order maximizes cache: `package.json` + lockfile and the install step before the source.

**Resources**
- Memory and CPU limits on services that can run away. Log rotation configured for the logging driver.

## Dev/prod parity

The same image (built once) runs everywhere; only configuration changes. Development additions (hot reload, debuggers, bind mounts, admin UIs) live in `compose.override.yaml` or profiles, not in the base file. Backing services use the same major version as production (Postgres 16 locally if production runs 16).

## Format

```
## Findings
| # | File:line | Category | Severity | Issue | Fix |
|---|---|---|---|---|---|

## Parity matrix
| Service | Dev (image/version, config) | Prod | Gap | Risk |

## Open questions
```

Severity: Blocker (secret exposure, data loss, prod-only failure) · Major · Minor · Nit.

## Next

- `ci-pipeline-review` when CI builds these images or runs the stack.
- `release-checklist` for config and version gaps before a deploy.
- `threat-modeling` for exposed services.

## Avoid

- `latest` tags.
- Publishing database ports to `0.0.0.0`.
- Secrets in `environment:` committed to the repo.
- `sleep` in entrypoints to wait for dependencies.
- Running as root by default.
- A dev stack on different major versions than production.
