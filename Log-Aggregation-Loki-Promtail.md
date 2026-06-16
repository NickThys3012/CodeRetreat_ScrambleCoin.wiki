# Log Aggregation (Loki + Promtail)

> **Last updated:** issue #81 — Loki + Promtail: structured log aggregation in Grafana

## Overview

The event observability stack gains a **log aggregation pipeline** so that structured
logs from `ScrambleCoin.Api` and `ScrambleCoin.Web` can be searched from Grafana — no
SSH-ing into the host to `tail` log files during the competition.

Three pieces work together:

| Component | Role | URL |
|-----------|------|-----|
| **Loki** | Log storage + LogQL query engine | http://localhost:3100 |
| **Promtail** | Scraper — tails Serilog log files and pushes lines to Loki | (no UI) |
| **Grafana** | Querying via **Explore** + the provisioned **"ScrambleCoin — Logs"** dashboard | http://localhost:3000 |

Promtail tails the Serilog **file** logs the apps already write and pushes them to Loki.
**Nothing is added to the application as a network dependency** — there is deliberately
**no Loki Serilog sink**. Promtail file scraping was chosen so the API/Web never have to
talk to Loki directly (Out of Scope in the issue).

> **Loki vs Prometheus.** Loki stores **logs** (this page). Prometheus stores **metrics**
> ([#80](Prometheus-Metrics)). They are separate systems that both surface in the same
> Grafana instance ([#79](Grafana-Dashboard)). Do not use Loki for counters/metrics.

---

## Architecture — how a log line flows

```
Serilog (JsonFormatter)          Promtail                    Loki              Grafana
 ┌──────────────────┐   tail   ┌───────────────┐  push   ┌──────────┐  LogQL  ┌──────────┐
 │ logs/*.log (JSON)│ ───────▶ │ json + labels │ ──────▶ │  store   │ ──────▶ │ Explore /│
 └──────────────────┘          └───────────────┘         └──────────┘         │ dashboard│
                                                                              └──────────┘
```

1. **Serilog writes JSON files.** A `JsonFormatter` was added to the file sink in **both**
   `ScrambleCoin.Api` and `ScrambleCoin.Web` `Program.cs`. The rolling-daily file now
   contains one JSON object per line with `Level`, `Timestamp`, `MessageTemplate`,
   `RenderedMessage`, and a nested `Properties` object (e.g. `Properties.GameId`,
   `Properties.BotId` from `ForContext(...)`).
2. **Promtail tails** the `*.log` files.
3. **Promtail parses JSON** via its `json` pipeline stage, extracting `level` (from
   `Level`), `timestamp` (from `Timestamp`), and for the API job `game_id` (from
   `Properties.GameId`) and `bot_id` (from `Properties.BotId`).
4. **`level` is promoted to a Loki label** for fast filtering. `game_id`/`bot_id` are
   **extracted but NOT promoted to labels** — they are high-cardinality and would explode
   Loki's index. You still match on them with a line filter (`|= "<GameId>"`).
5. **Promtail ships** to Loki at `http://loki:3100/loki/api/v1/push`.
6. **Grafana queries** Loki with **LogQL** — either Explore or the Logs dashboard.

### Why JSON (Option A)

The issue offered two options for structured fields: (A) add a Serilog `JsonFormatter`,
or (B) parse plain-text logs with fragile Promtail regex. **Option A was implemented** —
a one-line change per app for clean, reliable field extraction.

---

## Mixed host/container log access (important)

The two apps run in **different places**, so Promtail reaches their logs two different
ways. Both end up under `/var/log/scramblecoin/...` inside the Promtail container.

| App | Where it runs | How Promtail reads its logs |
|-----|---------------|-----------------------------|
| `scramblecoin-api` | **Container** | **Shared named volume** `api-logs` — mounted into the API at `/app/logs` and into Promtail at `/var/log/scramblecoin/api` (read-only) |
| `ScrambleCoin.Web` | **Host** (`dotnet run`) | **Bind-mount** of `./src/ScrambleCoin.Web/logs` into Promtail at `/var/log/scramblecoin/web` (read-only) |

### `docker-compose.yml` (relevant excerpts)

```yaml
services:
  scramblecoin-api:
    container_name: scramblecoin-api
    volumes:
      - api-logs:/app/logs        # API writes logs/ here, inside the container

  loki:
    image: grafana/loki:latest
    container_name: scramblecoin-loki
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml

  promtail:
    image: grafana/promtail:latest
    container_name: scramblecoin-promtail
    command: -config.file=/etc/promtail/config.yml
    volumes:
      - ./infra/promtail/config.yml:/etc/promtail/config.yml:ro
      - api-logs:/var/log/scramblecoin/api:ro            # API logs via shared volume
      - ./src/ScrambleCoin.Web/logs:/var/log/scramblecoin/web:ro  # Web logs via host bind-mount
    depends_on:
      - loki

volumes:
  api-logs:
```

> Because the API runs in a container, its `logs/` directory only exists **inside** the
> container — the `api-logs` named volume is what makes those files visible to Promtail.
> The Web app runs on the host, so its `src/ScrambleCoin.Web/logs/*.log` files are read
> straight off disk via the bind-mount. A committed `.gitkeep` keeps that directory
> present so the bind-mount source always exists.

### Promtail scrape config (`infra/promtail/config.yml`)

```yaml
scrape_configs:
  - job_name: scramblecoin-api
    static_configs:
      - targets: [localhost]
        labels:
          job: scramblecoin-api
          __path__: /var/log/scramblecoin/api/scramblecoin-api-*.log
    pipeline_stages:
      - json:
          expressions:
            level: Level
            timestamp: Timestamp
            game_id: 'Properties.GameId'   # extracted for matching, NOT a label
            bot_id: 'Properties.BotId'
      - labels:
          level:                            # only `level` becomes a Loki label
      - timestamp:
          source: timestamp
          format: RFC3339

  - job_name: scramblecoin-web
    static_configs:
      - targets: [localhost]
        labels:
          job: scramblecoin-web
          __path__: /var/log/scramblecoin/web/scramblecoin-web-*.log
    pipeline_stages:
      - json:
          expressions:
            level: Level
            timestamp: Timestamp
      - labels:
          level:
      - timestamp:
          source: timestamp
          format: RFC3339
```

Promtail pushes to Loki via `clients: [{ url: http://loki:3100/loki/api/v1/push }]` and
tracks read offsets in `/tmp/positions.yaml`.

### Grafana datasource (`infra/grafana/provisioning/datasources/loki.yaml`)

```yaml
apiVersion: 1
datasources:
  - name: ScrambleCoin Loki
    type: loki
    access: proxy
    uid: scramblecoin-loki
    url: http://loki:3100
    isDefault: false
    editable: false
```

---

## Bringing it up

```bash
cp .env.example .env      # one-time: provides MSSQL_SA_PASSWORD etc.
docker compose up -d
```

1. Confirm `scramblecoin-loki` and `scramblecoin-promtail` start.
2. Check Loki is ready: open <http://localhost:3100/ready> — it should return `ready`.
3. Open Grafana <http://localhost:3000> → **Explore** → select the **ScrambleCoin Loki**
   data source, or open the provisioned **ScrambleCoin — Logs** dashboard.

> The Web app runs on the **host**, so to see `{job="scramblecoin-web"}` logs you must run
> `ScrambleCoin.Web` on the host (it writes `src/ScrambleCoin.Web/logs/*.log`).

---

## LogQL cheat-sheet (high-value event queries)

```logql
# All API logs
{job="scramblecoin-api"}

# All Web logs
{job="scramblecoin-web"}

# Warnings and errors only (quick bot-error triage)
{job="scramblecoin-api", level=~"Warning|Error"}

# THE key debugging query — every event for one game (GameId is a line match, not a label)
{job="scramblecoin-api"} |= "<GameId>"

# Invalid move rejections (line filter on the rejection message text)
{job="scramblecoin-api"} |= "Invalid move"
```

`level` is a label, so `level=~"Warning|Error"` filters efficiently at the index. `GameId`,
`BotId`, and message text are matched with the `|=` line filter (substring match) since
they are not labels.

---

## The "ScrambleCoin — Logs" dashboard

Provisioned from `infra/grafana/provisioning/dashboards/logs.json`
(uid `scramblecoin-logs`, `refresh: 10s`, `liveNow: true`).

| Panel | Type | Query |
|-------|------|-------|
| **Live Warnings & Errors** | Logs | `{job=~"$job", level=~"Warning\|Error"} \|= "$search"` |
| **Log volume by level** | Time series (stacked bars) | `sum by (level) (count_over_time({job=~"$job"}[$__interval]))` |

### Template variables

| Variable | Type | Behaviour |
|----------|------|-----------|
| `job` | Custom (multi, include-All) | Filter to `scramblecoin-api`, `scramblecoin-web`, or **All** |
| `search` | Textbox (free text) | Substring line filter applied to the logs panel. **Empty `search` → matches everything** (harmless `\|= ""`). |

---

## Files

| File | Change | What it does |
|------|--------|--------------|
| `docker-compose.yml` | edited | Adds `loki` (port 3100) + `promtail` services and the `api-logs` named volume; mounts `api-logs` into the API at `/app/logs` |
| `infra/promtail/config.yml` | new | Promtail scrape config — two jobs, JSON pipeline, `level` label, push to Loki |
| `infra/grafana/provisioning/datasources/loki.yaml` | new | Provisions the **ScrambleCoin Loki** datasource (uid `scramblecoin-loki`) |
| `infra/grafana/provisioning/dashboards/logs.json` | new | The **ScrambleCoin — Logs** dashboard (uid `scramblecoin-logs`) |
| `src/ScrambleCoin.Api/Program.cs` | edited | Adds `formatter: new Serilog.Formatting.Json.JsonFormatter()` to the file sink |
| `src/ScrambleCoin.Web/Program.cs` | edited | Adds the same `JsonFormatter` to the file sink |
| `src/ScrambleCoin.Web/logs/.gitkeep` | new | Keeps the Web logs dir present so the Promtail bind-mount source exists |
| `infra/README.md` | edited | Documents the Loki/Promtail stack and the GameId LogQL query |
| `.gitignore` | edited | Un-ignores `src/ScrambleCoin.Web/logs/.gitkeep` (while still ignoring `*.log`) |
| `infra/grafana/validate_provisioning.py` / `.github/workflows/infra-validate.yml` | edited | CI guards the provisioning artifacts |

### Serilog change (both `Program.cs` files)

```csharp
.WriteTo.File(
    formatter: new Serilog.Formatting.Json.JsonFormatter(),  // ← added in #81
    path: "logs/scramblecoin-api-.log",                      // -web- for the Web app
    rollingInterval: RollingInterval.Day,
    retainedFileCountLimit: 7);
```

---

## Troubleshooting

- **No logs appearing.**
  - Confirm the app actually wrote a `*.log` file. The `__path__` globs
    (`scramblecoin-api-*.log` / `scramblecoin-web-*.log`) must match a real file.
  - For **Web** logs you must run `ScrambleCoin.Web` **on the host** — only then does it
    produce `src/ScrambleCoin.Web/logs/*.log` for the bind-mount. If only the container
    stack is up, `{job="scramblecoin-web"}` is legitimately empty.
  - Check Promtail logs: `docker logs scramblecoin-promtail`.
- **Loki "out of order" rejection after a restart.** Re-tailing a stale rotated file can
  push timestamps older than what Loki already stored, which Loki rejects as out of order.
  New lines on the current day's file ingest normally; this only affects old rotated files.
- **Empty `search` variable.** An empty `search` becomes `|= ""`, which matches all lines —
  this is harmless (match-all), not an error.

---

## Related pages

- [Live Tournament Dashboard (Grafana)](Grafana-Dashboard) — the #79 Grafana stack this plugs into
- [API Metrics & Observability (Prometheus)](Prometheus-Metrics) — the #80 **metrics** half of the observability stack (Loki is for logs, Prometheus for metrics)
- [Release and Deploy](Release-and-Deploy) — CI/CD pipeline
