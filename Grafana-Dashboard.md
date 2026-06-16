# Live Tournament Dashboard (Grafana)

> **Last updated:** issue #79 — Grafana + SQL Server: live tournament dashboard

## Overview

The **Live Tournament Dashboard** is a [Grafana](https://grafana.com/) instance that reads
directly from the existing ScrambleCoin SQL Server database and renders a real-time scoreboard
on a shared screen during the event. It shows active games, the distribution of games by status,
the bot leaderboard, and game throughput — all auto-refreshing every 5 seconds.

This is an **infrastructure-only** feature: there are **no application or C# code changes**. Grafana
runs as an extra container in `docker-compose.yml` and queries the `Games` and `RankingTracks`
tables that the platform already writes to. Everything (data source + dashboard) is
**auto-provisioned** from files checked into `infra/grafana/`, so no manual import or click-through
setup is required after `docker compose up`.

---

## Quick start

1. **Create your `.env`** from the template (the `.env` file is gitignored):

   ```bash
   cp .env.example .env
   ```

   Optionally edit the passwords. `.env.example` defines:

   ```dotenv
   MSSQL_SA_PASSWORD=ScrambleCoin_Dev!2024
   GRAFANA_ADMIN_PASSWORD=admin
   ```

2. **Start the stack:**

   ```bash
   docker compose up -d
   ```

3. **Open Grafana** at <http://localhost:3000> and log in with `admin` / the value of
   `GRAFANA_ADMIN_PASSWORD` (default `admin`).

4. Go to **Dashboards → "Tournament Dashboard"**. It is present automatically and refreshes
   every 5 seconds.

> The dashboard survives restarts: `docker compose down` then `docker compose up -d` re-provisions
> the data source and dashboard from files — no manual re-import needed.

---

## Container & configuration

The `grafana` service in `docker-compose.yml`:

| Setting | Value |
|---------|-------|
| Image | `grafana/grafana:latest` |
| Container name | `scramblecoin-grafana` |
| Port | `3000:3000` |
| Admin user | `admin` (`GF_SECURITY_ADMIN_USER`) |
| Admin password | `${GRAFANA_ADMIN_PASSWORD}` |
| Depends on | `sqlserver` (waits for `service_healthy`) |
| Provisioning mount | `./infra/grafana/provisioning` → `/etc/grafana/provisioning` (read-only) |
| Data volume | named volume `grafana-data` → `/var/lib/grafana` |

The SQL Server SA password is no longer stored in plaintext in `docker-compose.yml`. Both the
`sqlserver` and `grafana` services read it from the `${MSSQL_SA_PASSWORD}` environment variable,
which is supplied by the gitignored `.env` file.

---

## Provisioning files

Everything Grafana needs lives under `infra/grafana/provisioning/`:

| File | Purpose |
|------|---------|
| `datasources/mssql.yaml` | MSSQL data source (uid `scramblecoin-mssql`), points at `scramblecoin-sqlserver:1433`, database `ScrambleCoin`, user `sa`, password from `${MSSQL_SA_PASSWORD}`. Marked `isDefault: true`. |
| `dashboards/dashboards.yaml` | File-based dashboard provider that loads every dashboard JSON in the folder. |
| `dashboards/tournament.json` | The "Tournament Dashboard" (uid `scramblecoin-tournament`), `refresh: 5s`, 4 panels. |

---

## Dashboard panels

All panels query the SQL Server data source. The relevant schema realities are:

- `Games.Status` is an **INT enum**: `0 = WaitingForBots`, `1 = InProgress`, `2 = Finished`,
  `3 = Cancelled`.
- `Games.LastMoveAt` is the only timestamp available on the `Games` table, so it is used as the
  completion time for throughput.
- The leaderboard reads from the **`RankingTracks`** table because it carries human-readable bot
  **names** (and Wins/Losses/Draws/Points). `BotRegistrations` only stores GUIDs and is therefore
  not used for display.

| Panel | Type | Data |
|-------|------|------|
| **Active Games** | Stat | `COUNT(*) FROM Games WHERE Status = 1` (InProgress) |
| **Games by Status** | Pie | Count of games grouped by `Games.Status`, mapped to the labels `WaitingForBots` / `InProgress` / `Finished` / `Cancelled` |
| **Bot Leaderboard** | Table | `BotName`, `Wins`, `Losses`, `Draws`, `Points` from `RankingTracks`, ordered by `Points` descending |
| **Games Completed per Minute** | Time series | `Games` rows where `Status = 2` (Finished), bucketed by minute on `LastMoveAt` |

---

## Validation & CI

The provisioning artifacts are guarded by a validation script and a CI workflow so a broken
dashboard can't be merged:

- `infra/grafana/validate_provisioning.py` checks that the JSON and YAML are valid, that the
  dashboard references a data-source uid consistent with `mssql.yaml`, and that no plaintext
  password is committed.
- `.github/workflows/infra-validate.yml` runs that script on pull requests touching
  `docker-compose.yml`, `.env.example`, or `infra/grafana/**`, and also verifies that
  `docker compose config` resolves with a sample `.env`.

---

## Related pages

- [API Metrics & Observability (Prometheus)](Prometheus-Metrics) — the #80 follow-up that adds a Prometheus data source and an "API Health" dashboard to this same Grafana instance
- [Log Aggregation (Loki + Promtail)](Log-Aggregation-Loki-Promtail) — the #81 follow-up that adds Loki log search and a "ScrambleCoin — Logs" dashboard to this same Grafana instance
- [Tournament System](Tournament-System) — the competition the dashboard visualizes
- [Ranking & Leaderboard](Ranking-and-Leaderboard) — the ranking points shown in the leaderboard panel (sourced from `RankingTracks`)
- [Game Persistence](Game-Persistence) — the `Games` table schema the dashboard reads from
- [Release and Deploy](Release-and-Deploy) — CI/CD pipeline
