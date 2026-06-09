# Game Rules

> **Last updated:** issues #8, #10, #11, #44, #59 — Turn structure & phase enforcement · Piece placement & replace phase · Basic movement & coin collection · Jump movement (teleport to destination) · Piece turn-availability conditions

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
| **PlacePhase action** | A player's single act during `PlacePhase`: place a new piece, replace an existing one, or skip |
| **`_placePhaseDone`** | Internal `HashSet<Guid>` that tracks which players have already acted (or skipped) this phase; reset each time `CoinSpawn → PlacePhase` transitions |
| **`_movePhaseDone`** | Internal `HashSet<Guid>` that tracks which players have submitted their moves this phase; reset at the start of each `MovePhase`. When both players are present, the turn auto-advances. |
| **Segment** | One move action for a piece: an ordered list of positions (steps) it travels. A piece with `MovesPerTurn = 2` must submit exactly 2 segments. |
| **Path** | The complete list of all positions visited across all segments for a single piece's turn, recorded in `PieceMoved`. |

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

### `PiecePlaced`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised by `Game.PlacePiece()` when a player successfully places an off-board piece onto the board during `PlacePhase`.

```csharp
public sealed record PiecePlaced(
    Guid GameId,
    int TurnNumber,
    Guid PlayerId,
    Guid PieceId,
    Position Position,
    bool CoinCollected,
    int CoinValue,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game |
| `TurnNumber` | `int` | The turn (1–5) in which the placement occurred |
| `PlayerId` | `Guid` | Player who placed the piece |
| `PieceId` | `Guid` | Identifier of the piece that was placed |
| `Position` | `Position` | Board position where the piece was placed |
| `CoinCollected` | `bool` | `true` if a coin was on the target tile and was collected |
| `CoinValue` | `int` | Point value of the collected coin; `0` if no coin was collected |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp when the event was raised |

---

### `PieceReplaced`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised by `Game.ReplacePiece()` when a player removes an on-board piece and places a different lineup piece in its stead during `PlacePhase`.

```csharp
public sealed record PieceReplaced(
    Guid GameId,
    int TurnNumber,
    Guid PlayerId,
    Guid RemovedPieceId,
    Guid PlacedPieceId,
    Position Position,
    bool CoinCollected,
    int CoinValue,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game |
| `TurnNumber` | `int` | The turn (1–5) in which the replacement occurred |
| `PlayerId` | `Guid` | Player who performed the replacement |
| `RemovedPieceId` | `Guid` | Identifier of the piece that was removed from the board |
| `PlacedPieceId` | `Guid` | Identifier of the piece that was placed on the board |
| `Position` | `Position` | Board position where the new piece was placed |
| `CoinCollected` | `bool` | `true` if a coin was on the target tile and was collected |
| `CoinValue` | `int` | Point value of the collected coin; `0` if no coin was collected |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp when the event was raised |

---

### `PieceMoved`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised by `Game.MoveAllPieces()` once for each piece after it has completed all its move segments during `MovePhase`.

```csharp
public sealed record PieceMoved(
    Guid GameId,
    int TurnNumber,
    Guid PlayerId,
    Guid PieceId,
    Position From,
    Position To,
    IReadOnlyList<Position> Path,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game |
| `TurnNumber` | `int` | The turn (1–5) in which the piece moved |
| `PlayerId` | `Guid` | Player who owns the piece |
| `PieceId` | `Guid` | Identifier of the piece that moved |
| `From` | `Position` | The tile the piece started on at the beginning of `MovePhase` |
| `To` | `Position` | The final tile the piece occupies after all segments are resolved |
| `Path` | `IReadOnlyList<Position>` | Every tile visited (across all segments), in order; does **not** include the starting tile. Empty when a blocked piece submits one empty segment. |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp when the event was raised |

---

### `CoinCollected`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised by `Game.MoveAllPieces()` each time a piece steps onto a tile that contains a coin. One event is raised per coin collected, before the corresponding `PieceMoved` event.

```csharp
public sealed record CoinCollected(
    Guid GameId,
    int TurnNumber,
    Guid PlayerId,
    Guid PieceId,
    Position Position,
    CoinType CoinType,
    int Value,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game |
| `TurnNumber` | `int` | The turn (1–5) in which the coin was collected |
| `PlayerId` | `Guid` | Player who collected the coin |
| `PieceId` | `Guid` | Identifier of the piece that collected the coin |
| `Position` | `Position` | Board position where the coin was collected |
| `CoinType` | `CoinType` | `Silver` (1 pt) or `Gold` (3 pts) |
| `Value` | `int` | Point value of the collected coin (`1` or `3`) |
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

##### `PlacePiece(Guid playerId, Guid pieceId, Position position) → void`

Places an off-board piece onto the board at the given position during `PlacePhase`. If the target tile contains a coin, the coin is collected and added to the player's score. Marks the player as having acted this phase; when both players have acted (or skipped), automatically advances to `MovePhase` via `AdvancePhase()`. Raises `PiecePlaced`.

Throws `DomainException` when:
- The game is not in `PlacePhase`
- `playerId` is not a participant of this game
- The player has already acted during this `PlacePhase`
- `pieceId` is not in the player's lineup
- The piece is already on the board (use `ReplacePiece` to swap)
- The piece's `AvailableFromTurn` is set and `TurnNumber < AvailableFromTurn` (message: `"Piece '<Name>' (<id>) cannot be placed before turn <N>. Current turn: <M>."`)
- `position` is not a valid entry point for the piece's `EntryPointType`
- `position` is covered by an obstacle (`Rock` or `Lake`)
- The target tile is already occupied by another piece
- The player already has `MaxPiecesOnBoard` (3) pieces on the board

---

##### `ReplacePiece(Guid playerId, Guid existingPieceId, Guid newPieceId, Position position) → void`

Removes an on-board piece and places a different lineup piece at the given position during `PlacePhase`. The old piece is lifted off the board before the occupancy check, so the same tile is a valid target (same-tile replacement). If the target tile contains a coin, the coin is collected and added to the player's score. Marks the player as having acted this phase; when both players have acted (or skipped), automatically advances to `MovePhase`. Raises `PieceReplaced`.

Throws `DomainException` when:
- The game is not in `PlacePhase`
- `playerId` is not a participant of this game
- The player has already acted during this `PlacePhase`
- `existingPieceId == newPieceId` (must be two different pieces)
- `existingPieceId` is not in the player's lineup
- `existingPieceId` is **not** currently on the board
- `newPieceId` is not in the player's lineup
- `newPieceId` is already on the board
- `newPiece.AvailableFromTurn` is set and `TurnNumber < AvailableFromTurn` (same message format as `PlacePiece`; the restriction applies to the *incoming* piece only)
- `position` is not a valid entry point for `newPiece`'s `EntryPointType`
- `position` is covered by an obstacle (after the existing piece has been lifted)
- The target tile is occupied by another piece (after the existing piece has been lifted)

---

##### `SkipPlacement(Guid playerId) → void`

Records that the player has chosen not to place or replace a piece this turn. Marks the player as having acted this phase; when both players have acted (or skipped), automatically advances to `MovePhase`. No domain event is raised beyond the subsequent `TurnPhaseAdvanced`.

Throws `DomainException` when:
- The game is not in `PlacePhase`
- `playerId` is not a participant of this game
- The player has already acted during this `PlacePhase`

---

##### `MoveAllPieces(Guid playerId, IEnumerable<(Guid PieceId, IReadOnlyList<IReadOnlyList<Position>> Segments)> moves) → void`

Processes all move actions for every one of a player's on-board pieces during `MovePhase`. Each piece travels along its submitted segments in order; coins are collected along the way. When both players have submitted their moves, the game automatically advances to the next turn's `CoinSpawn` phase (or ends the game when it was turn 5).

**Path model:**  
A piece's movement is described as a list of *segments*. Each segment is itself an ordered list of positions (steps) the piece travels during one move action. The number of segments must equal `piece.MovesPerTurn`.

**Validation order per piece:**
1. The `moves` list must contain exactly one entry per on-board piece (set equality; no duplicates, no missing IDs).
2. Segment count must equal `piece.MovesPerTurn`. The only exception: if the piece is fully blocked and `MovesPerTurn == 1`, passing exactly one empty segment (`segments[0].Count == 0`) is allowed.
3. Each segment's length must be `> 0` unless the piece has no valid move at the current position; maximum is `piece.MaxDistance`.
4. Every consecutive step in a segment must be adjacent in the correct direction for `piece.MovementType`:
   - `Orthogonal` — horizontal or vertical only
   - `Diagonal` — diagonal only
   - `AnyDirection` — any of the 8 adjacent directions
5. Each step must be passable: not blocked by a Rock, Lake, or Fence (see `Board.IsPassable`).
6. The destination tile of each step must not be occupied by another piece.

**Coin collection:** when a step lands on a tile that contains a coin, the coin is removed from the board, the player's score is increased by `coin.Value`, and a `CoinCollected` event is raised immediately.

**Events raised (per piece, in order):**
1. Zero or more `CoinCollected` events — one for each coin collected along the path.
2. One `PieceMoved` event — after the piece has resolved all segments.

**Auto-advance:** after both players have called `MoveAllPieces`, `AdvanceTurn()` is called automatically. If the current turn was turn 5, this triggers `End()`. There is no manual `AdvancePhase()` call required from the application layer.

Throws `DomainException` when:
- The game is not in `MovePhase`
- `playerId` is not a participant of this game
- The player has already submitted moves this `MovePhase`
- The `moves` list does not match the set of on-board pieces exactly
- Any segment count, step direction, passability, or occupancy rule is violated

---

## Jump Movement (Issue #44)

Jump is a special movement type that allows pieces to teleport directly to their destination, ignoring all obstacles and pieces along the path. Jump pieces are represented by `MovementType.Jump` in the domain model.

### How Jump Works

**Segment model:** Unlike standard movement which submits a list of steps, a Jump segment contains exactly **one position** — the destination. The piece teleports directly from its current position to the destination.

**Direction constraints:** Jump respects the base movement type for direction validation:
- `Orthogonal + Jump` — destination must be on the same row or column (horizontal/vertical)
- `Diagonal + Jump` — destination must be on a diagonal line from the starting position
- `AnyDirection + Jump` — destination may be in any direction

**Distance calculation:** Jump uses **Chebyshev distance** (also called king-move distance or Chebyshev metric) to determine if the destination is within range. This is the **maximum of the absolute differences** in row and column:
- Distance from (0,0) to (3,0) = max(|3−0|, |0−0|) = **3** tiles
- Distance from (0,0) to (2,2) = max(|2−0|, |2−0|) = **2** tiles
- Distance from (0,0) to (2,3) = max(|2−0|, |3−0|) = **3** tiles

Destination must satisfy `distance ≤ piece.MaxDistance`.

**Destination validation:** The destination tile must:
1. **Not be occupied by a piece** (Jump cannot land on allies or opponents)
2. **Not be covered by an obstacle** (Rock, Lake, or Fence)
3. **Be within MaxDistance** (measured as Chebyshev distance)

The path **between** the current position and destination is **not checked** — obstacles and pieces along the way do not block the jump.

**Coin collection:** Only the coin at the destination tile is collected (if any). Coins on intermediate tiles are **not** collected. A `CoinCollected` event is raised only for the destination coin.

**Multi-move Jump pieces:** Pieces with `MovesPerTurn > 1` (e.g., Nala, Simba) execute each jump independently. After each jump, the piece's new position becomes the starting position for the next jump in the sequence. Each jump must satisfy all validation rules independently.

### Example

**Setup:** Goofy (Any 3 Jump) is at position (0,0). There is:
- A coin at (1,1) [intermediate position]
- An obstacle at (2,0) [intermediate position]
- An empty tile at (3,0) [destination]

**Action:** Jump from (0,0) to (3,0)

**Result:**
- Piece moves to (3,0) ✓
- Distance = max(|3−0|, |0−0|) = 3 ≤ MaxDistance(3) ✓
- Intermediate coin at (1,1) is **not** collected ✗
- Intermediate obstacle at (2,0) is **ignored** ✓
- Score increases by 0 (no coin at destination) = Score stays 0

---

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
    │  │                        resets _placePhaseDone    │
    │  │                                                  │
    │  │  PlacePhase phase  (each player acts once)       │
    │  │    ┌── PlacePiece(playerId, pieceId, pos)        │
    │  │    │     ──► raises PiecePlaced                  │
    │  │    │     ──► marks player as acted               │
    │  │    ├── ReplacePiece(playerId, old, new, pos)     │
    │  │    │     ──► raises PieceReplaced                │
    │  │    │     ──► marks player as acted               │
    │  │    └── SkipPlacement(playerId)                   │
    │  │          ──► marks player as acted               │
    │  │    When both players acted:                      │
    │  │    AdvancePhase()  ──► PlacePhase→MovePhase      │
    │  │                        raises TurnPhaseAdvanced   │
    │  │                                                  │
    │  │  MovePhase phase  (each player acts once)        │
    │  │    MoveAllPieces(playerId, moves)                │
    │  │      ──► raises CoinCollected (0..n per piece)   │
    │  │      ──► raises PieceMoved (1 per piece)         │
    │  │      ──► marks player as acted                   │
    │  │    When both players submitted:                  │
    │  │    AdvanceTurn()  (auto; no manual call needed)  │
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

### PlacePhase invariants

- Each player may act **exactly once** per `PlacePhase` — placing, replacing, or skipping.
- `_placePhaseDone` is cleared automatically when `AdvancePhase()` transitions `CoinSpawn → PlacePhase`.
- `PlacePhase → MovePhase` transition is triggered automatically the moment both players have acted; there is no manual `AdvancePhase()` call required from the application layer.
- **PlacePiece** requires the piece to be off-board and the player to have fewer than `MaxPiecesOnBoard` pieces on the board.
- **ReplacePiece** requires the existing piece to be on-board and the new piece to be off-board; they must be different pieces. The existing piece is lifted before the occupancy check, so targeting the same tile as the removed piece is valid.
- Both placement operations validate that the target tile satisfies the new piece's `EntryPointType` constraint (see [Board and Tiles](Board-and-Tiles) — `Board.IsValidEntryPoint`).
- Both placement operations reject a target tile that is covered by an obstacle or occupied by another piece (after the old piece is removed in a replace).
- Both placement operations reject a piece whose `AvailableFromTurn` is greater than the current `TurnNumber` (turn-availability condition — see [Pieces — Turn-availability conditions](Pieces#turn-availability-conditions)). For `ReplacePiece` this check applies only to the *incoming* piece.
- A coin on the target tile is collected when a piece occupies it — the piece's score is incremented and the tile's coin is cleared.
- **SkipPlacement** does not move any pieces; it only marks the player as having acted this phase.

### MovePhase invariants

- Each player may call `MoveAllPieces` **exactly once** per `MovePhase`.
- `_movePhaseDone` is cleared automatically when `AdvancePhase()` transitions `PlacePhase → MovePhase`.
- `MovePhase → CoinSpawn` (or game end) is triggered automatically the moment both players have submitted; there is no manual `AdvanceTurn()` or `AdvancePhase()` call required from the application layer.
- The `moves` list must contain **exactly one entry per on-board piece** (set equality by `PieceId`; no duplicates, no missing pieces).
- Segment count per piece must equal `piece.MovesPerTurn`. The single exception: a fully-blocked piece with `MovesPerTurn == 1` may submit exactly one empty segment.
- An empty segment is only valid when `Board.HasAnyValidMove` returns `false` for the piece's current position and movement type.
- Each segment's step count must be in `[1, piece.MaxDistance]` (or 0 only per the blocked-piece exception above).
- Step adjacency is enforced per `MovementType`: `Orthogonal` → cardinal only, `Diagonal` → diagonal only, `AnyDirection` → any of 8 directions.
- Every step must be passable via `Board.IsPassable` (no Rock, Lake, or Fence blocking).
- The destination of each step must not be occupied by another piece.
- A coin at a step destination is collected immediately: the tile is cleared, the player's score is incremented, and a `CoinCollected` event is raised.
- One `PieceMoved` event is raised per piece after all its segments are resolved. `Path` lists every position visited across all segments (excluding the starting tile).

---

## Application Layer

### `MoveAllPiecesCommand`

**Namespace:** `ScrambleCoin.Application.Games.MoveAllPieces`

The CQRS command that submits a player's moves for a game. Sent by the bot API handler and dispatched via MediatR.

```csharp
public sealed record PieceMovement(
    Guid PieceId,
    IReadOnlyList<IReadOnlyList<Position>> Segments);

public sealed record MoveAllPiecesCommand(
    Guid GameId,
    Guid PlayerId,
    IReadOnlyList<PieceMovement> Moves) : IRequest;
```

#### `PieceMovement`

| Member | Type | Description |
|--------|------|-------------|
| `PieceId` | `Guid` | Identifier of the piece to move |
| `Segments` | `IReadOnlyList<IReadOnlyList<Position>>` | One segment per `MovesPerTurn`; each segment is the ordered list of positions visited during that move action |

#### `MoveAllPiecesCommand`

| Member | Type | Description |
|--------|------|-------------|
| `GameId` | `Guid` | Identifier of the game |
| `PlayerId` | `Guid` | Player submitting the moves |
| `Moves` | `IReadOnlyList<PieceMovement>` | One `PieceMovement` per on-board piece |

#### `MoveAllPiecesCommandHandler`

**Namespace:** `ScrambleCoin.Application.Games.MoveAllPieces`

Loads the game from `IGameRepository`, maps `PieceMovement` to the domain tuple form, calls `game.MoveAllPieces(playerId, domainMoves)`, saves the updated game, then logs a structured message with `{GameId}`, `{PlayerId}`, `{Turn}`, and `{PieceCount}`.

```csharp
// Typical dispatch from a bot API controller or hub
var command = new MoveAllPiecesCommand(
    GameId: gameId,
    PlayerId: playerId,
    Moves: new[]
    {
        new PieceMovement(
            PieceId: mickeyId,
            Segments: new[]
            {
                // Segment 1: move right 2 tiles
                new[] { new Position(0, 4), new Position(0, 5) }
            }),
        new PieceMovement(
            PieceId: minnieId,
            Segments: new[]
            {
                // Segment 1: move diagonally one step
                new[] { new Position(3, 3) }
            })
    });

await mediator.Send(command, cancellationToken);
```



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
                               // resets _placePhaseDone

// ── PlacePhase ───────────────────────────────────────────────
// Player one places an off-board piece at an edge tile (EntryPointType.Borders)
game.PlacePiece(playerOneId, mickeyId, new Position(0, 3));
// raises PiecePlaced; if a coin was at (0,3) it is collected

// Player two replaces an on-board piece with a different lineup piece
game.ReplacePiece(playerTwoId, oldPieceId, newPieceId, new Position(7, 0));
// raises PieceReplaced; both players have now acted → AdvancePhase() called automatically
// raises TurnPhaseAdvanced (PreviousPhase=PlacePhase, NewPhase=MovePhase)

// ── PlacePhase — skip example ────────────────────────────────
// (next turn — player one and two both skip)
game.SkipPlacement(playerOneId);
game.SkipPlacement(playerTwoId); // both acted → auto-advances to MovePhase

// ── Wrong-phase guard example ─────────────────────────────────
// If still in CoinSpawn phase:
try
{
    game.PlacePiece(playerOneId, mickeyId, new Position(0, 3)); // throws
}
catch (DomainException ex)
{
    // "This action is only allowed during the PlacePhase phase. Current phase: CoinSpawn."
}

// ── MovePhase ────────────────────────────────────────────────
// Player one moves Mickey (Orthogonal, MaxDistance=3, MovesPerTurn=1) right 2 tiles
game.MoveAllPieces(playerOneId, new[]
{
    (
        PieceId: mickeyId,
        Segments: (IReadOnlyList<IReadOnlyList<Position>>)new[]
        {
            new[] { new Position(0, 4), new Position(0, 5) }  // 2 orthogonal steps
        }
    )
});
// raises CoinCollected if a coin was at (0,4) or (0,5)
// raises PieceMoved (From=(0,3), To=(0,5), Path=[(0,4),(0,5)])

// Player two submits — both players done → AdvanceTurn() called automatically
// raises TurnPhaseAdvanced (PreviousPhase=MovePhase, NewPhase=CoinSpawn, TurnNumber=1)
// game.TurnNumber == 2

// ── MovePhase — blocked piece example ────────────────────────
// If Mickey is completely blocked (HasAnyValidMove returns false):
game.MoveAllPieces(playerOneId, new[]
{
    (
        PieceId: mickeyId,
        Segments: (IReadOnlyList<IReadOnlyList<Position>>)new[]
        {
            Array.Empty<Position>()  // empty segment allowed when blocked
        }
    )
});
// raises PieceMoved (From=To=currentPos, Path=[])

// ── End of turn 5 ─────────────────────────────────────────────
// Both players submit moves on turn 5 → AdvanceTurn() auto-called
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
- [Coin Spawning](Coin-Spawning)
