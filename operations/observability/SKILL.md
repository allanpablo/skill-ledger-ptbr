---
name: observability
description: Use when preparing a service or feature for production: derives SLIs and SLOs from non-functional requirements, plans metrics, structured logs and traces, and defines symptom-based alerts with a runbook stub each.
---

# Observability

A system is observable when you can answer a new question about its behavior in production without shipping new code. The goal is not dashboards: it is knowing users are hurting before they tell you, and finding why fast.

The default output is an **observability plan**: SLOs, signals and alerts. Write instrumentation code only when the user asks for it.

## Conventions

- Inputs: measurable `RNF-NN` from `requirements-gathering`; endpoints from `api-design`; personal data classification from `lgpd-compliance`; security events from `threat-modeling`.
- Follow the codebase: its logging library, metrics backend and tracing setup. Default to [OpenTelemetry](https://opentelemetry.io/) and its semantic conventions when nothing exists.
- Unknown traffic, targets or on-call arrangements go to **Open questions**. Do not invent SLO targets; derive them or ask.

## SLIs and SLOs

- An **SLI** measures what the user experiences, as a ratio of good events to valid events: availability (non-5xx responses / all responses), latency (requests under X ms / all requests), freshness, correctness.
- An **SLO** is the target for an SLI over a window: "99.5% of `POST /orders` under 300 ms over 28 days".
- Derive each SLO from an `RNF-NN`. When the requirement isn't measurable, send it back to `requirements-gathering`.
- The **error budget** (100% − SLO) is what alerts and release decisions spend.
- Few SLOs, on user journeys that matter. Not one per endpoint.

## Metrics

- **RED** for request-driven services: Rate, Errors, Duration (as a histogram, never an average).
- **USE** for resources: Utilization, Saturation, Errors (pools, queues, CPU, memory).
- **Business metrics** that tell whether the feature works: orders created, payments failed.
- Labels with bounded cardinality only: route template, method, status class. Never user IDs, emails or raw URLs.

## Logs

- Structured (JSON), one event per line, with `timestamp`, `level`, `message`, `service`, `trace_id`, and the domain identifiers needed to investigate (order ID, not the customer's name).
- Levels mean something: `error` needs action; `warn` is unexpected but handled; `info` is a business or lifecycle event; `debug` is off in production.
- **No personal data, secrets or tokens** in logs (per `lgpd-compliance`). When an identifier is needed, use a pseudonymous ID.
- Log at boundaries and decisions, not on every line. Log each error once, where it is handled.
- Security events from `threat-modeling` (auth failures, permission denials, rate-limit hits) are logged with the actor and the object.

## Traces

- Propagate context across every boundary: HTTP, queues, jobs (W3C Trace Context).
- Spans for incoming requests, outgoing calls, database queries and queue operations, with semantic attributes.
- Sample by rate, but keep all error and slow traces when the backend supports tail sampling.

## Alerts

- Alert on **symptoms** users feel (SLO burn rate), not on causes (CPU at 80%).
- Use multi-window burn-rate alerts: fast burn pages (e.g. 2% of the budget in 1 h), slow burn opens a ticket (e.g. 10% in 3 days).
- Every page is actionable, urgent and needs a human. Anything else is a ticket or a dashboard.
- Every alert links to a runbook stub: what it means, first checks, mitigation, escalation.

## Format

```
## SLOs
| SLO | SLI (good / valid) | Target | Window | From |
|---|---|---|---|---|
| Order creation latency | POST /orders < 300 ms / all POST /orders | 99.5% | 28d | RNF-03 |

## Metrics
| Name | Type | Labels | Purpose |

## Logs
<events per use case: level, message, fields>

## Traces
<boundaries instrumented, sampling>

## Alerts
| Alert | Condition | Severity (page/ticket) | Runbook |

## Runbook stubs
### <Alert>
Meaning: … First checks: … Mitigation: … Escalation: …

## Open questions
```

## Next

- `testing`: assert that critical business events and errors are logged and metered.
- `pull-request`: list the new signals and alerts under "What".

## Avoid

- Alerting on every cause metric.
- Averages for latency.
- High-cardinality labels.
- Personal data, secrets or full request bodies in logs or span attributes.
- SLOs at 100%, or targets pulled from nowhere.
- Dashboards nobody looks at instead of alerts that matter.
