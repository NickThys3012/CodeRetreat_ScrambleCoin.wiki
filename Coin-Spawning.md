# Coin Spawning

> **Last updated:** issues #9, #36 — Coin Spawning · CoinSpawnService automation

## Overview

At the start of each turn, the game enters the `CoinSpawn` phase and places coins on the board according to a fixed turn schedule. Silver coins (worth 1 pt) appear in turns 1–3; gold coins (worth 3 pts) appear in turns 4–5. The number of coins per turn is either fixed or drawn from a bounded random range, as described in the schedule below.

Coin spawning is fully **automatic** — bots have no endpoint to trigger it. The platform orchestrates the entire workflow internally:

1. When `MovePieceCommandHandler` finishes processing both players' moves, the domain advances to the `CoinSpawn` phase of the next turn.
2. The handler detects this transition and immediately calls `CoinSpawnService.ExecuteForGameAsync`.
3. `CoinSpawnService` selects coins via `CoinSpawnSchedule`, shuffles free tiles, calls `game.SpawnCoins()`, advances the phase (`CoinSpawn → PlacePhase`), and saves — all in one atomic step.

Coin spawning is a three-layer operation:

- **Domain layer** (`Game.SpawnCoins`) validates and applies coin placement, raising a `CoinsSpawned` event.
- **Application layer** (`CoinSpawnService`) orchestrates which coins to spawn, where to place them, and phase advancement.
- **Trigger** (`MovePieceCommandHandler`) detects the `CoinSpawn` phase after a move and fires the service automatically.

Coins can only land on tiles that are empty, not covered by a Rock, and not covered by a Lake. The service silently reduces the spawn count if fewer free tiles are available than scheduled.

---

## Spawn Schedule

| Turn | Coin type | Count |
|------|-----------|-------|
| 1 | Silver | 7–9 (random, drawn via `Random.Next(7, 10)`) |
| 2 | Silver | 2–4 (random, drawn via `Random.Next(2, 5)`) |
| 3 | Silver | 2–4 (random, drawn via `Random.Next(2, 5)`) |
| 4 | Gold | 4 (fixed; conceptually 2 per player) |
| 5 | Gold | 3 (fixed; conceptually 2 for PlayerOne, 1 for PlayerTwo) |

> **Note:** Turn 5 uses a flat 3-gold spawn on random free tiles. Zone-based assignment (PlayerOne gets 2, PlayerTwo gets 1) is a logical distinction tracked by the overview rules, not enforced spatially by the current implementation.

Calling `CoinSpawnSchedule.For` for any turn outside 1–5 throws a `DomainException`.

---

## Domain API

### `Board.GetFreeTiles()`

**Namespace:** `ScrambleCoin.Domain.Entities`

Returns every tile on the 8×8 board that satisfies all three conditions:

1. No occupant — `Tile.IsEmpty` is `true` (neither a `Coin` nor a `Piece` is present).
2. Not covered by a `Rock`.
3. Not covered by a `Lake`.

Fences are on tile edges, not tile centres, so they do not exclude any tile.

| Member | Type | Description |
|--------|------|-------------|
| `GetFreeTiles()` | `IReadOnlyList<Tile>` | All unoccupied, obstacle-free tiles. Returns an empty list if every tile is occupied or blocked. |

---

### `Board.IsObstacleCovering(Position)`

**Namespace:** `ScrambleCoin.Domain.Entities`

| Member | Type | Description |
|--------|------|-------------|
| `IsObstacleCovering(Position position)` | `bool` | `true` if `position` is occupied by a `Rock` or falls within the bounds of a `Lake`; `false` otherwise. |

Fences are excluded — they occupy edges, not tile centres.

---

### `Game.SpawnCoins(IEnumerable<(Position, CoinType)> coins)`

**Namespace:** `ScrambleCoin.Domain.Entities`

Places one or more coins on the board in a single atomic operation. All coins must be valid before any are written; the first violation throws and leaves the board unchanged for that coin (coins earlier in the list will already have been placed — callers should pass only pre-validated positions).

| Member | Type | Description |
|--------|------|-------------|
| `SpawnCoins(IEnumerable<(Position Position, CoinType CoinType)> coins)` | `void` | Validates and places all coins, then raises `CoinsSpawned`. |

**Exceptions thrown by `SpawnCoins`:**

| Condition | Exception message pattern |
|-----------|--------------------------|
| Called outside `CoinSpawn` phase | `"This action is only allowed during the CoinSpawn phase. Current phase: {phase}."` |
| Target position is covered by an obstacle | `"Cannot spawn a coin at {position}: position is covered by an obstacle."` |
| Target tile is already occupied | `"Cannot spawn a coin at {position}: tile is already occupied."` |

After all coins are placed successfully, one `CoinsSpawned` domain event is added to the aggregate's event list.

---

### `Game.EnsureInCoinSpawnPhase()`

**Namespace:** `ScrambleCoin.Domain.Entities`

Public guard method used internally by `SpawnCoins`. Throws `DomainException` if the current phase is not `CoinSpawn`. External callers may use it to pre-check phase without performing a full spawn.

---

### `CoinSpawnSchedule` (Domain Service)

**Namespace:** `ScrambleCoin.Domain.Services`

Static service that encodes the coin spawn rules per turn.

| Member | Type | Description |
|--------|------|-------------|
| `For(int turnNumber, Random random)` | `IReadOnlyList<CoinType>` | Returns the ordered list of `CoinType` values to spawn for the given turn. |

**Exceptions:**

| Condition | Exception |
|-----------|-----------|
| `turnNumber` is 0, negative, or greater than 5 | `DomainException`: `"No coin spawn schedule defined for turn {n}. Valid turns are 1–5."` |

The returned list length equals the total coin count for that turn. Every element is either `CoinType.Silver` or `CoinType.Gold` — the ordering is uniform (all silver, then nothing else, or all gold).

---

## Domain Event: `CoinsSpawned`

**Namespace:** `ScrambleCoin.Domain.Events`

Raised once per successful `Game.SpawnCoins` call, after all coins have been written to the board.

```csharp
public sealed record CoinsSpawned(
    Guid GameId,
    int TurnNumber,
    IReadOnlyList<(Position Position, CoinType CoinType)> Coins,
    DateTimeOffset OccurredAt) : IDomainEvent;
```

| Field | Type | Description |
|-------|------|-------------|
| `GameId` | `Guid` | Identifier of the game in which coins were spawned. |
| `TurnNumber` | `int` | Turn on which spawning occurred (1–5). |
| `Coins` | `IReadOnlyList<(Position, CoinType)>` | Every coin that was successfully placed, in spawn order. |
| `OccurredAt` | `DateTimeOffset` | UTC timestamp at the moment the event was raised. |

---

## Application API

### `IGameRepository`

**Namespace:** `ScrambleCoin.Application.Interfaces`

```csharp
public interface IGameRepository
{
    Task<Game> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task SaveAsync(Game game, CancellationToken cancellationToken = default);
}
```

| Member | Description |
|--------|-------------|
| `GetByIdAsync` | Loads a `Game` aggregate by its ID. Throws if not found (implementation-defined). |
| `SaveAsync` | Persists the current state of the aggregate, including any new domain events. |

---

### `CoinSpawnService`

**Namespace:** `ScrambleCoin.Application.Services`

The central Application-layer service that owns the full coin-spawn workflow. It is **not** exposed as a bot-accessible endpoint; it is called internally when the game enters `CoinSpawn` phase.

**Constructor parameters:**

| Parameter | Type | Notes |
|-----------|------|-------|
| `gameRepository` | `IGameRepository` | Injected via DI |
| `random` | `Random` | Use `Random.Shared` in production (registered as a singleton); inject a seeded instance in tests for deterministic behaviour |
| `logger` | `ILogger<CoinSpawnService>` | Structured logger |

**Methods:**

| Member | Returns | Description |
|--------|---------|-------------|
| `ExecuteAsync(Guid gameId, CancellationToken ct)` | `Task` | Loads the game by ID, then calls `ExecuteForGameAsync`. Use when the caller does not already hold the game instance. |
| `ExecuteForGameAsync(Game game, CancellationToken ct)` | `Task` | Spawns coins on an already-loaded game, advances the phase, and saves. Prefer this overload when the game is already in memory to avoid a redundant repository round-trip. |

**`ExecuteForGameAsync` workflow:**

1. Retrieve free tiles via `game.Board.GetFreeTiles()`.
2. Determine the coin list for the current turn via `CoinSpawnSchedule.For(game.CurrentTurnNumber, _random)`.
3. Shuffle the free-tile list using **Fisher-Yates** (in-place, using the injected `Random`).
4. Cap the spawn count at `Math.Min(coinsToPlace.Count, shuffled.Count)`. If the board has fewer free tiles than scheduled coins, a `Warning` is logged and only available tiles are used — no exception is thrown.
5. Call `game.SpawnCoins` with the paired `(Position, CoinType)` list.
6. Call `game.AdvancePhase()` to transition `CoinSpawn → PlacePhase`.
7. Save the game via `IGameRepository.SaveAsync`.
8. Log at `Information` level: game ID, turn number, and coin count placed.

---

### Auto-trigger: `MovePieceCommandHandler`

**Namespace:** `ScrambleCoin.Application.Games.MovePiece`

After processing `MovePieceCommand`, the handler checks whether the domain has transitioned to the `CoinSpawn` phase (which happens when both players have moved and the turn advances). If so, it calls `CoinSpawnService.ExecuteForGameAsync` immediately — on the same already-loaded game — instead of saving the game itself. The service is then responsible for both saving and advancing the phase.

```csharp
// Inside MovePieceCommandHandler.Handle(…):
game.MovePiece(request.PlayerId, request.PieceId, request.Segments);

if (game.CurrentPhase == TurnPhase.CoinSpawn && game.Status == GameStatus.InProgress)
{
    // CoinSpawnService saves the game after spawning + AdvancePhase.
    await _coinSpawnService.ExecuteForGameAsync(game, cancellationToken);
}
else
{
    await _gameRepository.SaveAsync(game, cancellationToken);
}
```

This ensures the board is always in `PlacePhase` with fresh coins by the time the handler returns, so bots polling for state never see a transient `CoinSpawn` phase.

---

### `SpawnCoinsCommand`

**Namespace:** `ScrambleCoin.Application.Games.SpawnCoins`

MediatR `IRequest` (no return value).

```csharp
public sealed record SpawnCoinsCommand(Guid GameId) : IRequest;
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `GameId` | `Guid` | The unique identifier of the game to spawn coins for. |

> **Internal use only.** This command is not mapped to any bot-accessible REST endpoint.

**Usage (internal):**

```csharp
await mediator.Send(new SpawnCoinsCommand(gameId));
```

---

### `SpawnCoinsCommandHandler`

**Namespace:** `ScrambleCoin.Application.Games.SpawnCoins`

A thin MediatR handler that delegates entirely to `CoinSpawnService.ExecuteAsync`. All coin-spawn logic, phase advancement, and persistence are owned by the service.

```csharp
public Task Handle(SpawnCoinsCommand request, CancellationToken cancellationToken) =>
    _coinSpawnService.ExecuteAsync(request.GameId, cancellationToken);
```

**Constructor parameters:**

| Parameter | Type | Notes |
|-----------|------|-------|
| `coinSpawnService` | `CoinSpawnService` | Injected via DI |

---

## Error Conditions

| Scenario | Layer | Behaviour |
|----------|-------|-----------|
| `SpawnCoinsCommand` sent while game is not in `CoinSpawn` phase | Domain | `DomainException` thrown in `SpawnCoins` |
| Target tile is covered by a Rock | Domain | `DomainException` thrown in `SpawnCoins` |
| Target tile is covered by a Lake | Domain | `DomainException` thrown in `SpawnCoins` |
| Target tile is already occupied (Coin or Piece) | Domain | `DomainException` thrown in `SpawnCoins` |
| Turn number outside 1–5 | Domain | `DomainException` thrown in `CoinSpawnSchedule.For` |
| Fewer free tiles than scheduled coins | Application | Warning logged; only available tiles used — no exception |

---

## Examples

**Injecting and calling `CoinSpawnService` directly (by game ID):**

```csharp
// Loads the game, spawns coins, advances phase, saves — all in one call.
await coinSpawnService.ExecuteAsync(gameId, cancellationToken);
```

**Using the overload with an already-loaded game (no extra round-trip):**

```csharp
var game = await gameRepository.GetByIdAsync(gameId);
// ... other domain operations ...
await coinSpawnService.ExecuteForGameAsync(game, cancellationToken);
```

**Sending the command via MediatR (internal use):**

```csharp
await mediator.Send(new SpawnCoinsCommand(gameId));
```

**Previewing the spawn schedule for a given turn:**

```csharp
var schedule = CoinSpawnSchedule.For(1, Random.Shared);
// Returns 7, 8, or 9 CoinType.Silver entries
Console.WriteLine($"Turn 1 will spawn {schedule.Count} silver coin(s)");
```

**Checking free tile count before spawning (optional diagnostic):**

```csharp
var freeTiles = game.Board.GetFreeTiles();
Console.WriteLine($"{freeTiles.Count} tiles available for coin spawn on turn {game.CurrentTurnNumber}");
```

**Checking whether a specific position is blocked:**

```csharp
bool blocked = game.Board.IsObstacleCovering(new Position(3, 3));
```

---

## Test Coverage

| Test file | Tests | What is covered |
|-----------|-------|-----------------|
| `CoinSpawnScheduleTests.cs` | 16 | Turn 1 silver count bounds (7–9), turn 2–3 silver count bounds (2–4) with multi-seed verification, turn 4 always 4 gold, turn 5 always 3 gold, `DomainException` for turns 0, 6, and negative |
| `CoinSpawningTests.cs` | 22 | `SpawnCoins` outside `CoinSpawn` phase, spawn on Rock/Lake/interior Lake/occupied-coin/occupied-piece tiles all throw; spawn on free tile places Silver and Gold; `CoinsSpawned` event raised with correct `GameId`, `TurnNumber`, coin count, and positions; `GetFreeTiles` on empty board returns 64, excludes Rock tiles, Lake tiles, occupied coin tiles, occupied piece tiles, and combinations |
| `CoinSpawnServiceTests.cs` | — | All 5 turn schedules via `ExecuteAsync`; tile-shortage edge case (fewer free tiles than scheduled — no exception, Warning logged); correct phase advance (`CoinSpawn → PlacePhase`); game saved after spawn |

---

## Related Pages

- [Board and Tiles](Board-and-Tiles) — `Board`, `Tile`, `Rock`, `Lake`, `Fence`
- [Domain Model](Domain-Model) — `Position`, `CoinType`, `DomainException`
- [Game Rules](Game-Rules) — `Game` aggregate, `TurnPhase`, domain events, turn flow
