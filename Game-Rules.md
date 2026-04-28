# Game Rules

> **Last updated:** issue #7 — Game aggregate
>
> ⚠️ **Implementation status:** The `Game` aggregate (PR #28) is listed as merged but the source files (`Game.cs`, `GameStatus.cs`, domain events) are not yet present in the repository. This page documents the **planned API and rules** derived from the domain design and `SCRAMBLECOIN_OVERVIEW.md`. It will be updated once the implementation lands on `main`.

## Overview

The `Game` aggregate is the top-level consistency boundary for a single match. It coordinates two players, the `Board`, their `Lineup`s, and the turn sequence. The aggregate enforces all game-level invariants and raises `IDomainEvent`s when significant state changes occur.

## Key Concepts

| Term | Definition |
|------|-----------|
| **Aggregate** | The `Game` entity; the single point of entry for all game mutations |
| **Turn** | One complete cycle: coin spawn → optional piece placement → all pieces move |
| **Domain event** | An immutable record raised by the aggregate when an important transition occurs |
| **Forfeit** | A player disconnecting mid-game after lineup submission; results in a loss |

---

## Public API Reference

### `GameStatus`

**Namespace:** `ScrambleCoin.Domain.Enums`

The lifecycle state of a `Game`.

| Value | Description |
|-------|-------------|
| `WaitingForBots` | Game created; waiting for both players to submit their lineup |
| `InProgress` | Both lineups submitted; turns are being played |
| `Finished` | All 5 turns completed (or a forfeit occurred); no further mutations allowed |

---

### `IDomainEvent`

**Namespace:** `ScrambleCoin.Domain.Events`

Marker interface implemented by all domain events. Events are raised inside the aggregate and dispatched by the application layer after the aggregate is persisted.

---

### `GameStarted`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised when both players have submitted their lineups and the first turn begins.

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game that started |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp of the event |

---

### `GameEnded`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised when the game reaches `Finished` status (natural end or forfeit).

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game that ended |
| `WinnerId` | `Guid?` | Player who won; `null` on a draw |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp of the event |

---

### `Game`

**Namespace:** `ScrambleCoin.Domain.Entities`

The game aggregate. Controls the full lifecycle from setup to finish.

| Member | Type | Description |
|--------|------|-------------|
| `Id` | `Guid` | Unique game identifier |
| `Status` | `GameStatus` | Current lifecycle state |
| `Board` | `Board` | The 8×8 grid for this game |
| `CurrentTurn` | `int` | The turn number currently being played (1–5) |
| `DomainEvents` | `IReadOnlyList<IDomainEvent>` | Events raised since the last dispatch |
| `SubmitLineup(Guid playerId, Lineup lineup)` | `void` | Records a player's lineup. Throws `DomainException` if called after game has started or the lineup is for an unknown player |
| `Start()` | `void` | Transitions from `WaitingForBots` to `InProgress`; raises `GameStarted`. Throws `DomainException` if either player has not submitted a lineup |
| `AdvanceTurn()` | `void` | Moves to the next turn. Throws `DomainException` if the game is not `InProgress` |
| `End()` | `void` | Transitions to `Finished`; raises `GameEnded`. Throws `DomainException` if the game is not `InProgress` |
| `Forfeit(Guid playerId)` | `void` | Ends the game immediately with the other player as winner; raises `GameEnded` |

---

## Turn Flow

```
WaitingForBots
    │  SubmitLineup(playerA)
    │  SubmitLineup(playerB)
    │  Start()
    ▼
InProgress
    │  for turn = 1 to 5:
    │    1. SpawnCoins()       — board generates new coins
    │    2. PlacePiece()       — optional; player may place/replace one piece
    │    3. MoveAllPieces()    — every on-board piece moves
    │    4. AdvanceTurn()      — increments CurrentTurn
    │
    │  End()
    ▼
Finished  → GameEnded event dispatched
```

---

## Coin Spawn Schedule

| Turn | Player coins spawned | Opponent coins spawned |
|------|---------------------|----------------------|
| 1 (setup) | 7–9 silver | 7–9 silver (shared pool) |
| 1–3 | Silver only | Silver only |
| 4 | 2 gold | 2 gold |
| 5 | 2 gold | **1 gold** (balance mechanic for going second) |

---

## Invariants & Rules

- Both players must submit a `Lineup` before `Start()` can be called.
- `Start()` throws `DomainException` when called in any state other than `WaitingForBots`.
- `AdvanceTurn()` and `End()` throw `DomainException` when the game is not `InProgress`.
- A player may have **at most 3 pieces on the board** at any time.
- Each player selects exactly **1 piece to place or replace** per turn (optional — skippable).
- A game lasts exactly **5 turns**; the game ends after the opponent's 5th turn.
- Tied score at the end = **Draw** (`WinnerId` is `null` in `GameEnded`).
- A **forfeit** (disconnect after lineup) is a loss: 0 ranking points, game counts as played for the day.
- Domain events in `DomainEvents` must be cleared by the application layer after they are dispatched.

## Examples

```csharp
var game = new Game(playerAId, playerBId);

game.SubmitLineup(playerAId, lineupA);
game.SubmitLineup(playerBId, lineupB);
game.Start(); // raises GameStarted

// ... turn loop handled by application layer ...

game.End();   // raises GameEnded
```

## Related Pages

- [Domain Model](Domain-Model)
- [Board and Tiles](Board-and-Tiles)
- [Pieces](Pieces)
