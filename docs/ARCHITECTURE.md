# Architecture

ReleaseOps is a local order-processing application with asynchronous fulfillment,
a Docker Compose deployment, and a Jenkins preview release pipeline.
Orders are synthetic; no payments or personal information are collected.

```mermaid
flowchart LR
    Browser -->|localhost:8080| Nginx
    Nginx -->|/api/orders| API[FastAPI]
    API -->|transaction| DB[(PostgreSQL)]
    API -->|wake signal| Redis
    Redis --> Worker
    Worker -->|claim and complete| DB
    Prometheus -->|scrape| API
    Prometheus -->|scrape| Worker
    Grafana -->|query| Prometheus
    Prometheus -->|alerts| Alertmanager
```

## Request and processing path

1. Nginx serves the browser assets and forwards API requests to `api:8000`.
2. FastAPI validates product/quantity and checks an optional Idempotency-Key.
3. PostgreSQL stores the order transactionally before the API returns HTTP 202.
4. Redis publishes a wake signal. Its failure does not undo the accepted record.
5. The worker claims database rows, processes synthetic fulfillment and commits
   completion. Polling recovers missed notifications; expired leases recover claims
   abandoned by a crashed worker. PostgreSQL row locks coordinate concurrent workers.
6. A retry with the same key/payload returns the existing order; changed payload
   with that key returns HTTP 409. Callers should supply keys for retry safety.

`/health` reports process responsiveness. `/ready` checks database and Redis
availability. Neither means every accepted order has completed. Worker heartbeat,
queue depth and completion metrics cover the background path separately.

Readiness requires Redis to make dependency loss visible, while database polling
keeps accepted orders moving. Compose reports a failing readiness check as an
unhealthy API container. Monitor worker completion and queue depth separately.

## Deployment ownership

| Layer | Owner | Scope |
| --- | --- | --- |
| Local service topology | Docker Compose | Containers, bridge network and named volumes |
| Hosted CI | GitHub Actions | Checks, image build, scan and disposable integration |
| Local CI and preview release | Jenkins | Same checks plus an explicitly selected local preview release |
| Visibility | Prometheus/Grafana/Alertmanager | Metrics, dashboard, alert evaluation and local grouping |

GitHub Actions creates its own temporary test environment. Local Jenkins runs
commands on a separate agent, which connects over TLS to its dedicated Docker
engine. The preview has its own database and credentials.

## Design decisions

- PostgreSQL is authoritative; Redis notification loss cannot remove queued work.
- SQLite isolates unit tests; Compose tests exercise the real PostgreSQL/Redis path.
- Nginx gives browser assets and the API one origin, without browser CORS configuration.
- uv locks dependencies; Docker builds a fresh virtual environment inside the image.
- Shared scripts keep Jenkins and GitHub Actions checks aligned.
- Compose defines the full local runtime, including startup order, health checks,
  networking, and storage.
- Services bind published ports to loopback. Database and Redis are not published.
- Optional stacks reduce memory use. The laptop is a single failure domain.

## Current boundaries

The application serves synthetic orders on localhost. Alerts are routed locally
and releases target the Jenkins preview. The initial schema command creates
missing tables; existing-schema upgrades require versioned migrations. Synthetic
fulfillment can safely retry, while real external effects need their own idempotency.
