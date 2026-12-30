# 0002: EKS as the deploy target

## Status

Accepted

## Context

The service needs a container platform on AWS, provisioned by Terraform. It has
to run two long-running services behind a load balancer, a one-off migration,
and a scheduled purge.

Running on Kubernetes is a goal of this system, alongside Terraform
provisioning. The design should exercise scheduling, probes, rolling updates,
workload identity, Jobs, and CronJobs.

## Decision

Run on an EKS cluster with a managed node group in private subnets. Terraform
provisions the cluster and the node group.

## Alternatives considered

- **ECS Fargate.** It is simpler and has no control plane fee, but it exercises
  none of the Kubernetes features listed above.
- **k3s on EC2.** It is Kubernetes, but the control plane would be ours to
  install and maintain. EKS manages the control plane and is provisioned
  through the same Terraform as the rest of the topology.

## Consequences

- There are more moving parts than on Fargate: a node group, an ingress
  controller, and workload identity.
- Teardown needs an order. The load balancer is created by Kubernetes, not by
  Terraform, so Terraform does not know about it. The Ingress must be deleted,
  and its load balancer confirmed gone, before `terraform destroy`. Otherwise
  the load balancer is left running and can block deletion of the VPC.
- The EKS control plane costs about $0.10 an hour (roughly $73 a month) before
  nodes. The lifecycle handles this cost, not the choice of platform: the stack
  is stood up, evidenced, and destroyed.
- Deployments, Jobs, and CronJobs cover the services, the migration, and the
  scheduled purge on one platform.
