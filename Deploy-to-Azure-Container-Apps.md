# Deploy to Azure Container Apps (ACA)

> **Last updated:** issue #132 — Deploy full stack (app + observability) to Azure Container Apps

## Overview

For the event, the **entire ScrambleCoin stack** — Blazor Web, bot REST API, Grafana, Loki, and Prometheus — runs on **Azure Container Apps (ACA)** inside a single managed environment, with **Azure SQL Database** (reused from `infra/main.bicep`) as the database and an **Azure Container Registry (ACR)** holding all the images.

This is a **separate, full-stack deployment path** from the existing App Service deploy (`release-and-deploy.yml`, which ships only Web + API on push-to-`main`). The ACA path is triggered **manually** (`workflow_dispatch`) so the two never conflict. Both target the **same Azure SQL** database. See [Release and Deploy](Release-and-Deploy) for the App Service path.

Everything is defined in `infra/aca.bicep` and deployed by the `.github/workflows/deploy-aca.yml` GitHub Actions workflow.

### Topology

```
                          Internet (HTTPS, ACA-managed TLS)
                                     │
        ┌────────────────────┬───────┴────────┬───────────────────┐
        ▼                    ▼                ▼                   
 ┌──────────────┐    ┌──────────────┐   ┌──────────┐              
 │ scramblecoin │    │ scramblecoin │   │ grafana  │   (external ingress)
 │     -web     │    │     -api     │   │  :3000   │              
 │   :8080      │    │   :5001      │   └────┬─────┘              
 └──────┬───────┘    └──────┬───────┘        │                    
        │  bots connect here ──▲             │ queries            
        │                      │             │                    
        │   Container Apps Environment (cae-scramblecoin)         
        │            internal DNS by app name, port 80            
        │                      │             │                    
        ▼                      ▼             ▼                    
   ┌─────────────────────────────────────────────────┐           
   │   loki :3100 (internal)   prometheus :9090       │           
   │        ▲                       │ scrapes /metrics │          
   │        │ push logs             ▼                  │           
   │   (web + api ──► loki)   (prometheus ──► api)     │           
   └─────────────────────────────────────────────────┘           
        │                                                         
        ▼                                                         
 ┌──────────────────────┐      ┌────────────────────────┐         
 │  Azure SQL Database   │      │ Azure Container Registry│        
 │ (reused, main.bicep)  │      │  (acr<appName>, Basic)  │        
 └──────────────────────┘      └────────────────────────┘         
```

- **External HTTPS:** `scramblecoin-web`, `scramblecoin-api` (bots connect here), `grafana`.
- **Internal only:** `loki`, `prometheus` (reachable only inside the environment).
- **Reused / supporting:** Azure SQL Database, Azure Container Registry, a Log Analytics workspace (`log-<appName>-aca`) for ACA platform logs.

## Key concepts

| Term | Meaning |
|------|---------|
| **Container Apps Environment** | `cae-<appName>` — the managed boundary all five apps share; provides internal DNS and a single Log Analytics sink. |
| **External ingress** | App is published with an ACA-managed HTTPS FQDN. Used by `web`, `api`, `grafana`. |
| **Internal ingress** | App is reachable only by other apps in the same environment, by name. Used by `loki`, `prometheus`. |
| **Internal service-to-service DNS** | Inside the environment, apps reach each other by **app name over port 80** — so internal URLs are **port-less** (`http://loki`, `http://prometheus`, `http://scramblecoin-api`). The container's `targetPort` is irrelevant to callers; ingress maps port 80 → targetPort. |
| **Custom config-baked image** | Grafana/Loki/Prometheus images that bake their config/provisioning in at build time, because ACA cannot bind-mount host files. |
| **Ephemeral storage** | Loki and Prometheus keep data in the container's local filesystem only; **data is lost on restart**. Acceptable for a one-day event. There is **no Azure Files / persistent volume**. |

## How logs differ from local dev (important)

Local development (see [Log Aggregation (Loki + Promtail)](Log-Aggregation-Loki-Promtail), issue #81) uses **Promtail file-tailing**: Serilog writes JSON log files and Promtail scrapes them into Loki. ACA can't bind-mount host files or tail another app's log files across apps, so the cloud uses a different mechanism:

- The API and Web push logs **directly** to Loki using the **`Serilog.Sinks.Grafana.Loki`** push sink (package `Serilog.Sinks.Grafana.Loki` `8.3.0`, added to both projects).
- The sink is **conditional** — it is only wired up when the `Loki__Url` environment variable is set:

  ```csharp
  // src/ScrambleCoin.Api/Program.cs and src/ScrambleCoin.Web/Program.cs
  var lokiUrl = Environment.GetEnvironmentVariable("Loki__Url");
  if (!string.IsNullOrWhiteSpace(lokiUrl))
  {
      configuration.WriteTo.GrafanaLoki(
          lokiUrl,
          labels: new[]
          {
              new Serilog.Sinks.Grafana.Loki.LokiLabel { Key = "app", Value = "scramblecoin-api" } // "scramblecoin-web" in Web
          },
          propertiesAsLabels: new[] { "level" });
  }
  ```

- ACA sets `Loki__Url=http://loki`, so the push sink is active in the cloud. Local `docker compose` does **not** set `Loki__Url`, so local stays on Promtail file-tailing — **unchanged**.
- Each app pushes with an `app` label (`scramblecoin-api` / `scramblecoin-web`), so you can query them in Grafana Explore with `{app="scramblecoin-api"}`.

### Why the internal URLs have no port

Inside the environment, ingress listens on **port 80** and forwards to each app's `targetPort`. Callers therefore use the **port-less** name. That's why:

- The API's `Loki__Url` is `http://loki` (not `http://loki:3100`).
- Grafana's `LOKI_URL` is `http://loki` and `PROMETHEUS_URL` is `http://prometheus`.
- Prometheus scrapes the target `scramblecoin-api` (no port) in `prometheus.cloud.yml`.

> Do **not** add `:3100`/`:9090`/`:5001` to these internal URLs — those ports are the containers' `targetPort`s, not the address other apps dial.

## Why custom images

ACA cannot bind-mount config from the host, so the three observability services ship as **custom images** built from `infra/{grafana,loki,prometheus}/Dockerfile` and pushed to ACR:

| Image | Base | What's baked in |
|-------|------|-----------------|
| `loki` | `grafana/loki:latest` | Keeps the stock single-instance config (ephemeral local storage). Only pins the base image so the build/push pipeline is uniform; exposes 3100. |
| `prometheus` | `prom/prometheus:latest` | Copies `infra/prometheus/prometheus.cloud.yml` to `/etc/prometheus/prometheus.yml`. The cloud scrape config targets the API at its ACA name `scramblecoin-api` on `/metrics`. Exposes 9090. |
| `grafana` | `grafana/grafana:latest` | Copies the **`provisioning-cloud/`** datasources + dashboard provider, plus reuses the same dashboard JSONs as local dev (single source of truth). Exposes 3000. |

Grafana's cloud datasources use **env-var-driven URLs/secrets** (Grafana expands `${ENV}` in provisioning files at startup) instead of hardcoded localhost:

| Datasource (`provisioning-cloud/datasources/`) | Type | URL / config from env |
|---|---|---|
| `loki.yaml` (`ScrambleCoin Loki`) | loki | `url: ${LOKI_URL}` → `http://loki` |
| `prometheus.yaml` (`ScrambleCoin Prometheus`) | prometheus | `url: ${PROMETHEUS_URL}` → `http://prometheus` |
| `mssql.yaml` (`ScrambleCoin SQL Server`, default) | mssql | `url: ${AZURE_SQL_HOST}`, `user: ${AZURE_SQL_USER}`, `database: ${AZURE_SQL_DB}`, password from `${AZURE_SQL_PASSWORD}` secret, `encrypt: 'true'` |

The bicep sets these env vars on the Grafana container (`LOKI_URL`, `PROMETHEUS_URL`, `AZURE_SQL_HOST` = `<sqlServerFqdn>:1433`, `AZURE_SQL_DB`, `AZURE_SQL_USER`), with `GF_SECURITY_ADMIN_PASSWORD` and the SQL password injected as ACA **secrets** (never baked into the image).

## The `/metrics` gotcha (do not "fix" to Production)

The `scramblecoin-api` Container App runs with **`ASPNETCORE_ENVIRONMENT=Docker`**, *not* `Production`. This is deliberate:

> `Program.cs` only maps the Prometheus `/metrics` endpoint when the environment is **NOT** `Production`. Running the API as `Docker` (matching `docker-compose.yml`) keeps `/metrics` exposed so Prometheus can scrape it.

If someone "corrects" the API to `ASPNETCORE_ENVIRONMENT=Production`, `/metrics` disappears and Prometheus scraping silently breaks. The Web app, which has no metrics endpoint, runs as `Production` normally. See [API Metrics & Observability (Prometheus)](Prometheus-Metrics) for the Production guard detail.

## Prerequisites

1. An **Azure subscription** and the Azure CLI (`az login`).
2. A **resource group**, e.g. `az group create -n rg-scramblecoin -l swedencentral`.
3. **Azure SQL provisioned first** via `infra/main.bicep` (the ACA stack reuses it, it does not recreate it). Note the `sqlServerFqdn` output (e.g. `sql-scramblecoin.database.windows.net`).
4. The following **GitHub secrets** set on the repository:

   | Secret | Purpose |
   |--------|---------|
   | `AZURE_CREDENTIALS` | Service-principal JSON for `azure/login` (`az ad sp create-for-rbac --sdk-auth`). |
   | `AZURE_SQL_CONNECTION_STRING` | Full Azure SQL connection string — used by the EF Core migration step. |
   | `SQL_ADMIN_PASSWORD` | Azure SQL admin password — injected into the API/Web connection strings and the Grafana SQL datasource. |
   | `GRAFANA_ADMIN_PASSWORD` | Grafana admin password — set as an ACA secret (never baked into the image). |

> **ACR name must be globally unique.** ACR names are alphanumeric, 5–50 chars, globally unique. The bicep default is `acr<appName>` (e.g. `acrscramblecoin`). If it collides, override the `acrName` param (bicep) or the `acrName` workflow input.

## Step-by-step deploy runbook

### 1. Provision Azure SQL (once)

```bash
az group create -n rg-scramblecoin -l swedencentral

az deployment group create \
  -g rg-scramblecoin \
  --template-file infra/main.bicep \
  --parameters infra/main.parameters.json \
  --parameters sqlAdminPassword='<your-strong-password>'
```

Note the `sqlServerFqdn` output — you pass it to the ACA deploy.

### 2. Run the `deploy-aca.yml` workflow

GitHub → **Actions** → **Deploy to Azure Container Apps** → **Run workflow** (`workflow_dispatch`). Inputs:

| Input | Default | Notes |
|-------|---------|-------|
| `resourceGroup` | `rg-scramblecoin` | Must already contain the Azure SQL from step 1. |
| `acrName` | `acrscramblecoin` | Globally unique; override if it collides. |
| `location` | `swedencentral` | Azure region. |
| `sqlServerFqdn` | `sql-scramblecoin.database.windows.net` | From `main.bicep` output. |

The workflow:

1. `azure/login` with `AZURE_CREDENTIALS`.
2. **Ensures the ACR exists** (idempotent `az acr create` / `az acr update --admin-enabled`).
3. **`az acr build`** (server-side — no local Docker) all **five** images, tagged with the git SHA: `scramblecoin-api`, `scramblecoin-web`, `loki`, `prometheus`, `grafana`.
4. **`az deployment group create`** for `infra/aca.bicep` with `imageTag=<sha>`, passing `acrName`, `location`, `sqlServerFqdn`, and the `sqlAdminPassword` / `grafanaAdminPassword` secrets (plus `infra/aca.parameters.json`).
5. **Runs EF Core migrations** against Azure SQL (`dotnet ef database update`, project `ScrambleCoin.Infrastructure`, startup `ScrambleCoin.Api`, using `AZURE_SQL_CONNECTION_STRING`).
6. **Echoes the resulting URLs** (web / api / grafana) from the bicep outputs.

### 3. Read the output URLs

The final **Show deployment URLs** step prints the public endpoints. You can also read them any time:

```bash
az containerapp show -g rg-scramblecoin -n scramblecoin-web -o tsv --query properties.configuration.ingress.fqdn
az containerapp show -g rg-scramblecoin -n scramblecoin-api -o tsv --query properties.configuration.ingress.fqdn
az containerapp show -g rg-scramblecoin -n grafana         -o tsv --query properties.configuration.ingress.fqdn
```

### Manual `az` fallback (no GitHub Actions)

```bash
# Ensure the registry exists (admin-enabled)
az acr create -g rg-scramblecoin -n acrscramblecoin --sku Basic --admin-enabled true -l swedencentral

# Build + push all five images (server-side)
az acr build --registry acrscramblecoin --image scramblecoin-api:latest --file src/ScrambleCoin.Api/Dockerfile .
az acr build --registry acrscramblecoin --image scramblecoin-web:latest --file src/ScrambleCoin.Web/Dockerfile .
az acr build --registry acrscramblecoin --image loki:latest       --file infra/loki/Dockerfile infra/loki
az acr build --registry acrscramblecoin --image prometheus:latest --file infra/prometheus/Dockerfile infra/prometheus
az acr build --registry acrscramblecoin --image grafana:latest    --file infra/grafana/Dockerfile infra/grafana

# Deploy the ACA stack
az deployment group create \
  -g rg-scramblecoin \
  --template-file infra/aca.bicep \
  --parameters infra/aca.parameters.json \
  --parameters \
    acrName=acrscramblecoin \
    location=swedencentral \
    imageTag=latest \
    sqlServerFqdn='sql-scramblecoin.database.windows.net' \
    sqlAdminPassword='<pwd>' \
    grafanaAdminPassword='<pwd>'

# Apply EF Core migrations against Azure SQL
ConnectionStrings__DefaultConnection='<azure-sql-connection-string>' \
  dotnet ef database update \
    --project src/ScrambleCoin.Infrastructure \
    --startup-project src/ScrambleCoin.Api
```

## Verifying the deployment

- **Web** (`https://<web-fqdn>`) loads over HTTPS.
- **API** (`https://<api-fqdn>`): `/swagger` renders, and `/metrics` returns Prometheus exposition text (proves `ASPNETCORE_ENVIRONMENT=Docker` is in effect).
- **Grafana** (`https://<grafana-fqdn>`): log in with `admin` / `GRAFANA_ADMIN_PASSWORD`; all **3 datasources** (Loki, Prometheus, SQL Server) show green on the connection test; all **3 dashboards** (Tournament, API Health, Logs) load.
- **Logs**: in Grafana → Explore → Loki, run `{app="scramblecoin-api"}` (and `{app="scramblecoin-web"}`) and confirm pushed logs appear.

## Files

| File | Role |
|------|------|
| `infra/aca.bicep` (+ `infra/aca.parameters.json`, generated `infra/aca.json`) | The ACA stack: ACR, Log Analytics, Container Apps Environment, and the five Container Apps. |
| `.github/workflows/deploy-aca.yml` | Manual (`workflow_dispatch`) full-stack deploy: login → ensure ACR → `az acr build` ×5 → deploy bicep → EF migrations → print URLs. |
| `.github/workflows/aca-validate.yml` | CI validation of the ACA bicep. |
| `src/ScrambleCoin.Web/Dockerfile` | Multi-stage build for the Blazor Web app (mirrors the API Dockerfile; build context = repo root; exposes 8080). |
| `infra/loki/Dockerfile` | Custom Loki image (stock config, ephemeral storage). |
| `infra/prometheus/Dockerfile` | Custom Prometheus image baking `prometheus.cloud.yml`. |
| `infra/prometheus/prometheus.cloud.yml` | Cloud scrape config targeting `scramblecoin-api` `/metrics`. |
| `infra/grafana/Dockerfile` | Custom Grafana image baking the `provisioning-cloud/` tree + dashboard JSONs. |
| `infra/grafana/provisioning-cloud/**` | Env-var-driven cloud datasources (Loki, Prometheus, MSSQL) + dashboard provider. |
| `src/ScrambleCoin.Api/Program.cs`, `src/ScrambleCoin.Web/Program.cs` | Conditional `Serilog.Sinks.Grafana.Loki` push sink (active only when `Loki__Url` is set). |
| `src/ScrambleCoin.Api/ScrambleCoin.Api.csproj`, `src/ScrambleCoin.Web/ScrambleCoin.Web.csproj` | Add the `Serilog.Sinks.Grafana.Loki` `8.3.0` package reference. |
| `infra/README.md` | The deploy runbook (kept consistent with this page). |

## Cost & teardown

The ACA environment, Container Apps, ACR, Log Analytics, and Azure SQL are **billable**. After the event, tear everything down:

```bash
az group delete -n rg-scramblecoin
```

> Storage for Loki/Prometheus is **ephemeral** — there is nothing to back up; deleting the resource group removes all state.

## Relationship to the App Service deploy

| | App Service path | ACA path (this page) |
|---|---|---|
| Workflow | `release-and-deploy.yml` | `deploy-aca.yml` |
| Trigger | `push` to `main` (automatic) | `workflow_dispatch` (manual) |
| Scope | Web + API only | Full stack: Web, API, Grafana, Loki, Prometheus |
| Database | Azure SQL (same) | Azure SQL (same) |

Both paths still exist and are independent; they share the same Azure SQL database. See [Release and Deploy](Release-and-Deploy).

## Related pages

- [Release and Deploy](Release-and-Deploy) — the App Service (Web + API) deploy pipeline.
- [Live Tournament Dashboard (Grafana)](Grafana-Dashboard) — Grafana setup & dashboards (issue #79).
- [API Metrics & Observability (Prometheus)](Prometheus-Metrics) — `/metrics`, the Production guard, scrape config (issue #80).
- [Log Aggregation (Loki + Promtail)](Log-Aggregation-Loki-Promtail) — the local Promtail file-tailing approach the cloud push sink replaces (issue #81).
- [Architecture](Architecture) — solution structure and tech stack.
