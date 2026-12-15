# 2. Constraints

## Product and Delivery Constraints

- Delivery is planned for approximately 6–8 hours and a seven-day submission window.
- A smaller correct capability is preferred to broad, fragile coverage.
- No frontend is included.
- Authentication uses an `X-Api-Key` header for corporation operations.
- Corporation-specific configuration changes must be available without application redeployment.
- No latency, throughput, capacity, or production availability target is supplied.
- Seeded credentials are acceptable only for the supplied environment.
- Repeated submission with the same `externalOrderId` has no promised behavior in this slice.

## Technology Constraints and Accepted Choices

- Runtime stack: .NET 11 and ASP.NET Core, aligned with the repository SDK marker.
- Relational store: PostgreSQL.
- Deployment: Docker Compose for one API container and one PostgreSQL database.
- API style: JSON REST with RFC 9457 problem details.
- Configuration: database-backed and atomically versioned; not code- or environment-redeployment-driven.
- Architecture: modular monolith with ports-and-adapters boundaries inside modules.

## Data and Security Constraints

- Every business operation requires a recognized credential; corporation and configuration-owner credentials have separate authorization scopes.
- Credentials are stored as digests. Plaintext seeded credentials exist only in protected development/provisioning material.
- Reads of an Assessment Request are scoped by `(corporationId, requestId)` in the lookup itself.
- Existing Assessment Requests retain normalized accepted input and original routing output. They do not reference mutable routing configuration as their current source of truth.
- No formal regulatory or compliance regime is specified. The architecture therefore does not claim GDPR, insurance, residency, or data-retention compliance.
- Production secret storage, rotation, key usage auditing, backups, encryption at rest, retention, and legal assessment are deployment gates.

## Operational Constraints

- Starting the supplied environment must seed the two corporations and required country/routing configuration without an undocumented step.
- One-command verification must start or use the required database and exercise real PostgreSQL behavior.
- Liveness and readiness are separate signals.
- The supported local delivery is best-effort and single-database, not an HA topology.
- Fixed-cost components are minimized; no managed SaaS is required.

## Compatibility and Evolution Constraints

- External JSON values defined by the requirements are case-sensitive and stable.
- Internal modules may not directly depend on another module's persistence model.
- A module may be extracted into a separate service only when an independent scale, ownership, or failure-isolation need is demonstrated.
- Later idempotency, lifecycle, audit, listing, and notification work must not require changing the historical meaning of an Assessment Request's persisted initial route and reason.
