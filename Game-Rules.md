# Game Rules

> **Last updated:** issue #7 — Game aggregate (PR #28)

## Overview

The `Game` aggregate is the top-level consistency boundary for a single Scramblecoin match. It owns the `Board`, both player identifiers, their `Lineup`s, per-player scores, a pieces-on-board counter, a turn counter (1–5), and the current lifecycle status and phase. All game-level invariants are enforced here, and significant state transitions raise `IDomainEvent`s for the application layer to dispatch.

## Key Concepts

| Term | Definition |
|------|-----------|
| **Aggregate root** | `Game` is the single entry point for all game mutations |
| **Turn** | One complete cycle: coin spawn → optional piece placement → all pieces move |
| **Phase** | A string describing the active step within the current turn (e.g. `"PlayerOneAction"`) |
| **Domain event** | An immutable record raised by the aggregate; dispatched by the infrastructure layer after commit |
| **Lineup** | A player's pre-selected set of 5 pieces, submitted before the game starts |

---

## Public API Reference

### `GameStatus`

**Namespace:** `ScrambleCoin.Domain.Enums`

Represents the lifecycle state of a `Game`.

| Value | Description |
|-------|-------------|
| `WaitingForBots` | Game lobby is open; waiting for both bots to register and submit lineups |
| `InProgress` | Both lineups are set and turns are actively being played |
| `Finished` | All 5 turns have been completed and a winner (or draw) has been determined |

---

### `IDomainEvent`

**Namespace:** `ScrambleCoin.Domain.Events`

Marker interface implemented by all domain events raised by aggregate roots. Events are collected inside the aggregate and are **not** dispatched directly — the infrastructure layer reads `DomainEvents` and dispatches them after the unit of work commits.

```csharp
public interface IDomainEvent;
```

---

### `GameStarted`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised by `Game.Start()` when the game transitions from `WaitingForBots` to `InProgress`.

```csharp
public sealed record GameStarted(
    Guid GameId,
    Guid PlayerOne,
    Guid PlayerTwo,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game that started |
| `PlayerOne` | `Guid` | Identifier of player one |
| `PlayerTwo` | `Guid` | Identifier of player two |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp when the event was raised |

---

### `GameEnded`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised by `Game.End()` when the game transitions to `Finished`.

```csharp
public sealed record GameEnded(
    Guid GameId,
    int PlayerOneScore,
    int PlayerTwoScore,
    Guid? WinnerId,
    bool IsDraw,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game that ended |
| `PlayerOneScore` | `int` | Final score of player one |
| `PlayerTwoScore` | `int` | Final score of player two |
| `WinnerId` | `Guid?` | Identifier of the winning player; `null` when `IsDraw` is `true` |
| `IsDraw` | `bool` | `true` when both players share the same final score |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp when the event was raised |

---

### `Game`

**Namespace:** `ScrambleCoin.Domain.Entities`

The game aggregate root. `sealed` — cannot be subclassed.

#### Constructors

```csharp
// Primary constructor — explicit ID
public Game(Guid id, Guid playerOne, Guid playerTwo, Board board)

// Convenience constructor — generates a new Guid for Id
public Game(Guid playerOne, Guid playerTwo, Board board)
```

Both constructors throw `DomainException` when:
- `playerOne == playerTwo`
- `board` is `null`

The game is created with `Status = WaitingForBots`, `TurnNumber = 0`, and `CurrentPhase = "WaitingForLineups"`.

#### Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `TotalTurns` | `5` | Total number of turns in a game |
| `MaxPiecesOnBoard` | `3` | Maximum pieces a player may have on the board at any time |

#### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `Guid` | Unique game identifier |
| `PlayerOne` | `Guid` | Identifier of player one |
| `PlayerTwo` | `Guid` | Identifier of player two |
| `Board` | `Board` | The game board |
| `LineupPlayerOne` | `Lineup?` | Player one's lineup; `null` until `SetLineup` is called |
| `LineupPlayerTwo` | `Lineup?` | Player two's lineup; `null` until `SetLineup` is called |
| `Scores` | `IReadOnlyDictionary<Guid, int>` | Per-player scores, keyed by player identifier |
| `TurnNumber` | `int` | Current turn number (1–5); `0` before the game starts |
| `Status` | `GameStatus` | Current lifecycle status |
| `CurrentPhase` | `string` | Active phase within the current turn (e.g. `"PlayerOneAction"`, `"Finished"`) |
| `PiecesOnBoard` | `IReadOnlyDictionary<Guid, int>` | Number of pieces each player currently has on the board |
| `DomainEvents` | `IReadOnlyList<IDomainEvent>` | Domain events raised since the aggregate was last loaded |

#### Methods

##### `SetLineup(Guid playerId, Lineup lineup) → void`

Stores the lineup for the given player. Only allowed while the game is in `WaitingForBots` state.

Throws `DomainException` when:
- The game is not in `WaitingForBots` state
- `lineup` is `null`
- The player's lineup has already been set
- `playerId` is not a participant of this game

---

##### `Start() → void`

Transitions `WaitingForBots` → `InProgress`. Sets `TurnNumber = 1` and `CurrentPhase = "PlayerOneAction"`. Raises `GameStarted`.

Throws `DomainException` when:
- The game is not in `WaitingForBots` state
- `LineupPlayerOne` has not been set
- `LineupPlayerTwo` has not been set

---

##### `AdvanceTurn() → void`

Advances to the next turn. If the current turn is the final turn (`TurnNumber >= TotalTurns`), calls `End()` automatically. Otherwise increments `TurnNumber` and resets `CurrentPhase = "PlayerOneAction"`.

Throws `DomainException` when:
- The game is not in `InProgress` state

---

##### `End() → void`

Transitions `InProgress` → `Finished`. Sets `CurrentPhase = "Finished"`. Determines winner by comparing scores; raises `GameEnded`.

Throws `DomainException` when:
- The game is not in `InProgress` state

---

##### `AddScore(Guid playerId, int points) → void`

Increments the player's score by `points`.

Throws `DomainException` when:
- The game is not `InProgress`
- `points` is negative
- `playerId` is not a participant

---

##### `AddPieceToBoard(Guid playerId) → void`

Records that the player has placed a piece on the board. Increments their `PiecesOnBoard` count.

Throws `DomainException` when:
- The game is not `InProgress`
- `playerId` is not a participant
- The player already has `MaxPiecesOnBoard` (3) pieces on the board

---

##### `RemovePieceFromBoard(Guid playerId) → void`

Records that one of the player's pieces has been removed from the board. Decrements their `PiecesOnBoard` count.

Throws `DomainException` when:
- The game is not `InProgress`
- `playerId` is not a participant
- The player has no pieces on the board to remove

---

##### `GetScore(Guid playerId) → int`

Returns the current score for the player.

Throws `DomainException` when `playerId` is not a participant.

---

##### `GetPiecesOnBoardCount(Guid playerId) → int`

Returns the number of pieces the player currently has on the board.

Throws `DomainException` when `playerId` is not a participant.

---

##### `ClearDomainEvents() → void`

Removes all collected domain events. The application layer calls this after events have been dispatched.

---

## Turn Flow

```
WaitingForBots
    │  SetLineup(playerOne, lineupA)
    │  SetLineup(playerTwo, lineupB)
    │  Start()                         ──► raises GameStarted
    ▼
InProgress  (TurnNumber = 1, CurrentPhase = "PlayerOneAction")
    │
    │  for each turn (1–5):
    │    1. Application layer: spawn coins, place pieces, move pieces
    │    2. AddScore() / AddPieceToBoard() / RemovePieceFromBoard()
    │    3. AdvanceTurn()
    │         ├─ if TurnNumber < 5 → TurnNumber++, CurrentPhase = "PlayerOneAction"
    │         └─ if TurnNumber == 5 → calls End()
    │
    │  End()                            ──► raises GameEnded
    ▼
Finished  (CurrentPhase = "Finished")
```

---

## Coin Spawn Schedule

> Coin spawning is a board-level concern (see [Board and Tiles](Board-and-Tiles)). The schedule below is derived from the game rules in `SCRAMBLECOIN_OVERVIEW.md`.

| Turn | Silver coins spawned | Gold coins spawned |
|------|---------------------|-------------------|
| 1 (game start) | 7–9 (shared pool) | — |
| 1–3 | Additional silver each turn | — |
| 4 | Silver | 2 per player |
| 5 | Silver | 2 for player; 1 for opponent (balance mechanic) |

---

## Invariants & Rules

- `PlayerOne` and `PlayerTwo` must be different identifiers; constructor throws otherwise.
- `Board` must not be `null`; constructor throws otherwise.
- `SetLineup` may only be called in `WaitingForBots` state; each player's lineup can only be set once.
- `Start()` requires both lineups to be set and the game to be in `WaitingForBots`.
- `AdvanceTurn()`, `End()`, `AddScore()`, `AddPieceToBoard()`, and `RemovePieceFromBoard()` all require `Status == InProgress`.
- A player may have **at most `MaxPiecesOnBoard` (3) pieces** on the board at any time.
- `AddScore` rejects negative point values.
- `AdvanceTurn()` automatically ends the game when called on the 5th turn — callers do not need to call `End()` explicitly.
- `End()` determines the winner by comparing final scores; equal scores produce a draw (`WinnerId = null`, `IsDraw = true`).
- `DomainEvents` must be cleared by the application layer (via `ClearDomainEvents()`) after dispatch.
- A game lasts exactly **5 turns**; the game ends after both players complete their 5th turn actions.
- Tied score = **Draw**; player with the higher score wins otherwise.

---

## Examples

```csharp
// Create a game (auto-generates Id)
var game = new Game(playerOneId, playerTwoId, board);

// Submit lineups
game.SetLineup(playerOneId, lineupA);
game.SetLineup(playerTwoId, lineupB);

// Start — raises GameStarted
game.Start();
// game.Status == GameStatus.InProgress
// game.TurnNumber == 1
// game.CurrentPhase == "PlayerOneAction"

// During the turn — track board pieces and score
game.AddPieceToBoard(playerOneId);
game.AddScore(playerOneId, 3);   // player collected a gold coin

// Advance turn (turns 1–4 just increment the counter)
game.AdvanceTurn();
// game.TurnNumber == 2

// On turn 5, AdvanceTurn() calls End() automatically — raises GameEnded
// (Assumes we've already incremented to TurnNumber 5 via earlier AdvanceTurn calls)
game.AdvanceTurn();
// game.Status == GameStatus.Finished
// game.CurrentPhase == "Finished"

// Dispatch events, then clear
foreach (var evt in game.DomainEvents)
    dispatcher.Dispatch(evt);
game.ClearDomainEvents();

// Read the outcome from the GameEnded event
var ended = (GameEnded)game.DomainEvents[0]; // before clearing
Console.WriteLine(ended.IsDraw ? "Draw!" : $"Winner: {ended.WinnerId}");
```

---

## Related Pages

- [Domain Model](Domain-Model)
- [Board and Tiles](Board-and-Tiles)
- [Pieces](Pieces)
