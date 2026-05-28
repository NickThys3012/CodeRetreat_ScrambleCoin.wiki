# Matchmaking

> **Last updated:** issue #51 — 1v1 matchmaking — queue-based bot pairing and game lifecycle

## Overview

The matchmaking system allows bots to find opponents automatically without needing a tournament organiser to pre-create a game. A bot submits its 5-piece lineup to a queue; when a second bot joins, the server pairs them instantly, creates and starts a `Game`, and hands both bots their `gameId`, `playerId`, and bearer `token`.

The queue is **in-memory** (no database row per entry) and is intentionally ephemeral — queue state does not survive a server restart, but every matched game is persisted atomically to SQL before the response is returned.

---

## Queue lifecycle

A queue entry passes through these states in order:

```
          ┌─────────────────────────────────────────────────────────────────────┐
          │                         POST /api/games/queue                       │
          └────────────────────────┬───────────────────────────┬────────────────┘
                                   │                           │
                        no bot waiting                  bot already waiting /
                                   │                   active-game conflict
                                   ▼                           │
                          ┌──────────────┐                     ▼
                          │   waiting    │              ┌─────────────┐
                          │  (202 + queueId)            │  conflict   │  → 409
                          └──────┬───────┘              └─────────────┘
                                 │
             ┌───────────────────┴───────────────────┐
      opponent arrives                      no opponent within
      before timeout                        QueueOptions:TimeoutMinutes
             │                                        │
             ▼                                        ▼
     ┌──────────────┐                        ┌──────────────┐
     │   matched    │  → 200 (both bots)     │  timed_out   │  → 409 on poll
     └──────────────┘                        └──────────────┘
```

### Status values

| `Status` | Meaning | HTTP equivalent |
|----------|---------|-----------------|
| `waiting` | Bot is in the queue; no opponent yet | `202 Accepted` (on enqueue), `200 OK` (on poll) |
| `matched` | Game created; `gameId`, `playerId`, `token` are populated | `200 OK` |
| `conflict` | Bot already queued or in an active game | `409 Conflict` |
| `timed_out` | No opponent arrived before `TimeoutMinutes` expired | `409 Conflict` (on poll) |

---

## Key concepts

### `QueueEntry`
**Namespace:** `ScrambleCoin.Application.Services`

Immutable record returned to callers of `IQueueService`. Carries the status and, when matched, the game identifiers needed to play.

| Member | Type | Description |
|--------|------|-------------|
| `QueueId` | `Guid` | Unique polling handle returned to the bot as its `queueId` |
| `Status` | `string` | One of `"waiting"`, `"matched"`, `"conflict"`, `"timed_out"` |
| `GameId` | `Guid?` | Set when `Status == "matched"` |
| `PlayerId` | `Guid?` | Player-slot identifier, set when `Status == "matched"` |
| `Token` | `Guid?` | Bearer token for subsequent game-action calls, set when `Status == "matched"` |

### `QueueOptions`
**Namespace:** `ScrambleCoin.Application.Services`

Bind from the `"Queue"` configuration section in `appsettings.json`.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `TimeoutMinutes` | `int` | `5` | Minutes before a waiting entry is treated as expired |

**Example configuration:**

```json
{
  "Queue": {
    "TimeoutMinutes": 5
  }
}
```

### `IQueueService`
**Namespace:** `ScrambleCoin.Application.Services`

| Method | Return | Description |
|--------|--------|-------------|
| `EnqueueAsync(lineupPieceNames, botToken?, ct)` | `Task<QueueEntry>` | Adds bot to queue or pairs with a waiting bot. Returns `"conflict"` without touching queue state if the bot is already queued or in an active game. |
| `PollAsync(queueId, ct)` | `Task<QueueEntry?>` | Returns current entry status, or `null` if `queueId` is unknown. Detects timeout lazily on first poll after the window expires. |

### `StartMatchCommand` / `StartMatchResult`
**Namespace:** `ScrambleCoin.Application.Games.Matchmaking`

MediatR command dispatched by `QueueService` the moment two bots are matched.

`StartMatchCommand`:

| Member | Type | Description |
|--------|------|-------------|
| `LineupOne` | `IReadOnlyList<string>` | Piece names for the first (waiting) bot |
| `LineupTwo` | `IReadOnlyList<string>` | Piece names for the second (arriving) bot |

`StartMatchResult`:

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | The newly created game's ID |
| `PlayerOneId` | `Guid` | Player-slot GUID for the waiting bot |
| `PlayerOneToken` | `Guid` | Bearer token for the waiting bot |
| `PlayerTwoId` | `Guid` | Player-slot GUID for the arriving bot |
| `PlayerTwoToken` | `Guid` | Bearer token for the arriving bot |

### `GetGameResultQuery` / `GetGameResultDto`
**Namespace:** `ScrambleCoin.Application.Games.GetGameResult`

MediatR query to fetch a finished game's final scores.

`GetGameResultQuery`:

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | The game to retrieve results for |
| `BotToken` | `Guid` | Bearer token of the requesting bot; must belong to a player in this game |

`GetGameResultDto`:

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Unique identifier of the finished game |
| `Status` | `string` | Always `"finished"` |
| `PlayerOneId` | `Guid` | Player-slot identifier for player one |
| `PlayerOneScore` | `int` | Final score for player one |
| `PlayerTwoId` | `Guid` | Player-slot identifier for player two |
| `PlayerTwoScore` | `int` | Final score for player two |
| `WinnerId` | `Guid?` | Player ID of the winner, or `null` on a draw |
| `IsDraw` | `bool` | `true` when both players have the same final score |

### `GameNotFinishedException`
**Namespace:** `ScrambleCoin.Domain.Exceptions`

Thrown by `GetGameResultQueryHandler` when the game's `Status` is not `GameStatus.Finished`. Surfaces as `409 Conflict` at the HTTP layer.

```csharp
// Thrown when:
if (game.Status != GameStatus.Finished)
    throw new GameNotFinishedException(game.Id);
```

---

## Match creation flow (inside `StartMatchCommandHandler`)

When two bots are paired, the following steps run in a **single atomic transaction** via `IUnitOfWork`:

1. `Game.CreateShell(new Board())` — creates a game in `WaitingForBots` state with a fresh 8×8 board.
2. `PieceFactory.Create(name, playerId)` is called for each piece in both lineups → two `Lineup` objects.
3. `game.SetLineup(playerOne, lineupOne)` and `game.SetLineup(playerTwo, lineupTwo)`.
4. `game.Start()` — transitions the game to `InProgress`, triggers coin spawn.
5. Two `BotRegistration` entities are created (one per player), each holding a new bearer `Guid` token and the `GameId`.
6. `IGameRepository.StageAsync(game)` — stages the game write.
7. `IBotRegistrationRepository.StageAsync(regOne)` and `StageAsync(regTwo)` — stage both registrations.
8. `IUnitOfWork.SaveChangesAsync()` — flushes all staged changes in one `DbContext.SaveChangesAsync()` call.

If step 8 fails, the `QueueService` marks the waiting bot's entry as `"timed_out"` so it can learn the pairing attempt failed rather than being stranded in `"waiting"` forever.

---

## Conflict detection

Two conflict scenarios are enforced when a bot supplies `X-Bot-Token` on `POST /api/games/queue`:

| Scenario | Detection point | Result |
|----------|-----------------|--------|
| Same token already in queue | `_waitingTokens` concurrent dictionary (atomic `TryAdd`) | `"conflict"` / `409` |
| Token belongs to active game | `IBotRegistrationRepository.GetByTokenAsync` + `IGameRepository.HasActiveGameAsync` | `"conflict"` / `409` |

Conflict is checked **before** any queue state is mutated; no cleanup is needed on conflict.

---

## Timeout and lazy eviction

The queue does **not** run a background timer. Expired entries are cleaned up at two points:

1. **On poll** (`GET /api/games/queue/{queueId}`): if the entry is still `"waiting"` and `DateTimeOffset.UtcNow - enqueuedAt > _timeout`, the entry is removed and `"timed_out"` is returned.
2. **On next enqueue** (`POST /api/games/queue`): while searching the front of the `ConcurrentQueue<WaitingBot>` for a match candidate, any expired candidate is discarded before it can be paired with the incoming bot.

`_enqueuedAt` entries are intentionally **not** removed during poll-based eviction so that the lazy-eviction loop in `EnqueueAsync` can still call `IsExpired` on orphaned `WaitingBot` items that remain in the `ConcurrentQueue` (which cannot be removed mid-queue).

---

## Invariants & rules

- A lineup must contain **exactly 5** piece names; unknown names throw `DomainException` → `400 Bad Request`.
- A bot **cannot** be in the queue and in an `InProgress` game simultaneously (requires `X-Bot-Token` header to detect).
- The same bot token **cannot** appear in the queue twice.
- Queue entries are matched **FIFO**; the waiting bot always becomes `PlayerOne`, the incoming bot becomes `PlayerTwo`.
- Game creation and bot registration are persisted **atomically** — a partial failure cannot leave a game without both bot registrations.
- `GET /api/games/{gameId}/result` requires the requesting bot's token to belong to that game; other tokens receive `403 Forbidden`.
- The game result endpoint returns `409` if the game is not yet `Finished`; poll `GET /api/games/{gameId}/state` for the current phase instead.
- Queue state is **ephemeral** — lost on server restart. Matched games are persisted and survive restarts.

---

## Architecture notes

`QueueService` is registered as a **singleton** because it holds in-memory state. Repositories (`IGameRepository`, `IBotRegistrationRepository`) are **scoped** (per-request `DbContext`). To resolve scoped services from a singleton, `QueueService` accepts `IServiceScopeFactory` and creates a new scope per operation that needs DB access.

```csharp
// Simplified: QueueService resolving scoped repos
using var scope = _scopeFactory.CreateScope();
var sender = scope.ServiceProvider.GetRequiredService<ISender>();
var result = await sender.Send(new StartMatchCommand(lineup1, lineup2), ct);
```

| Service | Lifetime | Reason |
|---------|----------|--------|
| `IQueueService` / `QueueService` | Singleton | In-memory queue state must outlive individual HTTP requests |
| `IBotRegistrationRepository` | Scoped | Wraps `DbContext`, which is scoped |
| `IGameRepository` | Scoped | Wraps `DbContext`, which is scoped |
| `IUnitOfWork` / `ScrambleCoinDbContext` | Scoped | One transaction per HTTP request (or per explicit scope) |

---

## Examples

### Full matchmaking session (two bots, shell script)

```bash
HOST="https://<host>"
LINEUP='{"lineup":["Mickey","Minnie","Donald","Goofy","Scrooge"]}'

# Bot 1 — enqueues and waits
BOT1=$(curl -s -X POST "$HOST/api/games/queue" \
  -H "Content-Type: application/json" \
  -d "$LINEUP")
QUEUE_ID=$(echo $BOT1 | jq -r .queueId)
echo "Bot1 queued: $QUEUE_ID"

# Bot 2 — arrives and matches immediately
BOT2=$(curl -s -X POST "$HOST/api/games/queue" \
  -H "Content-Type: application/json" \
  -d "$LINEUP")
echo "Bot2 matched: $(echo $BOT2 | jq '{gameId,playerId,token}')"

# Bot 1 — polls until matched
while true; do
  POLL=$(curl -s -w "\n%{http_code}" "$HOST/api/games/queue/$QUEUE_ID")
  HTTP=$(echo "$POLL" | tail -1)
  BODY=$(echo "$POLL" | head -1)
  [ "$HTTP" = "409" ] && echo "Timed out or conflict" && break
  STATUS=$(echo $BODY | jq -r .status)
  if [ "$STATUS" = "matched" ]; then
    echo "Bot1 matched: $(echo $BODY | jq '{gameId,playerId,token}')"
    break
  fi
  sleep 1
done
```

### Fetching the game result

```bash
# After the game ends:
curl -s "https://<host>/api/games/$GAME_ID/result" \
  -H "X-Bot-Token: $MY_TOKEN"
# → { "gameId": "...", "status": "finished", "playerOneScore": 12, "playerTwoScore": 9,
#     "winnerId": "...", "isDraw": false }
```

### Conflict detection with X-Bot-Token

```bash
# Bot already has an active game — sends its old token
curl -s -X POST "https://<host>/api/games/queue" \
  -H "Content-Type: application/json" \
  -H "X-Bot-Token: $MY_OLD_TOKEN" \
  -d '{"lineup":["Mickey","Minnie","Donald","Goofy","Scrooge"]}'
# → 409 { "title": "Conflict", "detail": "Bot is already waiting in the queue or has an active game in progress." }
```

---

## Related pages

- [Bot API](Bot-API) — full HTTP endpoint reference for all game-action endpoints
- [Game Rules](Game-Rules) — `Game` aggregate, `GameStatus`, turn flow, `game.Start()`
- [Game Persistence](Game-Persistence) — EF Core schema including the `BotRegistrations` table
- [Architecture](Architecture) — solution layers and project references
- [Domain Model](Domain-Model) — `DomainException` and shared value objects
