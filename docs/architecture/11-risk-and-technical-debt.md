# 11. Risks and Technical Debt

## Prioritized Risks

| ID | Risk | Impact | Mitigation | Residual position |
|---|---|---|---|---|
| R1 | Normalized values, validation, and routing use different input interpretations | Wrong route or contradictory response | One accepted-input policy; persistence and routing receive only its output | Low if dependency rules and contract tests remain enforced |
| R2 | Routing rules are evaluated in the wrong order | Expert, automatic, and manual outcomes change | One ordered policy with matrix tests and stop-at-first-match semantics | Low after behavior coverage |
| R3 | Equal threshold is treated as below threshold | Boundary requests route incorrectly | Exact decimal `>=` policy and explicit boundary tests | Low |
| R4 | Local time or leap/calendar behavior makes date boundaries unstable | Valid requests rejected or future dates accepted | Controlled UTC clock and calendar-date boundary tests | Low |
| R5 | Cross-tenant existence leaks through status/body/timing | Privacy and trust breach | Compound tenant-scoped lookup; identical 404 path and problem shape; no prior existence check | Monitor timing/telemetry; prototype cannot prove side-channel elimination |
| R6 | Configuration updates mix revisions mid-intake | Inconsistent routing | Single committed snapshot per intake and atomic full replacement | Low; configuration unavailability fails safely |
| R7 | Configuration changes alter old requests | Existing decisions become retroactively wrong | Persist route/reason/status/missing groups and do not re-evaluate on read | Low |
| R8 | Seeded or accidentally logged API keys are exposed | Unauthorized access | Digest storage, no body/key logging, protected seed provisioning, production vault gate | Medium until production controls exist |
| R9 | Prototype is treated as production-ready HA | Expectations exceed guarantees | Best-effort topology and production gates documented | Medium; requires deployment-specific follow-up |
| R10 | Repeated submissions are assumed idempotent | Callers derive unsupported guarantees | No deduplication guarantee; explicit out-of-scope statement in delivery docs and API guidance | Medium until a later requirement resolves behavior |
| R11 | Configuration-owner API scope expands into request administration | Privilege creep and tenant disclosure | Separate identity/scope and dependency boundaries; admin has configuration-only operations | Low if reviewed per endpoint |
| R12 | Monolith modules access each other's tables | Tight coupling and painful extraction | Owned persistence adapters, architecture tests, and documented module dependency rules | Medium over time |
| R13 | Data protection expectations appear despite unspecified regime | Unplanned legal/compliance exposure | Do not claim compliance; require legal/privacy assessment and explicit retention/residency requirements before production | High organizational dependency |
| R14 | PostgreSQL startup/seed behavior varies between machines | Evaluation fails or manual steps emerge | Compose lifecycle, repeatable migrations/seeds, readiness, one-command verification | Low after integration test |

## Deliberate Technical Debt / Deferred Work

The following are intentional and must not be presented as implemented guarantees:

1. **No idempotency or duplicate-resolution:** retries with an identical external order ID have unspecified behavior.
2. **No listing/pagination:** collection query semantics and stable cursors remain absent.
3. **No document supplementation or lifecycle mutation:** only initial accepted documents and initial status exist.
4. **No audit history or immutable event record:** operational logs are not a business audit ledger.
5. **No notification outbox/delivery:** seeded destination is retained configuration only.
6. **No request concurrency version enforcement endpoint:** ETag establishes representation identity for future `If-Match`; writes are not yet present.
7. **No production high availability:** one API and one PostgreSQL node are supplied.
8. **No automated backups/restore:** production data-protection objectives are undecided.
9. **No regulatory, residency, retention, or deletion policy:** applicable obligations are unknown.
10. **No measured capacity model:** latency, throughput, data growth, and database sizing are unspecified.

## Follow-Up Decision Points

| Trigger | Architecture work required |
|---|---|
| Repeated submissions become required | Define idempotency equivalence, conflict semantics, and a database-enforced concurrency strategy. |
| Lifecycle mutations become required | Define aggregate transitions, ETag preconditions, audit append, and transactional event/outbox behavior. |
| Listing becomes required | Define filters, stable cursor ordering, indexes, and concurrency behavior. |
| Notifications become required | Define delivery guarantees, outbox, retry/backoff, multi-worker coordination, and recipient deduplication. |
| Production SLOs are approved | Design HA, backups, restore tests, capacity, alerts, and deployment topology. |
| Privacy regime is identified | Add retention, deletion, consent/legal basis, residency, breach, and access-control requirements. |
| Load/tenant count exceeds PostgreSQL vertical plan | Evaluate read replicas, partitioning, or extraction based on measured bottlenecks. |
| Independent teams/ownership emerge | Consider extracting modules through their existing contracts and moving owned data safely. |

## Scope-Growth Warning

Completing the parent epic in one increment would add concurrency, lifecycle, listing, audit, and notification failure modes beyond the current correctness budget. Such expansion should be rejected unless time, production SLOs, and acceptance verification are correspondingly increased.
