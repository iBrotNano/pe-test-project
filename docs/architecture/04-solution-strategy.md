# 4. Solution Strategy

## Architectural Style

The service is a **modular monolith** deployed as one ASP.NET Core process. Modules are bounded by domain/application contracts and ports-and-adapters dependencies rather than by network boundaries.

This balances the short delivery window and low fixed cost with clear seams for future extraction. A microservice split would introduce distributed authentication, data ownership, deployment, observability, and failure-management cost without a demonstrated requirement.

## Strategic Choices

| Concern | Choice | Rationale |
|---|---|---|
| Runtime | .NET 11 / ASP.NET Core | Aligns with repository SDK and supports a conventional HTTP service, dependency boundaries, health, and test hosting. |
| External API | REST + JSON + RFC 9457 | Directly fits create/retrieve operations, status semantics, `Location`, and stable problem details. |
| Internal architecture | Hexagonal, module-local | Isolates domain policy from HTTP and persistence; keeps validation/routing directly testable. |
| Persistence | PostgreSQL | Real relational semantics, transaction support, durable constraints, and a credible path to future concurrency features. |
| Configuration | Database revisions | Supports change without deployment and a single consistent committed snapshot during intake. |
| Tenant model | Corporation is tenant | Authentication principal is the only authority for the caller corporation. Cross-tenant records are not visible. |
| Deployment | Docker Compose | Provides a repeatable local API/database environment and one-command verification without managed infrastructure. |
| Scaling | Stateless API, vertical DB first | Allows more API replicas conceptually; avoids speculative database distribution until demand is known. |
| Security | Hashed credentials, separate admin scope | Reduces accidental disclosure and keeps configuration ownership distinct from request ownership. |
| Observability | Correlation + structured telemetry | Meets traceability without mandatory external cost. |
| Cost | Open source, one service, one DB | Minimizes fixed operational and licensing costs. |

## Domain Strategy

The **Assessment Request** is the core aggregate for this slice. It captures the corporation ownership, normalized submitted values, accepted documents, initial status, route, stable routing reason, missing-document groups, creation/update time, and representation version.

Corporation Identity and Routing Configuration are distinct supporting modules. Routing Configuration supplies a consistent read model for policy evaluation; it does not own Assessment Requests.

## Consistency Strategy

During intake:

1. Authenticate the corporation.
2. Read and normalize the body into one candidate input.
3. Collect all known validation/type errors.
4. Read one committed configuration revision for the authenticated corporation and country.
5. Evaluate routing once in strict rule order.
6. Atomically persist the complete Assessment Request and initial routing outcome.

The normalized, validated value object produced by the intake policy is the only input to routing and persistence. This prevents validation/routing drift.

Existing requests persist their original route and reason; retrieval never reruns mutable routing configuration. A `configurationRevision` attribution is retained for explanation and diagnosis, but the request's routing result remains the source of truth.

## Failure Strategy

- Authentication failures end before body validation.
- Business or shape validation returns all identified field errors together.
- Incomplete or unavailable configuration fails safely; intake does not route from partial or stale fallback settings.
- Unknown and cross-corporation request IDs share the same external 404 problem.
- Infrastructure and unexpected failures receive a stable internal problem code plus correlation identifier without sensitive details.
- Health readiness fails when PostgreSQL or required seed/configuration state is unavailable.

## Extensibility Strategy

The first slice establishes stable domain vocabulary, API resources, module contracts, and persistence ownership. Later capabilities can be added as modules or independent services without being coupled to HTTP controllers:

- idempotency at the intake transaction boundary;
- lifecycle and optimistic mutation inside the Assessment Request aggregate;
- audit records on persisted business changes;
- listing behind request query ports;
- transactional notification outbox behind the creation boundary.

No future feature is pre-implemented in this slice.
