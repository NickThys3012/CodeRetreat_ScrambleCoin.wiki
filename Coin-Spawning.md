# Coin Spawning

> **Last updated:** issue #9 — Coin Spawning

## Overview

At the start of each turn, the game enters the `CoinSpawn` phase and places coins on the board according to a fixed turn schedule. Silver coins (worth 1 pt) appear in turns 1–3; gold coins (worth 3 pts) appear in turns 4–5. The number of coins per turn is either fixed or drawn from a bounded random range, as described in the schedule below.

Coin spawning is a two-layer operation:

- **Domain layer** (`Game.SpawnCoins`) validates and applies coin placement, raising a `CoinsSpawned` event.
- **Application layer** (`SpawnCoinsCommandHandler`) decides *which* coins to spawn and *where*, then delegates to the domain.

Coins can only land on tiles that are empty, not covered by a Rock, and not covered by a Lake. The handler silently reduces the spawn count if fewer free tiles are available than scheduled.

---

## Spawn Schedule

| Turn | Coin type | Count |
|------|-----------|-------|
| 1 | Silver | 9–13 (7–9 initial + 2–4 additional, each range drawn independently) |
| 2 | Silver | 2–4 (random) |
| 3 | Silver | 2–4 (random) |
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

### `SpawnCoinsCommand`

**Namespace:** `ScrambleCoin.Application.Games.SpawnCoins`

MediatR `IRequest` (no return value).

```csharp
public sealed record SpawnCoinsCommand(Guid GameId) : IRequest;
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `GameId` | `Guid` | The unique identifier of the game to spawn coins for. |

**Usage:**

```csharp
await mediator.Send(new SpawnCoinsCommand(gameId));
```

---

### `SpawnCoinsCommandHandler`

**Namespace:** `ScrambleCoin.Application.Games.SpawnCoins`

Handles `SpawnCoinsCommand` using the following algorithm:

1. Load the game via `IGameRepository.GetByIdAsync`.
2. Retrieve free tiles via `Board.GetFreeTiles()`.
3. Determine the coin list for the current turn via `CoinSpawnSchedule.For(game.CurrentTurnNumber, _random)`.
4. Shuffle the free-tile list using **Fisher-Yates** (in-place, using the injected `Random`).
5. Cap the spawn count at `Min(coinsToPlace.Count, shuffled.Count)`. If the board has fewer free tiles than scheduled coins, a `Warning` is logged and only available tiles are used.
6. Call `Game.SpawnCoins` with the paired `(Position, CoinType)` list.
7. Save the game via `IGameRepository.SaveAsync`.
8. Log at `Information` level: coin count, game ID, and turn number.

**Constructor parameters:**

| Parameter | Type | Notes |
|-----------|------|-------|
| `gameRepository` | `IGameRepository` | Injected via DI |
| `random` | `Random` | Use `Random.Shared` in production; inject a seeded instance in tests |
| `logger` | `ILogger<SpawnCoinsCommandHandler>` | Structured logger |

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

**Sending the command from an application service:**

```csharp
await mediator.Send(new SpawnCoinsCommand(game.Id));
```

**Checking free tile count before spawning (optional diagnostic):**

```csharp
var freeTiles = game.Board.GetFreeTiles();
Console.WriteLine($"{freeTiles.Count} tiles available for coin spawn on turn {game.CurrentTurnNumber}");
```

**Previewing the spawn schedule for turn 1:**

```csharp
var schedule = CoinSpawnSchedule.For(1, Random.Shared);
// Returns between 9 and 13 CoinType.Silver entries
Console.WriteLine($"Turn 1 will spawn {schedule.Count} silver coin(s)");
```

**Checking whether a specific position is blocked:**

```csharp
bool blocked = game.Board.IsObstacleCovering(new Position(3, 3));
```

---

## Test Coverage

| Test file | Tests | What is covered |
|-----------|-------|-----------------|
| `CoinSpawnScheduleTests.cs` | 16 | Turn 1 silver count bounds (9–13), turn 2–3 silver count bounds (2–4) with multi-seed verification, turn 4 always 4 gold, turn 5 always 3 gold, `DomainException` for turns 0, 6, and negative |
| `CoinSpawningTests.cs` | 22 | `SpawnCoins` outside `CoinSpawn` phase, spawn on Rock/Lake/interior Lake/occupied-coin/occupied-piece tiles all throw; spawn on free tile places Silver and Gold; `CoinsSpawned` event raised with correct `GameId`, `TurnNumber`, coin count, and positions; `GetFreeTiles` on empty board returns 64, excludes Rock tiles, Lake tiles, occupied coin tiles, occupied piece tiles, and combinations |

---

## Related Pages

- [Board and Tiles](Board-and-Tiles) — `Board`, `Tile`, `Rock`, `Lake`, `Fence`
- [Domain Model](Domain-Model) — `Position`, `CoinType`, `DomainException`
- [Game Rules](Game-Rules) — `Game` aggregate, `TurnPhase`, domain events, turn flow
