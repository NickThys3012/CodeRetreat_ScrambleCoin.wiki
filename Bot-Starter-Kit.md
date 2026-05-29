# Bot Starter Kit (C#)

> **Last updated:** issue #55 — Bot starter kit — C# example bot that plays a full game

## Overview

`samples/ScrambleCoin.StarterBot/` is a self-contained C# 9 console application that plays a complete Scramblecoin game against the API server. It handles every part of the bot protocol — queuing, waiting for a match, polling board state, submitting placements and moves, and printing the final score — so that CodeRetreat participants can focus entirely on strategy.

The starter bot is intentionally simple: it places each piece on the first free border/corner tile it finds, then steps each piece one tile toward the nearest coin (Euclidean distance). The strategy logic is isolated behind a single `IStrategy` interface, making it straightforward to swap in a custom implementation without touching any plumbing.

Only the .NET 9 SDK and the standard library are required — no third-party NuGet packages beyond `System.Text.Json` (included in-box).

---

## Prerequisites

| Requirement | Minimum version | Download |
|---|---|---|
| .NET SDK | **9.0** | https://dotnet.microsoft.com/download/dotnet/9.0 |
| ScrambleCoin API server | running locally or accessible | `dotnet run --project src/ScrambleCoin.Web` |

---

## Quick Start

```bash
# 1. Move into the starter bot project
cd samples/ScrambleCoin.StarterBot

# 2. (First time) restore dependencies
dotnet restore

# 3. Build to verify everything compiles
dotnet build

# 4. Set the server URL and run
BASE_URL=http://localhost:5000 dotnet run
```

The bot prints a header banner, joins the matchmaking queue, and begins playing when matched.

---

## Configuration

All settings are passed as **environment variables**. Copy `.env.example` to `.env` and edit it, then load it before running.

```bash
cp .env.example .env
# Edit .env, then:
export $(cat .env | xargs) && dotnet run
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `BASE_URL` | **Yes** | `http://localhost:5000` | Base URL of the ScrambleCoin API server (no trailing slash) |
| `BOT_NAME` | No | `StarterBot` | Display name shown in console output only |
| `BOT_TOKEN` | No | _(auto-generated UUID)_ | Stable identity token sent as `X-Bot-Token` before a game token is assigned. Set this to maintain a persistent bot identity across restarts and avoid duplicate-queue rejections. Generate once with `uuidgen` (macOS/Linux) or `[guid]::NewGuid()` (PowerShell). |
| `GAME_ID` | No | _(not set)_ | Join a specific pre-created game instead of using matchmaking. Leave unset to use the queue. |

**Windows PowerShell alternative:**

```powershell
$env:BASE_URL = "http://localhost:5000"
$env:BOT_NAME = "MyBot"
dotnet run
```

**Join a specific game (admin pre-created):**

```bash
BASE_URL=http://localhost:5000 GAME_ID=<uuid> dotnet run
```

---

## How It Works

The bot runs a single-game loop. Here is the complete flow from startup to game end:

```
Program.cs
  │
  ├─ 1. Read BASE_URL / BOT_NAME / BOT_TOKEN / GAME_ID from environment
  ├─ 2. Create BotClient (HttpClient wrapper) and set bot identity token
  ├─ 3. Register Ctrl+C → CancellationTokenSource for graceful shutdown
  │
  ├─ Join phase
  │   ├─ If GAME_ID is set → POST /api/games/{id}/join  (direct join)
  │   └─ Otherwise          → POST /api/games/queue     (matchmaking)
  │       ├─ 200 OK  → matched immediately; receive gameId + playerId + token
  │       └─ 202 Acc → receive queueId; poll GET /api/games/queue/{queueId}
  │                     every 2 s until status = "matched" or "timed_out"
  │
  ├─ Replace bot identity token with the game-specific token from the join response
  │
  └─ GameLoop.RunAsync(gameId, playerId)
      │  (polls GET /api/games/{gameId}/state every 1 second)
      │
      ├─ Phase = null, Turn = 0  → waiting for game to start; keep polling
      ├─ Phase = "CoinSpawn"     → server places coins; keep polling
      ├─ Phase = "PlacePhase"    → HandlePlacePhaseAsync
      │     For each piece not yet on the board (and not placed this turn):
      │       IStrategy.DecidePlacement(state, piece)
      │         → Place(pieceId, position) → POST /api/games/{id}/place
      │         → Skip()                  → POST /api/games/{id}/place  { action: "skip" }
      │       Only ONE placement is submitted per round; break after first success.
      ├─ Phase = "MovePhase"     → HandleMovePhaseAsync
      │     Wait until state.ActivePlayer == playerId (opponent moves first)
      │     For the first on-board piece not yet moved this turn:
      │       IStrategy.DecideMove(state, piece)
      │         → MoveDecision(pieceId, segments)
      │         → POST /api/games/{id}/move
      │       Re-poll after each move; repeat until all pieces moved.
      └─ Phase = null, Turn > 0  → game ended
            Retry GET /api/games/{id}/result up to 5 times (1 s apart)
            Print outcome (WIN / DRAW / LOSS) and final scores; exit.
```

### Phase reference

| `phase` value | What the bot does |
|---|---|
| `null` + Turn 0 | Waiting for game to start — keep polling |
| `"CoinSpawn"` | Server-side coin spawning — keep polling |
| `"PlacePhase"` | Submit one placement (or skip) per round |
| `"MovePhase"` | Submit one move per on-board piece, only when `activePlayer` matches your player ID |
| `null` + Turn > 0 | Game has ended — fetch result and exit |

---

## Customising the Strategy

All decision-making lives in two files:

- **`IStrategy.cs`** — the interface; do not change the signature.
- **`GreedyStrategy.cs`** — the default implementation; replace or extend it.

### `IStrategy` interface

```csharp
public interface IStrategy
{
    /// Called once per unplaced piece during PlacePhase.
    PlacementDecision DecidePlacement(BoardState state, PieceState piece);

    /// Called once per on-board piece during MovePhase when it is your turn.
    MoveDecision DecideMove(BoardState state, PieceState piece);
}
```

### Implementing your own strategy

1. Create a new class in the project:

```csharp
public sealed class MyStrategy : IStrategy
{
    public PlacementDecision DecidePlacement(BoardState state, PieceState piece)
    {
        // Example: place on the tile with the most adjacent coins
        var bestTile = FindBestPlacementTile(state, piece);
        return bestTile is not null
            ? new PlacementDecision.Place(piece.PieceId, bestTile)
            : new PlacementDecision.Skip();
    }

    public MoveDecision DecideMove(BoardState state, PieceState piece)
    {
        // piece.MovesPerTurn tells you how many segments to return.
        // Each segment is a list of positions the piece steps through.
        // An empty segment [] means "stay still for this action".
        var segments = BuildSegments(state, piece);
        return new MoveDecision(piece.PieceId, segments);
    }
}
```

2. Swap the strategy in `Program.cs` (one line change):

```csharp
// Before:
var strategy = new GreedyStrategy();

// After:
var strategy = new MyStrategy();
```

The `BotClient` and `GameLoop` are unchanged — they handle all HTTP communication.

### What `BoardState` gives you

| Property | Type | Description |
|---|---|---|
| `Turn` | `int` | Current turn (1–5) |
| `Phase` | `string?` | `"CoinSpawn"`, `"PlacePhase"`, `"MovePhase"`, or `null` |
| `YourScore` | `int` | Your cumulative coin score |
| `OpponentScore` | `int` | Opponent's cumulative coin score |
| `Board.Tiles` | `List<TileState>` | Every tile: position, obstacle flag, fenced edges, occupant |
| `YourPieces` | `List<PieceState>` | Your pieces with name, position, movement type, `MaxDistance`, `MovesPerTurn`, `IsOnBoard` |
| `OpponentPieces` | `List<PieceState>` | Opponent pieces (same schema) |
| `AvailableCoins` | `List<CoinState>` | All coins on the board with position, `CoinType` (`"silver"`/`"gold"`), and `Value` (1/3) |
| `ActivePlayer` | `string?` | Player ID of the bot whose turn it is during MovePhase |

### What `PieceState` gives you

| Property | Type | Description |
|---|---|---|
| `PieceId` | `Guid` | Unique identifier; pass this in placement/move requests |
| `Name` | `string` | Figurine name (e.g. `"Mickey"`, `"Goofy"`) |
| `Position` | `Position?` | Current `(Row, Col)` on the 8×8 grid; `null` when not on board |
| `MovementType` | `string` | `"Orthogonal"`, `"Diagonal"`, `"AnyDirection"`, `"Jump"`, `"Charge"`, `"Ethereal"` |
| `MaxDistance` | `int` | Maximum tiles the piece can travel in one segment |
| `MovesPerTurn` | `int` | Number of segments to submit per move — must match `segments.Count` |
| `IsOnBoard` | `bool` | `true` when the piece is on the board and should be moved |

### `PlacementDecision` and `MoveDecision`

```csharp
// Place a piece at a specific tile
new PlacementDecision.Place(piece.PieceId, new Position(row, col));

// Skip placement this turn (no piece placed)
new PlacementDecision.Skip();

// Move a piece — one segment per MovesPerTurn
// Each segment lists intermediate + destination positions (not the start position)
// An empty segment means "don't move for this action"
new MoveDecision(piece.PieceId, new[]
{
    new[] { new Position(2, 3) },           // segment 1: step to (2,3)
    new[] { new Position(2, 4) },           // segment 2: step to (2,4)  (for MovesPerTurn = 2)
});
```

### What `GreedyStrategy` does (default)

**PlacePhase:**
- Looks up the piece's entry-point type (`Borders`, `Corners`, `Anywhere`) from a hard-coded map.
- Iterates candidate tiles in preference order (corners first for `Corners` pieces, non-corner borders for `Borders` pieces, all tiles for `Anywhere` pieces).
- Places the piece on the first free tile (no obstacle, no other piece, no coin occupying the tile).
- Skips if no valid tile is found.

**MovePhase:**
- For each movement segment (`MovesPerTurn` times), finds the nearest coin by Euclidean distance.
- Generates orthogonal, diagonal, or all-direction neighbours (one step) depending on `MovementType`.
- Filters out out-of-bounds and blocked positions.
- Picks the neighbouring tile closest to the target coin.
- Submits an empty segment if no valid step exists or there are no coins left.

> ⚠️ The greedy strategy does **not** implement multi-tile movement per segment (e.g. a Mickey with `MaxDistance = 3` only ever moves 1 tile per segment). Implementing multi-tile paths is one of the first improvements to make.

---

## Project Structure

```
samples/ScrambleCoin.StarterBot/
├── Program.cs           Entry point — reads env vars, sets up bot identity,
│                        joins via queue or direct GAME_ID, runs the game loop
├── BotClient.cs         HttpClient wrapper for all API calls; sets X-Bot-Token
│                        header; prints clear messages for 400/403/409 errors
├── IStrategy.cs         Strategy interface — implement this to change bot decisions
├── GreedyStrategy.cs    Default strategy: border placement + greedy coin-chasing
├── GameLoop.cs          Polls /state every second; delegates to IStrategy;
│                        submits placements and moves; handles matchmaking
├── Models/
│   ├── ApiModels.cs     All DTOs: BoardState, PieceState, TileState, CoinState,
│   │                    Position, GameResult, JoinResponse, QueueResponse,
│   │                    QueuePollResponse, PlacementResponse, MoveResponse
│   └── Decisions.cs     PlacementDecision (Place | Skip) and MoveDecision records
├── .env.example         Template for environment variable configuration
├── README.md            In-repo quick-start guide and full API contract reference
└── ScrambleCoin.StarterBot.csproj   Net9.0 console project; no third-party deps
```

| File | When to edit |
|---|---|
| `GreedyStrategy.cs` | Replace with your strategy logic |
| `IStrategy.cs` | Read the interface contract; do not change it |
| `Program.cs` | Change the default lineup (`lineup` array) or swap the `IStrategy` implementation |
| `BotClient.cs` | Rarely — only if the API contract changes |
| `GameLoop.cs` | Rarely — only if you need to change polling intervals or phase handling |
| `Models/ApiModels.cs` | Rarely — add fields if the server adds new properties to responses |

---

## Running Against Another Bot (Two-Terminal Setup)

To test 1v1 matchmaking locally, run two instances of the starter bot simultaneously. They will queue and be matched against each other.

**Terminal 1:**
```bash
cd samples/ScrambleCoin.StarterBot
BASE_URL=http://localhost:5000 BOT_NAME=BotAlpha dotnet run
```

**Terminal 2:**
```bash
cd samples/ScrambleCoin.StarterBot
BASE_URL=http://localhost:5000 BOT_NAME=BotBeta dotnet run
```

Both bots call `POST /api/games/queue`. The first one receives `202 Accepted` and polls for a match; as soon as the second bot enqueues the server matches them and both receive their `gameId`, `playerId`, and `token`.

**Tip:** Assign a stable `BOT_TOKEN` to each instance so the server can detect re-queuing across restarts:

```bash
# Terminal 1
BASE_URL=http://localhost:5000 BOT_NAME=BotAlpha BOT_TOKEN=<uuid-1> dotnet run

# Terminal 2
BASE_URL=http://localhost:5000 BOT_NAME=BotBeta BOT_TOKEN=<uuid-2> dotnet run
```

**Expected console output (each bot):**

```
╔══════════════════════════════════════════════════════════╗
║  ScrambleCoin StarterBot — BotAlpha                      ║
╚══════════════════════════════════════════════════════════╝
Server:   http://localhost:5000
Lineup:   Mickey, Minnie, Donald, Goofy, Scrooge
BotToken: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx (from BOT_TOKEN)

Joining matchmaking queue…
Waiting in queue (QueueId: …)…
  Queue status: matched
Matched! GameId: …
Bot token set. Ready to play.

[Turn 1] Phase: CoinSpawn | Score: 0 vs 0
  CoinSpawn — waiting for coins to be placed…

[Turn 1] Phase: PlacePhase | Score: 0 vs 0
  Placing piece: Mickey (…)
  → Placing Mickey at (0,1)
  ✓ Placement submitted. Phase after: MovePhase

[Turn 1] Phase: MovePhase | Score: 0 vs 0
  Moving piece: Mickey at (0,1) (…)
    Mickey at (0,1) → nearest coin at (3,4)
  ✓ Move submitted. Phase after: MovePhase | Score: 1 vs 0
…

══════════════════════════════════════════════════════════
GAME OVER
Result:     WIN 🎉
Your score: 12
Opponent:   9
Game ID:    xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
══════════════════════════════════════════════════════════
```

---

## Error Handling Reference

`BotClient` returns `null` on all recoverable API errors and prints a clear message. `GameLoop` catches `HttpRequestException` (server unreachable) and retries after 3 seconds.

| HTTP status | When it occurs | What the bot does |
|---|---|---|
| `400 Bad Request` | Invalid lineup, bad position, wrong number of segments, wrong phase | Prints `[API ERROR]` with the response body; returns `null`; loop continues |
| `403 Forbidden` | Missing or incorrect `X-Bot-Token` | Same as 400 |
| `404 Not Found` | Wrong game ID or queue ID | Same as 400 |
| `409 Conflict` | Already queued; already acted this turn; game full; queue timed out | Queue timeout: `GameLoop` exits matchmaking and returns `null` (restart to re-queue). In-game 409: same as 400. |
| Connection error | Server not running | Retries every 3 seconds with message `[ERROR] Connection failed: …` |

---

## Related Pages

- [Bot API](Bot-API) — full REST endpoint reference (create game, join, queue, state, place, move, result)
- [Matchmaking](Matchmaking) — queue lifecycle, conflict detection, timeout behaviour
- [Game Rules](Game-Rules) — turn structure, phase sequence, scoring
- [Pieces](Pieces) — entry-point types, movement types, piece catalogue
