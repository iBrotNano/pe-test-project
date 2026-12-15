# 10. Quality Requirements

## Quality Goals

The highest priorities are correctness, tenant isolation, and configuration consistency. No numeric performance or production availability SLO was specified; goals below therefore use scenario quality rather than invented capacity targets.

## Quality Scenarios

| ID | Quality | Stimulus | Response / Measure |
|---|---|---|---|
| Q1 | Validation completeness | One intake has several independent field and type problems | One `400` identifies every discoverable failing field with the same problem envelope. |
| Q2 | Authentication precedence | A malformed body has a missing or unknown credential | `401` is returned without attempting domain/body validation. |
| Q3 | Normalization consistency | External order has surrounding whitespace and optional values are omitted/null | The same normalized values are used for validation, routing, persistence, and the response. |
| Q4 | Date correctness | Incident date is today, exactly three calendar years ago, future, or one day older | UTC/calendar boundaries accept the first two and reject the latter two under controlled time. |
| Q5 | Routing precedence | One request matches several routing rules | The first matching rule alone determines route and reason. |
| Q6 | Threshold boundary | Amount equals the applicable corporation/country threshold | Expert Review is selected. |
| Q7 | Tenant isolation | A known corporation requests another corporation's ID or an unknown ID | Both responses are externally indistinguishable `404` problems. |
| Q8 | Routing immutability | Configuration changes after creation | Retrieval continues to return the original route/reason; a later request uses the new revision. |
| Q9 | Configuration coherence | Two configuration values are updated while intake is in progress | Intake uses all values from one committed revision; it never blends revisions. |
| Q10 | Atomic creation | Persistence fails during creation | No partially routed request is returned or retained. |
| Q11 | Reproducibility | A new environment is started | Required schema and seeds become ready without an undocumented manual action. |
| Q12 | Test fidelity | The full suite is run | One command exercises controlled-time behavior and real PostgreSQL integration. |
| Q13 | Traceability | A caller supplies a correlation identifier | Every relevant log, trace, and error/success response can be followed using it without exposing secrets. |
| Q14 | Dependency failure | PostgreSQL is unavailable or configuration is incomplete | Liveness remains meaningful; readiness fails; new intake fails safely without fallback routing. |
| Q15 | Maintainability | A later lifecycle capability is added | Changes remain inside the request module/contracts and do not require redesigning authentication, configuration, or API problem handling. |
| Q16 | Cost | The system is deployed for local evaluation | One API process and one PostgreSQL dependency are sufficient; no paid SaaS is required. |

## Quality Tactics

### Correctness

- One normalized accepted-input model.
- One ordered routing policy.
- Decimal-safe threshold comparisons.
- Controlled UTC time.
- Atomic request transaction and revisioned configuration reads.
- Acceptance-driven behavior and integration verification.

### Security

- Authentication-before-parsing/validation.
- Digest-only key storage in the system of record.
- Tenant identity from the principal, never input body.
- `(corporationId, requestId)` lookup.
- Separate administrative credential scope.
- Minimal, redacted structured logs.

### Availability and Operability

- Stateless API.
- Liveness/readiness separation.
- Seed validation as a readiness condition.
- Correlation and OpenTelemetry-compatible trace context.
- Safe failure if applicable configuration is unavailable.
- Production HA, backups, and restore objectives are explicit follow-up gates, not implied guarantees.

### Performance and Scalability

Correctness takes priority because no workload target is known. The architecture avoids avoidable coupling and preserves stateless API scale-out. PostgreSQL query access should be indexable by tenant/request and configuration revision. Capacity, load, and saturation targets must be supplied before selecting multi-instance or database-sharding investments.

### Maintainability and Extensibility

- Hexagonal module boundaries.
- Persistence ownership per module.
- Stable external vocabulary and problem/routing codes.
- No prebuilt lifecycle, listing, notification, or idempotency infrastructure.
- Extraction only when evidence establishes a need.

## Verification Matrix

| Requirement area | Verification |
|---|---|
| Authentication and tenant isolation | HTTP integration: absent/unknown keys; own vs cross-tenant vs unknown request IDs |
| Multi-field validation | Domain behavior and HTTP integration: all failures in one response; wrong type and malformed values |
| Optional/default behavior | Domain behavior: missing/null values and unknown fields |
| Date boundaries | Controlled-time policy tests |
| Routing and precedence | Behavior matrix covering all five ordered rules and threshold equality |
| Missing groups | Policy tests for each combination and order |
| Creation/retrieval equivalence | HTTP + PostgreSQL integration |
| Configuration ownership | Revision and integration tests showing old request stability and new request change |
| Operations | Startup, seed, liveness/readiness, correlation, one-command suite |

## Non-Goals

- Claiming a production SLA or quantified latency/throughput.
- Proving multi-region/database high availability.
- Testing repeated-submission behavior as accepted.
- Guaranteeing event delivery or audit completeness.
- Claiming compliance with an unspecified regulatory regime.
