# Release and Deploy

> **Last updated:** issue #18 — Auto-generate release notes + /changelog page

> **Looking for the full-stack event deploy?** This page covers the **Azure App Service** path (Web + API only, on push-to-`main`). To deploy the *entire* stack — Web, API, Grafana, Loki, and Prometheus — to **Azure Container Apps** (a separate, manual `workflow_dispatch` deploy that targets the same Azure SQL), see [Deploy to Azure Container Apps (ACA)](Deploy-to-Azure-Container-Apps).

## Overview

Every merge to `main` triggers a single GitHub Actions workflow (`release-and-deploy.yml`) that automatically versions the release, runs all tests, updates the in-app changelog, deploys to Azure App Service, and commits the updated changelog back to `main`. No manual steps are required after merging a pull request.

---

## The `release-and-deploy.yml` Workflow

**Trigger:** `push` to the `main` branch.

**Permissions required:** `contents: write`, `pull-requests: read`.

The workflow runs as a single job (`release-and-deploy`) on `ubuntu-latest`. Steps execute **sequentially**.

### Step-by-step

| Step | Name | What it does |
|------|------|-------------|
| 1 | **Checkout** | Full history clone (`fetch-depth: 0`) using `GH_PAT` so the bot can push back to `main` |
| 2 | **Get merged PR info** | Reads the merged PR's title and labels from the GitHub API using the commit SHA |
| 3 | **Determine next version** | Calculates the next semver tag from the latest git tag and the PR labels (see [Versioning](#versioning)) |
| 4 | **Tag and push** | Creates and pushes the new semver git tag to `origin` |
| 5 | **Create GitHub Release** | Creates a GitHub Release for the new tag with auto-generated release notes (`--generate-notes`) |
| 6 | **Update changelog.json** | Fetches the release body, extracts bullet-point notes, prepends a new entry to `changelog.json` |
| 7 | **Setup .NET 9 SDK** | Installs .NET 9 via `actions/setup-dotnet@v4` |
| 8 | **Restore & Build** | `dotnet restore` then `dotnet build --configuration Release` |
| 9 | **Install Playwright browsers** | Installs Chromium for E2E tests |
| 10 | **Run tests** | `dotnet test` with TRX logger and Coverlet code coverage; results uploaded as artifact `test-results-cd` |
| 11 | **Publish web app** | `dotnet publish` outputs to `./publish`; `changelog.json` (already updated) is bundled into the static files |
| 12 | **Run EF Core migrations** | `dotnet ef database update` against the Azure SQL database using `AZURE_SQL_CONNECTION_STRING` secret |
| 13 | **Deploy to Azure App Service** | `azure/webapps-deploy@v3` pushes the publish directory to app `app-scramblecoin` |
| 14 | **Commit changelog.json** | If `changelog.json` changed, commits it back to `main` with `[skip ci]` to avoid a re-trigger loop |

---

## Versioning

The workflow uses **semantic versioning** (`vMAJOR.MINOR.PATCH`). The bump level is driven by labels applied to the merged pull request:

| PR label | Bump | Example |
|----------|------|---------|
| `major` | Major version | `v1.2.3` → `v2.0.0` |
| `minor` | Minor version | `v1.2.3` → `v1.3.0` |
| `patch` (or no label) | Patch version | `v1.2.3` → `v1.2.4` |

If no semver tag exists in the repository yet, versioning starts from `v1.0.0`.

---

## `changelog.json` Format

The file lives at `src/ScrambleCoin.Web/wwwroot/changelog.json` and is a JSON array of release entries, newest first.

```json
[
  {
    "version": "v1.2.0",
    "date": "2026-04-28",
    "title": "Piece domain model",
    "notes": [
      "Piece domain model by @NickThys3012 in https://github.com/…/pull/27"
    ]
  },
  {
    "version": "v1.1.5",
    "date": "2026-04-27",
    "title": "Release",
    "notes": [
      "Board & Tile domain model by @NickThys3012 in https://github.com/…/pull/26"
    ]
  }
]
```

| Field | Type | Description |
|-------|------|-------------|
| `version` | `string` | Semver tag, e.g. `"v1.2.0"` |
| `date` | `string` | UTC date of the release (`YYYY-MM-DD`) |
| `title` | `string` | The merged PR title |
| `notes` | `string[]` | Bullet-point lines extracted from the GitHub Release body; falls back to `["See release notes on GitHub."]` if no bullets are found |

The file is bundled into the published app at build time (`dotnet publish`) and served as a static file.

---

## The `/changelog` Page

Route: `/changelog` — implemented in `src/ScrambleCoin.Web/Pages/Changelog.razor`.

On page load, the component reads `wwwroot/changelog.json` from disk via `IWebHostEnvironment.WebRootPath`. Each entry is rendered as a card in a `MudTimeline`:
- Version chip (primary colour)
- Title and date
- Bullet list of notes

If the file is missing or empty, an info alert is shown: *"No releases yet — check back after the first merge to main!"*  
If reading fails (e.g. JSON parse error), the component logs a warning and shows the empty state.

The `ChangelogEntry` model used internally:

```csharp
private sealed record ChangelogEntry(
    string       Version,
    string       Date,
    string       Title,
    List<string> Notes
);
```

---

## How to Trigger a Release

1. Create a feature branch and implement your changes.
2. Open a pull request targeting `main`.
3. Apply the appropriate **version label** (`patch`, `minor`, or `major`) to the PR.
4. Get the PR reviewed and approved.
5. **Merge** the PR — the workflow starts automatically.

No further action is needed. The workflow tags, releases, tests, deploys, and commits the changelog without human intervention.

---

## Required Secrets

| Secret | Purpose |
|--------|---------|
| `GH_PAT` | Personal Access Token used to check out with write permissions (bypasses branch protection on the changelog commit) |
| `AZURE_SQL_CONNECTION_STRING` | Connection string for the Azure SQL database (EF Core migrations) |
| `AZURE_WEBAPP_PUBLISH_PROFILE` | Azure App Service publish profile (deployment) |

## Related Pages

- [Deploy to Azure Container Apps (ACA)](Deploy-to-Azure-Container-Apps)
- [Architecture](Architecture)
- [Home](Home)
