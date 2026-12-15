# ADR-0003: Use Prospective, Revisioned Configuration

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Country and corporation routing settings must change without redeploying. One intake must not combine values from different committed changes. Existing requests must retain the route and explanation created under the then-applicable policy.

## Decision

Store configuration in PostgreSQL as atomically committed revisions. A configuration owner replaces a complete validated configuration set using a dedicated credential and expected revision. Intake reads one applicable revision and persists the resulting route, reason, status, missing groups, and revision attribution with the Assessment Request.

Retrieval does not reevaluate configuration.

## Consequences

### Positive

- Changes become active without application redeployment.
- Intake sees a coherent policy snapshot.
- Optimistic replacement prevents silent last-writer-wins updates.
- Existing requests are stable when rules change.
- The retained revision supports operational explanation without making a mutable rule the current source of truth.

### Negative

- Administrative replacement has a broader impact surface than a field-level patch unless future tooling narrows it.
- Configuration revisions and ownership add storage/validation responsibility.
- Incomplete or unavailable configuration cannot be silently bypassed; submission fails safely.

## Alternatives Considered

### Mounted Configuration File

Rejected because atomic ownership, concurrent administration, audit-friendly revisioning, and cross-process visibility are less direct in the supplied environment.

### Environment Settings

Rejected because changes generally require process/environment restart and do not satisfy configuration ownership well.

### Recompute Route on Retrieval

Rejected because it violates retention of the original routing outcome.
