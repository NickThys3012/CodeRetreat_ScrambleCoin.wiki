# SignalR Hub — Real-Time Spectator Push

> **Last updated:** issue #54 — SignalR spectator push — GameHub broadcasts board state after every move

## Overview

`GameHub` is an ASP.NET Core SignalR hub at `/hubs/game` that pushes live board state to spectators after every game event. Any client — a browser, a spectator dashboard, or a bot — can subscribe to a game group and receive push events without polling.

The hub is **read-only for spectators**: it does not expose any game-action methods. Bots continue to submit moves through the REST API (`POST /api/games/{gameId}/move`); the hub only delivers outbound notifications.

Blazor spectator pages at `/spectate/{gameId}` connect to the hub automatically and render the 8×8 board in real time.

---

## Architecture

```
REST command (PlacePiece / MovePiece / SkipPlacement / SpawnCoins)
    │
    ▼
MediatR command handler  ──succeeds──►  SignalRBroadcastBehaviour  ──►  IGameBroadcaster.BroadcastBoardStateAsync()
                                                                              │
                                          IHubContext<GameHub> ◄─────────────┘
                                              │
                                              ▼
                                    group "game-{gameId}"  ──►  BoardStateUpdated (all spectators)

Domain notification: TurnPhaseChangedNotification
    │
    ▼  BroadcastPhaseChangedHandler (Web layer)
    └──► IGameBroadcaster.BroadcastPhaseChangedAsync()  ──►  PhaseChanged

Domain notification: GameFinished
    │
    ▼  BroadcastGameEndedOnFinishedHandler (Web layer)
    └──► IGameBroadcaster.BroadcastGameEndedAsync()  ──►  GameEnded
```

### Key types

| Type | Namespace | Role |
|------|-----------|------|
| `GameHub` | `ScrambleCoin.Web.Hubs` | SignalR hub — manages group membership |
| `GameBroadcaster` | `ScrambleCoin.Web.Hubs` | Implements `IGameBroadcaster`; uses `IHubContext<GameHub>` to push events |
| `IGameBroadcaster` | `ScrambleCoin.Application.Abstractions` | Abstraction that keeps the Application layer free from SignalR |
| `SignalRBroadcastBehaviour<TRequest,TResponse>` | `ScrambleCoin.Application.Behaviours` | MediatR pipeline behaviour — broadcasts `BoardStateUpdated` after every `IGameStateChangingCommand` |
| `BroadcastPhaseChangedHandler` | `ScrambleCoin.Web.Notifications` | MediatR notification handler — broadcasts `PhaseChanged` on `TurnPhaseChangedNotification` |
| `BroadcastGameEndedOnFinishedHandler` | `ScrambleCoin.Web.Notifications` | MediatR notification handler — broadcasts `GameEnded` on `GameFinished` |

---

## Hub URL & registration

**Hub endpoint:** `/hubs/game`

Registered in `Program.cs`:

```csharp
builder.Services.AddSignalR();
builder.Services.AddScoped<IGameBroadcaster, GameBroadcaster>();
// ...
app.MapHub<GameHub>("/hubs/game");
```

---

## Client-callable methods

These are methods a client can `invoke` on the hub.

### `JoinGame(string gameId)`

Adds the caller to the SignalR group `game-{gameId}`. All subsequent push events for that game are delivered to the caller.

| Parameter | Type | Description |
|-----------|------|-------------|
| `gameId` | `string` | The game to spectate — must be a valid GUID string |

> Call this immediately after the connection is established, and again after a reconnect.

---

### `LeaveGame(string gameId)`

Removes the caller from the group `game-{gameId}`. The caller no longer receives events for that game.

| Parameter | Type | Description |
|-----------|------|-------------|
| `gameId` | `string` | The game to stop spectating |

> The Blazor spectator page calls `LeaveGame` automatically when the component is disposed.

---

## Server-pushed events

These events are sent by the server to all clients in the `game-{gameId}` group. Register handlers **before** starting the connection.

### `BoardStateUpdated`

**Payload type:** `BoardStateDto`

**Triggered by:** every `IGameStateChangingCommand` that succeeds — `PlacePiece`, `ReplacePiece`, `SkipPlacement`, `MovePiece`, `SpawnCoins`, and villain actions.

This is the primary event. It carries the full board snapshot so clients can render the board without tracking incremental deltas.

> **Note for spectators:** `BoardStateDto.YourScore` and `BoardStateDto.OpponentScore` are from the perspective of Player One (the hub always queries the board as Player One). `YourPieces` = Player One's pieces, `OpponentPieces` = Player Two's pieces.

#### `BoardStateDto` shape

```json
{
  "turn": 2,
  "phase": "MovePhase",
  "yourScore": 4,
  "opponentScore": 1,
  "activePlayer": "a1b2c3d4-...",
  "board": {
    "tiles": [
      {
        "position": { "row": 0, "col": 0 },
        "isObstacle": false,
        "occupant": null,
        "fencedEdges": []
      },
      {
        "position": { "row": 0, "col": 3 },
        "isObstacle": false,
        "occupant": {
          "type": "coin",
          "coinType": "Gold",
          "value": 3,
          "pieceId": null,
          "name": null,
          "playerId": null
        },
        "fencedEdges": ["North"]
      }
    ]
  },
  "yourPieces": [
    {
      "pieceId": "f47ac10b-...",
      "name": "Mickey",
      "position": { "row": 3, "col": 4 },
      "movementType": "Orthogonal",
      "maxDistance": 3,
      "movesPerTurn": 1,
      "isOnBoard": true,
      "availableFromTurn": null
    }
  ],
  "opponentPieces": [ ... ],
  "availableCoins": [
    { "position": { "row": 0, "col": 3 }, "coinType": "Gold", "value": 3 }
  ],
  "isSoloMode": false,
  "villainId": null
}
```

#### `BoardStateDto` fields

| Field | Type | Description |
|-------|------|-------------|
| `turn` | `int` | Current turn (1–5); 0 before the game starts |
| `phase` | `string?` | `"CoinSpawn"`, `"PlacePhase"`, or `"MovePhase"`; `null` if not started |
| `yourScore` | `int` | Player One's current score |
| `opponentScore` | `int` | Player Two's current score |
| `activePlayer` | `string?` | Player ID of the player whose turn it is; `null` outside `MovePhase` |
| `board.tiles` | `TileDto[]` | All 64 tiles in row-major order |
| `yourPieces` | `PieceDto[]` | Player One's pieces |
| `opponentPieces` | `PieceDto[]` | Player Two's pieces |
| `availableCoins` | `CoinDto[]` | All coins currently on the board |
| `isSoloMode` | `bool` | `true` when the game is a solo-mode game (bot vs. villain/CPU), in which case Player Two **is** the villain. Spectator UIs use this to render Player Two's pieces in the distinct villain colour. Defaults to `false`. |
| `villainId` | `string?` | In solo mode, the villain slug controlling Player Two (e.g. `"elsa"`); `null` otherwise. Useful for spectator tooltips. |

> **Bot contract unchanged:** `isSoloMode` and `villainId` are appended to `BoardStateDto` with default values (`false` / `null`), so the bot-facing `GET /api/games/{gameId}/state` response is unaffected. Bots can safely ignore both fields.

#### `TileDto` fields

| Field | Type | Description |
|-------|------|-------------|
| `position.row` | `int` | Row index (0–7) |
| `position.col` | `int` | Column index (0–7) |
| `isObstacle` | `bool` | `true` when the tile is a Rock or Lake (impassable) |
| `occupant` | `TileOccupantDto?` | Current occupant, or `null` if empty |
| `fencedEdges` | `string[]` | Directions blocked by a fence: `"North"`, `"South"`, `"East"`, `"West"` |

#### `TileOccupantDto` fields

Discriminated by `type`:

| `type` | Active fields | Description |
|--------|--------------|-------------|
| `"coin"` | `coinType`, `value` | A coin on this tile |
| `"piece"` | `pieceId`, `name`, `playerId` | A piece on this tile |

#### `PieceDto` fields

| Field | Type | Description |
|-------|------|-------------|
| `pieceId` | `Guid` | Unique piece identifier |
| `name` | `string` | Piece display name (e.g. `"Mickey"`) |
| `position` | `PositionDto?` | Current board position; `null` if not yet placed |
| `movementType` | `string` | `"Orthogonal"`, `"Diagonal"`, or `"AnyDirection"` |
| `maxDistance` | `int` | Maximum tiles per move |
| `movesPerTurn` | `int` | Number of move actions per turn |
| `isOnBoard` | `bool` | `true` when the piece has been placed |
| `availableFromTurn` | `int?` | Earliest turn (1-based) at which this piece may be placed; `null` means no restriction. See [Pieces — Turn-availability conditions](Pieces#turn-availability-conditions) |

#### `CoinDto` fields

| Field | Type | Description |
|-------|------|-------------|
| `position` | `PositionDto` | Tile the coin occupies |
| `coinType` | `string` | `"Silver"` (1 pt) or `"Gold"` (3 pts) |
| `value` | `int` | Point value |

---

### `PhaseChanged`

**Triggered by:** `TurnPhaseChangedNotification` domain event — fired when the game advances from one phase to the next (e.g. `CoinSpawn` → `PlacePhase`, `PlacePhase` → `MovePhase`, `MovePhase` → next turn's `CoinSpawn`).

**Payload shape:**

```json
{
  "gameId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "turn": 2,
  "previousPhase": "PlacePhase",
  "newPhase": "MovePhase"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `gameId` | `Guid` | The game that transitioned |
| `turn` | `int` | Turn number at the time of transition |
| `previousPhase` | `string?` | Phase before the transition; `null` at game start |
| `newPhase` | `string?` | Phase after the transition; `null` when the game ends |

> A `BoardStateUpdated` event is also pushed at the same time, so clients that only render the board can ignore `PhaseChanged`.

---

### `GameEnded`

**Triggered by:** `GameFinished` domain event — fired once when the game reaches `Finished` status.

**Payload shape:**

```json
{
  "gameId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "playerOneScore": 12,
  "playerTwoScore": 9,
  "winnerId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "isDraw": false
}
```

| Field | Type | Description |
|-------|------|-------------|
| `gameId` | `Guid` | The finished game |
| `playerOneScore` | `int` | Final score for Player One |
| `playerTwoScore` | `int` | Final score for Player Two |
| `winnerId` | `Guid?` | Player ID of the winner; `null` when `isDraw` is `true` |
| `isDraw` | `bool` | `true` when both scores are equal |

---

## Spectator page

**URL:** `/spectate/{gameId}`

> **Updated:** issue #107 — pieces are now colour-coded by owner so spectators can tell players (and the villain) apart.

The Blazor Server page at this URL connects to the hub automatically on load. It renders:

- An **8×8 board grid** with colour-coded tiles:
  - ⬛ Obstacle (Rock / Lake)
  - 🪙 Gold coin (+3 pts)
  - 🥈 Silver coin (+1 pt)
  - ♟ Player piece (with truncated name)
- A **status bar** showing current turn (of 5), phase, active player, and both scores
- A **game-over banner** when `GameEnded` fires, showing winner and final scores
- A **connection indicator** (Connected / Reconnecting… / Disconnected) with colour coding
- A **last update timestamp** (millisecond precision)
- A **mode-aware legend** identifying every tile and piece colour

The page uses `withAutomaticReconnect()` and re-joins the game group on every successful reconnect, so it self-heals from temporary network interruptions.

### Piece colours

Pieces are rendered as radial-gradient bubbles by `GameBoard.razor` (`ScrambleCoin.Web.Shared`). The colour is chosen per piece by owner — and, in solo mode, Player Two is treated as the villain:

```csharp
var pieceClass = isP1 ? "piece-p1" : (IsSoloMode ? "piece-villain" : "piece-p2");
```

| Owner | CSS class | Gradient | Legend swatch | When |
|-------|-----------|----------|---------------|------|
| Player 1 | `.piece-p1` | `#1e88e5` → `#0d47a1` (blue) | `#0d47a1` | Always |
| Player 2 (bot) | `.piece-p2` | `#e53935` → `#b71c1c` (red) | `#b71c1c` | Bot-vs-bot games |
| Villain / CPU | `.piece-villain` | `#7e57c2` → `#4527a0` (purple) | `#4527a0` | Solo mode (`IsSoloMode == true`) |

Gradients are saturated mid-tones with white emoji/text, chosen to stay legible on the dark board in both light and dark MudBlazor themes. `Spectate.razor` passes `IsSoloMode="_boardState?.IsSoloMode ?? false"` down to `GameBoard`.

### Mode-aware legend

The on-page legend's second piece entry adapts to the game mode:

| Mode | Player 1 entry | Second entry |
|------|---------------|--------------|
| Bot-vs-bot | "P1 Piece" (blue `#0d47a1`) | "P2 Piece" (red `#b71c1c`) |
| Solo | "P1 Piece" (blue `#0d47a1`) | "Villain (CPU)" (purple `#4527a0`) |

The mode is taken from `BoardStateDto.IsSoloMode`, which `GetSpectatorBoardStateQueryHandler` populates from `Game.GameMode == GameMode.Solo`. `VillainId` carries the villain slug for tooltips.

---

## Connecting from a bot or custom client

Bots are **not required** to use SignalR — they can continue polling `GET /api/games/{gameId}/state`. SignalR is provided primarily for human spectators and dashboards. That said, a bot may optionally subscribe to receive board pushes instead of polling.

### JavaScript / TypeScript example

```javascript
import * as signalR from "@microsoft/signalr";

const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/game")
    .withAutomaticReconnect()
    .build();

connection.on("BoardStateUpdated", (boardState) => {
    console.log("Turn:", boardState.turn, "Phase:", boardState.phase);
    renderBoard(boardState);
});

connection.on("PhaseChanged", (e) => {
    console.log(`Phase: ${e.previousPhase} → ${e.newPhase} (turn ${e.turn})`);
});

connection.on("GameEnded", (e) => {
    console.log(e.isDraw ? "Draw!" : `Winner: ${e.winnerId}`);
    console.log(`P1: ${e.playerOneScore} pts — P2: ${e.playerTwoScore} pts`);
});

connection.onreconnected(async () => {
    // Re-join the group after reconnect
    await connection.invoke("JoinGame", gameId);
});

await connection.start();
await connection.invoke("JoinGame", gameId);  // gameId is a GUID string
```

### C# / .NET example

```csharp
using Microsoft.AspNetCore.SignalR.Client;

var connection = new HubConnectionBuilder()
    .WithUrl("https://<server>/hubs/game")
    .WithAutomaticReconnect()
    .Build();

connection.On<BoardStateDto>("BoardStateUpdated", board =>
{
    Console.WriteLine($"Turn {board.Turn} | Phase: {board.Phase}");
});

connection.On<GameEndedPayload>("GameEnded", payload =>
{
    Console.WriteLine(payload.IsDraw ? "Draw!" : $"Winner: {payload.WinnerId}");
});

connection.Reconnected += async _ =>
{
    await connection.InvokeAsync("JoinGame", gameId);
};

await connection.StartAsync();
await connection.InvokeAsync("JoinGame", gameId.ToString());
```

---

## Invariants & rules

- Broadcast failures are **always swallowed** — a SignalR push error never causes a game command to fail. Spectators may miss a single update, but the game state is unaffected.
- `BoardStateUpdated` delivers the **full board snapshot** every time, not a diff. Clients should replace their local state entirely on each event.
- `IGameBroadcaster` lives in `Application.Abstractions` and has no SignalR reference. Only the Web layer implementation (`GameBroadcaster`) depends on `IHubContext<GameHub>`.
- The spectator board view always uses **Player One's perspective** (`YourPieces` = P1, `OpponentPieces` = P2).
- Anyone can connect to the hub — no authentication is required to spectate.
- A client that misses events while disconnected will receive the full current board state after it reconnects and re-invokes `JoinGame`, because `BoardStateUpdated` carries complete state.

---

## Related pages

- [Bot API](Bot-API) — REST endpoints for game session management, state polling, and move submission
- [Game Rules](Game-Rules) — `Game` aggregate, turn phases, domain events
- [Architecture](Architecture) — solution layers and project references
