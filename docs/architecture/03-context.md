# 3. System Context

## System Context Diagram (C4 Level 1)

```mermaid
C4Context
title Damage Assessment Intake - System Context

Person(caller, "Corporation Caller", "Submits and retrieves its own damage-assessment requests")
Person(owner, "Configuration Owner", "Maintains country and corporation routing configuration")
Person(operator, "Service Operator", "Starts, observes, and verifies the service")

System(system, "Damage Assessment Intake Service", "Authenticates tenants, validates intake, selects a route, stores requests, and returns tenant-safe representations")

System_Ext(db, "PostgreSQL", "Assessment requests, corporations, credentials, and versioned business configuration")
System_Ext(obs, "OpenTelemetry-compatible backend", "Optional future destination for logs, traces, and metrics")

Rel(caller, system, "Submit and retrieve requests", "HTTPS/JSON, X-Api-Key")
Rel(owner, system, "Replace configuration revisions", "HTTPS/JSON, admin credential")
Rel(operator, system, "Operate and check health", "HTTP and container tooling")
Rel(system, db, "Read and atomically write", "PostgreSQL protocol")
Rel(system, obs, "Export telemetry when configured", "OTLP-compatible trace/log export")
```

## External Actors and Responsibilities

### Corporation Caller

- Presents a recognized corporation API key on every business request.
- Submits requests only for the authenticated corporation.
- Receives normalized values, route, status, reason, missing-document groups, accepted documents, version, timestamps, and retrieval location.
- Retrieves only requests owned by the authenticated corporation.

### Corporation Configuration Owner

- Uses a dedicated administrative credential separate from corporation API keys.
- Replaces a complete country/corporation routing configuration revision atomically.
- Supplies an expected configuration revision to avoid last-writer-wins updates.
- Has no permission to read corporation Assessment Requests.

### Service Operator

- Starts the provided environment, consumes health results, follows correlation IDs, and runs verification.
- Provisions production secrets and storage controls outside the product prototype.

## External Systems

### PostgreSQL

The only required infrastructure dependency. It is the source of truth for Assessment Requests, corporation identities, credential digests, and versioned routing configuration.

### Observability Backend

Optional. The service emits structured console telemetry and OpenTelemetry-compatible trace context without requiring a collector or SaaS dependency in the supplied environment.

## Trust Boundaries

1. **Public/API boundary:** all input is untrusted. Authentication occurs before body interpretation or validation.
2. **Corporation tenant boundary:** all request access is parameterized by authenticated corporation identity.
3. **Configuration-owner boundary:** administrative configuration operations use a separate credential and authorization scope.
4. **Persistence boundary:** application modules access data only through owned persistence adapters; PostgreSQL enforces transactional and key constraints.
5. **Telemetry boundary:** request bodies, full API keys, and sensitive damage details must not be emitted into operational logs.

## System Responsibilities

The system is responsible for authentication, normalization, validation, configuration snapshot selection, initial routing, missing-document determination, persistent creation, tenant-safe retrieval, stable error translation, and health/telemetry.

Notification delivery, request lifecycle, mutation, idempotency, listing, and audit history are not responsibilities of this system slice.
