# Bot API

> **Last updated:** issue #40, #45, #51, #59 — Movement REST endpoint — POST /api/games/{gameId}/move · Charge movement example · 1v1 matchmaking queue — conflict detection, timeout, GET /api/games/{gameId}/result · Piece turn-availability conditions (`availableFromTurn`)

## Overview

The Bot API provides the four endpoints bots need to join a Scramblecoin game and authenticate for subsequent play actions. Two session-creation flows are supported:

1. **Admin-directed flow** — a tournament organiser pre-creates a game shell (`POST /api/games`), then hands the `gameId` to the bots. Each bot independently joins the named game (`POST /api/games/{gameId}/join`) with its chosen lineup. The game transitions to `InProgress` automatically once both slots are filled.

2. **Matchmaking / queue flow** — bots submit themselves to the matchmaking queue (`POST /api/games/queue`) with their lineup. The server pairs the first two waiting bots into a new game immediately. The second bot to arrive receives game details in the response; the first bot polls `GET /api/games/queue/{queueId}` until it is matched.

Both flows produce the same result: each bot holds a `playerId` and a bearer `token` that it must supply on every subsequent game-action endpoint (PlacePiece, MovePiece, etc.).

> **Observability:** `ScrambleCoin.Api` also exposes a Prometheus `/metrics` endpoint
> (request counts, latencies, and a `scramblecoin_moves_total` counter) in non-Production
> environments. See [API Metrics & Observability (Prometheus)](Prometheus-Metrics).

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

Optionally supply the `X-Bot-Token` header to enable duplicate and active-game conflict detection. When provided:
- If the same token is already waiting in the queue → `409 Conflict`.
- If the token belongs to a player in an active (`InProgress`) game → `409 Conflict`.

**Request**

| Part | Value |
|------|-------|
| Method | `POST` |
| Path | `/api/games/queue` |
| Content-Type | `application/json` |

**Headers**

| Header | Required | Description |
|--------|----------|-------------|
| `X-Bot-Token` | ❌ optional | Bearer token from a previous game. When provided, enables duplicate-queue and active-game conflict detection. |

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

Store `playerId` and `token` — you need both for every subsequent game-action call.

**Response — 202 Accepted** *(waiting for an opponent)*

```json
{
  "queueId": "7c8d9e0f-..."
}
```

Use `queueId` to poll `GET /api/games/queue/{queueId}` until status becomes `"matched"`.

**Error responses**

| Status | Condition |
|--------|-----------|
| `409 Conflict` | `X-Bot-Token` is already waiting in the queue, or the token belongs to a player in an active game |
| `400 Bad Request` | Lineup contains an unknown piece name or has fewer/more than 5 entries |

**Example — first bot (waits)**

```bash
curl -s -X POST https://<host>/api/games/queue \
  -H "Content-Type: application/json" \
  -d '{"lineup":["Mickey","Minnie","Donald","Goofy","Scrooge"]}'
# → 202 { "queueId": "7c8d9e0f-..." }
```

**Example — second bot (matches immediately)**

```bash
curl -s -X POST https://<host>/api/games/queue \
  -H "Content-Type: application/json" \
  -d '{"lineup":["Mickey","Minnie","Donald","Goofy","Scrooge"]}'
# → 200 { "gameId": "3fa85f64-...", "playerId": "a1b2c3d4-...", "token": "f7e6d5c4-..." }
```

---

### `GET /api/games/queue/{queueId}` — Poll queue status

Returns the current matchmaking status for a queued bot. Expired (timed-out) entries are detected on first poll after the timeout window passes; they are not pre-emptively removed.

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
| `409 Conflict` | Entry has `status: "timed_out"` — no opponent was found before the timeout window expired. Re-queue by calling `POST /api/games/queue` again. |

**Example**

```bash
# Poll every 2 seconds until matched
while true; do
  RESP=$(curl -s https://<host>/api/games/queue/7c8d9e0f-...)
  HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://<host>/api/games/queue/7c8d9e0f-...)
  if [ "$HTTP_STATUS" = "409" ]; then echo "Timed out — re-queue"; break; fi
  STATUS=$(echo $RESP | jq -r .status)
  [ "$STATUS" = "matched" ] && echo "$RESP" && break
  sleep 2
done
```

---

### `GET /api/games/{gameId}/result` — Retrieve game result

Returns the final scores and winner once a game has finished (`GameStatus.Finished`). Requires the bot's `X-Bot-Token` for authentication — the token must belong to a player in the requested game.

**Request**

| Part | Value |
|------|-------|
| Method | `GET` |
| Path | `/api/games/{gameId}/result` |
| Header | `X-Bot-Token: <token>` |

**Path parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `gameId` | `Guid` | The game to retrieve the result for |

**Headers**

| Header | Required | Description |
|--------|----------|-------------|
| `X-Bot-Token` | ✅ | The opaque `Guid` token returned when joining or queue-matching |

**Response — 200 OK**

```json
{
  "gameId":        "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status":        "finished",
  "playerOneId":   "a1b2c3d4-...",
  "playerOneScore": 12,
  "playerTwoId":   "b2c3d4e5-...",
  "playerTwoScore": 9,
  "winnerId":      "a1b2c3d4-...",
  "isDraw":        false
}
```

When scores are equal `winnerId` is `null` and `isDraw` is `true`.

**Response fields**

| Field | Type | Description |
|-------|------|-------------|
| `gameId` | `Guid` | The unique identifier of the finished game |
| `status` | `string` | Always `"finished"` |
| `playerOneId` | `Guid` | Player-slot identifier of the first player |
| `playerOneScore` | `int` | Final score for player one (silver coins × 1, gold coins × 3) |
| `playerTwoId` | `Guid` | Player-slot identifier of the second player |
| `playerTwoScore` | `int` | Final score for player two |
| `winnerId` | `Guid?` | The player ID of the winner, or `null` on a draw |
| `isDraw` | `bool` | `true` when both players finished with the same score |

**Error responses**

| Status | Condition |
|--------|-----------|
| `403 Forbidden` | `X-Bot-Token` is missing, not a valid `Guid`, or does not belong to a player in this game |
| `404 Not Found` | No game exists with the given `gameId` |
| `409 Conflict` | The game exists but has not yet finished (`GameNotFinishedException`). Poll `GET /api/games/{gameId}/state` for the current phase. |

**Example**

```bash
curl -s https://<host>/api/games/3fa85f64-.../result \
  -H "X-Bot-Token: f7e6d5c4-..."
```

---

### `GET /api/games/{gameId}/state` — Read board state

Returns the complete, current board state for the given game as seen by the requesting bot. All perspective-relative fields (`yourScore`, `yourPieces`, `opponentPieces`) are relative to the bot whose token is supplied. Both players see the full board — there is no hidden information.

**Request**

| Part | Value |
|------|-------|
| Method | `GET` |
| Path | `/api/games/{gameId}/state` |
| Header | `X-Bot-Token: <token>` |

**Path parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `gameId` | `Guid` | The game ID returned when joining or queue-matching |

**Headers**

| Header | Required | Description |
|--------|----------|-------------|
| `X-Bot-Token` | ✅ | The opaque `Guid` token returned on join |

**Response — 200 OK**

```json
{
  "turn": 2,
  "phase": "MovePhase",
  "yourScore": 3,
  "opponentScore": 1,
  "board": {
    "tiles": [
      {
        "position": { "row": 0, "col": 0 },
        "isObstacle": false,
        "occupant": null,
        "fencedEdges": []
      },
      {
        "position": { "row": 1, "col": 2 },
        "isObstacle": false,
        "occupant": { "type": "coin", "coinType": "Silver", "value": 1 },
        "fencedEdges": ["South"]
      },
      {
        "position": { "row": 3, "col": 4 },
        "isObstacle": false,
        "occupant": { "type": "piece", "pieceId": "a1b2c3d4-...", "name": "Mickey", "playerId": "f7e6d5c4-..." },
        "fencedEdges": []
      }
    ]
  },
  "yourPieces": [
    {
      "pieceId": "a1b2c3d4-...",
      "name": "Mickey",
      "position": { "row": 3, "col": 4 },
      "movementType": "Orthogonal",
      "maxDistance": 3,
      "movesPerTurn": 1,
      "isOnBoard": true,
      "availableFromTurn": null
    },
    {
      "pieceId": "c3d4e5f6-...",
      "name": "Elsa",
      "position": null,
      "movementType": "Orthogonal",
      "maxDistance": 4,
      "movesPerTurn": 1,
      "isOnBoard": false,
      "availableFromTurn": 2
    }
  ],
  "opponentPieces": [
    {
      "pieceId": "b2c3d4e5-...",
      "name": "Minnie",
      "position": null,
      "movementType": "Diagonal",
      "maxDistance": 3,
      "movesPerTurn": 1,
      "isOnBoard": false,
      "availableFromTurn": null
    }
  ],
  "availableCoins": [
    {
      "position": { "row": 1, "col": 2 },
      "coinType": "Silver",
      "value": 1
    }
  ],
  "activePlayer": "f7e6d5c4-..."
}
```

**Error responses**

| Status | Condition |
|--------|-----------|
| `403 Forbidden` | `X-Bot-Token` header is missing, not a valid `Guid`, or does not belong to a player in this game |
| `404 Not Found` | No game exists with the given `gameId` |

**Example**

```bash
curl -s https://<host>/api/games/3fa85f64-.../state \
  -H "X-Bot-Token: f7e6d5c4-..."
```

---

### `POST /api/games/{gameId}/place` — Submit a placement decision

During `PlacePhase`, each bot calls this endpoint **exactly once per turn** to place a new piece on the board, replace a piece already on the board, or skip placement entirely. When both players have acted, the phase automatically advances to `MovePhase`.

**Request**

| Part | Value |
|------|-------|
| Method | `POST` |
| Path | `/api/games/{gameId}/place` |
| Header | `X-Bot-Token: <token>` |
| Content-Type | `application/json` |

**Path parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `gameId` | `Guid` | The game ID returned when joining or queue-matching |

**Headers**

| Header | Required | Description |
|--------|----------|-------------|
| `X-Bot-Token` | ✅ | The opaque `Guid` token returned on join |

**Request body — action: `"place"`**

Places an off-board piece at a valid entry-point tile.

```json
{
  "action":   "place",
  "pieceId":  "a1b2c3d4-5678-90ab-cdef-000000000001",
  "position": { "row": 0, "col": 3 }
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `action` | `string` | ✅ | Must be `"place"` (case-insensitive) |
| `pieceId` | `Guid` | ✅ | The off-board piece from your lineup to place |
| `position` | `PositionDto` | ✅ | Target tile (`row`/`col`, zero-based 0–7) |

**Request body — action: `"replace"`**

Removes a piece that is already on the board and places a different piece from your lineup at the given position.

```json
{
  "action":          "replace",
  "pieceId":         "a1b2c3d4-5678-90ab-cdef-000000000002",
  "replacedPieceId": "a1b2c3d4-5678-90ab-cdef-000000000001",
  "position":        { "row": 0, "col": 3 }
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `action` | `string` | ✅ | Must be `"replace"` (case-insensitive) |
| `pieceId` | `Guid` | ✅ | The new (off-board) piece to put onto the board |
| `replacedPieceId` | `Guid` | ✅ | The existing on-board piece to remove |
| `position` | `PositionDto` | ✅ | Target tile for the new piece |

**Request body — action: `"skip"`**

Passes placement for this turn; no piece is added or moved.

```json
{
  "action": "skip"
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `action` | `string` | ✅ | Must be `"skip"` (case-insensitive) |

**Response — 200 OK**

Returned after any successful `place`, `replace`, or `skip` action.

```json
{
  "phase":        "MovePhase",
  "activePlayer": "f7e6d5c4-0000-0000-0000-000000000001"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `phase` | `string?` | Current phase after the action: `"PlacePhase"` (waiting for the other player) or `"MovePhase"` (both players have acted); `null` if the game has ended |
| `activePlayer` | `string?` | `playerId` of the player to move in `MovePhase`; `null` while still in `PlacePhase` |

> **Tip:** When `phase` is `"PlacePhase"` after your call, the other bot has not acted yet. Poll `GET /api/games/{gameId}/state` until `phase` becomes `"MovePhase"` before submitting your move.

**Error responses**

| Status | Title | Condition |
|--------|-------|-----------|
| `400 Bad Request` | Bad Request | Wrong phase (not `PlacePhase`); invalid or occupied position; piece does not belong to the player; missing required fields for the chosen action; unknown `action` value |
| `403 Forbidden` | Forbidden | `X-Bot-Token` header is missing, not a valid `Guid`, or does not match any player in this game |
| `404 Not Found` | Not Found | No game exists with the given `gameId` |
| `409 Conflict` | Conflict | The player has already acted during `PlacePhase` this turn (`PlayerAlreadyActedException`) |

All error responses use RFC 7807 problem details:

```json
{
  "title":  "Conflict",
  "detail": "Player f7e6d5c4-... has already acted during the Place Phase this turn.",
  "status": 409
}
```

**Examples**

```bash
# Place Mickey at row 0, col 3
curl -s -X POST https://<host>/api/games/3fa85f64-.../place \
  -H "X-Bot-Token: f7e6d5c4-..." \
  -H "Content-Type: application/json" \
  -d '{"action":"place","pieceId":"a1b2c3d4-...","position":{"row":0,"col":3}}'

# Replace an existing piece
curl -s -X POST https://<host>/api/games/3fa85f64-.../place \
  -H "X-Bot-Token: f7e6d5c4-..." \
  -H "Content-Type: application/json" \
  -d '{"action":"replace","pieceId":"b2c3d4e5-...","replacedPieceId":"a1b2c3d4-...","position":{"row":0,"col":3}}'

# Skip placement
curl -s -X POST https://<host>/api/games/3fa85f64-.../place \
  -H "X-Bot-Token: f7e6d5c4-..." \
  -H "Content-Type: application/json" \
  -d '{"action":"skip"}'
```

---

### `POST /api/games/{gameId}/move` — Submit a piece move

During `MovePhase`, each bot calls this endpoint once **per piece on the board** to move that piece. PlayerOne must finish moving all their pieces before PlayerTwo may submit any moves — this sequential order is enforced by the domain. When all pieces from both players have acted, the phase auto-advances to `CoinSpawnPhase` for the next turn.

**Request**

| Part | Value |
|------|-------|
| Method | `POST` |
| Path | `/api/games/{gameId}/move` |
| Header | `X-Bot-Token: <token>` |
| Content-Type | `application/json` |

**Path parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `gameId` | `Guid` | The game ID returned when joining or queue-matching |

**Headers**

| Header | Required | Description |
|--------|----------|-------------|
| `X-Bot-Token` | ✅ | The opaque `Guid` token returned on join |

**Request body**

```json
{
  "pieceId": "a1b2c3d4-5678-90ab-cdef-000000000001",
  "segments": [
    [
      { "row": 0, "col": 1 },
      { "row": 0, "col": 2 }
    ]
  ]
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `pieceId` | `Guid` | ✅ | The on-board piece to move |
| `segments` | `array` | ✅ | One element per `movesPerTurn` for this piece (see below) |

**Understanding `segments`**

`segments` is an **array of arrays**. The outer array has exactly one entry per `movesPerTurn` value of the piece. Each inner array is the **path** the piece travels during that move action — an ordered list of `{ row, col }` positions the piece steps through, **not including the starting position**.

- For a piece with `movesPerTurn = 1`, supply exactly one segment.
- For a piece with `movesPerTurn = 2`, supply two segments.
- The path is validated against the piece's `movementType` and `maxDistance`.
- An empty inner segment `[]` is permitted **only** when `movesPerTurn == 1` and the piece has no valid moves available (e.g. surrounded by obstacles).

**Example — single move action, 2 steps orthogonally**

```json
{
  "pieceId": "a1b2c3d4-5678-90ab-cdef-000000000001",
  "segments": [
    [{ "row": 0, "col": 1 }, { "row": 0, "col": 2 }]
  ]
}
```

**Example — piece with no valid moves (empty segment)**

```json
{
  "pieceId": "a1b2c3d4-5678-90ab-cdef-000000000001",
  "segments": [[]]
}
```

**Response — 200 OK**

```json
{
  "phase":         "MovePhase",
  "activePlayer":  "f7e6d5c4-0000-0000-0000-000000000002",
  "yourScore":     3,
  "opponentScore": 1
}
```

| Field | Type | Description |
|-------|------|-------------|
| `phase` | `string?` | Current phase after the move: `"MovePhase"` (more pieces to move) or `"CoinSpawnPhase"` (all pieces have moved, turn rolls over); `null` if the game has ended |
| `activePlayer` | `Guid?` | The `playerId` of the next player to move, or `null` when `MovePhase` has ended (i.e. `phase` is `"CoinSpawnPhase"`) |
| `yourScore` | `int` | Your current coin score after the move |
| `opponentScore` | `int` | Opponent's current coin score after the move |

> **Coin collection:** Coins are collected as the piece steps through each tile in the path. Scores are updated immediately and reflected in `yourScore` / `opponentScore`.

> **Turn rollover:** When `phase` returns as `"CoinSpawnPhase"`, the turn has rolled over. New coins will be spawned automatically by the server. Poll `GET /api/games/{gameId}/state` to confirm the board state at the start of the next turn.

**Error responses**

| Status | Title | Condition |
|--------|-------|-----------|
| `400 Bad Request` | Bad Request | Not in `MovePhase`; not the requesting player's turn; `segments` is null; invalid position in a segment; piece already moved this turn; path violates movement rules |
| `403 Forbidden` | Forbidden | `X-Bot-Token` header is missing, not a valid `Guid`, or does not resolve to a player registered in this game |
| `404 Not Found` | Not Found | No game exists with the given `gameId` |

All error responses use RFC 7807 problem details:

```json
{
  "title":  "Bad Request",
  "detail": "It is not your turn to move.",
  "status": 400
}
```

**Examples**

```bash
# Move Mickey two tiles east (orthogonal, 1 move action)
curl -s -X POST https://<host>/api/games/3fa85f64-.../move \
  -H "X-Bot-Token: f7e6d5c4-..." \
  -H "Content-Type: application/json" \
  -d '{
    "pieceId": "a1b2c3d4-...",
    "segments": [
      [{"row": 0, "col": 1}, {"row": 0, "col": 2}]
    ]
  }'

# Move Pumbaa with Charge movement (slide east until blocked)
curl -s -X POST https://<host>/api/games/3fa85f64-.../move \
  -H "X-Bot-Token: f7e6d5c4-..." \
  -H "Content-Type: application/json" \
  -d '{
    "pieceId": "a1b2c3d4-...",
    "segments": [
      [{"row": 0, "col": 1}]
    ]
  }'

# Submit an empty move for a trapped piece
curl -s -X POST https://<host>/api/games/3fa85f64-.../move \
  -H "X-Bot-Token: f7e6d5c4-..." \
  -H "Content-Type: application/json" \
  -d '{
    "pieceId": "a1b2c3d4-...",
    "segments": [[]]
  }'
```

---

### Response DTO reference

#### `BoardStateDto`

Top-level response object. All perspective-relative fields use the requesting bot's point of view.

| Field | Type | Description |
|-------|------|-------------|
| `turn` | `int` | Current turn number (1–5); `0` before the game starts |
| `phase` | `string?` | Current phase: `"CoinSpawn"`, `"PlacePhase"`, `"MovePhase"`, or `null` if the game has not started |
| `yourScore` | `int` | Requesting bot's coin score |
| `opponentScore` | `int` | Opponent's coin score |
| `board` | `BoardDto` | Full 8×8 board with all tiles |
| `yourPieces` | `PieceDto[]` | All pieces in the requesting bot's lineup (on-board and waiting) |
| `opponentPieces` | `PieceDto[]` | All pieces in the opponent's lineup |
| `availableCoins` | `CoinDto[]` | All coins currently on the board |
| `activePlayer` | `string?` | `playerId` of the player whose turn it is; `null` outside `MovePhase` |

#### `BoardDto`

| Field | Type | Description |
|-------|------|-------------|
| `tiles` | `TileDto[]` | All 64 tiles in row-major order (row 0 first, col 0–7, then row 1, …) |

#### `TileDto`

| Field | Type | Description |
|-------|------|-------------|
| `position` | `PositionDto` | Row/column coordinates of this tile |
| `isObstacle` | `bool` | `true` when the tile is covered by a Rock or Lake (impassable, cannot be entered) |
| `occupant` | `TileOccupantDto?` | Current tile contents; `null` if the tile is empty |
| `fencedEdges` | `string[]` | Directions where a fence blocks movement **out of** this tile. Possible values: `"North"`, `"South"`, `"East"`, `"West"` |

> **Fence rule:** A fence on an edge is listed on **both** tiles that share that edge. Check both the tile you are leaving and the tile you are entering for blocking fences. Fences also block diagonal movement if two fences meet at a corner.

#### `PositionDto`

| Field | Type | Description |
|-------|------|-------------|
| `row` | `int` | Zero-based row index (0 = top row) |
| `col` | `int` | Zero-based column index (0 = left column) |

#### `TileOccupantDto`

Discriminated union — inspect `type` first.

| Field | `type = "coin"` | `type = "piece"` |
|-------|-----------------|------------------|
| `type` | `"coin"` | `"piece"` |
| `coinType` | `"Silver"` or `"Gold"` | `null` |
| `value` | `1` (Silver) or `3` (Gold) | `null` |
| `pieceId` | `null` | Piece `Guid` |
| `name` | `null` | Piece display name (e.g. `"Mickey"`) |
| `playerId` | `null` | Owner's player `Guid` |

#### `PieceDto`

| Field | Type | Description |
|-------|------|-------------|
| `pieceId` | `Guid` | Unique identifier for this piece instance |
| `name` | `string` | Display name (e.g. `"Mickey"`, `"Minnie"`) |
| `position` | `PositionDto?` | Current board position, or `null` if the piece has not been placed yet |
| `movementType` | `string` | One of `"Orthogonal"`, `"Diagonal"`, `"AnyDirection"` |
| `maxDistance` | `int` | Maximum tiles the piece may move per move action |
| `movesPerTurn` | `int` | Number of move actions the piece must perform each turn |
| `isOnBoard` | `bool` | `true` when the piece is currently placed on the board |
| `availableFromTurn` | `int?` | Earliest turn (1-based) at which this piece may be placed; `null` means no restriction (placeable from turn 1). Enforced by the server in `POST /api/games/{gameId}/place` |

> **Tip:** A piece with `isOnBoard = false` has `position = null`. Always check `isOnBoard` before using `position`.
>
> **Tip:** Before sending a `place` action, filter your off-board pieces so that `availableFromTurn` is `null` or `<= turn`. Otherwise the server will reject the request with `400 Bad Request` and a `DomainException` of the form `"Piece '<Name>' (<id>) cannot be placed before turn <N>. Current turn: <M>."`.

#### `CoinDto`

| Field | Type | Description |
|-------|------|-------------|
| `position` | `PositionDto` | Tile this coin occupies |
| `coinType` | `string` | `"Silver"` (1 pt) or `"Gold"` (3 pts) |
| `value` | `int` | Point value: `1` for Silver, `3` for Gold |

> `availableCoins` lists every coin currently on tiles. A coin disappears from this list the moment a piece moves through (or lands on) its tile. Coins listed here also appear as occupants in the matching `TileDto.occupant`.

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
- Each player may call `POST /api/games/{gameId}/place` **at most once per turn**. A second call in the same turn returns `409 Conflict` (`PlayerAlreadyActedException`).
- `POST /api/games/{gameId}/place` is only valid during `PlacePhase`. Calling it during `MovePhase` or `CoinSpawn` returns `400 Bad Request`.
- The queue service is an **in-memory singleton**. Queue state is lost on server restart; bots waiting across a server restart must re-queue.
- Bearer tokens are `Guid` values with no expiry. They are stored in the `BotRegistrations` SQL table and survive server restarts.
- A bot may not be in the queue and in an active (`InProgress`) game simultaneously. Attempting to queue while already in an active game returns `409` (requires `X-Bot-Token` header to detect).
- A bot may not enqueue twice with the same token. Duplicate token detection is atomic — if `TryAdd` fails the bot is never added to the queue.
- Queue entries time out after `QueueOptions:TimeoutMinutes` minutes (default: 5). Timeout is detected lazily: on the next `PollAsync` call **or** when a new bot is trying to pair and skips expired candidates. No background sweeper runs.
- After a timeout the bot must call `POST /api/games/queue` again with a fresh entry; the old `queueId` returns `409` (timed out).
- `GET /api/games/{gameId}/result` only returns data once `GameStatus == Finished`; calling it on an in-progress game returns `409 Conflict`.

---

- `POST /api/games/{gameId}/move` is only valid during `MovePhase`. Calling it during `PlacePhase` or `CoinSpawn` returns `400 Bad Request`.
- Moves are **sequential by player**: all of PlayerOne's pieces must finish moving before PlayerTwo may submit any moves. A `400` is returned if PlayerTwo attempts to move while PlayerOne still has unmoved pieces.
- Each piece may be moved **at most once per turn**. A second call for the same `pieceId` in the same turn returns `400`.
- The `segments` array must **not be null**; a null value returns `400` (not `500`).
- An empty inner segment `[]` is only accepted when `movesPerTurn == 1` and the piece is genuinely unable to move.

---

| Concern | Layer | Type |
|---------|-------|------|
| Game shell creation | Domain | `Game.CreateShell(Board)` factory method |
| Bot registration entity | Domain | `BotRegistration` (in `ScrambleCoin.Domain.BotRegistrations`) |
| Game-not-finished guard | Domain | `GameNotFinishedException` |
| Full-game guard | Domain | `GameFullException` |
| Missing-game guard | Domain | `GameNotFoundException` |
| Already-acted guard | Domain | `PlayerAlreadyActedException` |
| Piece construction | Domain | `PieceFactory.Create(name, playerId)` |
| Create-game use case | Application | `CreateGameCommand` / `CreateGameCommandHandler` |
| Join-game use case | Application | `JoinGameCommand` / `JoinGameCommandHandler` |
| Match pairing use case | Application | `StartMatchCommand` / `StartMatchCommandHandler` |
| Match result DTO | Application | `StartMatchResult` record (`GameId`, `PlayerOneId`, `PlayerOneToken`, `PlayerTwoId`, `PlayerTwoToken`) |
| Game result query | Application | `GetGameResultQuery` / `GetGameResultQueryHandler` |
| Game result DTO | Application | `GetGameResultDto` record |
| Place-piece use case | Application | `PlacePieceCommand` / `PlacePieceCommandHandler` |
| Replace-piece use case | Application | `ReplacePieceCommand` / `ReplacePieceCommandHandler` |
| Skip-placement use case | Application | `SkipPlacementCommand` / `SkipPlacementCommandHandler` |
| Move-piece use case | Application | `MovePieceCommand` / `MovePieceCommandHandler` |
| Move result DTO | Application | `MoveResult` record (`Phase`, `ActivePlayer`, `YourScore`, `OpponentScore`) |
| Queue contract | Application | `IQueueService`, `QueueEntry` record, `QueueOptions` |
| Queue timeout config | Application | `QueueOptions` — bind from `"Queue"` config section |
| Bot registration contract | Application | `IBotRegistrationRepository` |
| Unit-of-work contract | Application | `IUnitOfWork` (atomic save for match persistence) |
| Queue implementation | Infrastructure | `QueueService` (singleton, `ConcurrentQueue<T>`, lazy eviction) |
| Bot registration persistence | Infrastructure | `BotRegistrationRepository` (EF Core, `BotRegistrations` table) |
| Atomic match persistence | Infrastructure | `ScrambleCoinDbContext` implements `IUnitOfWork` |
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
- [SignalR Hub](SignalR-Hub) — real-time spectator push via `GameHub`; `BoardStateUpdated`, `PhaseChanged`, `GameEnded` events
