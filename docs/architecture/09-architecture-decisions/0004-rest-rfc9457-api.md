# ADR-0004: Expose a REST API with RFC 9457 Problems

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Callers need authenticated creation and retrieval, standard status semantics, a retrieval `Location`, a current version, and consistent machine-readable errors for malformed and business-invalid input.

## Decision

Expose JSON REST resources. Use `201 Created` with `Location` and `ETag` for creation, `200 OK` with `ETag` for retrieval, and RFC 9457 problem details for all errors. Extend problem details with stable `code`, `correlationId`, and field-level `errors` where applicable.

## Consequences

### Positive

- Status, headers, resource identity, and cache/validation conventions remain interoperable.
- A single error envelope supports malformed transport input and business validation aggregation.
- ETags prepare the API for later `If-Match` changes without redefining request versions.

### Negative

- Binary or highly interactive workflow use cases would need a different API style later.
- The team must maintain a disciplined vocabulary for stable fields and codes.

## Alternatives Considered

### GraphQL

Rejected because the two simple operations do not justify a schema server, resolver graph, and custom error-authorization complexity.

### Custom RPC Responses

Rejected because it would duplicate established HTTP semantics and weaken consistency for clients.
