---
name: ci-pipeline-review
description: Use when writing or reviewing GitHub Actions workflows: checks triggers, concurrency, caching, matrix, quality gates, secrets and permissions, action pinning, timeouts and cost, and reports findings ranked by severity.
---

# CI Pipeline Review

A pipeline is a gate. It must stop broken or unsafe code reliably, quickly enough that people don't route around it, and without becoming an attack path into the repository or the cloud.

The default output is a **findings table**. Edit workflow files only when the user asks for it.

## Conventions

- Scope: `.github/workflows/*.yml`, composite actions in `.github/actions/`, and the repo settings the user can share (branch protection, required checks, environments).
- Inputs: the commands the project actually uses (package scripts, Makefile) and the testing split from `testing` (fast suite vs integration).
- Existing structure wins unless it causes a finding.
- Every finding cites `file:line` and a reason.

## Checklist

**Triggers and concurrency**
- `pull_request` for checks; `push` on the default branch for builds and deploys. Path filters only when they can't skip required checks.
- `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true }` for PR workflows; never cancel deploys mid-run.
- Scheduled and manual (`workflow_dispatch`) triggers have a purpose.

**Speed and caching**
- Dependency cache keyed on lockfiles (`actions/setup-node` with `cache: npm|pnpm|yarn`, installs with `npm ci` / `pnpm install --frozen-lockfile`).
- Build/test cache where the tool supports it. Docker layer cache (`cache-from`/`cache-to: type=gha`).
- Independent jobs run in parallel; `needs:` only for real dependencies.
- Matrix only where it pays (Node versions in `engines`, or OSes the project actually ships). `fail-fast` stated deliberately.
- `timeout-minutes` on every job.

**Gates**
- Order: format/lint → type check (`tsc --noEmit`) → unit tests → build → integration tests → deploy.
- The same commands developers run locally (`make test`), not a separate script that drifts.
- Required status checks on the default branch match the job names. A renamed job silently drops its gate.
- Deploys go through `environment:` with protection rules; production needs approval or a release tag.

**Security**
- Top-level `permissions: contents: read`; widen per job only as needed.
- OIDC (`id-token: write`) to cloud providers instead of long-lived keys in secrets.
- `pull_request_target` and `workflow_run` never check out and run untrusted PR code with secrets.
- No `${{ github.event.* }}` interpolated directly into `run:` scripts (script injection). Pass through `env:`.
- Third-party actions pinned to a full commit SHA, with the version in a comment. Dependabot or Renovate updates them.
- Secrets never echoed; masked values not transformed into unmasked ones.

**Reliability and cost**
- Flaky tests quarantined with an issue, not retried silently.
- Artifacts with `retention-days`; no large artifacts on every PR.
- Runner size fits the job.

## Severity

Blocker (security hole, gate that doesn't gate) · Major (slow or flaky enough to be bypassed, missing timeout) · Minor (cost, clarity) · Nit.

## Format

```
## Summary
<pipeline shape, total duration if known, blockers count>

## Findings
| # | File:line | Category | Severity | Issue | Fix |
|---|---|---|---|---|---|

## Suggested changes
<YAML snippets, only on request>
```

## Next

- `commit-message`: `ci:` commits for the fixes.
- `release-checklist` relies on the gates being real.
- `docker-compose-review` when CI builds or runs containers.

## Avoid

- Actions pinned to `@main` or a mutable tag.
- `permissions: write-all` or no `permissions` block.
- `continue-on-error: true` on required steps.
- Separate CI-only scripts that diverge from local commands.
- Recommending a matrix "for completeness".
- Rewriting the whole pipeline when a few findings fix it.
