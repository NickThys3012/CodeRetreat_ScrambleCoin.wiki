# Admin Panel

> **Last updated:** issue #57 — Admin panel — organiser UI for tournament management and live game monitoring

## Overview

The admin panel is a Blazor Server page at `/admin` for event organisers to manage tournaments and monitor live games from a single dashboard — no REST calls or database access required. It dispatches MediatR commands and queries directly from the Blazor component, in keeping with the Clean Architecture CQRS pattern used throughout the project.

No authentication is required; organisers are trusted at the event.

---

## URL

```
/admin
```

---

## Dashboard layout

The page opens with four **summary cards** showing at a glance:

| Card | Value |
|------|-------|
| 🎮 Active Games | Count of games with status `InProgress` or `WaitingForBots` |
| 🏆 Tournaments | Total number of tournaments in the system |
| 📊 Ranked Bots | Number of bots on the leaderboard |
| 👾 Solo Players | Number of bots that have played solo mode |

Below the cards, content is split into tabbed panels.

---

## Panels

### 🎮 Active Games

Displays a live table of every game whose status is `InProgress` or `WaitingForBots`.

| Column | Source field | Notes |
|--------|-------------|-------|
| Game ID | `ActiveGameSummaryDto.GameId` | Truncated to 8 characters; full ID shown on hover |
| Status | `ActiveGameSummaryDto.Status` | Colour-coded chip (`InProgress` = green, `WaitingForBots` = orange) |
| Turn | `ActiveGameSummaryDto.TurnNumber` | `0` before the game starts |
| Phase | `ActiveGameSummaryDto.Phase` | `null` displayed as `—` |
| P1 Score | `ActiveGameSummaryDto.ScorePlayerOne` | Coin score |
| P2 Score | `ActiveGameSummaryDto.ScorePlayerTwo` | Coin score |
| Last Move | Derived from `ActiveGameSummaryDto.LastMoveAt` | Shown as "Ns ago"; displays "unknown" if more than 24 hours old |
| Action | — | **Force End** button (see below) |

### 🏆 Tournaments

Allows organisers to create and manage tournaments.

**Create form** fields:

| Field | Type | Constraints |
|-------|------|-------------|
| Tournament Name | string | Required |
| Max Participants | int | 2–64 |
| Top N advance to knockout | int | 2–16 |

**Tournament list** shows all tournaments ordered newest-first. Selecting a tournament expands a management section with:
- **Add Bot by name** — enter the bot's registered name and click Add
- **Start** — starts the selected tournament (only enabled when status is `Pending` and at least 2 bots are registered)
- **Cancel** — cancels the selected tournament
- **Standings table** — live group-stage and knockout standings (auto-refreshed with the rest of the page)

### 👾 Solo Progress

Shows each bot's villain-path progress in solo mode, ordered by villains defeated (descending).

| Column | Source field |
|--------|-------------|
| Bot Name | `BotProgressDto.BotName` |
| Villains Defeated | `BotProgressDto.VillainsDefeated` |
| Pieces Unlocked | `BotProgressDto.PiecesUnlocked` |

### 📊 Leaderboard

An embedded read-only leaderboard widget that mirrors the full ranking page. Auto-refreshes with the rest of the dashboard.

---

## Force-End behaviour

When an organiser clicks **Force End** on a game, `ForceEndGameCommand` is dispatched. The outcome depends on the game's current status:

| Game status | Outcome |
|-------------|---------|
| `WaitingForBots` | `game.ForceCancel()` is called → status becomes `Cancelled`. **No ranking points are awarded.** |
| `InProgress` | `game.End()` is called → winner is determined by current coin scores. The timed-out bot typically has fewer coins due to missed moves. A `GameFinished` notification is published → ranking points are awarded and a SignalR broadcast is sent via the existing notification pipeline. |
| `Finished` or `Cancelled` | Request is silently ignored (logged as a warning). |

---

## `LastMoveAt` field

`GameRecord.LastMoveAt` is a `DateTimeOffset` column (added by the EF Core migration `AddLastMoveAtToGameRecord`) that records the UTC timestamp of the last move applied to a game. It is set to `DateTimeOffset.UtcNow` each time a move is processed.

In the admin panel the elapsed time since the last move is computed in the UI:

```
elapsed = DateTimeOffset.UtcNow - LastMoveAt
display = elapsed > 24 h ? "unknown" : "{elapsed.TotalSeconds:F0}s ago"
```

This makes it easy to spot stuck games at a glance.

---

## Auto-refresh

All panels refresh automatically every **10 seconds** using a `PeriodicTimer` started in `OnInitializedAsync`. The timer loop marshals data loading onto the Blazor circuit thread via `InvokeAsync` to eliminate race conditions with in-progress renders:

```csharp
private async Task RefreshLoopAsync(CancellationToken ct)
{
    using var timer = new PeriodicTimer(TimeSpan.FromSeconds(10));
    while (await timer.WaitForNextTickAsync(ct))
        await InvokeAsync(LoadAllAsync);
}
```

The timer is cancelled when the component is disposed (`IDisposable`). The timestamp of the last successful refresh is shown below the page title.

---

## Architecture — CQRS handlers

The admin page dispatches the following MediatR requests; there are no direct service calls.

| MediatR type | Namespace | Returns | Purpose |
|---|---|---|---|
| `GetAllActiveGamesQuery` | `ScrambleCoin.Application.Games.Admin` | `IReadOnlyList<ActiveGameSummaryDto>` | Loads all games with status `InProgress` or `WaitingForBots` |
| `ForceEndGameCommand` | `ScrambleCoin.Application.Games.Admin` | `Unit` | Force-ends a specific game by ID |
| `GetAllTournamentsQuery` | `ScrambleCoin.Application.Tournament.GetAllTournaments` | `IReadOnlyList<TournamentSummaryDto>` | Lists all tournaments, newest first |
| `GetAllBotsProgressQuery` | `ScrambleCoin.Application.Ranking.GetAllBotsProgress` | `IReadOnlyList<BotProgressDto>` | Solo-mode villain progress per bot, ordered by villains defeated desc |
| `GetLeaderboardQuery` | `ScrambleCoin.Application.Ranking.GetLeaderboard` | `IReadOnlyList<LeaderboardEntryDto>` | Full ranking leaderboard |

Tournament management commands (`CreateTournamentCommand`, `AddParticipantCommand`, `StartTournamentCommand`, `CancelTournamentCommand`) are also dispatched from the Tournaments tab.

### Repository interfaces extended

| Interface | Method added |
|-----------|-------------|
| `IGameRepository` | `GetAllActiveAsync(CancellationToken)` |
| `IBotUnlocksRepository` | `GetAllAsync(CancellationToken)` |
| `ITournamentRepository` | `GetAllAsync(CancellationToken)` |

---

## Data transfer objects

### `ActiveGameSummaryDto`

**Namespace:** `ScrambleCoin.Application.Games.Admin`

| Property | Type | Description |
|----------|------|-------------|
| `GameId` | `Guid` | Unique game identifier |
| `PlayerOne` | `Guid` | Player-slot identifier for the first player |
| `PlayerTwo` | `Guid` | Player-slot identifier for the second player |
| `Status` | `string` | Human-readable game status (`"InProgress"`, `"WaitingForBots"`) |
| `TurnNumber` | `int` | Current turn number; `0` before the game starts |
| `Phase` | `string?` | Current phase name, or `null` when no phase is active |
| `ScorePlayerOne` | `int` | Coin score for PlayerOne |
| `ScorePlayerTwo` | `int` | Coin score for PlayerTwo |
| `LastMoveAt` | `DateTimeOffset` | UTC timestamp of the last move recorded |

### `BotProgressDto`

**Namespace:** `ScrambleCoin.Application.Ranking.GetAllBotsProgress`

| Property | Type | Description |
|----------|------|-------------|
| `BotId` | `Guid` | Unique bot identifier |
| `BotName` | `string` | Display name from ranking track; falls back to short ID |
| `VillainsDefeated` | `int` | Total distinct villains defeated |
| `PiecesUnlocked` | `int` | Total pieces unlocked through villain defeats |

### `TournamentSummaryDto`

**Namespace:** `ScrambleCoin.Application.Tournament.GetAllTournaments`

| Property | Type | Description |
|----------|------|-------------|
| `TournamentId` | `Guid` | Unique tournament identifier |
| `Name` | `string` | Human-readable tournament name |
| `Status` | `string` | Lifecycle status (`"Pending"`, `"GroupStage"`, `"Completed"`, …) |
| `ParticipantCount` | `int` | Number of bots registered |
| `MaxParticipants` | `int` | Maximum allowed participants |
| `CreatedAtUtc` | `DateTimeOffset` | UTC creation timestamp |

---

## Out of scope

- Authentication / role-based access
- Historical game replay
- Bot ban / mute

---

## Related pages

- [Tournament System](Tournament-System) — full tournament bracket mechanics and REST endpoints
- [Ranking & Leaderboard](Ranking-and-Leaderboard) — how ranking points are calculated
- [Solo Mode — Villain Progression System](Solo-Mode-Villain-Progression) — villain tree and piece-unlock rules
- [SignalR Hub](SignalR-Hub) — how `GameFinished` notifications are broadcast after a force-end
- [Game Rules](Game-Rules) — `GameStatus`, `game.End()`, and `game.ForceCancel()` domain behaviour
