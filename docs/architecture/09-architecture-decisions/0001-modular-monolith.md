# ADR-0001: Use a Modular Monolith for the Intake Service

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

The first product slice covers corporation authentication, configuration-backed intake, routing, and retrieval. It has a 6–8 hour effort constraint, no throughput target, and explicitly defers several later capabilities. The repository has no existing application architecture.

## Decision

Build one deployable ASP.NET Core application as a modular monolith. Separate Corporation Identity, Routing Configuration, and Assessment Intake into modules with ports-and-adapters boundaries and owned persistence access.

## Consequences

### Positive

- One deployment and transaction boundary keep cost and operational work low.
- Business policies can be tested independently of HTTP and persistence.
- Module contracts establish seams for later extraction.
- A future idempotency/outbox requirement can be added within the creation transaction without distributed coordination.

### Negative

- Failure isolation between modules is process-local rather than service-local.
- Teams must enforce dependency rules because physical deployment does not.
- Independently scaling identity or configuration is not available initially.

## Alternatives Considered

### Layered Monolith

Rejected because conventional technical layers alone would not establish explicit ownership for identity, configuration, and request behavior, making future feature growth more coupled.

### Microservices

Rejected because it adds network failure modes, distributed identity/data ownership, and deployment/observability cost without demonstrated load or organizational isolation requirements.
