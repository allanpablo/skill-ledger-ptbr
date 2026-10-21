---
name: release-checklist
description: Use before deploying a release to production: checks migrations, feature flags, rollback plan, observability, communication and timing, and gives a go/no-go recommendation with the blockers.
---

# Release Checklist

A deploy is safe when undoing it is easy and you will know quickly whether you need to. This checklist confirms both before the change reaches users, so that problems are found in a review, not in an incident.

The default output is a **filled checklist with a go/no-go recommendation**. The decision belongs to the user; deploying is never part of this skill.

## Conventions

- Inputs: the release from `release-notes` (version, breaking changes); migration plan from `data-migrations`; SLOs and alerts from `observability`; open risks from `threat-modeling`; CI status from `ci-pipeline-review`.
- Each item is ✅ (done, with evidence), ⚠ (risk accepted, with reason and owner), ❌ (blocker), or N/A (with reason).
- Evidence means a link, a command output or a named person. "Should be fine" is not evidence.
- Scale to the change: a copy fix needs the core items; a schema change or a breaking API needs all of them.

## Checklist

**Scope**
- What ships: version, PRs and commits since the last release. Nothing unreviewed or unmerged.
- Breaking changes listed, with consumers notified.

**Build and tests**
- CI green on the exact commit or artifact being deployed.
- The artifact is the one tested (same image digest), not rebuilt.
- Staging (or equivalent) ran this version, with smoke tests passing.

**Database**
- Migrations are backward compatible with the currently running version (expand phase only; see `data-migrations`).
- Lock and duration risk assessed for large tables; `lock_timeout` set.
- Backfills run separately and are resumable.
- Contract steps (drops) are **not** in this release unless the old code is already gone.
- Backup or point-in-time recovery confirmed recent.

**Feature flags**
- Risky behavior behind a flag, default off, with a kill switch.
- Each flag has an owner and a removal date.
- Flag states for this rollout written down (who sees what, when).

**Rollback**
- How to roll back: previous artifact, flag off, or migration rollback. Steps written and tested at least once.
- Who decides, and the trigger (e.g. error rate above the SLO burn alert for 10 minutes).
- What can't be rolled back (data written in a new format, emails sent, external calls) is named.

**Observability**
- Dashboards and alerts for the changed paths exist and work (see `observability`).
- A watch window after deploy, with a named person watching.
- Success signals known: what "working" looks like in metrics.

**Security and compliance**
- Open `threat-modeling` items for this change are mitigated or accepted with an owner.
- New personal data processing reviewed under `lgpd-compliance`.
- Secrets and config present in the target environment.

**Communication**
- Release notes ready; support briefed on visible changes.
- Users or API consumers notified of breaking changes and maintenance windows.
- The team knows the deploy time and the channel to report problems.

**Timing**
- Not during a freeze or peak traffic; not late on the last working day before people are unavailable.
- The people who can roll back are available for the watch window.

**After deploy**
- Smoke tests in production.
- Decision point at the end of the watch window: keep, roll back, or roll forward.

## Recommendation

- **Go**: no ❌; every ⚠ has an owner.
- **Go with conditions**: no ❌, but ⚠ items need a step first (e.g. "deploy with flag off").
- **No-go**: any ❌. List what clears each one.

## Format

```
# Release <version> — <date/time UTC>

| Area | Item | Status | Evidence / note |
|---|---|---|---|

## Blockers
## Accepted risks (owner)
## Rollback plan
## Recommendation: <Go | Go with conditions | No-go> — <one-line reason>
```

## Next

- `executive-writing` for a go/no-go note to stakeholders.
- `incident-postmortem` if the rollout goes wrong.

## Avoid

- Ticking items without evidence.
- Shipping migrations and the code that needs them as an incompatible pair.
- Flags without a kill switch or a removal date.
- A rollback plan never tried.
- Deploying with nobody watching.
- Deploying as part of this skill.
