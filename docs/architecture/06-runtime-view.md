# 6. Runtime View

## Successful Intake Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Corporation Caller
    participant API as HTTP API
    participant Identity as Corporation Identity
    participant Intake as Assessment Intake
    participant Policy as Intake Policy
    participant Config as Routing Configuration
    participant DB as PostgreSQL

    Caller->>API: POST Assessment Request + X-Api-Key + correlation
    API->>Identity: Authenticate credential
    Identity->>DB: Resolve credential digest and corporation
    DB-->>Identity: Recognized corporation or none
    alt Missing or unknown credential
        Identity-->>API: Authentication failure
        API-->>Caller: 401 RFC 9457 problem
    else Authenticated
        API->>Intake: Create for corporation
        Intake->>Policy: Normalize, parse, and validate candidate
        Policy-->>Intake: Accepted Intake or all field problems
        alt Any validation problem
            Intake-->>API: Validation failure
            API-->>Caller: 400 RFC 9457 problem with all errors
        else Valid
            Intake->>Config: Read applicable committed snapshot once
            Config->>DB: Read coherent configuration revision
            DB-->>Config: Country + corporation policy snapshot
            alt Configuration unavailable or invalid
                Config-->>Intake: Configuration failure
                Intake-->>API: Fail-safe service outcome
                API-->>Caller: 503 RFC 9457 problem + correlation ID
            else Configuration valid
                Intake->>Policy: Route Accepted Intake using snapshot
                Policy-->>Intake: Route, reason, status, missing groups
                Intake->>DB: Atomically persist complete Assessment Request
                DB-->>Intake: Stored ID, times, and version
                Intake-->>API: Created representation
                API-->>Caller: 201 + Location + ETag + representation
            end
        end
    end
```

## Tenant-Scoped Retrieval Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Corporation Caller
    participant API as HTTP API
    participant Identity as Corporation Identity
    participant Intake as Assessment Intake
    participant DB as PostgreSQL

    Caller->>API: GET request by ID + X-Api-Key
    API->>Identity: Authenticate credential
    alt Missing or unknown credential
        Identity-->>API: Authentication failure
        API-->>Caller: 401 RFC 9457 problem
    else Authenticated
        API->>Intake: Retrieve(corporationId, requestId)
        Intake->>DB: Find by corporationId AND requestId
        alt No row, including cross-tenant row
            DB-->>Intake: No result
            Intake-->>API: Same not-found outcome
            API-->>Caller: 404 RFC 9457 problem
        else Owned row exists
            DB-->>Intake: Assessment Request
            Intake-->>API: Stored original representation and version
            API-->>Caller: 200 + ETag + representation
        end
    end
```

No separate global existence test is performed. This avoids timing, body, or status differences that would reveal a different corporation's resource.

## Routing Activity

```mermaid
flowchart TD
    A[Validated Accepted Intake] --> B{Emergency?}
    B -- Yes --> C[ExpertReview / Emergency]
    B -- No --> D{Amount >= applicable threshold?}
    D -- Yes --> E[ExpertReview / ThresholdReached]
    D -- No --> F{Always-expert damage type?}
    F -- Yes --> G[ExpertReview / AlwaysExpertDamageType]
    F -- No --> H{DamagePhoto and Invoice-or-CostEstimate?}
    H -- Yes --> I[AutomaticReview / CompleteDocuments]
    H -- No --> J[ManualReview / ManualReviewDocumentsRequired]
    C --> K[Open; no missing groups]
    E --> K
    G --> K
    I --> K
    J --> L[AwaitingDocuments; ordered missing groups]
```

Evaluation stops at the first match. The reasons above are stable external values. Missing groups for Manual Review are ordered `DamagePhoto`, then `InvoiceOrCostEstimate`.

## Configuration Replacement Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Configuration Owner
    participant API as HTTP API
    participant Identity as Corporation Identity
    participant Config as Routing Configuration
    participant DB as PostgreSQL

    Owner->>API: Replace complete configuration + expected revision
    API->>Identity: Authenticate admin credential and scope
    alt Missing/unknown admin credential
        Identity-->>API: Authentication failure
        API-->>Caller: 401 RFC 9457 problem
    else Authorized
        API->>Config: Validate and replace configuration
        Config->>DB: Atomic revision replacement
        alt Expected revision is stale
            DB-->>Config: Optimistic revision conflict
            Config-->>API: Conflict outcome
            API-->>Owner: 412 or 409 RFC 9457 problem
        else Replacement succeeds
            DB-->>Config: New revision
            Config-->>API: New configuration representation
            API-->>Owner: 200 + new revision
        end
    end
```

A replacement becomes visible atomically. In-progress intake reads a single committed revision, so country/corporation values from different revisions are never combined.

## Error Precedence and Shape

For intake, external precedence is:

1. Authentication.
2. Transport/body parsing and business validation, aggregated together where possible.
3. Configuration/persistence/system failure.

All error responses use RFC 9457 fields plus stable additions:

- `code`: outcome-level stable code.
- `errors`: field-level entries when applicable.
- `correlationId`: trace identifier.

Selected outcome codes:

| Outcome | Status | Stable code |
|---|---:|---|
| Missing or unknown corporation credential | 401 | `AUTHENTICATION_REQUIRED` |
| Invalid/malformed intake | 400 | `INTAKE_VALIDATION_FAILED` |
| Unknown or cross-corporation request | 404 | `ASSESSMENT_REQUEST_NOT_FOUND` |
| Unavailable/invalid applicable configuration | 503 | `ROUTING_CONFIGURATION_UNAVAILABLE` |
| Stale configuration replacement revision | 412 | `CONFIGURATION_VERSION_CONFLICT` |

Field problems are identified by field name and a stable validation code and human-readable explanation. They share the same `INTAKE_VALIDATION_FAILED` envelope as wrong types and malformed values.

## Configuration and Existing Requests

A changed configuration affects only later intakes. Retrieval reads the Assessment Request's persisted route, reason, status, missing groups, documents, times, and version. It does not re-query or re-run routing configuration.

## Event Flow

No business event bus or asynchronous event flow exists in this slice. Notification delivery and outbox processing remain a future capability. Creation and retrieval are synchronous and commit or fail within the calling operation.
