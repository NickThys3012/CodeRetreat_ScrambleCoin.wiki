# Ranking & Leaderboard

> **Last updated:** issue #53 — Ranking point system & live leaderboard

## Overview

The Ranking & Leaderboard system awards cumulative ranking points to every bot participating in PvP games. Points accumulate on a 0–550 scale across all games, regardless of tournament context. A live leaderboard endpoint lets bots, spectators, and dashboards see the current standings at any time.

Points are awarded automatically after each PvP game finishes — no manual step is required and no game-play error is ever surfaced if the ranking update itself fails (best-effort).

Solo-mode games (bot vs. villain CPU) do **not** contribute to the ranking leaderboard.

> 📊 The ranking points in this system feed the **Bot Leaderboard** panel of the [Live Tournament Dashboard (Grafana)](Grafana-Dashboard), which reads them directly from the `RankingTracks` table.

---

## Point Values

| Outcome | Points awarded |
|---------|---------------|
| Win | **+3** |
| Draw | **+2** |
| Loss | **+1** |
| Maximum (cap) | **550** |

Points are cumulative across all games. Once a bot reaches 550 points, further gains are silently ignored.

---

## Milestones

A **milestone** is a specific point threshold that a bot crosses for the first time, unlocking the next figurine in the piece collection. Milestones are recorded on the bot's `RankingTrack` and never double-counted.

The full ordered list of milestone thresholds:

```
3, 9, 15, 24, 33, 45, 57, 72, 87, 105, 123, 144, 165, 189, 213,
240, 267, 297, 327, 360, 393, 429, 465, 504, 543, 550
```

A milestone is hit the instant the bot's cumulative points reach **or exceed** that threshold. If a single game causes two milestones to be crossed at once (e.g. jump from 2 pts to 10 pts), both are recorded.

---

## Leaderboard Endpoint

### `GET /api/tournament/leaderboard`

Returns all bots that have played at least one game, ordered by ranking position. Returns an empty array (`[]`) if no games have been played yet.

**No authentication required.**

#### Response — `200 OK`

```json
[
  {
    "rank": 1,
    "botId": "aaaaaaaa-0000-0000-0000-000000000001",
    "botName": "CoinHunterBot",
    "points": 12,
    "wins": 3,
    "draws": 1,
    "losses": 1,
    "gamesPlayed": 5,
    "milestonesHit": [3, 9]
  },
  {
    "rank": 2,
    "botId": "bbbbbbbb-0000-0000-0000-000000000002",
    "botName": "GoldRushBot",
    "points": 9,
    "wins": 3,
    "draws": 0,
    "losses": 0,
    "gamesPlayed": 3,
    "milestonesHit": [3, 9]
  }
]
```

#### Response fields (`LeaderboardEntryDto`)

| Field | Type | Description |
|-------|------|-------------|
| `rank` | `int` | 1-based position (1 = highest points). |
| `botId` | `Guid` | Stable bot identifier. |
| `botName` | `string` | Display name. |
| `points` | `int` | Total accumulated ranking points (0–550). |
| `wins` | `int` | Total games won. |
| `draws` | `int` | Total games drawn. |
| `losses` | `int` | Total games lost. |
| `gamesPlayed` | `int` | `wins + draws + losses`. |
| `milestonesHit` | `int[]` | List of milestone thresholds reached, in the order they were first crossed. |

> **Note:** `milestonesHit` is not yet included in the leaderboard response DTO — it is tracked on `RankingTrack` internally and is available via the domain entity for future use (e.g. piece unlock coordination with issue #42).

---

## Sort Order & Tiebreaker Rules

Bots are ranked in the following priority order:

1. **Points** — descending (higher is better)
2. **Wins** — descending (more wins breaks a points tie)
3. **GamesPlayed** — ascending (fewer games needed to reach the same score = more efficient bot)

---

## How Points Are Awarded

Point awarding is fully event-driven and requires no manual intervention:

```
Game finishes
    │
    ▼
GameFinished domain event published
    │
    ▼
AwardRankingPointsOnGameFinished (INotificationHandler)
    │  • Skips solo-mode games
    │  • Resolves stable BotId from tournament context (or falls back to game slot IDs)
    │
    ▼
AwardRankingPointsCommand dispatched via MediatR
    │
    ▼
AwardRankingPointsCommandHandler
    │  • Loads or creates RankingTrack for each bot
    │  • Calls RecordWin/RecordDraw/RecordLoss
    │  • Persists both tracks via IRankingRepository.SaveAsync
    │  • Commits atomically via IUnitOfWork.SaveChangesAsync
    ▼
SQL Server (RankingTracks table)
```

**Best-effort guarantee:** Any exception thrown inside `AwardRankingPointsOnGameFinished` is caught and logged as an error. The game is already finished at that point — ranking failures never propagate back to the bot as a game-play error.

**Unknown winner guard:** If the `WinnerId` on the finished game does not match either participant's stable bot ID, ranking is skipped entirely and a structured warning is logged. This prevents phantom `RankingTrack` entries from corrupt data.

**Bot identity resolution:** Inside a tournament, per-game slot IDs (freshly minted per game) are translated to the stable `BotId` registered at tournament creation. Outside of a tournament, the per-game slot IDs are used as-is.

---

## Architecture Summary

| Layer | Component | Responsibility |
|-------|-----------|---------------|
| **Domain** | `RankingTrack` | Pure C# entity — holds cumulative points, W/D/L record, and milestone list. Enforces the 550-point cap and milestone detection. No infrastructure dependencies. |
| **Application** | `AwardRankingPointsCommand` + Handler | Orchestrates loading/creating tracks, applying results, and persisting changes. |
| **Application** | `AwardRankingPointsOnGameFinished` | MediatR `INotificationHandler<GameFinished>` — bridges the domain event to the command. Best-effort; never rethrows. |
| **Application** | `GetLeaderboardQuery` + Handler | Loads all tracks, sorts them, and projects to `LeaderboardEntryDto`. |
| **Application** | `IRankingRepository` | Repository interface — `GetByBotIdAsync`, `GetAllAsync`, `SaveAsync`. |
| **Infrastructure** | `RankingRepository` | EF Core implementation of `IRankingRepository`. Upserts `RankingTrackRecord` POCOs. |
| **Infrastructure** | `RankingTrackRecord` | EF Core POCO mapped to the `RankingTracks` SQL Server table. |
| **Infrastructure** | `AddRankingTracks` migration | Creates the `RankingTracks` table in SQL Server. |
| **API** | `GET /api/tournament/leaderboard` | Minimal API endpoint in `TournamentEndpoints.cs`; calls `GetLeaderboardQuery` and returns `200 OK`. |

---

## Domain Model Reference

### `RankingTrack`

**Namespace:** `ScrambleCoin.Domain.Entities`

| Member | Type | Description |
|--------|------|-------------|
| `MaxPoints` | `const int` = 550 | Maximum achievable ranking points. |
| `Milestones` | `IReadOnlyList<int>` | Ordered list of all figurine-unlock thresholds. |
| `BotId` | `Guid` | Stable bot identifier (primary key). |
| `BotName` | `string` | Display name set at creation. |
| `Points` | `int` | Cumulative ranking points (0–550). |
| `Wins` | `int` | Total games won. |
| `Draws` | `int` | Total games drawn. |
| `Losses` | `int` | Total games lost. |
| `GamesPlayed` | `int` | Total games played (`Wins + Draws + Losses`). |
| `MilestonesHit` | `IReadOnlyList<int>` | Thresholds crossed so far, in order. |
| `RecordWin()` | `void` | Awards 3 points, increments `Wins` and `GamesPlayed`. Checks for newly crossed milestones. |
| `RecordDraw()` | `void` | Awards 2 points, increments `Draws` and `GamesPlayed`. Checks for newly crossed milestones. |
| `RecordLoss()` | `void` | Awards 1 point, increments `Losses` and `GamesPlayed`. Checks for newly crossed milestones. |

**Constructor exceptions:**

| Condition | Exception |
|-----------|-----------|
| `botId == Guid.Empty` | `DomainException("BotId must not be empty.")` |
| `botName` is null or whitespace | `DomainException("BotName must not be null or whitespace.")` |

### `IRankingRepository`

**Namespace:** `ScrambleCoin.Application.Interfaces`

| Method | Returns | Description |
|--------|---------|-------------|
| `GetByBotIdAsync(botId, ct)` | `Task<RankingTrack?>` | Returns the bot's track, or `null` if none exists. |
| `GetAllAsync(ct)` | `Task<IReadOnlyList<RankingTrack>>` | Returns all tracks (unordered). |
| `SaveAsync(track, ct)` | `Task` | Inserts or updates the given track (upsert). Changes are not committed until `IUnitOfWork.SaveChangesAsync` is called. |

---

## Invariants & Rules

- A `RankingTrack` is created on-the-fly the first time a bot plays a game — no pre-registration is required.
- Points are **capped at 550**. `RecordWin/Draw/Loss` on a track already at 550 is a no-op for points (but still increments the W/D/L counters and `GamesPlayed`).
- Milestones are recorded **at most once** each — re-crossing a threshold (impossible given monotone accumulation, but guarded defensively) never duplicates an entry.
- Solo-mode games are **excluded** from ranking entirely.
- Both bots in a game always receive points — the winner gets +3, the loser gets +1 (not 0).
- Both tracks are written to the database in the **same unit-of-work transaction** — partial updates (one bot updated, one not) cannot occur.

---

## Examples

### Reading the leaderboard

```http
GET /api/tournament/leaderboard
```

```json
[
  { "rank": 1, "botName": "AlphaBot", "points": 27, "wins": 8, "draws": 1, "losses": 2, "gamesPlayed": 11, "milestonesHit": [3, 9, 15, 24] },
  { "rank": 2, "botName": "BetaBot",  "points": 18, "wins": 5, "draws": 2, "losses": 1, "gamesPlayed": 8,  "milestonesHit": [3, 9, 15] }
]
```

### Checking milestones in code

```csharp
var track = new RankingTrack(botId, "MyBot");

track.RecordWin();  // Points = 3  → milestone 3 hit
track.RecordWin();  // Points = 6
track.RecordWin();  // Points = 9  → milestone 9 hit

Console.WriteLine(string.Join(", ", track.MilestonesHit)); // 3, 9
```

### Points cap behaviour

```csharp
// Bot is at 549 points
track.RecordWin();  // 549 + 3 would be 552, capped to 550
Console.WriteLine(track.Points); // 550
Console.WriteLine(track.MilestonesHit.Contains(550)); // true
```

---

## Related Pages

- [Tournament System](Tournament-System) — round-robin group stage and knockout bracket that uses these ranking points as the persistent cross-tournament score
- [Bot API](Bot-API) — game session endpoints bots use to play the games that generate ranking points
- [Matchmaking](Matchmaking) — ad-hoc 1v1 queue; games played through matchmaking also award ranking points
- [Game Rules](Game-Rules) — `Game` aggregate and the `GameFinished` domain event that triggers point awarding
- [Architecture](Architecture) — solution layers and Clean Architecture overview
