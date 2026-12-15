# 7. Deployment View

## Supplied Deployment (C4 Deployment)

```mermaid
C4Deployment
title Damage Assessment Intake - Local / Evaluation Deployment

Deployment_Node(host, "Developer or Evaluation Host", "Docker-capable workstation") {
  Deployment_Node(compose, "Docker Compose", "Single Compose application") {
    Container(api, "api", "ASP.NET Core container", "One stateless service instance")
    ContainerDb(db, "postgres", "PostgreSQL container", "Persistent relational data volume")
  }
}

Rel(api, db, "Read/write over private network")
Rel_U(host, api, "Published HTTP port")
```

## Startup Responsibilities

The environment starts without undocumented setup steps:

1. PostgreSQL becomes available with its persistent or ephemeral evaluation volume.
2. Schema initialization/migration completes.
3. Required seed data is created: Corporation A, Corporation B, separate hashed credentials, DE/AU/US configuration, corporation overrides, and notification destinations.
4. The API starts and reports liveness.
5. Readiness becomes healthy only after database connectivity and required seeded configuration checks succeed.

Startup must be repeatable and must not duplicate seed state.

## Health Signals

- **Liveness:** proves the process and HTTP host can respond; it must not depend on PostgreSQL.
- **Readiness:** proves PostgreSQL connectivity and the presence/validity of required seeded routing and identity state.

The readiness check is safe for load balancers and operators; it must not expose configuration contents or credentials.

## One-Command Verification

The documented verification command must prepare the needed PostgreSQL runtime (or use its Compose service), run behavior and HTTP/database integration verification, and return a single success/failure result.

Boundary date tests use a controlled UTC clock and fixed dates. They do not depend on the execution date or workstation time zone.

Integration verification uses the same PostgreSQL engine and persistence characteristics as the supplied runtime, not an in-memory substitute.

## Scaling Posture

- The API holds no caller or business state in process memory; it is safe for horizontal API replication conceptually.
- The supplied deployment runs one API replica and one PostgreSQL node.
- PostgreSQL may initially scale vertically. Horizontal database scale, partitioning, read replicas, and cross-region topology require measured need and a separate decision.
- No latency or throughput SLO is claimed.

## Availability

The supported environment is best effort. Process restart is expected to recover the stateless API; PostgreSQL durability follows the supplied data volume. Database failover, multi-zone replicas, automated restoration, and high-availability SLOs are production concerns and are intentionally not included.

## Production Considerations (Required Before Production)

- Move credentials into a vault or managed secret store and implement revocation and rotation.
- Provision TLS at ingress and restrict administrative configuration access by network and identity controls.
- Define encryption at rest, backup frequency, restore objectives, and routine restore testing.
- Define legal retention and deletion requirements after the applicable privacy/insurance regime is identified.
- Add capacity tests, dependency SLOs, alerting, telemetry retention, and database high availability to match approved objectives.
- Separate and least-privilege database credentials for schema migration and runtime use.
- Establish an auditable configuration-owner identity and administrative action policy.

## Cost Constraints

The supplied topology deliberately uses one service and one database with open-source components and no required SaaS. Managed identity, observability, secret storage, and database services may be adopted in production when budget, SLO, and compliance requirements justify them; they are not prerequisites for this slice.
