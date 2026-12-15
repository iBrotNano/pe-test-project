# ADR-0005: Separate Corporation and Configuration-Owner Credentials

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Corporation callers may access only their own requests. Configuration owners alter shared routing policy but must not gain tenant request data by virtue of configuration authority. Seeded credentials are acceptable for the supplied evaluation environment, while production handling must be stronger.

## Decision

Store credential digests in PostgreSQL for the seeded runtime. Resolve corporation API keys into a corporation principal and business scope. Resolve administrative credentials into a separate configuration scope that cannot read Assessment Requests. Never expose or log plaintext keys after provisioning.

The production deployment must replace seed credential distribution with a vault or managed secret store, rotation, revocation, and usage auditing.

## Consequences

### Positive

- Least privilege remains understandable and testable.
- Accidental database/configuration exposure does not reveal reusable plaintext credentials.
- Corporation authentication cannot authorize configuration mutation.

### Negative

- Operators must provision and rotate two credential classes.
- The prototype still lacks a full identity provider, key hierarchy, or managed authentication lifecycle.

## Alternatives Considered

### Reuse Corporation Keys for Administration

Rejected because it combines tenant access and configuration authority.

### Anonymous Internal Configuration Endpoint

Rejected because network placement is not a sufficient long-term authorization boundary and fails the production security path.

### Immediate External Vault Integration

Deferred because it adds operational dependencies to a 6–8 hour slice; the storage/rotation path is documented as a production gate.
