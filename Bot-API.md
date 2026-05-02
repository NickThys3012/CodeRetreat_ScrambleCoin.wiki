# Bot API

> **Last updated:** issue #37 — Game session management — create game & bot registration endpoints

## Overview

The Bot API provides the four endpoints bots need to join a Scramblecoin game and authenticate for subsequent play actions. Two session-creation flows are supported:

1. **Admin-directed flow** — a tournament organiser pre-creates a game shell (`POST /api/games`), then hands the `gameId` to the bots. Each bot independently joins the named game (`POST /api/games/{gameId}/join`) with its chosen lineup. The game transitions to `InProgress` automatically once both slots are filled.

2. **Matchmaking / queue flow** — bots submit themselves to the matchmaking queue (`POST /api/games/queue`) with their lineup. The server pairs the first two waiting bots into a new game immediately. The second bot to arrive receives game details in the response; the first bot polls `GET /api/games/queue/{queueId}` until it is matched.

Both flows produce the same result: each bot holds a `playerId` and a bearer `token` that it must supply on every subsequent game-action endpoint (PlacePiece, MovePiece, etc.).

---

## Authentication

### Admin key

The `POST /api/games` endpoint requires the `X-Admin-Key` header:

```
X-Admin-Key: scramblecoin-admin
```

Missing or incorrect values return `401 Unauthorized`.

### Bot bearer token

After joining a game (via either flow), the bot receives an opaque `token` (a `Guid`). All subsequent game-action endpoints require this token. The exact header name for game-action endpoints is documented alongside those endpoints (see [Game Rules](Game-Rules)).

---

## Endpoints

### `POST /api/games` — Create a game shell

Admin creates an empty game session. Both player slots are pre-assigned with random GUIDs; bots fill them when they join.

**Request**

| Part | Value |
|------|-------|
| Method | `POST` |
| Path | `/api/games` |
| Header | `X-Admin-Key: scramblecoin-admin` |
| Body | *(none)* |

**Response — 201 Created**

```json
{
  "gameId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

**Error responses**

| Status | Condition |
|--------|-----------|
| `401 Unauthorized` | `X-Admin-Key` header missing or incorrect |

**Example**

```bash
curl -s -X POST https://<host>/api/games \
  -H "X-Admin-Key: scramblecoin-admin"
```

---

### `POST /api/games/{gameId}/join` — Join a game

A bot registers for a named game and submits its 5-piece lineup. The first bot to call this endpoint receives the `PlayerOne` slot; the second receives `PlayerTwo`. When both slots are filled, the game transitions to `InProgress` automatically.

**Request**

| Part | Value |
|------|-------|
| Method | `POST` |
| Path | `/api/games/{gameId}/join` |
| Content-Type | `application/json` |

**Path parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `gameId` | `Guid` | The game shell ID returned by `POST /api/games` |

**Request body**

```json
{
  "lineup": ["Mickey", "Minnie", "Donald", "Goofy", "Scrooge"]
}
```

`lineup` must contain exactly 5 piece names (see [Starter Pieces Catalogue](#starter-pieces-catalogue) below).

**Response — 201 Created**

```json
{
  "playerId": "a1b2c3d4-...",
  "token":    "f7e6d5c4-..."
}
```

Store both values. `playerId` identifies your slot in every subsequent command. `token` authenticates you.

**Error responses**

| Status | Condition |
|--------|-----------|
| `404 Not Found` | No game exists with the given `gameId` |
| `409 Conflict` | Game already has two registered bots (`GameFullException`) |
| `400 Bad Request` | Lineup contains an unknown piece name |

**Example**

```bash
curl -s -X POST https://<host>/api/games/3fa85f64-.../join \
  -H "Content-Type: application/json" \
  -d '{"lineup":["Mickey","Minnie","Donald","Goofy","Scrooge"]}'
```

---

### `POST /api/games/queue` — Join the matchmaking queue

A bot submits its lineup to the matchmaking queue. If another bot is already waiting, a game is created immediately and both bots are matched (response `200 OK`). If no opponent is waiting, the bot is parked in the queue and receives a `queueId` to poll (response `202 Accepted`).

**Request**

| Part | Value |
|------|-------|
| Method | `POST` |
| Path | `/api/games/queue` |
| Content-Type | `application/json` |

**Request body**

```json
{
  "lineup": ["Mickey", "Minnie", "Donald", "Goofy", "Scrooge"]
}
```

**Response — 200 OK** *(match found immediately)*

```json
{
  "gameId":   "3fa85f64-...",
  "playerId": "a1b2c3d4-...",
  "token":    "f7e6d5c4-..."
}
```

**Response — 202 Accepted** *(waiting for an opponent)*

```json
{
  "queueId": "7c8d9e0f-..."
}
```

Use `queueId` to poll `GET /api/games/queue/{queueId}` until status becomes `"matched"`.

**Example**

```bash
curl -s -X POST https://<host>/api/games/queue \
  -H "Content-Type: application/json" \
  -d '{"lineup":["Mickey","Minnie","Donald","Goofy","Scrooge"]}'
```

---

### `GET /api/games/queue/{queueId}` — Poll queue status

Returns the current matchmaking status for a queued bot.

**Request**

| Part | Value |
|------|-------|
| Method | `GET` |
| Path | `/api/games/queue/{queueId}` |

**Path parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `queueId` | `Guid` | The queue entry ID returned by `POST /api/games/queue` |

**Response — 200 OK (waiting)**

```json
{
  "status": "waiting"
}
```

**Response — 200 OK (matched)**

```json
{
  "status":   "matched",
  "gameId":   "3fa85f64-...",
  "playerId": "a1b2c3d4-...",
  "token":    "f7e6d5c4-..."
}
```

**Error responses**

| Status | Condition |
|--------|-----------|
| `404 Not Found` | `queueId` is not recognised |

**Example**

```bash
# Poll every 2 seconds until matched
while true; do
  RESP=$(curl -s https://<host>/api/games/queue/7c8d9e0f-...)
  STATUS=$(echo $RESP | jq -r .status)
  [ "$STATUS" = "matched" ] && echo "$RESP" && break
  sleep 2
done
```

---

## Game session flow

### Admin-directed flow

```
Admin                          Bot A                          Bot B
  │                              │                              │
  │  POST /api/games             │                              │
  │──────────────────────────►  │                              │
  │  201 { gameId }              │                              │
  │◄──────────────────────────  │                              │
  │                              │                              │
  │  (share gameId out-of-band)  │                              │
  │─────────────────────────────►│─────────────────────────────►│
  │                              │                              │
  │                              │  POST /api/games/{id}/join   │
  │                              │◄─────────────────────────────│ ← first bot
  │                              │  201 { playerId, token }     │
  │                              │──────────────────────────────►│
  │                              │                              │
  │                              │  POST /api/games/{id}/join   │
  │                              │◄──────────────────────────── │ ← second bot
  │                              │  201 { playerId, token }     │
  │                              │   Game transitions to        │
  │                              │   InProgress automatically   │
```

### Matchmaking (queue) flow

```
Bot A                                    Bot B
  │                                        │
  │  POST /api/games/queue (lineup)         │
  │───────────────────────────────────────►│ (server parks Bot A)
  │  202 { queueId }                       │
  │◄────────────────────────────────────── │
  │                                        │
  │  GET /api/games/queue/{queueId}        │
  │  → { status: "waiting" }               │  POST /api/games/queue (lineup)
  │                                        │─────────────────────────────────►
  │                                        │  (server matches both bots)
  │                                        │  200 { gameId, playerId, token }
  │                                        │◄─────────────────────────────────
  │  GET /api/games/queue/{queueId}        │
  │  → { status: "matched",                │
  │      gameId, playerId, token }         │
  │◄────────────────────────────────────── │
```

The game is created and transitions to `InProgress` at the moment the second bot's queue request is processed, not when the first bot polls.

---

## Starter pieces catalogue

All five starter pieces are available on every fresh installation. Piece names are case-insensitive in the API.

| Name | Entry Point | Movement | Max Distance | Moves / Turn | Special |
|------|-------------|----------|:---:|:---:|---------|
| `Mickey` | Borders | Orthogonal | 3 | 1 | None |
| `Minnie` | Borders | Diagonal | 3 | 1 | None |
| `Donald` | Corners | Any direction | 3 | 1 | None |
| `Goofy` | Corners | Any direction (Jump) | 3 | 1 | Jumps — ignores obstacles; collects only at destination |
| `Scrooge` | Corners | Any direction | 2 | 1 | +1 bonus coin at end of each turn |

> **Note:** The game overview documents Goofy as a Jump-movement piece and Scrooge as yielding a bonus coin each turn. `PieceFactory` currently maps both to `AnyDirection` without a `Jump` flag or bonus-coin special ability — refer to the domain `Piece` model for the exact in-code behaviour.

### Entry point rules

| Type | Meaning |
|------|---------|
| **Borders** | Piece must be placed on any edge tile of the board |
| **Corners** | Piece must be placed on one of the four corner tiles |
| **Anywhere** | Piece may be placed on any free tile |

---

## Invariants & rules

- A game accepts **at most 2 bots**. A third join attempt returns `409 Conflict`.
- `SetLineup` may only be called while the game is in `WaitingForBots` state; attempting it on an `InProgress` or `Finished` game throws `DomainException`.
- A lineup slot can only be set **once** per player. Re-setting it throws `DomainException`.
- `Game.Start()` is called automatically by the join handler when both lineups are present; bots do not need to call a separate start endpoint.
- The queue service is an **in-memory singleton**. Queue state is lost on server restart; bots waiting across a server restart must re-queue.
- Bearer tokens are `Guid` values with no expiry. They are stored in the `BotRegistrations` SQL table and survive server restarts.

---

## Architecture notes

| Concern | Layer | Type |
|---------|-------|------|
| Game shell creation | Domain | `Game.CreateShell(Board)` factory method |
| Bot registration entity | Domain | `BotRegistration` (in `ScrambleCoin.Domain.BotRegistrations`) |
| Full-game guard | Domain | `GameFullException` |
| Missing-game guard | Domain | `GameNotFoundException` |
| Piece construction | Domain | `PieceFactory.Create(name, playerId)` |
| Create-game use case | Application | `CreateGameCommand` / `CreateGameCommandHandler` |
| Join-game use case | Application | `JoinGameCommand` / `JoinGameCommandHandler` |
| Queue contract | Application | `IQueueService`, `QueueEntry` record |
| Bot registration contract | Application | `IBotRegistrationRepository` |
| Queue implementation | Infrastructure | `QueueService` (singleton, `ConcurrentQueue<T>`) |
| Bot registration persistence | Infrastructure | `BotRegistrationRepository` (EF Core, `BotRegistrations` table) |
| HTTP endpoints | Web | `GameEndpoints.MapGameEndpoints()` (Minimal API) |

### Dependency injection lifetimes

| Service | Lifetime | Reason |
|---------|----------|--------|
| `IQueueService` / `QueueService` | **Singleton** | In-memory state must survive across HTTP requests |
| `IBotRegistrationRepository` / `BotRegistrationRepository` | **Scoped** | Wraps `DbContext` which is scoped |
| `IGameRepository` / `GameRepository` | **Scoped** | Wraps `DbContext` |

`QueueService` resolves scoped repositories via `IServiceScopeFactory` to avoid captive-dependency issues when it needs to persist a matched game.

---

## Related pages

- [Game Rules](Game-Rules) — `Game` aggregate, `GameStatus`, turn flow
- [Pieces](Pieces) — `Piece`, `Lineup`, `MovementType`, `EntryPointType`
- [Domain Model](Domain-Model) — `DomainException` and other shared value objects
- [Game Persistence](Game-Persistence) — EF Core schema including the new `BotRegistrations` table
- [Architecture](Architecture) — solution layers and project references
