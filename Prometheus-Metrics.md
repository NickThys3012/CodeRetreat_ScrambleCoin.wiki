# API Metrics & Observability (Prometheus)

> **Last updated:** issue #80 — Prometheus metrics endpoint for real-time API observability

## Overview

`ScrambleCoin.Api` exposes a Prometheus-compatible `/metrics` endpoint so that API
throughput, request latency, error rate, and move-submission rate can be observed in
real time during the event. A **Prometheus** container scrapes that endpoint every 5
seconds, and **Grafana** (set up in [#79](Grafana-Dashboard)) renders the data on an
**"API Health"** dashboard alongside the existing "Tournament Dashboard".

This feature builds on the #79 Grafana stack and adds two new containers
(`scramblecoin-api` and `prometheus`) plus the application-level instrumentation needed
to count moves. The metrics library used is
[`prometheus-net.AspNetCore`](https://github.com/prometheus-net/prometheus-net) (v8.2.1).

> **Scope:** real-time observability only. Alerting/alert rules, scraping the Blazor
> `ScrambleCoin.Web` app, Loki log aggregation, and OpenTelemetry are explicitly **out of
> scope**.

---

## The `/metrics` endpoint

`Program.cs` wires up metrics in two steps:

```csharp
// Collect default HTTP metrics for every request.
app.UseHttpMetrics();

// Prometheus scrape endpoint (GET /metrics) — exposed in all non-Production environments.
if (!app.Environment.IsProduction())
{
    app.MapMetrics();
}
```

- `app.UseHttpMetrics()` is middleware that records the built-in ASP.NET Core HTTP
  metrics for every request.
- `app.MapMetrics()` maps the `GET /metrics` route that emits Prometheus exposition-format
  text.

### ⚠️ Production guard (non-obvious)

`MapMetrics()` is **only** registered when `!app.Environment.IsProduction()`. This means:

| Environment | `/metrics` available? |
|-------------|-----------------------|
| `Development` | ✅ yes |
| `Docker` (used by the compose stack) | ✅ yes |
| `Production` | ❌ **no — returns 404** |

The `scramblecoin-api` container therefore sets `ASPNETCORE_ENVIRONMENT=Docker` precisely
so the endpoint stays exposed for scraping. `UseHttpMetrics()` still runs in all
environments; only the public scrape route is suppressed in Production.

---

## Metrics exposed

### Default HTTP metrics (from `UseHttpMetrics()`)

| Metric | Type | Description |
|--------|------|-------------|
| `http_requests_received_total` | Counter | Request count, labelled by endpoint and HTTP status `code`. Used for requests/sec and error-rate panels. |
| `http_request_duration_seconds` | Histogram | Request latency by endpoint. Used for p50/p95/p99 latency panels. |

### Custom counter — `scramblecoin_moves_total`

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `scramblecoin_moves_total` | Counter | `game_id`, `player_id` | Total moves successfully submitted. Incremented once per committed move. |

This counter is implemented with Clean Architecture so the **Application** layer stays
free of any metrics-library dependency:

- **Application layer** — `ScrambleCoin.Application.Abstractions.IMoveMetrics`:

  ```csharp
  public interface IMoveMetrics
  {
      // Records a single successfully-committed move for the given game and player.
      void RecordMove(Guid gameId, Guid playerId);
  }
  ```

- **Api layer** — `ScrambleCoin.Api.Observability.PrometheusMoveMetrics` implements it
  using `prometheus-net`:

  ```csharp
  public sealed class PrometheusMoveMetrics : IMoveMetrics
  {
      private static readonly Counter MoveCounter = Metrics.CreateCounter(
          "scramblecoin_moves_total",
          "Total moves submitted",
          new CounterConfiguration { LabelNames = new[] { "game_id", "player_id" } });

      public void RecordMove(Guid gameId, Guid playerId)
          => MoveCounter.WithLabels(gameId.ToString(), playerId.ToString()).Inc();
  }
  ```

- The implementation is registered as a singleton in `Program.cs` and injected into
  `MovePieceCommandHandler`, which calls `RecordMove(...)` **only on the
  committed-success path** — invalid/rejected moves do not increment the counter.

---

## Containers & configuration

`docker compose up -d` now starts **four** containers: `sqlserver`, `grafana`,
`scramblecoin-api`, and `prometheus`.

### `scramblecoin-api`

| Setting | Value |
|---------|-------|
| Build | `src/ScrambleCoin.Api/Dockerfile` (build context = repo root) |
| Container name | `scramblecoin-api` |
| Port | `5001:5001` |
| `ASPNETCORE_ENVIRONMENT` | `Docker` (non-Production → `/metrics` stays exposed) |
| `ASPNETCORE_URLS` | `http://+:5001` |
| Connection string | points at the `scramblecoin-sqlserver` container |
| Depends on | `sqlserver` (waits for `service_healthy`) |

### `prometheus`

| Setting | Value |
|---------|-------|
| Image | `prom/prometheus:latest` |
| Container name | `scramblecoin-prometheus` |
| Port | `9090:9090` |
| Config mount | `./infra/prometheus.yml` → `/etc/prometheus/prometheus.yml` (read-only) |
| Data volume | named volume `prometheus-data` |
| `extra_hosts` | `host.docker.internal:host-gateway` (so it can reach an API run on the host) |
| Depends on | `scramblecoin-api` |

---

## Scrape configuration (`infra/prometheus.yml`)

```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 5s

scrape_configs:
  - job_name: scramblecoin-api
    metrics_path: /metrics
    static_configs:
      - targets: ['scramblecoin-api:5001']
        labels: { source: 'container' }
      - targets: ['host.docker.internal:5001']
        labels: { source: 'host' }
```

### ⚠️ Dual scrape targets (non-obvious)

Prometheus scrapes **two** targets for the same job:

1. `scramblecoin-api:5001` — the API running **inside** the compose stack
   (label `source=container`).
2. `host.docker.internal:5001` — an API running **on the host** via `dotnet run`
   (label `source=host`).

This is **by design**: whichever API instance is actually running shows **UP** on
Prometheus → Status → Targets, and the other shows **DOWN**. If you run the full
container stack, the `container` target is UP; if you instead run the API on your host
with `dotnet run` (port 5001), the `host` target is UP. Seeing one target DOWN is
expected, not an error.

---

## Grafana provisioning

The Prometheus data source and the API dashboard are auto-provisioned from files checked
into `infra/grafana/provisioning/` (no manual import needed):

| File | Purpose |
|------|---------|
| `datasources/prometheus.yaml` | Prometheus data source (uid `scramblecoin-prometheus`), url `http://prometheus:9090`, `isDefault: false`. |
| `dashboards/api-health.json` | The **"API Health"** dashboard (uid `scramblecoin-api-health`), `refresh: 5s`. |

### "API Health" dashboard panels

| Panel | Type | Source metric |
|-------|------|---------------|
| **HTTP Requests/sec by Endpoint** | Time series | `http_requests_received_total` |
| **Move Submission Latency (p50/p95/p99)** | Time series | `http_request_duration_seconds` histogram |
| **Error Rate (4xx+5xx)** | Time series | `http_requests_received_total` filtered by status `code` |
| **Moves per Second** | Time series | `scramblecoin_moves_total` |

The MSSQL data source and "Tournament Dashboard" from #79 are unaffected — both
dashboards appear side by side in Grafana.

---

## Quick start

1. **Create your `.env`** from the template (the `.env` file is gitignored):

   ```bash
   cp .env.example .env
   ```

2. **Start the stack** (now 4 containers — sqlserver, grafana, scramblecoin-api, prometheus):

   ```bash
   docker compose up -d
   ```

3. **Metrics endpoint:** open <http://localhost:5001/metrics> — Prometheus exposition-format
   text (dev/Docker only; 404 in Production).

4. **Prometheus UI:** open <http://localhost:9090>, then **Status → Targets** — the
   `container` target should be **UP** (the `host` target shows DOWN unless you run the API
   on the host).

5. **Grafana:** open <http://localhost:3000>; the **"API Health"** dashboard appears
   automatically alongside the "Tournament Dashboard". It auto-refreshes every 5 seconds.

> If you instead run the API on the host via `dotnet run` (port 5001), the
> `host.docker.internal:5001` target is the one that goes **UP**.

---

## Validation & CI

The Grafana/Prometheus provisioning artifacts are guarded by
`infra/grafana/validate_provisioning.py` and a CI workflow, so a broken data source or
dashboard can't be merged.

---

## Related pages

- [Live Tournament Dashboard (Grafana)](Grafana-Dashboard) — the #79 Grafana stack this builds on
- [Log Aggregation (Loki + Promtail)](Log-Aggregation-Loki-Promtail) — the #81 **logs** half of the observability stack (Prometheus is for metrics, Loki is for logs)
- [Bot API](Bot-API) — the API whose requests and moves these metrics measure
- [Release and Deploy](Release-and-Deploy) — CI/CD pipeline
