# 0001: FastAPI for ingest, Django for admin and purge

## Status

Accepted

## Context

The system has two kinds of work. Device ingest is a narrow API that receives
many small writes, spends most of its time waiting on the database, and must
reject malformed input. Data ownership is the opposite: models, migrations, an
admin for operators, and retention through django-db-purge, which is a Django
package. One framework could do both, but one side would then be working
against its tools.

## Decision

Run two services against one Postgres database.

- A typed async FastAPI service handles device ingest. Every body is a Pydantic
  model, and the service passes `mypy --strict`.
- Django owns all models, migrations, the admin, and django-db-purge.

FastAPI never creates or alters tables. Schema changes have one source, the
Django migrations, which run as a Kubernetes Job and not on container start.
Containers that migrate on start can race each other when several start
together, and a failed migration would look like a failed deploy of the
service itself.

## Consequences

- Each side uses the tool that fits it: validated async input on one, the admin
  and the purge package on the other.
- Ingest and admin deploy as separate containers, so a change to one does not
  require a change to the other unless the schema moves.
- The shared database is a coupling point. FastAPI depends on a schema that it
  does not define, so schema changes must stay compatible with the ingest code
  that is running.
- There are two container images and two dependency sets to maintain.
- Both services compete for one database. Isolating them is not a goal here.
