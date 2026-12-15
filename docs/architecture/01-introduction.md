# 1. Introduction and Goals

## Purpose

This architecture defines a tenant-isolated damage-assessment intake service. An authenticated corporation can submit a normalized and validated assessment request, receive a stable initial route, and later retrieve the same immutable routing result.

The service is a **time-boxed first product capability** designed to remain a sound foundation for later lifecycle, idempotency, audit, listing, and notification capabilities.

## Product Goals

1. Reject malformed or inconsistent submissions with one actionable response containing all identified field problems.
2. Route valid submissions deterministically from a consistent configuration revision.
3. Preserve the route, reason, status, missing-document groups, and accepted input of an existing request when configuration changes.
4. Prevent data disclosure across corporations, including through retrieval failures.
5. Run reproducibly with seeded configuration and real relational persistence.
6. Keep deployment, operations, and fixed costs proportionate to the current scale and delivery window.

## Scope

### In scope

- Corporation API-key authentication and tenant isolation.
- Assessment Request creation and retrieval.
- Normalization, aggregated validation, and initial routing.
- Configuration-backed country, currency, threshold, corporation override, always-expert, and notification-destination settings.
- A separately authenticated, version-protected configuration-owner interface for atomic full replacements.
- PostgreSQL persistence, seed initialization, health signals, correlation IDs, structured logs, and trace propagation.
- Automated behavior and HTTP/database integration verification.

### Deliberately out of scope

- Repeated-submission/idempotency behavior and guarantees.
- Listing and pagination.
- Document supplementation.
- Lifecycle transitions, version-protected request changes, and audit history.
- Notification production, delivery, retries, and event ordering.
- Frontend experiences.
- Production high availability, database failover, backups, regional residency, and regulatory certification.

These cuts preserve a small, correct intake and retrieval capability. The consequence is that callers must not infer duplicate-submission semantics, request changes, notifications, or complete historical auditability from this architecture.

## Principal Stakeholders

| Stakeholder | Concern |
|---|---|
| Corporation / insurer caller | Reliable submission, clear errors, predictable routing, private retrieval |
| Corporation configuration owner | Safe, atomic configuration changes that affect new requests only |
| Service operator | Repeatable startup, readiness, correlation, supportable failure modes |
| Maintainer | Clear boundaries, testable business policy, limited coupling, extensible foundation |
| Future product teams | Ability to add lifecycle, idempotency, audit, listing, and notifications without replacing the service |

## Driving Requirements

- Authentication precedes input validation.
- Routing uses the normalized input accepted in the response.
- Routing-rule order is fixed, and evaluation stops at the first match.
- Amount equal to the applicable threshold reaches Expert Review.
- Incident dates use the UTC date and a calendar-year boundary.
- Unknown or cross-corporation request IDs have indistinguishable `404 Not Found` responses.
- Existing requests retain the original route and routing reason.
- All errors use RFC 9457 problem details with stable machine-readable outcome and field codes.
- The entire automated suite is runnable with one command and exercises the same relational characteristics as the supplied environment.

## Quality Priorities

In descending priority:

1. Correctness and explainability
2. Tenant isolation and credential protection
3. Configuration/request consistency
4. Operational traceability and reproducibility
5. Maintainability and extensibility
6. Cost and implementation simplicity
7. Scalability beyond the currently unspecified load target
