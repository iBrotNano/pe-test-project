## Goal

Deliver the first runnable damage-assessment capability: a Corporation Caller can authenticate with `X-Api-Key`, submit a normalized and validated Assessment Request, receive a deterministic initial Routing Decision, and retrieve that same tenant-owned Assessment Request later. The product must reject all discoverable intake problems in one response, apply one coherent Routing Configuration revision, preserve the original Routing Decision, and make cross-Corporation requests externally indistinguishable from unknown requests.

## Solution

Provide a JSON REST API in the modular-monolith architecture. The API authenticates the caller before interpreting an intake body, delegates creation and retrieval to the Assessment Intake module, and returns RFC 9457 problem details for failures.

Creation is performed through one Intake Policy. It produces one Accepted Intake from normalized input, validates that accepted representation, reads one committed Configuration Revision, evaluates routing rules in strict order, derives the initial status and Missing Document Groups, and atomically persists the Assessment Request. Retrieval uses a compound Corporation/request identifier lookup and returns persisted state without recalculating routing.

Corporation credentials and configuration-owner credentials remain separate. Routing Configuration is database-backed, atomically revisioned, replaceable without redeploying, and prospective: a replacement affects later submissions only.

## Scope

- Corporation A and Corporation B, each with a separate recognized Corporation Credential.
- Authentication on Assessment Request intake and retrieval.
- Tenant-isolated creation and retrieval; cross-Corporation identifiers return the same outcome as unknown identifiers.
- Normalization, malformed-input handling, and aggregated field validation.
- Seeded DE, AU, and US country configuration and the Corporation-specific rules defined below.
- Configuration-backed initial routing, stable Routing Reasons, initial status, and ordered Missing Document Groups.
- Creation with `201 Created`, `Location`, `ETag`, and the stored representation.
- Retrieval with `200 OK`, `ETag`, and the same original accepted input and Routing Decision.
- Stable RFC 9457 outcome and validation codes.
- A separately authenticated, version-protected complete replacement of Routing Configuration by a Configuration Owner.
- PostgreSQL persistence, repeatable seed/migration startup, liveness, readiness, correlation identifiers, and structured operational records.
- Automated domain behavior and real-PostgreSQL HTTP integration verification.
- Build, startup, verification, stable-code, configuration-default, scope-cut, operational, and production-credential documentation.

## Out of Scope

- Repeated or concurrent submission behavior for the same External Order Identifier, including uniqueness, idempotency, equivalence, and conflict semantics. No such guarantee may be claimed.
- Listing, filtering, and cursor pagination.
- Adding documents after creation.
- Lifecycle transitions, request mutation, `If-Match` request updates, and request concurrency protection beyond exposing the current Version.
- Audit history; operational records are not a business audit ledger.
- Notification production, outbox processing, delivery, retry, or event ordering. Seeded notification destinations are retained only as Routing Configuration.
- Frontend experiences.
- Production high availability, database failover, backups/restore, residency, retention/deletion policy, regulatory certification, or a quantified capacity/SLA commitment.

Scope cuts intentionally prioritize correct validation, routing, tenant isolation, and creation/retrieval. Consequences include unspecified retry behavior, no request changes, no list API, no auditable business history, and no delivered notifications. Those behaviors require later requirements before implementation.

## User Stories

1. As a Corporation Caller, I want to present a recognized `X-Api-Key`, so that the service associates every operation with my Corporation.
2. As a Corporation Caller, I want absent and unknown credentials to be rejected before body validation, so that unauthenticated callers cannot probe business validation.
3. As Corporation A, I want a credential distinct from Corporation B, so that tenant identity cannot be confused.
4. As a Corporation Caller, I want my Corporation identity to come from authentication rather than caller-supplied tenant data, so that I cannot select another Corporation accidentally or intentionally.
5. As a Corporation Caller, I want to submit an Assessment Request for my Corporation, so that it can enter assessment.
6. As a Corporation Caller, I want surrounding whitespace removed from the External Order Identifier, so that its retained value is normalized consistently.
7. As a Corporation Caller, I want the normalized External Order Identifier to be non-empty and at most 64 characters, so that invalid references are rejected clearly.
8. As a Corporation Caller, I want the External Order Identifier to remain case-sensitive, so that its original business meaning is preserved.
9. As a Corporation Caller, I want exact uppercase country validation, so that an unambiguous configured country is selected.
10. As a Corporation Caller, I want the currency to match the selected country's configured currency, so that incompatible money values are rejected.
11. As a Corporation Caller, I want the estimated damage amount to be positive and limited to two decimal places, so that routing uses exact accepted monetary data.
12. As a Corporation Caller, I want accepted Damage Type values to be case-sensitive, so that routing terminology is stable.
13. As a Corporation Caller, I want invalid incident-date formats, future dates, and dates older than the permitted boundary to be rejected, so that only valid incident dates enter review.
14. As a Corporation Caller, I want today and exactly three calendar years ago to remain valid, so that the date boundary is inclusive.
15. As a Corporation Caller, I want missing or null `isEmergency` to default to `false`, so that optional input is predictable.
16. As a Corporation Caller, I want missing or null `documents` to default to an empty collection, so that I can submit without optional documents.
17. As a Corporation Caller, I want duplicate document entries retained, so that the Accepted Intake reflects what I submitted.
18. As a Corporation Caller, I want more than 20 document entries or an unknown document value rejected, so that the accepted representation remains valid.
19. As a Corporation Caller, I want unknown fields ignored, so that additive client metadata does not block a valid submission.
20. As a Corporation Caller, I want null required values treated as missing, so that errors are consistent and actionable.
21. As a Corporation Caller, I want all discoverable field failures in one `400 Bad Request`, so that I can correct them in one attempt.
22. As a Corporation Caller, I want malformed JSON and wrong value types to use the same problem-details convention as business validation, so that one client error handler is sufficient.
23. As a Corporation Caller, I want each field problem to include the field, stable machine-readable code, and human-readable explanation, so that UI and automated handling are possible.
24. As a Corporation Caller, I want emergency routing to win over every later rule, so that urgent requests receive Expert Review.
25. As a Corporation Caller, I want an amount at the applicable threshold to receive Expert Review, so that boundary behavior is unambiguous.
26. As Corporation B submitting in DE, I want the 5,000 override used instead of the 10,000 country default, so that my Corporation's policy applies.
27. As a Corporation Caller, I want configured always-expert Damage Types to receive Expert Review before document completeness is considered, so that policy precedence is reliable.
28. As a Corporation Caller, I want complete non-expert evidence to receive Automatic Review, so that well-documented routine requests can be assessed automatically.
29. As a Corporation Caller, I want every remaining valid request to receive Manual Review, so that incomplete evidence has a defined destination.
30. As a Corporation Caller, I want the first deciding rule represented as a stable Routing Reason, so that the route is explainable.
31. As a Corporation Caller with Manual Review, I want the exact ordered unmet document groups, so that I know what is missing.
32. As a Corporation Caller with Expert or Automatic Review, I want no Missing Document Groups, so that the response is unambiguous.
33. As a Corporation Caller, I want Manual Review requests to start in `AwaitingDocuments`, so that their initial state describes the evidence gap.
34. As a Corporation Caller, I want Expert and Automatic Review requests to start in `Open`, so that their initial readiness is explicit.
35. As a Corporation Caller, I want successful creation to return the full stored representation, retrieval location, and current Version, so that I can continue using the resource.
36. As a Corporation Caller, I want to retrieve only an Assessment Request owned by my authenticated Corporation, so that tenant data remains private.
37. As a Corporation Caller, I want unknown and cross-Corporation identifiers to receive identical `404 Not Found` problems, so that resource existence is not disclosed.
38. As a Corporation Caller, I want retrieval to return the original accepted documents, normalized input, timestamps, Version, and Routing Decision, so that it matches creation.
39. As a Corporation Caller, I want configuration changes not to alter an existing Assessment Request, so that historical decisions remain stable.
40. As a Corporation Caller, I want a later submission to use the latest committed configuration, so that policy updates take effect prospectively.
41. As a Configuration Owner, I want to replace a complete valid Routing Configuration revision, so that countries, thresholds, overrides, always-expert types, and notification destinations can change without redeployment.
42. As a Configuration Owner, I want expected-revision protection, so that two replacements cannot silently overwrite one another.
43. As a Configuration Owner, I want a credential and authorization scope separate from Corporation access, so that policy administration does not grant tenant request data.
44. As a Service Operator, I want startup to seed the required identities and routing data idempotently, so that the environment needs no undocumented setup.
45. As a Service Operator, I want separate liveness and readiness signals, so that process health and database/configuration health are distinguishable.
46. As a Service Operator, I want a supplied or generated correlation identifier on every response and operation record, so that I can trace one request without exposing sensitive payloads.
47. As a Service Operator, I want the full suite to run with one command and use PostgreSQL, so that verification represents the supplied runtime.
48. As a maintainer, I want domain policy independent of HTTP and persistence, so that behavior can be tested at a stable high-level seam.
49. As a maintainer, I want module-owned persistence access and documented contracts, so that later features can evolve without cross-module table coupling.
50. As an integration consumer, I want stable outcome codes, Routing Reasons, field identifiers, status values, and problem details, so that integrations do not depend on prose or incidental messages.

## Scenarios / Examples

### Authentication precedes validation

Given a caller supplies no API key and a malformed body, when Assessment Request creation is attempted, then `401 Unauthorized` is returned with no body-validation errors.

Given a caller supplies an unknown API key, when creation or retrieval is attempted, then the same `401 Unauthorized` problem is returned.

### Aggregated validation and normalization

Given an authenticated caller submits a JSON object whose External Order Identifier is whitespace, amount is zero and has too many decimal places, Damage Type has the wrong case, `countryCode` is unsupported, and `currency` mismatches the selected country, when intake is validated, then one `400 Bad Request` identifies all discoverable failing fields in the single problem envelope.

Given required fields are `null`, when intake is validated, then each is reported as missing. Given omitted or null `isEmergency` and `documents`, those values instead normalize to `false` and an empty collection and do not produce errors.

Given an External Order Identifier is `"  ORDER-7  "`, then the Accepted Intake, stored value, creation response, and retrieval response use `"ORDER-7"`.

Given a valid request includes an unknown field, then the field is ignored and does not appear as an error or stored business input.

### Malformed and wrong-typed input

Given the request body is malformed JSON, then `400 Bad Request` uses outcome code `INTAKE_VALIDATION_FAILED` and includes a parse-related field entry identifying the body/root input.

Given `isEmergency` is a string rather than a boolean, or `documents` is not an array, then the same problem shape and outcome code are used.

### UTC date boundaries under a controlled clock

At a controlled UTC date of 2026-06-15, incident dates `2026-06-15` and `2023-06-15` are valid; `2026-06-16` and `2023-06-14` are invalid. Calendar years, not a fixed count of days, define the lower boundary.

### Routing precedence

A request that is emergency, equal to or above threshold, and always-expert is `ExpertReview` with reason `Emergency`; later matching rules do not alter the decision.

A non-emergency amount at exactly 10,000 for Corporation A in DE is `ExpertReview` with reason `ThresholdReached`.

A non-emergency Corporation B request in DE at exactly 5,000 is `ExpertReview` with reason `ThresholdReached`; the DE override, not the 10,000 country default, is applied.

A below-threshold Corporation A `Fire` request is `ExpertReview` with reason `AlwaysExpertDamageType`, even when documents are complete.

A below-threshold Corporation A `Water` request with `DamagePhoto` and either `Invoice` or `CostEstimate` is `AutomaticReview` with reason `CompleteDocuments`.

Any other valid below-threshold, non-always-expert request is `ManualReview` with reason `ManualReviewDocumentsRequired` and initial status `AwaitingDocuments`.

### Missing Document Groups

Given Manual Review contains `DamagePhoto` but neither `Invoice` nor `CostEstimate`, `missingDocuments` is `["InvoiceOrCostEstimate"]`.

Given Manual Review contains `Invoice` but no `DamagePhoto`, `missingDocuments` is `["DamagePhoto"]`.

Given Manual Review contains neither group, `missingDocuments` is `["DamagePhoto", "InvoiceOrCostEstimate"]`.

Expert and Automatic Review always return `missingDocuments: []`.

### Creation and retrieval

Given valid intake, then the service persists once and returns `201 Created`, a tenant-retrievable `Location`, a Version in the representation, and an `ETag` for the same Version. The representation contains the request identifier, normalized accepted input, accepted documents, status, route, Routing Reason, Missing Document Groups, creation/update timestamps, and configuration attribution retained for diagnostics.

When the owning Corporation retrieves the returned location, `200 OK` returns the same request identifier, Version, normalized business state, timestamps, and Routing Decision, with the corresponding `ETag`.

### Tenant-safe retrieval

Given Corporation B owns a request, when Corporation A retrieves its identifier, the response is identical in status, code, title, and external detail shape to retrieval of an unknown identifier: `404 Not Found`, `ASSESSMENT_REQUEST_NOT_FOUND`.

### Prospective configuration

Given a request was created under revision R1, after revision R2 changes the applicable threshold, retrieval of the R1 request still returns R1's route and reason. A valid new submission uses R2 and records R2's revision attribution.

### Coherent configuration and unavailable dependency

When a configuration replacement occurs during intake, the intake uses either the entire old committed revision or the entire new revision, never a mixed set. If an applicable complete configuration is unavailable or invalid, intake fails safely with `503` and no Assessment Request is created.

## Business Rules

### Intake and normalization

- Authentication occurs before request-body parsing or validation.
- Unknown JSON fields are ignored.
- Null is missing for every field except `isEmergency` and `documents`.
- Missing or null `isEmergency` becomes `false`.
- Missing or null `documents` becomes an empty array.
- `externalOrderId` is trimmed before validation and is retained in trimmed, case-sensitive form.
- All validation and routing consume the same Accepted Intake.
- A valid Accepted Intake is the caller-visible source of original normalized business input.

### Field rules

- `externalOrderId`: required; non-empty after trimming; at most 64 characters after trimming; case-sensitive.
- `countryCode`: required; exact uppercase; configured for the authenticated Corporation.
- `currency`: required; exact uppercase; equal to the configured currency for the selected country.
- `estimatedDamageAmount`: required; numeric decimal greater than zero; no more than two decimal places; compared exactly, not through binary floating-point conversion.
- `damageType`: required and exactly one of `Water`, `Fire`, `Storm`, `Glass`, or `Other`.
- `incidentDate`: required; valid ISO `yyyy-MM-dd`; no timezone or time component; no later than the current UTC date; no earlier than the same UTC month/day three calendar years earlier, with exactly that date valid.
- `isEmergency`: optional boolean; only JSON boolean values are accepted when present and non-null.
- `documents`: optional array of at most 20 entries; each entry is exactly `Invoice`, `CostEstimate`, `DamagePhoto`, or `Other`; duplicate entries are accepted and retained.

### Seeded Routing Configuration

| Country | Currency | Default Threshold |
|---|---|---:|
| DE | EUR | 10,000 |
| AU | AUD | 12,000 |
| US | USD | 15,000 |

- Corporation A has no threshold override and treats `Fire` as always expert-required.
- Corporation B overrides DE to 5,000 and treats `Fire` and `Storm` as always expert-required.
- Each seeded Corporation has a notification destination retained in configuration, but no notification is sent.
- A Corporation threshold override takes precedence over its country's default.
- Configuration changes are complete, atomically committed revisions and affect new submissions only.

### Routing order

Stop after the first matching rule:

1. `isEmergency` is `true` → `ExpertReview`, reason `Emergency`.
2. Accepted amount is greater than or equal to the applicable Threshold → `ExpertReview`, reason `ThresholdReached`.
3. Accepted Damage Type is configured as always expert-required → `ExpertReview`, reason `AlwaysExpertDamageType`.
4. Accepted documents contain `DamagePhoto` and at least one of `Invoice` or `CostEstimate` → `AutomaticReview`, reason `CompleteDocuments`.
5. Otherwise → `ManualReview`, reason `ManualReviewDocumentsRequired`.

### Status and missing documents

- `ManualReview` starts in `AwaitingDocuments`.
- `ExpertReview` and `AutomaticReview` start in `Open`.
- For Manual Review, add `DamagePhoto` when no damage photo is present.
- For Manual Review, add `InvoiceOrCostEstimate` when neither invoice nor cost estimate is present.
- Emit present groups in this order: `DamagePhoto`, then `InvoiceOrCostEstimate`.
- For Expert and Automatic Review, emit an empty Missing Document Groups collection.

### Stable API vocabulary

- Routes: `ExpertReview`, `AutomaticReview`, `ManualReview`.
- Initial statuses: `Open`, `AwaitingDocuments`.
- Routing Reasons: `Emergency`, `ThresholdReached`, `AlwaysExpertDamageType`, `CompleteDocuments`, `ManualReviewDocumentsRequired`.
- Missing Document Groups: `DamagePhoto`, `InvoiceOrCostEstimate`.
- Document values: `Invoice`, `CostEstimate`, `DamagePhoto`, `Other`.

### Error contract

All errors use RFC 9457 and contain a stable `code`, human-readable `detail`, and `correlationId`. Validation responses additionally contain `errors`; every entry contains `field`, a stable `code`, and a human-readable `detail`.

Outcome codes:

| Outcome | HTTP status | Code |
|---|---:|---|
| Missing or unknown Corporation Credential | 401 | `AUTHENTICATION_REQUIRED` |
| Invalid or malformed intake | 400 | `INTAKE_VALIDATION_FAILED` |
| Unknown or cross-Corporation Assessment Request | 404 | `ASSESSMENT_REQUEST_NOT_FOUND` |
| Applicable Routing Configuration unavailable or invalid | 503 | `ROUTING_CONFIGURATION_UNAVAILABLE` |
| Stale expected Configuration Revision | 412 | `CONFIGURATION_VERSION_CONFLICT` |
| Unexpected service failure | 500 | `INTERNAL_ERROR` |

Stable field-validation codes are `REQUIRED`, `INVALID_TYPE`, `INVALID_FORMAT`, `INVALID_VALUE`, `TOO_LONG`, `TOO_MANY_ITEMS`, and `OUT_OF_RANGE`. A field-specific condition must use the same applicable code consistently across type and business failures. Malformed document/root parsing uses `field: "$body"`.

Authentication is the only pre-validation outcome for intake. The product must not resolve a prior request or use an External Order Identifier as an alternate success path before validation. This slice promises no repeated-submission outcome.

## Non-Functional Requirements

### Correctness and consistency

- Validation, routing, persistence, and response use the same Accepted Intake.
- Decimal comparison is exact, including equality at the Threshold.
- Incident-date boundaries use one controlled UTC current-date source in tests and calendar-year arithmetic.
- One intake reads exactly one coherent committed Configuration Revision.
- Creation commits the complete Assessment Request or nothing.
- Retrieval returns persisted routing data and never reruns current configuration.

### Security and privacy

- Every business endpoint requires a recognized credential before business processing.
- Plaintext Corporation Credentials are not logged or returned; persistence stores non-reversible credential digests.
- Corporation identity comes from the authenticated principal, never request body content or a route-supplied tenant.
- Retrieval performs a direct `(corporationId, requestId)` lookup without a preliminary global existence check.
- Unknown and cross-Corporation 404 responses use the same status, outcome code, title, detail, and external field shape.
- Configuration administration uses a separate principal and scope with no Assessment Request read authority.
- Logs and traces exclude complete bodies, keys, credential digests, notification destinations, and sensitive damage details.
- Production requires vault/managed-secret storage, key rotation/revocation, usage auditing, TLS, least privilege, and auditable configuration authority.

### Operations and availability

- Starting the supplied Docker Compose environment migrates and seeds idempotently without an undocumented manual step.
- Liveness proves that the HTTP host responds and does not depend on PostgreSQL.
- Readiness requires PostgreSQL connectivity and valid required seeded identity/configuration state.
- Correlation identifiers are accepted where valid or generated, returned on all responses, and propagated to logs and compatible traces.
- The supplied topology is one stateless API and one PostgreSQL dependency and claims no HA or production SLA.

### Testability

- Tests inject a controlled UTC clock for date boundaries.
- Domain behavior is testable without HTTP or PostgreSQL implementation details.
- HTTP and persistence verification exercises real PostgreSQL with the same relational characteristics as runtime.
- One documented command runs the complete automated suite and yields one success/failure result.

### Maintainability and performance

- Preserve the modular-monolith and ports-and-adapters dependency rules from the architecture.
- Keep Intake Policy independent of framework and persistence types.
- Do not invent capacity targets; correctness and isolation take priority.
- No future idempotency, lifecycle, listing, audit, or notification infrastructure is pre-implemented.

## Implementation Decisions

1. **System shape:** Implement a single ASP.NET Core modular monolith containing Corporation Identity, Assessment Intake, Routing Configuration, and Operations concerns. Use the repository's .NET 11 target and centralized build conventions.
2. **Primary HTTP resources:** Use `POST /assessment-requests` for creation and `GET /assessment-requests/{requestId}` for tenant-scoped retrieval. Create responses are `201`, include `Location`, an opaque `ETag`, and the Assessment Request representation. Retrieval is `200` with `ETag` and that representation.
3. **Representation:** Include `requestId`, `externalOrderId`, `countryCode`, `currency`, `estimatedDamageAmount`, `damageType`, `incidentDate`, `isEmergency`, `documents`, `status`, `route`, `routingReason`, `missingDocuments`, `createdAt`, `updatedAt`, `version`, and the attributed Configuration Revision. Timestamps are UTC ISO 8601 values. The accepted numeric amount is represented consistently as a decimal; unknown intake fields are absent.
4. **Version:** The body `version` and response `ETag` identify the same opaque current representation. Request changes do not exist in this slice, so no `If-Match` operation is introduced.
5. **Testing seam:** The preferred highest seam is the Assessment Intake application contract. Its externally observable operations are create-for-authenticated-Corporation and retrieve-for-authenticated-Corporation. Use the Intake Policy as the pure internal behavior seam where it avoids constructing HTTP/database infrastructure, and verify the full HTTP-to-PostgreSQL path for contract and ownership guarantees. Do not make persistence internals or controller internals the primary test seam.
6. **Authentication seam:** Resolve `X-Api-Key` to a Corporation principal before delegating to Assessment Intake. The creation command receives only that trusted principal and transport input. A tenant identifier from the body cannot override it.
7. **Validation model:** Parse transport shape and normalize candidate values into one intake result. Aggregate all independent discoverable field problems in one validation outcome; do not stop after the first field. If JSON cannot be parsed sufficiently to inspect fields, report `$body` while retaining the standard envelope.
8. **Configuration contract:** Assessment Intake depends on a narrow snapshot port rather than Configuration persistence tables. The snapshot contains one revision, applicable country/currency/Threshold, always-expert Damage Types, and diagnostic attribution. The port must return a complete committed snapshot or fail.
9. **Configuration ownership:** Provide a separately authenticated complete replacement operation for a Configuration Owner. Validate the complete replacement, require an expected revision, commit atomically, and return `CONFIGURATION_VERSION_CONFLICT` with `412` for stale expectations. The operation does not expose Assessment Request data.
10. **Routing policy:** Keep strict first-match rule evaluation in one pure Intake Policy. It produces route, stable reason, initial status, and Missing Document Groups as one Routing Decision.
11. **Persistence:** PostgreSQL is the system of record. Store Corporation ownership, credential digests, committed Routing Configuration revisions, and complete Assessment Requests through module-owned adapters. Create the accepted input and Routing Decision atomically in one transaction.
12. **Historical ownership:** An Assessment Request stores the original Accepted Intake, route, reason, status, Missing Document Groups, timestamps, Configuration Revision attribution, and Version. Retrieval does not consult mutable Routing Configuration to recalculate any of them.
13. **Tenant-safe retrieval:** Issue a single lookup scoped by both authenticated Corporation and request identifier. Map no result, including a result owned elsewhere, to one not-found application outcome and common problem translation.
14. **Problem translation:** Use one RFC 9457 mapper across malformed HTTP input, validation outcomes, authentication, retrieval, configuration, and unexpected failures. Only the problem-safe fields and stable codes cross the API boundary.
15. **Observability:** Attach/propagate correlation identifiers, emit stable structured operation/outcome records, and never log sensitive values or bodies. Provide distinct liveness and readiness health endpoints.
16. **Environment:** Docker Compose supplies the one API and PostgreSQL. Migration and seed execution are repeatable and readiness depends on successful seed/configuration validation.
17. **No repeated-submission schema guarantee:** Do not add an External Order Identifier uniqueness constraint or duplicate-resolution branch for this slice because neither behavior nor concurrency semantics are specified.

## Testing Decisions

A good test asserts externally meaningful behavior and avoids coupling to controllers, queries, table layouts, or private helpers. Use fixed inputs and a controlled clock. Tests should state the business context in their names, make one primary behavioral assertion set, and have no shared mutable system-under-test state.

### Assessment Intake policy behavior

At the policy/application boundary, verify:

- normalization of trimmed External Order Identifier and optional defaults;
- ignored unknown fields and null semantics;
- multi-field aggregation, malformed/type problems, and stable field codes;
- today, exactly three calendar years ago, future, and one day-too-old dates using controlled UTC time;
- positive amount and two-decimal constraints;
- exact Damage Type and document values, 20-entry boundary, and retained duplicates;
- all five routing paths and first-match precedence;
- exact Threshold equality, below-Threshold fallthrough, and Corporation B's DE override;
- all always-expert configurations;
- every Manual Review missing-document combination and required order;
- empty missing groups for Expert and Automatic Review;
- resulting initial status for every route.

### HTTP integration behavior

Against the hosted application and real PostgreSQL, verify:

- missing and unknown credentials produce `401` before malformed-body handling;
- valid creation returns `201`, `Location`, `ETag`, Version, normalized values, and expected Routing Decision;
- malformed body and wrong types use the same RFC 9457 `INTAKE_VALIDATION_FAILED` convention;
- own retrieval returns `200` and the exact persisted creation state and Version;
- unknown and cross-Corporation identifiers are externally indistinguishable `404` problems;
- authenticated Corporation A and B may both submit the same External Order Identifier without a promised deduplication result being asserted;
- no `externalOrderId` idempotency behavior, conflict, or uniqueness is encoded by tests;
- problem responses contain outcome/field codes, human-readable details, and correlation identifiers;
- correlation identifiers are returned for success and error responses;
- liveness and readiness are distinct and readiness fails for missing required seed/configuration state.

### PostgreSQL integration behavior

Verify:

- atomic creation commits all request state or retains none after failure;
- tenant-scoped lookup cannot return another Corporation's request;
- normalized Accepted Intake and immutable Routing Decision round-trip exactly;
- a configuration replacement in one transaction is visible only as a complete new revision;
- an existing request retains its original route/reason while a later intake uses the changed configuration;
- the Version and timestamps persisted at creation are returned consistently;
- startup migration and seed operations are repeatable.

### Prior art

The repository currently contains architecture and requirements rather than an implemented application test suite. Tests should use the runtime and build conventions present in the repository, with ordinary .NET behavior tests, hosted ASP.NET Core HTTP integration tests, and PostgreSQL-backed integration tests. This is the initial prior-art set for the service; no private implementation detail becomes precedent merely because it was convenient to test.

### Verification command

The complete suite must be executable through one documented command. That command owns or prepares PostgreSQL (through the supplied Compose/runtime setup), runs all policy and integration verification, and returns a single non-zero failure or zero success result.

## Acceptance Criteria

### AC-2.01 — Authentication and tenant isolation

1. A creation or retrieval request with no `X-Api-Key` returns `401 Unauthorized`, problem code `AUTHENTICATION_REQUIRED`, and does not report intake validation errors even if the body is malformed.
2. The same outcome is returned for an unknown credential.
3. Corporation A and Corporation B use separately recognized credentials.
4. Corporation A retrieving a Corporation B request receives `404`, `ASSESSMENT_REQUEST_NOT_FOUND`, with no indication that the resource exists.
5. Unknown and cross-Corporation request identifiers produce externally identical not-found problem status, code, title, and detail shape.
6. Created requests are associated with the authenticated principal; caller input cannot switch the tenant.

### AC-2.02 — Intake validation and normalization

1. One validly authenticated submission with multiple independent field violations returns one `400`, outcome `INTAKE_VALIDATION_FAILED`, and identifies every discoverable failing field.
2. Each field error includes field name, stable machine-readable code, and human-readable detail.
3. Malformed JSON and wrong-typed values use the same problem-details and field-error conventions as business validation.
4. Null required fields are treated as missing; omitted or null `isEmergency` and `documents` normalize to `false` and empty.
5. External Order Identifier trimming occurs before length/empty validation and retention.
6. Unknown fields are ignored and do not fail an otherwise valid request.
7. Accepted documents retain order and duplicates and contain no invalid value or more than 20 entries.
8. Creation, persistence, response, and routing all use the same normalized Accepted Intake.

### AC-2.03 — Incident dates

1. Under a controlled UTC clock, today is accepted.
2. Exactly three calendar years ago is accepted.
3. A date later than today is rejected with `400`.
4. A date earlier than three calendar years ago is rejected with `400`.
5. Tests do not depend on workstation time, local timezone, or the date on which the suite executes.

### AC-2.04 — Routing and precedence

1. Emergency matches first and produces Expert Review with `Emergency` even when all later rules also match.
2. A below-Threshold request proceeds to subsequent rules.
3. Amount exactly equal to the applicable Threshold produces Expert Review with `ThresholdReached`.
4. Corporation B's DE 5,000 override is used rather than the 10,000 default.
5. Corporation A treats `Fire`, and Corporation B treats `Fire` and `Storm`, as always-expert after Threshold evaluation.
6. A below-Threshold, non-always-expert request containing `DamagePhoto` and `Invoice` or `CostEstimate` receives Automatic Review with `CompleteDocuments`.
7. A valid request matching no earlier rule receives Manual Review with `ManualReviewDocumentsRequired`.
8. Every Assessment Request persists and returns exactly the Routing Reason for the first deciding rule.

### AC-2.05 — Missing Document Groups and status

1. Manual Review lacking a photo but containing an invoice/estimate returns only `DamagePhoto` in `missingDocuments`.
2. Manual Review lacking invoice/estimate but containing a photo returns only `InvoiceOrCostEstimate`.
3. Manual Review lacking both groups returns `["DamagePhoto", "InvoiceOrCostEstimate"]` in that order.
4. Expert Review and Automatic Review return an empty `missingDocuments` collection.
5. Manual Review starts in `AwaitingDocuments`; Expert Review and Automatic Review start in `Open`.

### AC-2.06 — Creation and retrieval

1. A valid creation returns `201 Created`.
2. The response contains a tenant-retrievable `Location`, `ETag`, current `version`, request identifier, normalized accepted input, documents, status, route, Routing Reason, Missing Document Groups, creation/update timestamps, and Configuration Revision attribution.
3. The owning Corporation can retrieve the location with `200 OK`.
4. Retrieval matches the created identifier, accepted input, accepted documents, status, route, reason, missing groups, timestamps, Configuration Revision attribution, and Version.
5. The creation and retrieval ETags correspond to the representation Version.
6. No route, status, or reason is recomputed during retrieval.

### AC-2.07 — Configuration ownership

1. Startup seeds DE/EUR/10,000, AU/AUD/12,000, and US/USD/15,000 plus both Corporations, their distinct credentials, overrides, always-expert types, and notification destinations.
2. Routing Configuration can be replaced without source change or application redeployment.
3. One replacement is visible atomically; intake never combines values from two revisions.
4. Existing Assessment Requests retain their original route and Routing Reason after a configuration replacement.
5. A later valid submission uses the new applicable configuration revision.
6. A complete replacement with a stale expected revision returns `412`, `CONFIGURATION_VERSION_CONFLICT`, and does not alter the committed revision.
7. A configuration-owner credential cannot read Assessment Request data.
8. If applicable configuration is incomplete or unavailable, intake returns `503`, `ROUTING_CONFIGURATION_UNAVAILABLE`, and creates no request.

### AC-2.08 — Delivery and verification

The delivery must contain:

1. source and meaningful repository history;
2. repeatable migrations and seed data;
3. one-command verification of the complete automated suite;
4. verification that exercises real PostgreSQL;
5. build, startup, health, seed-credential, and verification instructions with no undocumented manual step;
6. documented outcome codes, field-validation codes, Routing Reasons, configuration defaults, and API representations;
7. an explicit statement that repeated-submission/idempotency behavior is not promised or tested as an accepted behavior;
8. documented deliberate scope cuts, consequences, and follow-up needs;
9. production considerations for credential storage/rotation, TLS, database backup/restore, observability, and privacy/legal assessment;
10. AI tools used and one corrected AI mistake if AI tools were used, plus any planning prompts or agent instructions used;
11. separate liveness/readiness and correlation traceability behavior.

## Further Notes

- The architecture's glossary controls domain capitalization and vocabulary in implementation and public documentation: Corporation, Corporation Caller, Corporation Credential, Assessment Request, Accepted Intake, Routing Configuration, Configuration Revision, Routing Decision, Route, Routing Reason, Missing Document Groups, and Version.
- The Configuration Owner is separate from the corporation domain and must not inherit tenant read access.
- Architecture-selected stable Routing Reasons are adopted here as the exact public values; the open requirements decision is therefore resolved.
- RFC 9457 is the required problem representation. A stable `code` is additive to standard fields, and `errors` is an extension only when validation problems apply.
- The 6–8 hour implementation estimate and seven-day window favor complete correctness of this thin slice. Any pressure to add lifecycle, idempotency, listing, audit, or notifications must be treated as a scope decision rather than implicit work.
- Credential values used for local verification are protected development/provisioning material. Delivery documentation may explain how to obtain or configure them, but response and operational logs must not reveal them.
- Operational records provide traceability but are not represented as the absent business audit history.

## Definition of Done

- All acceptance criteria in this specification are covered and passing.
- Authentication precedes malformed/business validation on every covered intake path.
- All intake validation, routing, missing-document, status, persistence, and retrieval consistency behaviors are verified.
- Tenant isolation is verified for own, unknown, and cross-Corporation retrieval with indistinguishable external failures.
- Controlled-time date boundary tests are present and deterministic.
- PostgreSQL integration exercises the same persistence engine and characteristics as the supplied environment.
- Existing requests remain unchanged after configuration replacement and new requests use the replacement.
- No repeated-submission uniqueness or idempotency guarantee is implemented or documented.
- One command starts/prepares required dependencies and runs the complete suite successfully.
- The provided Compose environment starts, migrates, seeds, and becomes ready without undocumented actions.
- Source builds without critical warnings or errors, and automated tests pass.
- Public API, stable codes, Routing Reasons, configuration defaults, scope cuts, and production considerations are documented.
- README and CHANGELOG are updated as required by the repository's delivery practices.
- No secrets, request bodies, credential digests, notification destinations, or sensitive damage details are written to logs.
- Module dependency rules and the accepted architecture decisions remain respected.
- No deactivated code, unresolved TODOs, or implementation of out-of-scope capabilities is left in the change.
- The final change has reviewable repository history and a completed review of licensing, documentation, startup, and operational claims.
