---
name: api-design
description: Use when designing or reviewing an HTTP API: derives resources from the domain model, defines methods, status codes, error model, pagination, idempotency, versioning and authorization per endpoint, and drafts an OpenAPI contract.
---

# API Design

An API is a contract that outlives its first implementation. Clients will depend on every field, status code and error you expose, so the cheapest time to get them right is before the first client exists.

The default output is an **endpoint specification and an OpenAPI 3.1 skeleton**. Write handler code only when the user asks for it.

## Conventions

- Inputs: aggregates, invariants and domain events from `domain-modeling`; `RF-NN` / `RNF-NN` from `requirements-gathering`; data classification from `lgpd-compliance`.
- Resource and field names in the ubiquitous language, as in the domain model. Pick one case style for JSON fields (`camelCase` or `snake_case`) and use it everywhere.
- Follow the codebase: an existing API's style, error format and versioning win over this skill's defaults. When the API is gRPC or GraphQL, apply the same rules in that protocol's idioms.
- Unknowns go to **Open questions**. Do not invent consumers, limits or SLAs.

## From the domain model to resources

- **Aggregate root** → collection + item resource (`/orders`, `/orders/{orderId}`). Entities inside an aggregate are reached through the root (`/orders/{orderId}/items`), never as independent top-level resources.
- **Value objects** → nested JSON objects, validated as a whole (`period: {start, end}`), never split into loose fields.
- **Behavior / state transition** that is not plain field editing → an action sub-resource (`POST /orders/{orderId}/cancel`), not `PATCH status`. The invariants of the transition stay on the server.
- **Domain event** → webhook or event payload, when a consumer needs to react.
- **Invariant violation** → `409` or `422` with a specific error type, never `500`.
- **Read models** that cross aggregates → separate query endpoints, read-only.

## Rules

- **Methods**: `GET` safe; `PUT` and `DELETE` idempotent; `POST` creates or runs an action; `PATCH` partial update (JSON Merge Patch unless the codebase uses another format).
- **Status codes**: `200`, `201` + `Location`, `202` for async work, `204`; `400` malformed, `401` unauthenticated, `403` forbidden, `404`, `409` state conflict, `412` precondition failed, `422` rule violation, `429` rate limited. `5xx` only for server faults.
- **Errors**: [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) `application/problem+json` with a stable `type` URI per error kind, plus `errors[]` with field pointers for validation. Clients branch on `type`, never on `detail`.
- **Pagination**: cursor-based for lists that grow (`?limit=&cursor=`, response `nextCursor`); offset only for small, stable lists. Always a maximum `limit`.
- **Filtering and sorting**: explicit allowed fields only (`?status=open&sort=-createdAt`).
- **Idempotency**: `POST` that creates or charges accepts `Idempotency-Key`; the server stores the first response per key for a stated window.
- **Concurrency**: `ETag` + `If-Match` on updates to aggregates edited by several actors; `412` on mismatch.
- **Time and money**: timestamps in RFC 3339 UTC; money as `{amount: "10.50", currency: "BRL"}` with a decimal string, never float.
- **IDs**: opaque strings. Never expose sequential database IDs when they leak volume or allow enumeration.
- **Versioning**: additive changes don't need a new version. Breaking changes (removing or renaming fields, changing types or meaning, new required input) need a new major version (`/v2` or a header, following the codebase) and a deprecation window with `Deprecation` and `Sunset` headers.
- **Authorization**: state, per endpoint, who may call it and which resources they can see. Object-level checks (this user, this order) are required, not only role checks.
- **Personal data**: mark fields classified by `lgpd-compliance`. Never put them in URLs or query strings (they end up in logs). Return only what the purpose needs.
- **Limits**: request size, page size and rate limits stated explicitly.

## Endpoint specification

```
### <METHOD> <path> — <purpose in ubiquitous language>
Covers: RF-NN, RN-NN
Auth: <who may call; object-level rule>
Request: <body / params, with required fields and validation>
Responses:
- 2xx: <shape>
- 4xx: <status> <problem type> — <when>
Idempotency / concurrency: <key, ETag, or none>
Personal data: <fields and classification, or none>
```

Then the OpenAPI 3.1 skeleton: `paths`, `components.schemas` for each resource and value object, `components.responses` for the shared problem types, and `securitySchemes`.

Close with **Breaking-change check** (when changing an existing API: each change classified as additive or breaking) and **Open questions**.

## Next

- `data-migrations` for the storage behind the resources.
- `threat-modeling` uses the endpoints and trust boundaries.
- `testing` turns each response case into handler tests.
- `architecture-decision-record` for choices like versioning scheme or REST vs gRPC.

## Avoid

- One endpoint per database table, or exposing the storage schema as the API.
- Verbs in resource paths for CRUD (`/getOrders`, `/createOrder`).
- `200` with an error in the body.
- Booleans that will become states (`isCancelled` → `status`).
- Leaking stack traces, SQL or internal IDs in errors.
- Breaking changes without a new version and a deprecation window.
- Designing for hypothetical clients. Design for the stated requirements.
