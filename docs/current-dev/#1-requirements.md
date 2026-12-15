# Requirements: Damage Assessment Intake Service

- **Source:** GitHub issue #1 — “API-Test-Prototype”
- **Delivery type:** Time-boxed take-home product capability and technical interview submission
- **Business deadline:** Submission within 7 days of receiving the task
- **Planned effort:** Approximately 6–8 hours

## 1. Objective

Provide insurers with a reliable, tenant-isolated service for receiving and managing damage-assessment requests. A corporation must be able to submit an order once, have it validated and routed consistently, follow it through its lifecycle, retrieve its history, and receive notifications when significant events occur.

The solution must demonstrate correct behavior under concurrent submissions and concurrent changes. Completeness is valued less than a smaller, correct, well-reasoned capability; any deliberate scope reduction must be documented with its rationale.

## 2. Motivation and Expected Benefits

The change is intended to:

- eliminate duplicate assessment requests caused by retries or simultaneous submissions;
- prevent one insurer from viewing or changing another insurer’s information;
- apply country- and corporation-specific review rules without requiring an existing request to change retroactively;
- make routing decisions and missing-document requirements clear to callers;
- protect request changes from lost updates;
- provide an auditable, traceable lifecycle;
- notify insurers reliably about relevant order events;
- support stable retrieval of large request collections while new items arrive.

## 3. Users and Roles

### Corporation / Insurer caller

- Authenticates as a corporation for every request.
- Submits and resubmits assessment requests.
- Reads and lists only that corporation’s requests.
- Adds documents and changes the lifecycle of that corporation’s requests.
- Reads that corporation’s request history.

### Corporation configuration owner

- Maintains corporation- and country-specific routing configuration.
- Configuration changes apply to new assessment requests only and do not modify existing routing decisions.

### Notification recipient

- Receives notifications at the corporation’s configured webhook destination.
- Can recognize and ignore duplicate event deliveries using the event identifier.

## 4. Scope

### Included

- Corporation authentication and tenant isolation.
- Assessment-request intake, normalization, validation, and idempotent submission.
- Configuration-driven routing to expert, automatic, or manual review.
- Retrieval, filtering, and stable pagination of assessment requests.
- Document supplementation.
- Controlled lifecycle transitions.
- Optimistic change protection.
- Append-only audit history.
- Durable, retrying webhook notifications.
- A user-facing runbook and delivery explanation for the take-home submission.
- Automated tests for the required business behaviors against a real relational database engine.

### Explicitly out of scope

- A frontend.
- Additional review workflow stages beyond those stated below.
- Changes to the route of an existing request caused by configuration changes or ordinary rule re-evaluation.

Technical implementation deliberately left open.

## 5. Functional Requirements

### FR-01 — Corporation Identification

Every assessment-request operation must be associated with one authenticated corporation.

- A caller identifies its corporation with an `X-Api-Key` header.
- A missing or unknown key returns `401 Unauthorized`.
- At least corporations A and B are available, each with a separate key.
- Both seeded corporations support DE, AU, and US.
- One corporation must never see or change another corporation’s requests or history.
- Requests or history belonging to another corporation appear as `404 Not Found`, not `403 Forbidden`.

### FR-02 — Assessment Intake

An authenticated corporation may submit an assessment request containing:

| Field | Presence | Business rule |
|---|---|---|
| `externalOrderId` | Required | Non-empty after trimming; at most 64 characters after trimming |
| `countryCode` | Required | Configured for the calling corporation; exact uppercase value |
| `currency` | Required | Currency associated with the selected country; exact uppercase value |
| `estimatedDamageAmount` | Required | Greater than zero; no more than two decimal places |
| `damageType` | Required | One of `Water`, `Fire`, `Storm`, `Glass`, or `Other`; case-sensitive |
| `incidentDate` | Required | Valid ISO date `yyyy-MM-dd`; not in the future in UTC; no more than three years in the past; exactly three years ago remains valid |
| `isEmergency` | Optional | Boolean; defaults to `false` when missing or null |
| `documents` | Optional | Up to 20 entries; each entry is `Invoice`, `CostEstimate`, `DamagePhoto`, or `Other`; case-sensitive; duplicates permitted; defaults to empty when missing or null |

Unknown fields are ignored. For fields other than `isEmergency` and `documents`, a null value counts as missing.

All failing fields must be reported together in one standard `400 Bad Request` response. Malformed input and wrong value types use the same response shape as business validation failures.

### FR-03 — Country and Currency Configuration

The following default combinations and expert-review thresholds are seeded:

| Country | Currency | Default threshold |
|---|---:|---:|
| DE | EUR | 10,000 |
| AU | AUD | 12,000 |
| US | USD | 15,000 |

A corporation may override a country threshold.

Seed corporation rules:

- Corporation A: no threshold overrides; `Fire` always requires an expert.
- Corporation B: DE threshold is 5,000; `Fire` and `Storm` always require an expert.

Countries, currencies, thresholds, overrides, and always-expert damage types must be changeable without code changes or redeployment. New corporations and countries may be added. Changes affect only newly submitted requests.

### FR-04 — Initial Routing

Routing rules are evaluated in this strict order, stopping at the first match:

1. Emergency requests go to `ExpertReview`.
2. Amounts greater than or equal to the applicable threshold go to `ExpertReview`.
3. Damage types configured as always requiring an expert go to `ExpertReview`.
4. Requests containing `DamagePhoto` and at least one of `Invoice` or `CostEstimate` go to `AutomaticReview`.
5. All other requests go to `ManualReview`.

Every routed request names the deciding `routingReason`.

For `ManualReview`, `missingDocuments` identifies required document groups:

- `DamagePhoto` when no damage photo is present;
- `InvoiceOrCostEstimate` when neither invoice nor cost estimate is present;
- both, in the order `DamagePhoto`, `InvoiceOrCostEstimate`, when both groups are absent.

For other routes, the list is empty. Exact stable `routingReason` values may be selected by the product implementer and must be documented.

### FR-05 — Idempotent Intake

`externalOrderId` is unique within a corporation but may be reused by another corporation.

When a request with an existing external order identifier is submitted again:

- equivalent normalized input returns `200 OK` with the existing request in its current state;
- different input returns `409 Conflict` naming the conflicting `externalOrderId`.

Equivalence rules are:

- `externalOrderId` is trimmed and remains case-sensitive;
- document order and duplicate document entries do not affect equivalence;
- numerically equal monetary values are equivalent regardless of trailing zeros;
- all other submitted fields must match after the stated normalization.

Comparison is always against the data originally submitted, even if the current request later has additional documents or a different status.

Validation occurs before the idempotency decision. A resubmission which no longer satisfies current configuration receives `400 Bad Request` rather than a prior success response.

### FR-06 — Concurrent Duplicate Intake

Many identical requests submitted at the same time for the same corporation and external order identifier must create exactly one assessment request, including when multiple service instances participate.

For a batch of concurrent equivalent submissions:

- exactly one receives `201 Created`;
- every other caller receives `200 OK`;
- exactly one stored request exists.

### FR-07 — Lifecycle

A newly created request starts:

- in `AwaitingDocuments` when routed to `ManualReview`;
- in `Open` for any other route.

The only allowed transitions are:

| Current status | Trigger | Result |
|---|---|---|
| `AwaitingDocuments` | Documents added while something remains missing | Remains `AwaitingDocuments` |
| `AwaitingDocuments` | Documents added and requirements become complete | Becomes `Open`; route becomes `AutomaticReview` |
| `Open` | `Start` | `InReview` |
| `InReview` | `Complete` | `Completed` |
| `AwaitingDocuments`, `Open`, or `InReview` | `Cancel` | `Cancelled` |

All other transitions return `409 Conflict` and identify the current status and attempted trigger.

When late documents complete an `AwaitingDocuments` request, expert-review rules 1–3 are not reconsidered. The request goes directly to `AutomaticReview` with a new documented routing reason.

### FR-08 — Adding Documents

A caller may add documents using the request’s identifier.

- Added entries follow intake document-value rules.
- The total stored list, counting duplicates, must never exceed 20 entries.
- In `AwaitingDocuments`, added documents may complete the request under FR-07.
- In `Open` or `InReview`, documents are stored without changing the route or status.
- In `Completed` or `Cancelled`, adding documents returns `409 Conflict`.
- Each successful change returns the updated request.

### FR-09 — Lifecycle Actions

A caller may request `Start`, `Complete`, or `Cancel` according to FR-07.

- Any other action value returns `400 Bad Request`.
- A valid action that is not allowed by the current status returns `409 Conflict`.

### FR-10 — Optimistic Change Control

Every request representation includes an `ETag` representing its current version.

Every changing call after intake must provide that version in `If-Match`.

- A missing `If-Match` returns `428 Precondition Required`.
- A stale `If-Match` returns `412 Precondition Failed`.
- Of two simultaneous changes based on the same version, no more than one may succeed.
- A successful change returns the new `ETag`.

The required order of checks for an existing request is:

1. authentication (`401`);
2. tenant-scoped existence (`404`);
3. missing `If-Match` (`428`);
4. stale `If-Match` (`412`);
5. invalid body (`400`);
6. status-disallowed operation (`409`).

### FR-11 — Reading a Request

A corporation may retrieve one of its assessment requests.

The representation includes current status, route, routing reason, missing documents, all documents, creation time, update time, and version. Unknown or cross-corporation identifiers return `404 Not Found`.

### FR-12 — Listing Requests

A corporation may list only its requests, newest first, with optional exact-match filters for:

- status;
- route;
- country code.

Optional time filtering is also supported:

- `createdFrom` is an inclusive ISO 8601 UTC timestamp;
- `createdTo` is an exclusive ISO 8601 UTC timestamp.

Pagination rules:

- default page size is 50;
- maximum page size is 100;
- a page size above 100 returns `400 Bad Request`;
- a cursor is opaque and is obtained from the previous page;
- an invalid filter or cursor returns the standard `400` error response;
- the final page contains a null `nextCursor`;
- paging remains correct while new requests arrive, including requests created at the same moment: no item is skipped and no item is repeated.

### FR-13 — Audit History

Every request change appends one audit entry. History:

- starts with request creation;
- records event time;
- records the triggering action;
- records status before and after;
- records route before and after;
- is returned oldest first;
- is never updated or deleted.

Audit trigger names may be selected by the product implementer and must be documented.

### FR-14 — Notifications

Each creation and each status change produces one notification event containing a unique event identifier, request identifier, event type, and event time.

- Adding documents without a status change does not produce an event.
- The event and its causing request change must become durable together or neither becomes durable.
- A corporation webhook destination receives the event after the request change is complete.
- A corporation with no webhook destination has events marked not applicable and not retried.
- Any response outside 2xx, timeout, or connection failure is a failed attempt.
- Failed delivery is retried with increasing delays.
- An event is marked failed and retained after five failed attempts in total.
- The process stopping between the request change and delivery must not lose an event.
- A slow or unreachable corporation must not block notifications for other corporations.
- Multiple delivery workers must not produce duplicate loss or suppression of the required at-least-once behavior.
- Receivers may deduplicate using the unique event identifier.

The documented delivery behavior must explicitly state whether order is guaranteed for events belonging to the same request.

## 6. Response Rules

All errors use RFC 9457 problem details with a stable, machine-readable code in addition to a human-readable message.

| Outcome | Status |
|---|---|
| New request created | `201 Created`, representation, `Location`, and `ETag` |
| Equivalent duplicate | `200 OK`, original identifier and creation time, current state and `ETag` |
| Conflicting duplicate | `409 Conflict` |
| Invalid or malformed input | `400 Bad Request` |
| Missing/unknown key | `401 Unauthorized` |
| Unknown or cross-corporation request | `404 Not Found` |
| Request operation disallowed by status | `409 Conflict` |
| Missing version condition | `428 Precondition Required` |
| Stale version condition | `412 Precondition Failed` |

For intake, precedence is: authentication, validation, then the idempotency outcome.

The successful representation has at least the following concepts:

- request identifier;
- external order identifier;
- current status and route;
- routing reason;
- missing document groups;
- documents;
- creation and update times.

## 7. Non-Functional Requirements

### Reliability and Consistency

- Idempotency must hold across multiple service instances.
- No lifecycle change may be accepted from an obsolete request version.
- Notification events must survive process interruption after the related business change is committed.
- Notification processing is at least once; duplicates are acceptable and must be detectable by event identifier.
- Audit history is immutable and complete.

### Performance and Scalability

- One inaccessible or slow webhook must not delay unrelated corporations.
- Listing and pagination must support normal page sizes up to 100 without skipped or duplicate items during concurrent creation.
- The system must retain correct tenant isolation and idempotency when multiple service instances run concurrently.
- No specific latency or throughput target is supplied. Technical implementation deliberately left open.

### Security and Privacy

- API access requires a recognized corporation key.
- Tenant data and history are isolated.
- Cross-corporation resource discovery is prevented by returning `404`.
- Production key storage and rotation expectations must be documented, while seeded/configured keys are acceptable for this take-home.
- No regulatory or formal compliance regime is specified.

### Availability and Operations

- A documented health signal is available.
- Operational records carry a correlation identifier so a single caller request can be traced.
- Delivery, run, build, and test procedures must require no undocumented manual steps.
- Starting the provided environment creates working seed data, including webhook destinations.

### Accessibility

No end-user accessibility standard is applicable because no frontend is included. Machine-readable errors must remain sufficiently clear for consuming organizations.

### Testability

- Tests use controlled time rather than depend on the current date.
- The entire suite is runnable with one command.
- Database-behavior tests exercise a real relational database engine.

## 8. Acceptance Criteria

### AC-01 — Intake and Validation

**Given** an authenticated corporation  
**When** several fields violate their validation rules  
**Then** the caller receives one `400` response identifying every failing field.

**Given** malformed input or a wrong value type  
**When** intake is attempted  
**Then** the response uses the same problem-details structure and stable error-code convention.

**Given** an incident date exactly three years ago  
**When** a request is submitted  
**Then** the date is accepted; dates older than that or in the future are rejected.

### AC-02 — Routing

Tests demonstrate all five routing paths, including routing-rule precedence, a threshold boundary, Corporation B’s DE override, and an always-expert damage type.

Tests also demonstrate manual review with each missing-document combination: photo only, invoice/cost estimate only, and both, with the required ordering.

### AC-03 — Idempotency and Concurrency

**Given** an existing request and equivalent input  
**When** resubmitted  
**Then** the caller receives `200`, with the same request identifier and creation time and the current state and version.

**Given** different input with the same corporation and external order identifier  
**When** resubmitted  
**Then** `409 Conflict` is returned.

**Given** many parallel equivalent submissions for one corporation and external order identifier  
**When** all complete  
**Then** exactly one response is `201`, all others are `200`, and only one request exists.

**Given** the same external order identifier under corporations A and B  
**When** each corporation submits it  
**Then** both independently valid requests exist.

### AC-04 — Tenant Isolation

A caller from Corporation A receives `404` when reading or requesting history for a Corporation B request.

### AC-05 — Lifecycle and Versioning

- Late documents can move `AwaitingDocuments` to `Open` and `AutomaticReview`.
- Forbidden transitions return `409` with the current status and attempted trigger.
- A changing call without `If-Match` returns `428`.
- A changing call with an obsolete version returns `412`.
- Two simultaneous transitions based on the same version result in at most one successful transition.
- Documents added after completion or cancellation receive `409`.
- Audit history is ordered and reflects creation and every subsequent change.

### AC-06 — Listing

Tests prove that filtered, cursor-based pagination returns no item twice and skips no item while new requests are being created, including same-time creations.

### AC-07 — Notifications

Tests demonstrate that a durable event is created with the business change, delivery occurs, a failed delivery is retried, and the retained event becomes failed after the total-attempt limit.

### AC-08 — Delivery Package

The submission includes source, tests, repository history, and a README that explains:

- build, test, and run steps;
- chosen error codes, routing reasons, and audit triggers;
- idempotency behavior and guarantee boundaries;
- startup behavior with multiple instances;
- notification ordering and multi-worker behavior;
- design decisions and rejected alternatives;
- deliberate scope cuts and known untested areas;
- production considerations for keys, observability, and notification scaling;
- AI tools used and one corrected AI mistake;
- where any planning prompts or agent instructions were used.

## 9. Business Constraints and Risks

### Constraints

- Delivery is time-boxed to about 6–8 hours and due within seven days of task receipt.
- The submission is evaluated both from the repository and through a live follow-up interview.
- A smaller correct submission is preferred to broad but fragile coverage.
- Configuration must support change without redeploying code.
- Existing requests must retain their original routing decisions when configuration changes.

### Risks

- Concurrency tests may appear correct under one process while allowing duplicate requests or conflicting updates across instances.
- Validation or routing can drift between initial submission and late-document behavior.
- Pagination can skip or duplicate same-timestamp records without a stable ordering strategy.
- Notification delivery can block unrelated tenants or lose events during process interruption if durability is not treated as part of the business change.
- Cross-corporation identifiers can leak existence information if isolation checks are ordered incorrectly.
- A deliberately cut scope may leave evaluators unable to assess the highest-value guarantees.

Any scope reduction must be explicit, justified, and accompanied by the known consequences and proposed follow-up.

## 10. Traceability

- Intake, validation, and errors: FR-01–FR-02, FR-05–FR-06 → AC-01, AC-03
- Configuration and routing: FR-03–FR-04 → AC-02
- Lifecycle, documents, and optimistic changes: FR-07–FR-10 → AC-05
- Tenant-safe read access: FR-01, FR-11–FR-12 → AC-04, AC-06
- Auditability: FR-13 → AC-05
- Durable notifications: FR-14 → AC-07
- Delivery quality and scope: Section 9 → AC-08

## 11. Open Decisions

The following are intentionally owned by the implementer, but each final choice must be documented consistently in errors and delivery material:

- stable machine-readable error codes;
- `routingReason` values;
- audit trigger names;
- guarantees around notification order per request;
- how multi-worker delivery is coordinated;
- deliberate scope cuts and their rationale.

These choices must not weaken the business rules or acceptance criteria above.