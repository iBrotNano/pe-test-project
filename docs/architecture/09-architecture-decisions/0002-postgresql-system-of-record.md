# ADR-0002: Use PostgreSQL as the System of Record

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

The system must persist tenant-owned requests, versioned routing configuration, and credential digests. Verification must exercise the persistence characteristics of the supplied runtime. Future capabilities include concurrency, transactional changes, and audit/notification semantics.

## Decision

Use PostgreSQL as the only required system of record and run it in Docker Compose with the API for the supplied environment. Use transactions for complete request creation and configuration revision replacement.

## Consequences

### Positive

- Durable relational constraints and atomic transactions match the consistency priorities.
- Verification exercises a real PostgreSQL engine.
- Future idempotency, optimistic changes, outbox events, and query indexing have a viable foundation.
- Open-source deployment minimizes fixed cost and avoids vendor lock-in.

### Negative

- Docker and database startup add more local infrastructure than embedded storage.
- PostgreSQL high availability, backup, encryption, and recovery are not provided by this local deployment.
- Runtime and schema evolution require controlled migration procedures.

## Alternatives Considered

### SQL Server

Rejected for this slice because it increases image/licensing and local operational weight without a current product requirement that justifies it.

### SQLite

Rejected because it would provide less representative behavior for future multi-instance concurrency and production relational operation.
