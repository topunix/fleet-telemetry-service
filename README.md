# fleet-telemetry-service

A device fleet telemetry service. Devices check in, report status, and emit
heartbeats, and the service keeps each device's current state, a last-seen
timestamp, and an append-only telemetry table. The design pairs a typed async
FastAPI service for device ingest with a Django project that owns the models,
migrations, admin, and data retention, both sharing one Postgres database on
AWS.

Status: design phase

- [Design note](docs/design.md)
- [Architecture decision records](docs/adr/)

## License

MIT. See [LICENSE](LICENSE).
