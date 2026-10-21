---
name: threat-modeling
description: Use when designing or changing a system, feature or API that crosses a trust boundary: maps data flows, finds threats with STRIDE, rates their risk, and turns mitigations into requirements and test cases.
---

# Threat Modeling

Asks four questions, in order: what are we building, what can go wrong, what are we going to do about it, and did we do a good job. It is done at design time, when a mitigation costs a line in a spec instead of a rewrite.

The default output is a **threat table with mitigations**. It is a design review, not a penetration test; it ends with what still needs verification.

## Conventions

- Inputs: actors and `RF-NN` / `RNF-NN` from `requirements-gathering`; endpoints and auth rules from `api-design`; data classification from `lgpd-compliance`; ADRs for architecture.
- Mitigations become requirements (`RNF-NN`, new IDs only through `requirements-gathering`) and test cases for `testing`.
- Scope: one feature or change at a time. A whole-system model is only for the first pass or a major redesign.
- Do not invent attackers' capabilities or incidents. Unknowns (hosting, network exposure, third-party guarantees) go to **Open questions**.

## Process

### 1. Model the system
Draw a data-flow diagram (Mermaid or a list) with:
- **External entities**: users, admins, third-party systems.
- **Processes**: services, jobs, functions.
- **Data stores**: databases, caches, queues, buckets, logs.
- **Data flows** between them, labeled with what travels (credentials, personal data, payments).
- **Trust boundaries**: where privilege or ownership changes (internet → API, API → database, your system → vendor).

Threats live where flows cross boundaries. Mark those flows.

### 2. Find threats with STRIDE

| Threat | Violates | Ask | Typical mitigation |
|---|---|---|---|
| **S**poofing | Authentication | Can someone pretend to be another user or service? | Strong auth, MFA, mTLS, signed tokens with short expiry |
| **T**ampering | Integrity | Can data be changed in transit or at rest? | TLS, input validation, signatures, constraints, least-privilege writes |
| **R**epudiation | Non-repudiation | Can someone deny an action we can't prove? | Audit log with actor, time and object, append-only |
| **I**nformation disclosure | Confidentiality | Can data reach someone who shouldn't see it? | Object-level authorization, encryption, minimal responses, no secrets or personal data in logs |
| **D**enial of service | Availability | Can someone exhaust a resource? | Rate limits, size limits, timeouts, quotas, pagination limits |
| **E**levation of privilege | Authorization | Can someone gain rights they shouldn't have? | Server-side checks on every request, deny by default, no mass assignment |

Apply per element: external entities (S, R), processes (all six), data stores (T, I, D, and R for logs), data flows (T, I, D). Also check the usual suspects: broken object-level authorization (IDOR), injection, SSRF, secrets in code or logs, dependency vulnerabilities, and insecure defaults.

### 3. Rate the risk
Likelihood (low/medium/high) × impact (low/medium/high), with one line of reasoning. Impact on personal data follows `lgpd-compliance` (sensitive data raises impact).

### 4. Decide
Per threat: **mitigate**, **eliminate** (remove the feature or data), **transfer** (to a vendor, with the contract stated), or **accept**. An accepted risk needs an owner and a review date, and may deserve an ADR.

### 5. Validate
Each mitigation has a verification: a test case, a configuration check, or a review item. A mitigation with no verification is a hope.

## Format

```
## Scope
<feature/change, in one paragraph; what is out of scope>

## Data-flow diagram
<mermaid or list; trust boundaries marked>

## Threats
| ID | Element / flow | STRIDE | Threat | Likelihood | Impact | Decision | Mitigation | Verification |
|---|---|---|---|---|---|---|---|---|
| T-01 | Internet → API: GET /orders/{id} | I | User reads another user's order by changing the ID | High | High | Mitigate | Object-level check on owner | Test: other user's ID returns 404 |

## Accepted risks
| ID | Owner | Reason | Review on |

## Open questions
```

## Next

- `requirements-gathering` records mitigations as `RNF-NN`.
- `testing` gets one case per verification.
- `observability` logs and alerts on the attacks you mitigated (auth failures, rate-limit hits).
- `architecture-decision-record` for accepted risks and security architecture choices.

## Avoid

- Listing generic threats without tying them to an element of this system.
- Mitigations without verification.
- Treating client-side checks as security.
- Accepting risk without an owner.
- Rating everything high. If everything is critical, nothing is prioritized.
- Recommending a tool or product as the mitigation instead of the control it provides.
