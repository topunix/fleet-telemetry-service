# 0002: ECS Fargate instead of Kubernetes

## Status

Accepted

## Context

The project needs to run two containers behind a load balancer, plus one-off
and scheduled tasks. The goal is Terraform and AWS provisioning, not cluster
operations. The stack is stood up, evidenced, and destroyed, so any fixed cost
or setup that does not serve that goal is waste.

Kubernetes on EKS would run the same containers. Its control plane alone costs
about $73 a month before any nodes, and the nodes, cluster add-ons, and
upgrades would all need attention.

## Decision

Run both services on ECS Fargate, provisioned by Terraform. Migrations and the
scheduled purge also run as ECS tasks.

Kubernetes is deferred, not rejected.

## Consequences

- There is no control plane cost and there are no nodes to size, patch, or
  drain.
- The Terraform stays focused on the network, database, load balancer,
  services, and IAM.
- One platform covers long-running services, the migration task, and the
  scheduled purge.
- Task definitions and service configuration are specific to ECS. A later move
  to Kubernetes would reuse the container images but not that configuration.
- This repository demonstrates nothing about operating Kubernetes, and its
  documentation makes no such claim.
- Revisit this decision, in a new ADR, if the system needs something that ECS
  does not provide, such as custom controllers or portability across providers.
