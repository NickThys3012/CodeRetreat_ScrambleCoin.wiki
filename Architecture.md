# Architecture

> **Last updated:** issue #35 — EF Core game persistence — map Game aggregate to SQL

## Overview

ScrambleCoin follows **Clean Architecture**, separating business logic from infrastructure concerns. The four layers form a strict dependency hierarchy: outer layers depend on inner layers, never the reverse.

```
┌─────────────────────────────┐
│     ScrambleCoin.Web        │  ← Presentation (Blazor Server)
├─────────────────────────────┤
│  ScrambleCoin.Infrastructure│  ← Data access, EF Core, external services
├─────────────────────────────┤
│  ScrambleCoin.Application   │  ← Use-cases, MediatR commands & queries
├─────────────────────────────┤
│    ScrambleCoin.Domain      │  ← Entities, value objects, domain events
└─────────────────────────────┘
```

## Solution Structure

```
ScrambleCoin.sln
├── src/
│   ├── ScrambleCoin.Domain/          # Domain layer
│   │   ├── Entities/                 # Board, Tile, Coin, Piece, Game
│   │   ├── Enums/                    # CoinType, MovementType, EntryPointType, GameStatus
│   │   ├── Events/                   # IDomainEvent, GameStarted, GameEnded
│   │   ├── Exceptions/               # DomainException
│   │   ├── Obstacles/                # Rock, Lake, Fence
│   │   └── ValueObjects/             # Position, Lineup
│   ├── ScrambleCoin.Application/     # Application layer
│   │   └── Placeholder.cs            # (use-cases added per issue)
│   ├── ScrambleCoin.Infrastructure/  # Infrastructure layer
│   │   ├── Migrations/               # EF Core migrations (AddGameTable, …)
│   │   └── Persistence/              # ScrambleCoinDbContext, GameRepository
│   │       └── Records/              # GameRecord POCO + JSON DTOs
│   └── ScrambleCoin.Web/             # Presentation layer
│       ├── Pages/                    # Razor pages (Index, Changelog, …)
│       ├── Shared/                   # Layouts (MainLayout)
│       ├── wwwroot/                  # Static files (changelog.json, css, …)
│       └── Program.cs                # Host configuration
├── tests/
│   ├── ScrambleCoin.Domain.Tests/    # Unit tests — domain layer
│   ├── ScrambleCoin.Integration.Tests/
│   └── ScrambleCoin.E2E.Tests/       # Playwright end-to-end tests
├── infra/                            # Azure IaC (Bicep / ARM)
├── .github/workflows/
│   └── release-and-deploy.yml        # Combined CI/CD pipeline
└── SCRAMBLECOIN_OVERVIEW.md          # Authoritative game rules
```

## Tech Stack

| Concern | Technology | Notes |
|---------|-----------|-------|
| Runtime | .NET 9 | `global.json` pins the SDK version |
| UI framework | Blazor Server | Server-side rendering over SignalR |
| Component library | MudBlazor | Dark theme; primary `#7C4DFF`, secondary `#FFD740` |
| Messaging / CQRS | MediatR | Commands and queries registered from `Application` assembly |
| ORM | EF Core 9 (SQL Server) | `ScrambleCoinDbContext`; migrations in `Infrastructure` |
| Logging | Serilog | Console + rolling file; optional Application Insights sink |
| Telemetry | Azure Application Insights | Activated when `APPLICATIONINSIGHTS_CONNECTION_STRING` env var is set |
| Testing — unit | xUnit + FluentAssertions | Domain layer tests |
| Testing — E2E | Playwright (.NET) | Chromium browser, Release build |
| Coverage | Coverlet | Settings in `coverlet.runsettings` |
| Hosting | Azure App Service | App name: `app-scramblecoin` |
| CI/CD | GitHub Actions | `release-and-deploy.yml` (see [Release and Deploy](Release-and-Deploy)) |

## Dependency Rules

| Layer | May reference | Must NOT reference |
|-------|--------------|-------------------|
| `Domain` | Nothing (no project references) | Application, Infrastructure, Web |
| `Application` | `Domain` | Infrastructure, Web |
| `Infrastructure` | `Domain`, `Application` | Web |
| `Web` | `Application`, `Infrastructure` | — (top of the hierarchy) |

## MediatR Conventions

All use-cases are expressed as MediatR **commands** or **queries** in `ScrambleCoin.Application`:

- **Command** — mutates state; returns `Unit` or a typed result. Name ends in `Command` (e.g. `StartGameCommand`).
- **Query** — reads state; returns a DTO. Name ends in `Query` (e.g. `GetBoardStateQuery`).
- **Handler** — one handler class per request, named `<RequestName>Handler`, lives alongside its request.

MediatR services are registered in `Program.cs` via:

```csharp
builder.Services.AddMediatR(cfg =>
    cfg.RegisterServicesFromAssemblies(
        typeof(ScrambleCoin.Application.Placeholder).Assembly));
```

## Related Pages

- [Domain Model](Domain-Model)
- [Board and Tiles](Board-and-Tiles)
- [Game Persistence](Game-Persistence)
- [Release and Deploy](Release-and-Deploy)
