# Requirements: Authenticated Damage-Assessment Intake, Validation, and Routing

- **Source:** GitHub issue #2 — “Authenticated intake, validation, and configuration-driven routing”
- **Parent epic:** GitHub issue #1 — “API-Test-Prototype”
- **Delivery slice:** First runnable product capability for submitting and retrieving damage-assessment requests
- **Business deadline:** Submission within 7 days of receiving the task
- **Planned effort:** Approximately 6–8 hours
- **Baseline:** `docs/current-dev/#1-requirements.md`

## 1. Objective

Enable an authenticated insurer to submit a validated damage-assessment request and subsequently retrieve it, with each request routed according to the insurer’s applicable country and corporation rules while never exposing another insurer’s data.

This slice must demonstrate the highest-value intake behaviors reliably. A smaller, correct slice is preferred to broad but fragile coverage, and deliberate scope reductions must be documented.

## 2. Motivation and Expected Benefits

The change is intended to:

- prevent malformed or inconsistent assessment requests from entering review;
- make routing decisions predictable and explainable to callers;
- apply country- and corporation-specific rules consistently;
- prevent one insurer from viewing another insurer’s requests;
- provide actionable information about all input problems in one response;
- establish a verifiable baseline for later lifecycle, idempotency, audit, and notification capabilities.

Success means that representative valid requests are accepted and routed correctly, invalid requests are rejected clearly, and tenant boundaries are enforced in both success and failure scenarios.

## 3. Users and Roles

### Corporation / Insurer caller

- Identifies its corporation for every request.
- Submits damage-assessment requests for its own corporation.
- Receives the resulting status, route, reason, and missing-document information.
- Retrieves only its own damage-assessment requests.

### Corporation configuration owner

- Maintains countries, currencies, thresholds, threshold overrides, always-expert damage types, and notification destinations.
- Expects configuration changes to affect newly submitted requests without altering existing requests.

## 4. Scope

### Included

- Recognition of corporation credentials.
- Tenant-isolated intake and retrieval.
- Intake normalization and multi-field validation.
- Configuration-driven initial routing.
- Initial status and missing-document determination.
- Stable, machine-readable error responses.
- Initial seeded business configuration for corporations A and B and countries DE, AU, and US.
- Automated verification of validation, routing, configuration overrides, retrieval, and tenant isolation.
- Delivery instructions sufficient to run the capability and its verification without undocumented steps.

### Explicitly out of scope

- Resolution of repeated or concurrent submissions with the same external order identifier.
- Listing and cursor pagination.
- Adding documents after creation.
- Lifecycle transitions, version-protected changes, and audit history.
- Notification delivery or retry behavior beyond retaining the seeded destination configuration.
- Frontend experiences.

Repeated-submission behavior is not promised by this issue and must not be represented as accepted until a later requirement defines it.

Technical implementation deliberately left open.

## 5. Functional Requirements

### FR-2.01 — Corporation Identification

Every intake or retrieval request must be associated with one recognized corporation.

- The caller supplies an `X-Api-Key` credential.
- A missing or unknown credential returns `401 Unauthorized`.
- Corporation A and Corporation B have separate recognized credentials.
- Both corporations may submit requests for DE, AU, and US under their own identity.
- Data belonging to one corporation is never returned to or disclosed through another corporation’s access.
- For another corporation’s request identifier, retrieval returns `404 Not Found`, indistinguishable from an unknown identifier.

### FR-2.02 — Intake Data and Normalization

An authenticated corporation may submit an assessment request containing:

| Field | Presence | Business rule |
|---|---|---|
| `externalOrderId` | Required | Non-empty after trimming; no more than 64 characters after trimming; case-sensitive |
| `countryCode` | Required | Exact uppercase country code configured for the calling corporation |
| `currency` | Required | Exact uppercase currency associated with the selected country |
| `estimatedDamageAmount` | Required | Greater than zero and with no more than two decimal places |
| `damageType` | Required | Exactly one of `Water`, `Fire`, `Storm`, `Glass`, or `Other` |
| `incidentDate` | Required | Valid ISO date `yyyy-MM-dd`; not in the future in UTC; no more than three years in the past; exactly three years ago remains valid |
| `isEmergency` | Optional | Boolean; defaults to `false` when missing or null |
| `documents` | Optional | No more than 20 entries; each entry is exactly `Invoice`, `CostEstimate`, `DamagePhoto`, or `Other`; duplicate entries are permitted; defaults to empty when missing or null |

Business rules:

- Unknown fields are ignored.
- A null value is treated as missing except for `isEmergency` and `documents`.
- `externalOrderId` is trimmed before evaluation and retention.
- Validation considers the resulting normalized value.
- Routing uses the same normalized, validated values accepted by the caller-facing response.

### FR-2.03 — Validation Responses

All validation failures identified for one intake attempt must be reported together in one `400 Bad Request` response.

- Every failing field is identifiable to the caller.
- Malformed input and wrong value types use the same problem-details structure and stable machine-readable error convention as business validation failures.
- A human-readable explanation accompanies the machine-readable error.
- Authentication is checked before input validation.

### FR-2.04 — Seeded Country and Corporation Configuration

The following country settings must be available initially:

| Country | Currency | Default expert-review threshold |
|---|---|---:|
| DE | EUR | 10,000 |
| AU | AUD | 12,000 |
| US | USD | 15,000 |

Corporation-specific seed rules are:

- Corporation A has no country threshold override; `Fire` always requires an expert.
- Corporation B uses a DE threshold of 5,000; `Fire` and `Storm` always require an expert.
- Each seeded corporation has a configured notification destination, although notification delivery is outside this issue.

Countries, currencies, thresholds, corporation threshold overrides, always-expert damage types, and notification destinations must be changeable as configuration without changing or redeploying the product. Changes affect newly submitted requests only; existing requests retain the routing outcome and routing explanation determined when they were created.

### FR-2.05 — Initial Routing

The initial route is selected in the strict order below. Evaluation stops at the first match:

1. An emergency request routes to `ExpertReview`.
2. An amount greater than or equal to the applicable threshold routes to `ExpertReview`.
3. A damage type configured as always expert-required routes to `ExpertReview`.
4. A request containing `DamagePhoto` and at least one of `Invoice` or `CostEstimate` routes to `AutomaticReview`.
5. Every other request routes to `ManualReview`.

Every routed request includes a stable `routingReason` that explains the deciding rule. Exact reason values may be selected by the implementer but must be documented and used consistently. Threshold comparison is at the configured boundary; an amount equal to the threshold matches rule 2.

### FR-2.06 — Missing Documents

For a request routed to `ManualReview`, `missingDocuments` identifies the unmet document groups as follows:

- `DamagePhoto` when there is no damage photo;
- `InvoiceOrCostEstimate` when neither an invoice nor a cost estimate is present;
- when both groups are missing, they appear in the order `DamagePhoto`, `InvoiceOrCostEstimate`.

For `ExpertReview` and `AutomaticReview`, `missingDocuments` is empty.

### FR-2.07 — Initial Status

A newly created request starts:

- in `AwaitingDocuments` when its route is `ManualReview`;
- in `Open` when its route is `ExpertReview` or `AutomaticReview`.

### FR-2.08 — Successful Intake Response

A successful new submission returns `201 Created` and:

- a representation of the created request;
- a location at which the corporation can retrieve it;
- a version identifier for the current representation;
- the external order identifier;
- the current status and route;
- the stable routing reason;
- missing document groups;
- accepted documents;
- creation and update times.

The submission response and subsequent retrieval response describe the same created request and original routing decision.

### FR-2.09 — Retrieval

An authenticated corporation may retrieve one of its assessment requests by request identifier.

The representation includes, at minimum:

- request identifier;
- external order identifier;
- current status and route;
- routing reason;
- missing document groups;
- all accepted documents;
- creation time and update time;
- current version.

An unknown identifier, or an identifier owned by another corporation, returns `404 Not Found`.

## 6. Response Rules

All errors use a consistent problem-details response with a stable machine-readable code and a human-readable explanation.

| Outcome | Status |
|---|---:|
| Missing or unknown corporation credential | `401 Unauthorized` |
| Invalid or malformed intake | `400 Bad Request` |
| Request not found for the calling corporation | `404 Not Found` |
| New request created | `201 Created` |

For intake, error precedence is authentication followed by validation. A request from an authenticated caller with invalid input must not be accepted merely because a request with similar identifiers may exist.

## 7. Non-Functional Requirements

### Reliability and Consistency

- The validation and routing outcome for a submission must be consistent with the configuration applicable to that submission.
- Existing requests retain their original routing decision when configuration later changes.
- Tenant checks apply consistently to all retrieval outcomes.

### Performance and Scalability

No specific latency, throughput, or capacity target is supplied. Correctness and tenant isolation take priority for this time-boxed slice. Technical implementation deliberately left open.

### Security and Privacy

- Every business operation covered by this issue requires a recognized corporation credential.
- Cross-corporation identifiers must not reveal resource existence.
- Seeded credentials are acceptable for the time-boxed submission.
- Production credential storage and rotation expectations must be documented as delivery considerations.
- No formal regulatory or compliance regime is specified.

### Availability and Operations

- The delivery includes clear build, startup, and verification instructions.
- Starting the provided environment supplies the required seeded corporations and configuration.
- A request can be followed through operational records using a correlation identifier.
- A documented health signal is available.
- No undocumented manual step may be required to run or verify the slice.

### Accessibility

No end-user accessibility standard applies because this slice has no frontend. Machine-readable errors must remain clear enough for consuming organizations to handle programmatically.

### Testability

- Boundary dates must be verified using controlled time rather than depending on the date of execution.
- The complete automated suite must run with one command.
- Verification covers behavior using the same real persistence characteristics expected in the supplied runtime environment.
- Technical implementation deliberately left open.

## 8. Acceptance Criteria

### AC-2.01 — Authentication and Tenant Isolation

**Given** no corporation credential or an unknown credential  
**When** intake or retrieval is attempted  
**Then** the response is `401 Unauthorized` and uses the standard problem-details format.

**Given** a request owned by Corporation B  
**When** Corporation A retrieves it  
**Then** Corporation A receives `404 Not Found` with no indication that the request exists.

**Given** the same request identifier is unknown  
**When** its owner or another corporation retrieves it  
**Then** the externally observable response is `404 Not Found`.

### AC-2.02 — Multi-field Validation

**Given** an authenticated corporation  
**When** several intake fields violate their rules  
**Then** one `400 Bad Request` response identifies every failing field.

**Given** malformed input or a value of the wrong type  
**When** intake is attempted  
**Then** the caller receives the same problem-details structure and stable machine-readable error convention used for business validation.

**Given** optional `isEmergency` or `documents` values are missing or null  
**When** an otherwise valid request is submitted  
**Then** the values are treated as `false` and empty respectively.

**Given** unknown intake fields  
**When** an otherwise valid request is submitted  
**Then** the request is accepted without treating those fields as a caller error.

### AC-2.03 — Incident Date Boundaries

**Given** controlled time  
**When** the incident date is today or exactly three calendar years ago  
**Then** the date is accepted.

**Given** controlled time  
**When** the incident date is in the future or older than three years  
**Then** the request receives `400 Bad Request`.

### AC-2.04 — Routing and Precedence

Automated verification demonstrates:

- emergency routing takes precedence over every other rule;
- an amount equal to the applicable threshold routes to `ExpertReview`;
- an amount below the threshold can proceed to later routing rules;
- Corporation B’s DE threshold of 5,000 is used instead of the country default;
- an always-expert damage type routes to `ExpertReview`;
- the document-complete non-expert route is `AutomaticReview`;
- all remaining valid requests route to `ManualReview`;
- the routing reason identifies the rule that decided the route.

### AC-2.05 — Missing Document Groups

**Given** a request routed to `ManualReview`  
**Then** the response identifies the exact missing groups required by its accepted documents.

Verification covers:

- only `DamagePhoto` missing;
- only `InvoiceOrCostEstimate` missing;
- both missing, in the order `DamagePhoto`, `InvoiceOrCostEstimate`;
- no missing-document values for `ExpertReview` or `AutomaticReview`.

### AC-2.06 — Creation and Retrieval

**Given** a valid authenticated submission  
**When** the request is created  
**Then** the caller receives `201 Created`, a retrieval location, a current version, the original normalized input, the expected status, route, reason, and missing documents.

**Given** the created request is retrieved by its owning corporation  
**When** retrieval completes  
**Then** the representation matches the created request’s identifier, business state, routing outcome, documents, timestamps, and version.

### AC-2.07 — Configuration Ownership

**Given** routing configuration changes after a request exists  
**When** the existing request is retrieved or a new request is submitted  
**Then** the existing request retains its original route and routing reason while the new request uses the changed configuration.

### AC-2.08 — Delivery and Verification

The submission includes:

- source and repository history;
- one-command automated verification;
- run instructions for a working seeded environment;
- documented stable error codes, routing reasons, and configuration defaults;
- explicit statement that repeated-submission behavior is outside this slice;
- deliberate scope cuts and their consequences;
- production considerations for credential management and operational observability;
- AI tools used and one corrected AI mistake, if AI was used;
- any planning prompts or agent instructions used.

## 9. Constraints and Risks

### Constraints

- Work is limited to approximately 6–8 hours and a seven-day submission window.
- A smaller correct capability is preferred over broad, partially correct coverage.
- No frontend is included.
- Configuration must support change without product redeployment.
- Existing requests must retain the routing outcome and explanation from creation.

### Risks

- Validation and routing may drift if they interpret normalized input differently.
- Incorrect precedence may change the route for requests that match several rules.
- A threshold comparison may incorrectly treat an amount equal to the threshold as below it.
- Date checks may vary with local time rather than the required UTC boundary.
- Cross-corporation failures may disclose whether a request exists.
- The configuration used for a new request may be inconsistent if related values are changed mid-submission.
- Broadening this slice into later capabilities may undermine the quality of the required intake behavior.

No specific mitigation is prescribed here. Technical implementation deliberately left open.

## 10. Traceability

- Corporation identity and isolation: FR-2.01 → AC-2.01
- Intake data and normalization: FR-2.02, FR-2.03 → AC-2.02, AC-2.03
- Configuration: FR-2.04 → AC-2.04, AC-2.07
- Routing: FR-2.05, FR-2.06, FR-2.07 → AC-2.04, AC-2.05
- Creation and retrieval: FR-2.08, FR-2.09 → AC-2.06
- Delivery quality and constraints: Section 9 → AC-2.08

## 11. Open Decision

The precise stable values for machine-readable error codes and `routingReason` values remain owned by the implementer. Chosen values must be consistent, documented, and must not weaken any requirement or acceptance criterion in this document.
