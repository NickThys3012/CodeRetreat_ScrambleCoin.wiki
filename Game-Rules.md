# Game Rules

> **Last updated:** issue #8 — Turn structure & phase enforcement

## Overview

The `Game` aggregate is the top-level consistency boundary for a single Scramblecoin match. It owns the `Board`, both player identifiers, their `Lineup`s, per-player scores, a pieces-on-board counter, a turn counter (1–5), and the current lifecycle status and phase. All game-level invariants are enforced here, and significant state transitions raise `IDomainEvent`s for the application layer to dispatch.

Each of the 5 turns is divided into three mandatory phases — `CoinSpawn → PlacePhase → MovePhase` — enforced by the aggregate. Actions attempted in the wrong phase throw a `DomainException`.

## Key Concepts

| Term | Definition |
|------|-----------|
| **Aggregate root** | `Game` is the single entry point for all game mutations |
| **Turn** | One complete 3-phase cycle: `CoinSpawn → PlacePhase → MovePhase`; there are exactly 5 turns |
| **Phase** | The active step within the current turn, represented by the `TurnPhase` enum |
| **Phase guard** | A method that throws `DomainException` when called in the wrong phase (e.g. `EnsureInPlacePhase`) |
| **Domain event** | An immutable record raised by the aggregate; dispatched by the infrastructure layer after commit |
| **Lineup** | A player's pre-selected set of 5 pieces, submitted before the game starts |

---

## Public API Reference

### `TurnPhase`

**Namespace:** `ScrambleCoin.Domain.Enums`

Represents the three sequential phases that make up a single turn. Every turn must progress through all three values in order.

| Value | Order | Description |
|-------|-------|-------------|
| `CoinSpawn` | 1st | Coins are spawned onto the board. Only coin-spawn operations are valid here. |
| `PlacePhase` | 2nd | Players may place or replace a piece. Placement is **optional for players** but the phase itself is mandatory. |
| `MovePhase` | 3rd | Players move their pieces. After this phase, the turn counter increments (or the game ends after turn 5). |

---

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

### `TurnPhaseAdvanced`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised by `Game.AdvancePhase()` on every phase transition — including the final transition at the end of turn 5, where `NewPhase` is `null` and `End()` is called immediately after.

```csharp
public sealed record TurnPhaseAdvanced(
    Guid GameId,
    int TurnNumber,
    TurnPhase PreviousPhase,
    TurnPhase? NewPhase,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game in which the phase advanced |
| `TurnNumber` | `int` | The turn (1–5) during which the transition occurred |
| `PreviousPhase` | `TurnPhase` | The phase that just ended |
| `NewPhase` | `TurnPhase?` | The phase now active; `null` when the final `MovePhase` of turn 5 completes and the game is ending |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp when the event was raised |

> **Note:** When `NewPhase` is `null`, the subsequent `GameEnded` event is also present in `DomainEvents` because `End()` is called in the same `AdvancePhase()` invocation.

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

The game is created with `Status = WaitingForBots`, `TurnNumber = 0`, and `CurrentPhase = null`.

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
| `CurrentTurnNumber` | `int` | Alias for `TurnNumber`; provided for phase-based naming consistency |
| `Status` | `GameStatus` | Current lifecycle status |
| `CurrentPhase` | `TurnPhase?` | Active phase within the current turn; `null` when the game has not yet started or has already finished |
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

Transitions `WaitingForBots` → `InProgress`. Sets `TurnNumber = 1` and `CurrentPhase = TurnPhase.CoinSpawn`. Raises `GameStarted`.

Throws `DomainException` when:
- The game is not in `WaitingForBots` state
- `LineupPlayerOne` has not been set
- `LineupPlayerTwo` has not been set

---

##### `AdvancePhase() → void`

Advances the current phase following the mandatory sequence:
`CoinSpawn → PlacePhase → MovePhase`.

After `MovePhase`:
- If `TurnNumber < TotalTurns (5)` — increments `TurnNumber` and resets `CurrentPhase = TurnPhase.CoinSpawn`.
- If `TurnNumber == TotalTurns (5)` — raises `TurnPhaseAdvanced` (with `NewPhase = null`), then calls `End()` automatically.

A `TurnPhaseAdvanced` domain event is raised on **every** transition.

Throws `DomainException` when:
- The game is not in `InProgress` state

---

##### `AdvanceTurn() → void`

Asserts the game is in `MovePhase` (via `EnsureInMovePhase()`), then delegates to `AdvancePhase()`. This is a convenience wrapper — prefer calling `AdvancePhase()` directly when managing phase advancement explicitly.

Throws `DomainException` when:
- The game is not in `InProgress` state
- The current phase is not `MovePhase`

---

##### `EnsureInCoinSpawnPhase() → void`

Guards that the game is currently in `TurnPhase.CoinSpawn`. Call this at the start of any coin-spawn operation.

Throws `DomainException` when `CurrentPhase != CoinSpawn`.

---

##### `EnsureInPlacePhase() → void`

Guards that the game is currently in `TurnPhase.PlacePhase`. Call this at the start of any placement or piece-replacement operation.

Throws `DomainException` when `CurrentPhase != PlacePhase`.

---

##### `EnsureInMovePhase() → void`

Guards that the game is currently in `TurnPhase.MovePhase`. Call this at the start of any movement operation.

Throws `DomainException` when `CurrentPhase != MovePhase`.

---

##### `End() → void`

Transitions `InProgress` → `Finished`. Sets `CurrentPhase = null`. Determines the winner by comparing final scores; raises `GameEnded`.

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
WaitingForBots  (TurnNumber = 0, CurrentPhase = null)
    │  SetLineup(playerOne, lineupA)
    │  SetLineup(playerTwo, lineupB)
    │  Start()  ──► raises GameStarted
    ▼
InProgress  (TurnNumber = 1, CurrentPhase = CoinSpawn)
    │
    │  ┌──────────────── turns 1–5 ─────────────────────┐
    │  │                                                  │
    │  │  CoinSpawn phase                                 │
    │  │    EnsureInCoinSpawnPhase()   (called by infra)  │
    │  │    AdvancePhase()  ──► CoinSpawn→PlacePhase      │
    │  │                        raises TurnPhaseAdvanced   │
    │  │  PlacePhase phase                                │
    │  │    EnsureInPlacePhase()       (called by infra)  │
    │  │    AdvancePhase()  ──► PlacePhase→MovePhase      │
    │  │                        raises TurnPhaseAdvanced   │
    │  │  MovePhase phase                                 │
    │  │    EnsureInMovePhase()        (called by infra)  │
    │  │    AdvancePhase()             (or AdvanceTurn())  │
    │  │      ├─ if TurnNumber < 5 ──► TurnNumber++       │
    │  │      │                        CurrentPhase=CoinSpawn
    │  │      │                        raises TurnPhaseAdvanced
    │  │      └─ if TurnNumber == 5 ──► NewPhase=null     │
    │  │                                raises TurnPhaseAdvanced
    │  │                                calls End()        │
    │  └──────────────────────────────────────────────────┘
    │
    │  End()  ──► raises GameEnded
    ▼
Finished  (CurrentPhase = null)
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
- `AdvancePhase()`, `AdvanceTurn()`, `End()`, `AddScore()`, `AddPieceToBoard()`, and `RemovePieceFromBoard()` all require `Status == InProgress`.
- `CurrentPhase` is `null` before `Start()` is called and after `End()` is called.
- `CurrentTurnNumber` (alias: `TurnNumber`) is `0` before `Start()` and remains at its last value after `End()`.
- Every turn must complete all three phases in order (`CoinSpawn → PlacePhase → MovePhase`). Phase-guard methods throw `DomainException` if called out of sequence.
- A player may have **at most `MaxPiecesOnBoard` (3) pieces** on the board at any time.
- `AddScore` rejects negative point values.
- `AdvanceTurn()` requires the game to be in `MovePhase`; it delegates entirely to `AdvancePhase()`.
- `AdvancePhase()` called during `MovePhase` on turn 5 automatically calls `End()` — callers do not need to call `End()` explicitly.
- `TurnPhaseAdvanced` is raised **before** `GameEnded` when the game ends at the end of turn 5's `MovePhase`.
- `End()` determines the winner by comparing final scores; equal scores produce a draw (`WinnerId = null`, `IsDraw = true`).
- `DomainEvents` must be cleared by the application layer (via `ClearDomainEvents()`) after dispatch.
- A game lasts exactly **5 turns** of exactly **3 phases each**.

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
// game.Status       == GameStatus.InProgress
// game.TurnNumber   == 1
// game.CurrentPhase == TurnPhase.CoinSpawn

// ── CoinSpawn phase ──────────────────────────────────────────
game.EnsureInCoinSpawnPhase(); // no-op — we are in CoinSpawn
// ... infrastructure spawns coins on the board ...
game.AdvancePhase();           // CoinSpawn → PlacePhase
                               // raises TurnPhaseAdvanced (PreviousPhase=CoinSpawn, NewPhase=PlacePhase)

// ── PlacePhase ───────────────────────────────────────────────
game.EnsureInPlacePhase();     // no-op — we are in PlacePhase
game.AddPieceToBoard(playerOneId);
// ... infrastructure places the piece on the board ...
game.AdvancePhase();           // PlacePhase → MovePhase
                               // raises TurnPhaseAdvanced (PreviousPhase=PlacePhase, NewPhase=MovePhase)

// ── MovePhase ────────────────────────────────────────────────
game.EnsureInMovePhase();      // no-op — we are in MovePhase
game.AddScore(playerOneId, 3); // player collected a gold coin
// ... infrastructure moves pieces ...
game.AdvancePhase();           // MovePhase → CoinSpawn (turn 1 → turn 2)
                               // raises TurnPhaseAdvanced (PreviousPhase=MovePhase, NewPhase=CoinSpawn, TurnNumber=1)
// game.TurnNumber == 2

// ── Wrong-phase guard example ─────────────────────────────────
// game.CurrentPhase is now CoinSpawn (turn 2)
try
{
    game.EnsureInMovePhase(); // throws — we are in CoinSpawn, not MovePhase
}
catch (DomainException ex)
{
    Console.WriteLine(ex.Message);
    // "This action is only allowed during the MovePhase phase. Current phase: CoinSpawn."
}

// ── End of turn 5 ─────────────────────────────────────────────
// (Assume we've played through turns 2–4 and are now in turn 5 MovePhase)
game.AdvancePhase();
// Raises TurnPhaseAdvanced (PreviousPhase=MovePhase, NewPhase=null, TurnNumber=5)
// Then calls End(), which raises GameEnded
// game.Status       == GameStatus.Finished
// game.CurrentPhase == null

// Dispatch events, then clear
foreach (var evt in game.DomainEvents)
    dispatcher.Dispatch(evt);
game.ClearDomainEvents();
```

---

## Related Pages

- [Domain Model](Domain-Model)
- [Board and Tiles](Board-and-Tiles)
- [Pieces](Pieces)
