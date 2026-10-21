# My Skill Ledger

Personal skills for engineering and app production, grouped by purpose. Each skill is a folder with a `SKILL.md`; the folder name matches the skill's `name`.

## Catalog

### product
| Skill | Purpose |
|---|---|
| [product-evaluation](product/product-evaluation/SKILL.md) | Stress-test a product idea and return a GO / WEAK GO / NO-GO verdict. |

### requirements
| Skill | Purpose |
|---|---|
| [requirements-elicitation](requirements/requirements-elicitation/SKILL.md) | Draw knowledge out of stakeholders and record sourced findings, conflicts and gaps. |
| [requirements-gathering](requirements/requirements-gathering/SKILL.md) | Turn findings into a verifiable requirements specification. |

### planning
| Skill | Purpose |
|---|---|
| [backlog-slicing](planning/backlog-slicing/SKILL.md) | Split requirements into small vertical stories with acceptance criteria and sizes. |

### design
| Skill | Purpose |
|---|---|
| [event-storming](design/event-storming/SKILL.md) | Discover domain events, commands, policies and hotspots before modeling. |
| [bounded-context-mapping](design/bounded-context-mapping/SKILL.md) | Map bounded contexts and their relationships (Customer–Supplier, ACL, Shared Kernel…). |
| [domain-modeling](design/domain-modeling/SKILL.md) | Model aggregates, entities, value objects, invariants and policies. |
| [architecture-decision-record](design/architecture-decision-record/SKILL.md) | Record a technical decision with alternatives, consequences and reversibility. |
| [technical-spike](design/technical-spike/SKILL.md) | Plan and record a time-boxed proof of concept for a technical uncertainty. |
| [api-design](design/api-design/SKILL.md) | Design an HTTP contract from the domain model and draft its OpenAPI. |
| [data-migrations](design/data-migrations/SKILL.md) | Map aggregates to a schema and plan zero-downtime migrations with rollbacks. |

### quality
| Skill | Purpose |
|---|---|
| [testing](quality/testing/SKILL.md) | Decide what to test and where, in any language, following the codebase's idioms. |

### typescript
| Skill | Purpose |
|---|---|
| [ts-module-layout](typescript/ts-module-layout/SKILL.md) | Organize modules by context, without cycles, barrel files or generic folders; enforce the rules in CI. |
| [ts-async-patterns](typescript/ts-async-patterns/SKILL.md) | Choose bounded concurrency, AbortSignal timeouts, backpressure and graceful shutdown deliberately. |
| [ts-testing](typescript/ts-testing/SKILL.md) | TypeScript/JavaScript idioms for writing the tests. Use with `testing`. |
| [ts-code-review](typescript/ts-code-review/SKILL.md) | Review TS/JS code for type safety, boundaries, errors, async leaks, coupling and idioms. |

### security
| Skill | Purpose |
|---|---|
| [threat-modeling](security/threat-modeling/SKILL.md) | Find threats with STRIDE and turn mitigations into requirements and tests. |

### operations
| Skill | Purpose |
|---|---|
| [observability](operations/observability/SKILL.md) | Derive SLOs, metrics, logs, traces and alerts from the requirements. |
| [query-performance](operations/query-performance/SKILL.md) | Read EXPLAIN ANALYZE plans and propose indexes and rewrites. |
| [incident-postmortem](operations/incident-postmortem/SKILL.md) | Write a blameless postmortem with timeline, contributing factors and actions. |

### delivery
| Skill | Purpose |
|---|---|
| [ci-pipeline-review](delivery/ci-pipeline-review/SKILL.md) | Review GitHub Actions for caching, matrix, gates, secrets and permissions. |
| [docker-compose-review](delivery/docker-compose-review/SKILL.md) | Review healthchecks, networks, volumes, images and dev/prod parity. |
| [release-checklist](delivery/release-checklist/SKILL.md) | Go/no-go check of migrations, flags, rollback, observability and communication. |

### ai
| Skill | Purpose |
|---|---|
| [prompt-spec](ai/prompt-spec/SKILL.md) | Write directive backend/frontend prompts for coding agents, code analysis first. |

### compliance
| Skill | Purpose |
|---|---|
| [lgpd-compliance](compliance/lgpd-compliance/SKILL.md) | Classify personal data under LGPD and derive legal bases, retention and controls. |

### communication
| Skill | Purpose |
|---|---|
| [executive-writing](communication/executive-writing/SKILL.md) | Turn analyses into decision-oriented summaries, memos and announcements. |

### git
| Skill | Purpose |
|---|---|
| [commit-message](git/commit-message/SKILL.md) | Write Conventional Commits messages from the diff and branch purpose; commit on approval. |
| [pull-request](git/pull-request/SKILL.md) | Write a PR title and body from the branch; open it on approval. |
| [release-notes](git/release-notes/SKILL.md) | Pick the semver bump and write user-facing release notes; tag on approval. |

## Typical chain

`product-evaluation` → `requirements-elicitation` → `event-storming` → `requirements-gathering` → `backlog-slicing` → `bounded-context-mapping` → `domain-modeling` / `api-design` / `data-migrations` / `ts-module-layout` / `architecture-decision-record` / `technical-spike` → `threat-modeling` → `prompt-spec` (when an agent implements) → `testing` + `ts-testing` → `ts-code-review` → `observability` → `commit-message` → `pull-request` → `ci-pipeline-review` → `release-checklist` → `release-notes` → `executive-writing`

`lgpd-compliance` runs alongside any step that touches personal data. `commit-message` closes any step that changes the repository. `ts-async-patterns` applies whenever TypeScript/JavaScript code needs concurrency, and `docker-compose-review` whenever compose files or Dockerfiles change. `query-performance` and `incident-postmortem` run on demand in production.

## Installing

Tools expect one folder per skill, not the catalogs. Link or upload the leaf folders, e.g.:

```sh
ln -s "$PWD"/*/*/ ~/.claude/skills/
```
