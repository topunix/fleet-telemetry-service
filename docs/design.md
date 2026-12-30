# Design note

Status: design phase. This is the intended design. Decisions are in
[docs/adr/](adr/).

## Problem

A fleet of devices checks in, reports status, and emits heartbeats. The service
must answer what state each device is in now, which needs one current record per
device, and what it has reported over time, which needs an append-only table
that grows until something deletes from it. Retries must not create duplicate
rows.

## Non-goals

- Metrics and alerting
- A queue between ingest and the database
- Table partitioning
- Performance tuning

One load run of a few thousand simulated devices is planned, reported as
measured.

## Architecture diagram

```mermaid
%%{init: {"flowchart": {"rankSpacing": 30}}}%%
flowchart TB
  D[Devices] --> ALB[AWS load balancer, created by the Ingress]
  O[Operators] --> ALB
  subgraph EKS[EKS, private subnets]
    F[FastAPI ingest Deployment]
    J[Django admin Deployment]
    M[Migration Job]
    P[db_purge CronJob]
    G[MCP purge server, one-off pod]
  end
  ALB --> F
  ALB --> J
  F --> DB[(Postgres on RDS, private subnets)]
  J --> DB
  M --> DB
  P --> DB
  G --> DB
  X[Operator or agent] -->|stdio over kubectl| G
```

FastAPI handles ingest because it is a narrow, typed, async API. Django owns the
models, migrations, admin, and purge package ([ADR
0001](adr/0001-fastapi-ingest-django-admin-and-purge.md)). Sharing one database
avoids synchronizing two copies of the data. Both run on EKS, on a managed node
group ([ADR 0002](adr/0002-eks-as-the-deploy-target.md)), each as a Deployment
with two or more replicas, resource requests and limits, and readiness and
liveness probes. Traffic enters through an Ingress backed by an AWS Application
Load Balancer. Migrations run as a Kubernetes Job, not on container start. Each
workload has its own IAM role, bound to its Kubernetes service account through
EKS Pod Identity or IRSA. Secrets come from AWS Secrets Manager. None are
committed in manifests.

Terraform provisions the VPC, subnets, RDS, EKS, and IAM, with remote, locked
state. GitHub Actions builds and deploys on merge to main through OIDC, so no
long-lived AWS keys exist to leak.

## Data model

Django defines these (logical names, not final columns).

- **Device**: identity, current state, and last-seen timestamp, so reading current
  state never scans telemetry.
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
4. It writes the telemetry row and updates the device's state and last-seen
   timestamp. A retry creates no second row, so resending is safe.

FastAPI and Django both use OpenTelemetry, including database spans. The load
balancer does not emit OpenTelemetry spans, so the trace starts at FastAPI and
the load balancer hop is correlated through its header. The purge package
already emits its own spans. For those, this project supplies only the SDK and
exporter.

## Retention strategy

Both paths come from `django-db-purge[mcp,otel]==2.4.0` ([ADR
0003](adr/0003-two-retention-paths.md)).

| | Scheduled | Guarded |
| --- | --- | --- |
| Use | Routine expiry by age | Ad hoc delete, such as one decommissioned device |
| Runs as | Kubernetes CronJob | One-off pod |
| Safeguard | All policies validated before any delete | Preview, then a matching single-use token |
| Limit | Batches of 1000 by default, no row cap | 10,000 rows |

The scheduled path is unattended, so nobody could confirm it. Guarded requests
come from an operator or agent who could be mistaken, so preview shows the row
count and sample rows. The server speaks stdio only, has no listening port, and
keeps tokens in memory. It runs as a one-off pod with its own Kubernetes service
account and IAM role: it gets least privilege instead of borrowing an
application pod's role, and a rolling update cannot replace it and lose tokens
between preview and execute.

## Cost

The stack is stood up, evidenced, and destroyed; Terraform is the deliverable.
An AWS budget alarm exists before the first apply. Nodes sit in private subnets and reach AWS APIs and image
registries through one NAT gateway, which is part of the running cost. The EKS control plane is about $0.10 an hour (roughly $73 a month)
before nodes. Kubernetes creates the load balancer, so teardown deletes the
Ingress before `terraform destroy`.

## What I would add next

| Addition | Worthwhile when |
| --- | --- |
| Metrics, a dashboard, and two alerts | The stack stays up long enough that a fault could go unseen |
| Repeatable benchmark, bottleneck fix | The load run shows a limit that would constrain the target fleet size |
| Postgres partitioning, purge benchmark | Batched deletes lag ingest, or their cleanup slows other queries |
| CI scanning (Semgrep, Trivy, Checkov) | Code, images, and Terraform change too often for manual review |
| Offline detection, credential revocation | A silent device or a stolen credential must trigger action |
| Queue between ingest and database | Bursts exceed the database, or ingest must continue while it is down |
