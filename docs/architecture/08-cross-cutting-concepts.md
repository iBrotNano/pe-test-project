# 8. Cross-Cutting Concepts

## 8.1 Security and Privacy

### Authentication

- Corporation endpoints require `X-Api-Key`.
- Missing, disabled, or unknown credentials return the same `401` problem outcome.
- Configuration administration uses a separate credential and authorization scope.
- Credential digests are stored, not plaintext keys. Seed plaintext values are development/provisioning secrets and must not be committed to logs or public configuration.
- Production migration requires a vault/secret manager, rotation, revocation, least privilege, and key-use auditing.

### Tenant Authorization

Authenticated corporation identity is authoritative; corporation identity supplied in a body or route cannot select another tenant. Creation associates the request with the principal. Retrieval filters by both corporation ID and request ID before returning data.

Unknown and cross-corporation request IDs produce identical status, problem code, title, and external detail shape. Timing disclosure is mitigated to the extent appropriate by using the same not-found path and avoiding a separate existence check. Coarser authorization failures are not represented as `403` for Assessment Request IDs.

### Data Protection

- Do not log complete request bodies, API keys, credential hashes, notification destinations, or damage details.
- Operational events may record request ID, corporation ID in protected telemetry, route, outcome, configuration revision, and correlation ID according to approved production privacy policy.
- No formal compliance or data-residency regime is assumed. Production deployment requires a privacy and legal assessment.

## 8.2 Domain Consistency

A single intake policy owns normalization, validation, routing, status, and missing-document determination. The accepted normalized representation is retained and returned. Routing never consumes raw values that differ from caller-visible accepted values.

Amount comparisons are exact decimal comparisons. Date calculations use the UTC current date and calendar-year subtraction; exactly three years ago is accepted.

Configuration is read as one committed revision. Intake either uses a complete valid snapshot or fails without creating a request. There is no fallback to partial or stale settings.

## 8.3 Versioning

Each Assessment Request representation includes an opaque current version. Successful creation and retrieval expose it as an `ETag` and as the documented current-version concept in the representation. Later mutation capabilities can reuse `If-Match`; this slice does not yet add mutation endpoints.

Configuration revisions also use an opaque revision and expected-version checks for administrative replacement. Configuration and request versions are distinct concepts.

## 8.4 API Contract

### Resources

- Corporation call: create `Assessment Request` through a collection resource.
- Corporation call: retrieve one `Assessment Request` by opaque request identifier.
- Configuration owner: read/replace versioned business configuration through an administrative resource.

### Success Semantics

Creation returns `201 Created`, a tenant-retrievable `Location`, a current `ETag`, and the same representation that retrieval later returns for the stored initial state. Retrieval returns `200 OK` and the current `ETag`.

### Error Semantics

All errors follow RFC 9457 and include stable `code`, human-readable `detail`, and `correlationId`. Validation adds an `errors` collection in which each item identifies its field, stable validation code, and explanation. Unknown fields are ignored and are not errors.

### Stable Routing Reasons

| Deciding rule | Stable reason |
|---|---|
| Emergency | `Emergency` |
| Threshold reached | `ThresholdReached` |
| Always-expert damage type | `AlwaysExpertDamageType` |
| Complete documents | `CompleteDocuments` |
| Manual fallback | `ManualReviewDocumentsRequired` |

## 8.5 Persistence and Transactions

Creation is one atomic database transaction. It includes the Assessment Request, accepted input, ownership, original route/reason/status, missing groups, configuration revision attribution, version, and timestamps. It returns success only after commit.

Existing request retrieval is read-only and never updates routing output. Configuration replacement is a separate atomic transaction using revision comparison.

Repeated `externalOrderId` behavior is not defined. This architecture must not add or advertise a uniqueness/idempotency guarantee until a future requirement specifies the return status, concurrency behavior, and equivalence rules.

## 8.6 Observability

### Correlation

- Accept an inbound trace/correlation identifier where valid; otherwise create one.
- Return the correlation ID in every response, including problems.
- Propagate it to logs, trace spans, and persistence-operation telemetry context.

### Structured Records

Emit events with stable names and contextual fields such as operation, outcome, HTTP status, authenticated corporation identifier, request identifier (when resolved), configuration revision, elapsed time, and correlation ID. Do not emit secrets or full intake bodies.

### Health

Liveness and readiness are distinct. Readiness tests dependency availability and seed/configuration validity without revealing details to an unauthenticated public caller.

## 8.7 Configuration Management

Seeded settings:

| Country | Currency | Default threshold |
|---|---|---:|
| DE | EUR | 10,000 |
| AU | AUD | 12,000 |
| US | USD | 15,000 |

Corporation A has no threshold override and treats `Fire` as always expert. Corporation B overrides DE to 5,000 and treats `Fire` and `Storm` as always expert. Each seeded corporation retains a notification destination even though delivery is not part of this slice.

Configuration replacement is complete, authenticated, validated, atomically versioned, and prospective. The administrative API does not grant access to request payloads or cross-tenant reads.

## 8.8 Maintainability and Testing

- Module boundaries are verified structurally and through dependency rules, not by process/network separation alone.
- Business tests cover routing precedence, exact threshold boundaries, date boundaries, aggregation, missing groups, and immutable outcomes.
- HTTP integration tests cover authentication precedence, problem shapes, `Location`, `ETag`, normalization, retrieval equality, and tenant-safe 404s.
- PostgreSQL integration tests cover the same transaction and query behavior expected at runtime.
- Controlled time avoids execution-date-dependent assertions.
- One command runs the full suite.

## 8.9 Accessibility

No end-user UI is present. API problem messages and field identifiers remain clear, deterministic, and machine-readable for consuming organizations.
