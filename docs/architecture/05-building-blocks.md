# 5. Building Blocks

## Container Diagram (C4 Level 2)

```mermaid
C4Container
title Damage Assessment Intake - Containers

Person(caller, "Corporation Caller")
Person(owner, "Configuration Owner")

System_Boundary(service, "Damage Assessment Intake Service") {
  Container(api, "API Application", ".NET 11 / ASP.NET Core", "REST endpoints, authentication, validation orchestration, domain policy, and telemetry")
  ContainerDb(db, "PostgreSQL", "PostgreSQL", "Corporations, credential digests, configuration revisions, and Assessment Requests")
}

Rel(caller, api, "POST /assessment-requests; GET /assessment-requests/{id}", "HTTPS/JSON")
Rel(owner, api, "Replace routing configuration", "HTTPS/JSON + admin credential")
Rel(api, db, "Read/write owned persistence models", "PostgreSQL")
```

## Component Diagram (C4 Level 3)

```mermaid
C4Component
title API Application - Components

Container_Boundary(api, "API Application") {
  Component(http, "HTTP API", "ASP.NET Core endpoints", "Authentication, transport parsing, problem-details mapping, Location and ETag responses")
  Component(auth, "Corporation Identity", "Module", "Resolves corporation API credentials and administrative configuration-owner scope")
  Component(intake, "Assessment Intake", "Module", "Normalizes, validates, routes, creates, and retrieves Assessment Requests")
  Component(config, "Routing Configuration", "Module", "Owns committed country/corporation policy revisions and atomic replacements")
  Component(policy, "Intake Policy", "Domain policy", "Produces one validated normalized input, route, reason, status, and missing groups")
  Component(requestStore, "Assessment Request Persistence", "Adapter", "Tenant-scoped request reads and atomic request creation")
  Component(configStore, "Configuration Persistence", "Adapter", "Revisioned snapshots and optimistic configuration replacement")
  Component(telemetry, "Cross-cutting Operations", "Infrastructure", "Correlation, structured logs, traces, liveness, and readiness")
}

ContainerDb(db, "PostgreSQL", "PostgreSQL")

Rel(http, auth, "Authenticate caller")
Rel(http, intake, "Create/retrieve through application contract")
Rel(http, config, "Administer configuration through application contract")
Rel(intake, policy, "Apply accepted-input and routing policy")
Rel(intake, config, "Read one committed configuration snapshot")
Rel(intake, requestStore, "Persist or tenant-read Assessment Request")
Rel(auth, db, "Resolve credential digest through owned adapter")
Rel(requestStore, db, "Read/write")
Rel(config, configStore, "Read/update revisions")
Rel(configStore, db, "Read/write")
Rel(http, telemetry, "Request observability")
```

## Module Responsibilities

### HTTP API

- Expose create/retrieve Assessment Request resources and configuration-owner operations.
- Apply authentication before interpreting an intake body.
- Translate transport failures, validation failures, and domain/application outcomes to a single problem-details convention.
- Return `201 Created`, `Location`, and `ETag` for creation.
- Attach or propagate a correlation identifier.

The HTTP adapter does not own business normalization or routing policy.

### Corporation Identity

- Resolve a presented API key to a corporation or reject it.
- Keep corporation credentials distinct from configuration-owner credentials.
- Place a tenant identity and permitted scope into the request context.
- Compare stored credential digests without logging credentials.

### Routing Configuration

- Own countries and currencies, default thresholds, corporation overrides, always-expert damage types, and notification destinations.
- Provide the Assessment Intake module with one committed configuration snapshot applicable to a corporation/country.
- Accept complete replacement revisions through a separately authenticated administrative contract.
- Use an expected revision so concurrent configuration writers cannot silently overwrite one another.
- Treat changes as prospective: it never mutates existing Assessment Requests.

### Assessment Intake

- Own the Assessment Request aggregate and its creation/retrieval use cases.
- Normalize and validate all submitted fields through one intake policy.
- Obtain the applicable configuration snapshot once and route from that snapshot.
- Atomically persist accepted normalized input and the initial routing result.
- Retrieve by both corporation identity and request ID.

### Intake Policy

- Is pure with respect to current wall-clock time by depending on a controlled UTC clock input at verification time.
- Normalizes `externalOrderId` and optional values.
- Aggregates field-shape and business failures.
- Evaluates routing in this fixed order: emergency, threshold, always-expert damage type, document completeness, manual review.
- Derives status and ordered missing-document groups from the route and accepted documents.

### Assessment Request Persistence Adapter

- Persists the request, accepted input, initial result, configuration revision attribution, and version in one transaction.
- Supports tenant-scoped lookup without a separate global existence lookup.
- Owns request-table details so the domain/application layer remains independent of relational representation.

### Configuration Persistence Adapter

- Reads a coherent committed revision.
- Replaces a configuration set atomically under optimistic revision control.
- Keeps table structures and query mechanics inside the Configuration module.

### Operations

- Supplies liveness and readiness endpoints.
- Creates or accepts correlation IDs and emits structured records and compatible tracing metadata.
- Does not duplicate business authorization or configuration behavior.

## Logical Data Relationships

```mermaid
erDiagram
    CORPORATION ||--o{ ASSESSMENT_REQUEST : owns
    CORPORATION ||--o{ CORPORATION_CREDENTIAL_DIGEST : authenticates
    CORPORATION ||--o{ CORPORATION_ROUTING_RULE : configures
    COUNTRY_CONFIGURATION ||--o{ CORPORATION_ROUTING_RULE : overridden_by
    CORPORATION ||--o{ CONFIGURATION_REVISION : contributes_to
    COUNTRY_CONFIGURATION ||--o{ CONFIGURATION_REVISION : contributes_to
    ASSESSMENT_REQUEST }o--|| CONFIGURATION_REVISION : records_revision_attribution

    CORPORATION {
      identifier id PK
      text display_name
      bool enabled
      text notification_destination
    }
    ASSESSMENT_REQUEST {
      identifier id PK
      identifier corporation_id FK
      text external_order_id
      text country_code
      text currency
      decimal estimated_damage_amount
      text damage_type
      date incident_date
      bool is_emergency
      json documents
      text status
      text route
      text routing_reason
      json missing_documents
      text configuration_revision
      text version
      timestamp created_at
      timestamp updated_at
    }
    COUNTRY_CONFIGURATION {
      text country_code PK
      text currency
      decimal default_expert_threshold
    }
    CORPORATION_ROUTING_RULE {
      identifier corporation_id FK
      text country_code FK
      decimal threshold_override_nullable
      json always_expert_damage_types
    }
    CONFIGURATION_REVISION {
      text revision PK
      timestamp effective_at
      json committed_configuration
      text changed_by
    }
    CORPORATION_CREDENTIAL_DIGEST {
      identifier id PK
      identifier corporation_id FK
      text credential_digest
      bool enabled
    }
```

The diagram is logical. Relational normalization choices may differ if they preserve these ownership and consistency relationships.

## Domain Model

- **Corporation:** an authenticated tenant and owner of Assessment Requests.
- **Assessment Request:** the aggregate created from accepted normalized intake and immutable initial routing output.
- **Accepted Intake:** normalized values after validation; the sole input to routing and the retained representation of original business input.
- **Routing Configuration:** the coherent country and corporation policy snapshot applicable at intake time.
- **Routing Decision:** route, deciding reason, initial status, and missing-document groups.
- **Route:** `ExpertReview`, `AutomaticReview`, or `ManualReview`.
- **Status:** `Open` for Expert/Automatic Review and `AwaitingDocuments` for Manual Review.
- **Credential Digest:** non-reversible identifier used to authenticate a supplied key; never a returned resource concept.
- **Configuration Revision:** an atomically committed version of business configuration.

## Dependency Rules

1. Domain policy depends on no framework, HTTP, or database model.
2. Assessment Intake depends on a narrow configuration contract, not Configuration persistence tables.
3. HTTP depends on application contracts, never on persistence adapters directly.
4. Persistence adapters depend inward on module contracts and outward on PostgreSQL.
5. Modules may share stable transport/domain vocabulary, but may not directly query another module's tables.
6. Cross-cutting operations may observe requests and outcomes but must not alter business decisions.

## Extension Points

- Add lifecycle commands and audit as capabilities inside the Assessment Intake module.
- Add listing through a dedicated read port so it does not alter creation behavior.
- Add duplicate-resolution after a separate idempotency policy and concurrency guarantee are approved.
- Add an outbox and notification workers after delivery semantics are approved.
- Extract modules only if operational or ownership evidence justifies deployment separation.
