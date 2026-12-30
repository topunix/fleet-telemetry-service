# Design note

Status: design phase. This note describes the intended design. The decisions
behind it are in [docs/adr/](adr/).

## Problem

A fleet of devices checks in, reports status, and emits heartbeats. The service
must answer two questions: what state is each device in now, and what has it
reported over time? The first needs one small, current record per device. The
second needs an append-only table that grows until something deletes from it.
Devices also retry, so a repeated submission must not become a duplicate row.

## Non-goals

- Kubernetes ([ADR 0002](adr/0002-ecs-fargate-instead-of-kubernetes.md))
- Metrics and alerting
- A queue between ingest and the database
- Table partitioning
- Performance tuning

One measured load run of a few thousand simulated devices is planned. Its
numbers will be reported as measured.

## Architecture diagram

```mermaid
flowchart TB
  D[Devices] --> ALB[Load balancer]
  O[Operators] --> ALB
  subgraph ECS[ECS Fargate]
    F[FastAPI ingest]
    J[Django admin]
    M[One-off migration task]
    P[Scheduled db_purge task]
  end
  G[On-demand MCP purge server]
  ALB --> F
  ALB --> J
  F --> DB[(Postgres on RDS, private subnets)]
  J --> DB
  M --> DB
  P --> DB
  G --> DB
  X[Operator or agent] -->|stdio, ECS Exec or bastion| G
```

FastAPI handles ingest because it is a narrow, typed, async API. Django owns the
models, migrations, admin, and purge package
([ADR 0001](adr/0001-fastapi-ingest-django-admin-and-purge.md)). Sharing one
database avoids synchronizing two copies of the data.

Terraform provisions the VPC, subnets, RDS, load balancer, ECS, and IAM. Its
state is remote and locked, so concurrent applies cannot corrupt it. GitHub
Actions builds and deploys on merge to main through OIDC, so no long-lived AWS
keys exist to leak. Application secrets come from AWS Secrets Manager, not from
the repository or images.

## Data model

Django defines these. The list is logical, not final column names.

- **Device**: identity, current state, and last-seen timestamp. Keeping current
  state here means reading it never scans telemetry.
- **Device credential**: one per device, so a request identifies exactly one
  device.
- **Telemetry**: append-only rows, each tied to a device and carrying the
  device-generated submission identifier. The database enforces uniqueness on
  that identifier, so concurrent retries cannot both insert.

## Request path

1. A device sends a submission with its own credential and an identifier that it
   generated.
2. The load balancer adds an `X-Amzn-Trace-Id` header and forwards the request.
3. FastAPI starts the trace, rejects unknown devices, and validates the body
   against a Pydantic model.
4. It writes the telemetry row and updates the device's current state and
   last-seen timestamp. A retry with the same identifier creates no second row,
   so a device that never saw a response can safely send again.

FastAPI and Django both use OpenTelemetry, including database spans. The load
balancer does not emit OpenTelemetry spans, so the trace starts at FastAPI and
the load balancer hop is correlated through its header. The purge package
already emits its own spans. For those, this project supplies only the SDK and
exporter.

## Retention strategy

Both paths come from `django-db-purge[mcp,otel]==2.4.0`
([ADR 0003](adr/0003-two-retention-paths.md)).

| | Scheduled | Guarded |
| --- | --- | --- |
| Use | Routine expiry by age | Ad hoc delete, such as one decommissioned device |
| Runs as | Scheduled ECS task | One on-demand process |
| Safeguard | All policies validated before any delete | Preview, then a matching single-use token |
| Limit | Batches of 1000 by default, no row cap | 10,000 rows |

The scheduled path is deterministic and unattended, so a confirmation step would
have nobody to answer it. The guarded path takes requests from an operator or
agent, who could be mistaken, so it shows the row count and sample rows before
it will delete. Its server speaks stdio only and keeps tokens in memory, which
is why it is a single process with no listening port and not a service behind
the load balancer.

## Cost

The stack is stood up, evidenced, and destroyed. The Terraform is the
deliverable, not a running environment. An AWS budget alarm exists before the
first apply, so a forgotten resource is noticed. Fargate avoids the EKS control
plane, which alone is about $73 a month before nodes.

## What I would add next

| Addition | Worthwhile when |
| --- | --- |
| Kubernetes (EKS or k3s) | The system needs scheduling or extension features that ECS lacks, or must run outside AWS |
| Metrics, a dashboard, and two alerts | The stack stays up long enough that a fault could go unseen |
| A repeatable benchmark with a bottleneck fix | The load run shows a limit that would constrain the target fleet size |
| Postgres partitioning with a purge benchmark | Batched deletes cannot keep pace with ingest, or their cleanup slows other queries |
| Security scanning in CI (Semgrep, Trivy, Checkov) | Code, images, and Terraform exist to scan and change often enough that manual review misses regressions |
| Offline detection and credential revocation | Something must act on a silent device, or a credential can be lost or stolen while its device record remains |
| A queue layer between ingest and the database | Bursts exceed what the database can absorb, or ingest must accept data while the database is down |
