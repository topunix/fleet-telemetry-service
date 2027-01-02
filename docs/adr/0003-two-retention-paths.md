# 0003: Two retention paths

## Status

Accepted

## Context

Telemetry is append-only and grows without limit, so old rows must be deleted.
Two different needs lead to a delete:

- Routine expiry. The rule is fixed, reviewed in advance, and the same every
  run. Nobody is present to confirm it.
- An ad hoc request from an operator or agent, such as removing telemetry for
  one decommissioned device. The request can be wrong.

One path cannot serve both. A confirmation step would block the unattended job,
and an unguarded command would expose ad hoc requests to mistakes.

## Decision

Use both paths of `django-db-purge[mcp,otel]==2.4.0`.

**Scheduled.** `db_purge` runs as a Kubernetes CronJob. It validates every
policy before deleting anything, then deletes expired rows in batches (default
1000 rows, one transaction each). By package design it has no preview, row cap,
or confirmation. Its safety comes from a deterministic, age-based rule.

**Guarded.** An MCP server exposes `list_policies`, `preview_purge`, and
`execute_purge`. Preview returns a row count, sample rows, and a single-use
token bound to the policy and params. Execute deletes only with a matching
token. The row cap is 10,000.

## Consequences

- Routine retention needs no human, and no ad hoc delete skips the handshake.
- A wrong retention period in the scheduled policy deletes data with no second
  check, so changes to it need careful review.
- The guarded server is stdio only, holds tokens in process memory, and has no
  listening port. Preview and execute must reach the same process, so they
  must share one session.
- The server runs as a one-off pod with its own Kubernetes service account and
  its own IAM role. The purge path gets a least-privilege role instead of
  borrowing an application pod's role, and a rolling update of the application
  cannot replace the pod and lose the in-memory tokens between preview and
  execute.
- Deletes above the cap are refused on the guarded path.
