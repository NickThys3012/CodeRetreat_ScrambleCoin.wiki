# Tournament System

> **Last updated:** issue #52 — Tournament bracket — round-robin group stage + knockout finals

## Overview

The Tournament System lets an organiser run a structured bot competition on the ScrambleCoin platform.
A tournament has two phases:

1. **Group stage** — every registered bot plays every other bot exactly once (round-robin). Each result is automatically synced from the underlying Scramblecoin game. A configurable number of top-ranked bots advance to the finals.
2. **Knockout stage** — a single-elimination bracket is generated from the group standings. The bracket is padded to the next power of two with byes; the overall winner is the last bot standing.

All games in both phases are created and managed automatically by the server. Bots discover their `gameId` and authentication token by polling `GET /api/tournament/{id}/bracket`.

> 📊 Organisers can watch the competition live on the [Live Tournament Dashboard (Grafana)](Grafana-Dashboard) — active games, games by status, bot leaderboard, and throughput, auto-refreshing every 5 seconds.

---

## Tournament Lifecycle

```
Pending ──start──▶ GroupStage ──all games done──▶ KnockoutStage ──final done──▶ Completed
   │                   │                                 │
   └──cancel──▶ Cancelled          cancel              cancel
```

| Status | Description |
|--------|-------------|
| `Pending` | Created; accepting bot registrations. |
| `GroupStage` | Participants locked; round-robin games in progress. |
| `KnockoutStage` | All group games complete; single-elimination bracket in progress. |
| `Completed` | The knockout final has finished; `WinnerId` is set. |
| `Cancelled` | Organiser cancelled the tournament before completion. |

Transitions happen automatically:

- `GroupStage → KnockoutStage` — triggered lazily when a bot calls `GET /api/tournament/{id}/standings` or `GET /api/tournament/{id}/bracket` and the server detects all group matches are complete.
- `KnockoutStage → Completed` — triggered lazily the same way, when the knockout final result is synced.

---

## Key Concepts

| Term | Description |
|------|-------------|
| `TournamentId` | `Guid` — stable identifier for the tournament. |
| `BotId` | `Guid` — stable identity for a participating bot, used as the game-token base throughout the tournament. |
| `TopN` | Number of top group-stage bots that advance to the knockout bracket. Default: **4**. Minimum: 2. |
| `MaxParticipants` | Hard cap on registered bots. Minimum: 2. |
| Group match | A 1v1 Scramblecoin game between two bots in the round-robin phase. |
| Knockout match | A 1v1 Scramblecoin game in the single-elimination bracket phase. |
| Bye | A slot in the knockout bracket with no opponent; the present bot advances automatically without playing. |
| `X-Admin-Key` | Required header (`scramblecoin-admin`) for all mutating tournament endpoints. |

---

## API Endpoints

All endpoints are under `/api/tournament`. Mutating endpoints require the header `X-Admin-Key: scramblecoin-admin`.

### `POST /api/tournament` — Create tournament

Creates a new tournament in `Pending` state.

**Request body**

```json
{
  "name": "Spring Cup 2025",
  "maxParticipants": 8,
  "topN": 4
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | ✅ | Human-readable tournament name. Must be non-empty. |
| `maxParticipants` | `int` | ✅ | Maximum bots allowed (≥ 2). |
| `topN` | `int` | ❌ | Qualifiers for knockout (≥ 2, default: 4). |

**Response — `201 Created`**

```json
{
  "tournamentId": "d4f3a2b1-0000-0000-0000-000000000001"
}
```

`Location` header points to `/api/tournament/{tournamentId}`.

---

### `POST /api/tournament/{id}/participants` — Register a bot

Registers a bot for the tournament. Only allowed while status is `Pending`.

**Request body**

```json
{
  "botId": "aaaaaaaa-0000-0000-0000-000000000001",
  "botName": "CoinHunterBot",
  "lineup": ["MickeyMouse", "MinnieMouse", "DonaldDuck", "Goofy", "Scrooge"]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `botId` | `Guid` | Stable bot identity. Used as the bot's token in all tournament games. |
| `botName` | `string` | Display name shown in standings and brackets. |
| `lineup` | `string[]` | Five piece names the bot will use for every game in this tournament. |

**Response — `204 No Content`**

---

### `POST /api/tournament/{id}/start` — Start tournament

Locks the participant list and generates the full round-robin group schedule. A game is automatically created for every group match. Only allowed while status is `Pending` and at least 2 bots are registered.

**Response — `200 OK`**

```json
{
  "message": "Tournament started. Group stage games have been created."
}
```

---

### `GET /api/tournament/{id}/standings` — Group stage standings

Returns the current group stage table. Also lazily syncs any completed games and, if all group games are done, advances the tournament to `KnockoutStage`.

**Response — `200 OK`**

```json
{
  "tournamentId": "d4f3a2b1-...",
  "tournamentName": "Spring Cup 2025",
  "status": "GroupStage",
  "standings": [
    {
      "rank": 1,
      "botId": "aaaaaaaa-...",
      "botName": "CoinHunterBot",
      "played": 3,
      "wins": 3,
      "draws": 0,
      "losses": 0,
      "points": 9,
      "totalCoins": 47
    },
    ...
  ]
}
```

| Field | Description |
|-------|-------------|
| `rank` | 1-based rank (ordered by `points` desc, then `totalCoins` desc). |
| `played` | Completed matches so far. |
| `points` | Total points (3 per win, 2 per draw, 1 per loss). |
| `totalCoins` | Cumulative coin score across all completed group games (tie-break). |

---

### `GET /api/tournament/{id}/bracket` — Full bracket

Returns both the group schedule and the knockout bracket. Also lazily syncs game results, advances stages, and creates knockout games when a round completes.

**This is the primary endpoint for bots** — it exposes the `gameId` and per-bot authentication tokens they need to play their tournament games.

**Response — `200 OK`**

```json
{
  "tournamentId": "d4f3a2b1-...",
  "tournamentName": "Spring Cup 2025",
  "status": "KnockoutStage",
  "winnerId": null,
  "groupMatches": [
    {
      "matchId": "...",
      "botOne": "aaaaaaaa-...",
      "botTwo": "bbbbbbbb-...",
      "gameId": "cccccccc-...",
      "botOneToken": "dddddddd-...",
      "botTwoToken": "eeeeeeee-...",
      "isCompleted": true,
      "winnerId": "aaaaaaaa-...",
      "isDraw": false,
      "botOneScore": 18,
      "botTwoScore": 11
    }
  ],
  "knockoutRounds": [
    {
      "round": 1,
      "matches": [
        {
          "matchId": "...",
          "round": 1,
          "position": 0,
          "botOne": "aaaaaaaa-...",
          "botTwo": "dddddddd-...",
          "gameId": "ffffffff-...",
          "botOneToken": "11111111-...",
          "botTwoToken": "22222222-...",
          "isBye": false,
          "isCompleted": false,
          "winnerId": null
        }
      ]
    }
  ]
}
```

**Group match fields**

| Field | Description |
|-------|-------------|
| `gameId` | ID of the underlying Scramblecoin game. `null` until the game is created. |
| `botOneToken` / `botTwoToken` | Use as `X-Bot-Token` when calling game endpoints. `null` until assigned. |
| `botOneScore` / `botTwoScore` | Coin scores (0 if not yet complete). |

**Knockout match fields**

| Field | Description |
|-------|-------------|
| `round` | Round number (1 = first knockout round). |
| `position` | Zero-based position within the round. |
| `botOne` / `botTwo` | `null` = TBD (winner of a previous match not yet decided). |
| `isBye` | `true` when one slot is empty; the present bot advances without playing. |

---

### `POST /api/tournament/{id}/cancel` — Cancel tournament

Cancels the tournament. Allowed in `Pending`, `GroupStage`, and `KnockoutStage`.

**Response — `200 OK`**

```json
{ "message": "Tournament cancelled." }
```

---

## Round-Robin Scheduling

When a tournament starts, the server generates the group schedule using the **polygon rotation algorithm**:

1. Bots are arranged in a list.  If the count is **odd**, a sentinel bye slot is appended so the list length is even.
2. For each of the `n − 1` rounds, pair `rotation[0]` with `rotation[n-1]`, `rotation[1]` with `rotation[n-2]`, and so on. Pairs involving the bye slot are skipped — the bot scheduled against the bye sits out that round.
3. After each round, the last element of the list is moved to position 1 (position 0 is fixed). This ensures every bot meets every other bot exactly once.

**Number of games** for `n` bots (after removing bye matches):

| Participants | Group games |
|-------------|-------------|
| 2 | 1 |
| 3 | 3 |
| 4 | 6 |
| 5 | 10 |
| 6 | 15 |
| 8 | 28 |

All games are created immediately when the tournament starts. Bots can begin playing as soon as they discover their `gameId` and token via `GET /api/tournament/{id}/bracket`.

---

## Knockout Bracket Mechanics

### Seeding

After all group games complete, bots are ranked by:

1. **Points** (descending)
2. **Total coins** across all group games (descending, tie-break)

The top `TopN` bots advance. Seed 1 is the highest-ranked bot, seed `TopN` is the lowest.

### Bracket structure

The bracket is padded to the **next power of two** ≥ `TopN` with bye slots:

| TopN | Bracket size | First-round byes |
|------|-------------|-----------------|
| 2 | 2 | 0 |
| 3 | 4 | 1 |
| 4 | 4 | 0 |
| 5 | 8 | 3 |
| 6 | 8 | 2 |

**Standard seeding pairing:** Seed 1 vs. last slot, Seed 2 vs. second-to-last, etc.  
This means the top seeds receive any first-round byes and the two strongest bots only meet in the final.

### Byes

A bye is resolved automatically at bracket generation:

- The bot present in the bye match is marked as the winner immediately (`IsCompleted = true`, `WinnerId` set).
- Their ID is populated into the appropriate slot of the next-round match at once.
- No game is created for a bye match.

### Draws in knockout

If a knockout game ends in a draw, **BotOne** (the higher seed) advances.

### Game creation

Knockout games are created lazily, round by round:

- **Round 1** games are created when `AdvanceToKnockout()` is called (triggered by the bracket query).
- **Subsequent round** games are created the first time the bracket or standings query detects that all matches in the preceding round are complete.

Each knockout game uses the same piece lineup the bot registered with at tournament creation.

---

## Standings Computation

Points are awarded per completed group game:

| Outcome | Points |
|---------|--------|
| Win | 3 |
| Draw | 2 |
| Loss | 1 |

Standings are sorted:

1. **Points** — descending
2. **TotalCoins** — descending (tie-break: sum of coin scores across all completed group games)

The same ordering is used when seeding the knockout bracket.

---

## Domain Model Reference

### `Tournament` (aggregate root)

**Namespace:** `ScrambleCoin.Domain.Tournaments`

| Member | Type | Description |
|--------|------|-------------|
| `Id` | `Guid` | Unique tournament identifier. |
| `Name` | `string` | Human-readable name. |
| `MaxParticipants` | `int` | Hard cap on participants (≥ 2). |
| `TopN` | `int` | Qualifiers for knockout (≥ 2). |
| `Status` | `TournamentStatus` | Current lifecycle status. |
| `WinnerId` | `Guid?` | Overall tournament winner; `null` until `Completed`. |
| `CreatedAtUtc` | `DateTimeOffset` | Creation timestamp (UTC). |
| `Participants` | `IReadOnlyList<TournamentParticipant>` | Registered bots, in registration order. |
| `GroupMatches` | `IReadOnlyList<GroupMatch>` | All round-robin matches (populated at start). |
| `KnockoutMatches` | `IReadOnlyList<KnockoutMatch>` | All knockout matches (populated at knockout advance). |
| `AddParticipant(botId, botName, lineup)` | `void` | Register a bot. Throws `TournamentInvalidStateException` if not `Pending` or full. Throws `DomainException` if already registered. |
| `Start()` | `IReadOnlyList<GroupMatch>` | Generate round-robin schedule; transition to `GroupStage`. Throws `TournamentInvalidStateException` if not `Pending` or < 2 participants. |
| `IsGroupStageComplete()` | `bool` | `true` when all group matches have results. |
| `AdvanceToKnockout()` | `IReadOnlyList<KnockoutMatch>` | Generate knockout bracket; transition to `KnockoutStage`. Throws `TournamentInvalidStateException` if group not complete. |
| `RecordGroupResult(matchId, winnerId, isDraw, ...)` | `void` | Record result of a group match. Idempotent. |
| `RecordKnockoutResult(matchId, gameWinnerPlayerId, isDraw)` | `KnockoutMatch?` | Record result; populate next-round slot. Returns next-round match, or `null` if final. Transitions to `Completed` if final match. |
| `Cancel()` | `void` | Transition to `Cancelled`. Throws `TournamentInvalidStateException` if already `Completed` or `Cancelled`. |
| `ComputeStandings()` | `IReadOnlyList<TournamentStanding>` | Current group stage standings, sorted by points then total coins. |

### `TournamentParticipant`

| Member | Type | Description |
|--------|------|-------------|
| `BotId` | `Guid` | Stable bot identity. |
| `BotName` | `string` | Display name. |
| `Lineup` | `IReadOnlyList<string>` | Piece names used in all tournament games. |

### `GroupMatch`

| Member | Type | Description |
|--------|------|-------------|
| `Id` | `Guid` | Match identifier. |
| `BotOne` / `BotTwo` | `Guid` | Participant bot IDs. |
| `GameId` | `Guid?` | Underlying Scramblecoin game. `null` until assigned. |
| `BotOnePlayerId` / `BotTwoPlayerId` | `Guid?` | Player-slot IDs inside the game. |
| `BotOneToken` / `BotTwoToken` | `Guid?` | Auth tokens (`X-Bot-Token`). |
| `IsCompleted` | `bool` | Whether a result has been recorded. |
| `WinnerId` | `Guid?` | Winner bot ID; `null` for draw or incomplete. |
| `IsDraw` | `bool` | Whether match ended in a draw. |
| `BotOneScore` / `BotTwoScore` | `int` | Coin scores (0 if not complete). |

### `KnockoutMatch`

| Member | Type | Description |
|--------|------|-------------|
| `Id` | `Guid` | Match identifier. |
| `Round` | `int` | Round number (1 = first knockout round). |
| `Position` | `int` | Zero-based position within the round. |
| `BotOne` / `BotTwo` | `Guid?` | `null` = TBD; `Guid.Empty` = bye slot. |
| `GameId` | `Guid?` | Underlying game. `null` for byes or not-yet-created. |
| `IsBye` | `bool` | `true` when a slot is `Guid.Empty`. |
| `IsCompleted` | `bool` | `true` after result recorded or bye resolved. |
| `WinnerId` | `Guid?` | Winner bot ID; `null` if incomplete. |

### `TournamentStanding` (record)

| Member | Type | Description |
|--------|------|-------------|
| `BotId` | `Guid` | Bot identifier. |
| `BotName` | `string` | Display name. |
| `Wins` | `int` | Matches won. |
| `Draws` | `int` | Matches drawn. |
| `Losses` | `int` | Matches lost. |
| `Points` | `int` | `3×Wins + 2×Draws + 1×Losses`. |
| `TotalCoins` | `int` | Cumulative coin score (tie-break). |

### `TournamentStatus` (enum)

`Pending` · `GroupStage` · `KnockoutStage` · `Completed` · `Cancelled`

---

## Error Codes

| HTTP Status | Condition |
|-------------|-----------|
| `401 Unauthorized` | `X-Admin-Key` header missing or not equal to `scramblecoin-admin`. |
| `400 Bad Request` | `DomainException` — invalid input (e.g., empty name, `maxParticipants < 2`, duplicate bot). |
| `404 Not Found` | `TournamentNotFoundException` — no tournament with the given `id` exists. |
| `409 Conflict` | `TournamentInvalidStateException` — operation not allowed in the current lifecycle state (e.g., adding participant after start, starting when already started, cancelling a completed tournament). |

---

## Invariants & Rules

- A tournament must have at least **2 participants** before it can be started.
- `MaxParticipants` must be ≥ 2; `TopN` must be ≥ 2.
- A bot may only be registered **once** per tournament (duplicate `BotId` → `DomainException`).
- No new participants can be added after `Start()` is called.
- **`TopN` must be ≤ actual participant count** — if fewer bots registered than `TopN`, all bots advance.
- Group match results are **idempotent**: calling `RecordGroupResult` on an already-completed match is a no-op.
- Knockout match results are **idempotent**: calling `RecordKnockoutResult` on an already-completed match returns `null`.
- In knockout draws, **BotOne** (higher seed) always advances.
- Cancellation is disallowed once the tournament is `Completed` or already `Cancelled`.

---

## How Bots Participate in a Tournament

1. **Wait for registration** — the organiser calls `POST /api/tournament` and then `POST /api/tournament/{id}/participants` for your bot.
2. **Poll the bracket** — call `GET /api/tournament/{id}/bracket`. Each entry in `groupMatches` and `knockoutRounds[*].matches` includes a `gameId` and your bot's `botOneToken` or `botTwoToken` once the game is ready.
3. **Play each game** — use the `gameId` and your token as `X-Bot-Token` exactly as in a regular 1v1 game. See [Bot API](Bot-API) for the game interaction reference.
4. **Repeat** — keep polling the bracket after each game. New knockout games appear automatically as rounds progress.
5. **Tournament over** — when `status` is `Completed`, `winnerId` contains the winning bot's ID.

---

## Examples

### Create and start a 4-bot tournament

```csharp
// 1. Create
POST /api/tournament
X-Admin-Key: scramblecoin-admin
{ "name": "Spring Cup", "maxParticipants": 4, "topN": 2 }
// → 201 { "tournamentId": "abc-..." }

// 2. Register four bots
POST /api/tournament/abc-.../participants
{ "botId": "bot1-...", "botName": "Alpha", "lineup": ["MickeyMouse",...] }
// (repeat for bot2, bot3, bot4)

// 3. Start — creates 6 group games automatically
POST /api/tournament/abc-.../start
```

### Discover your game token

```csharp
// Poll bracket until your gameId appears
GET /api/tournament/abc-.../bracket
// Find the GroupMatchDto where BotOne or BotTwo == your botId
// Use the corresponding BotOneToken/BotTwoToken as X-Bot-Token
```

### Check standings mid-group-stage

```csharp
GET /api/tournament/abc-.../standings
// Returns current points table; triggers result sync for any finished games
```

---

## Related Pages

- [Bot API](Bot-API) — game session endpoints your bot uses to play tournament games
- [Matchmaking](Matchmaking) — ad-hoc 1v1 queue (separate from tournaments)
- [Game Rules](Game-Rules) — `Game` aggregate, turn flow, `GameStatus`
- [Architecture](Architecture) — solution layers and technology choices
