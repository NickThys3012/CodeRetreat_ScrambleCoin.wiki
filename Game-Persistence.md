# Game Persistence

> **Last updated:** issue #35 — EF Core game persistence — map Game aggregate to SQL

## Overview

The `GameRepository` provides durable storage for the `Game` aggregate using **EF Core 9** and a **SQL Server** backend. Game state survives server restarts: every call to `SaveAsync` writes a complete snapshot of the aggregate to the `Games` table; `GetByIdAsync` reconstructs a fully operational `Game` object from that snapshot.

The Domain layer has **zero EF Core dependencies**. A dedicated persistence model (`GameRecord`) lives in the Infrastructure layer and acts as the boundary between EF Core and the domain. The `GameRepository` translates between the two representations.

---

## Architecture

```
Domain          Application          Infrastructure                 Database
──────────────────────────────────────────────────────────────────────────────
Game            IGameRepository  ←── GameRepository               Games table
                                      │
                                      ├── ExtractRecord()           GameRecord
                                      │     (Game → POCO + JSON)
                                      │
                                      └── ReconstructGame()         GameRecord
                                            (POCO + JSON → Game)
```

The `IGameRepository` interface is defined in `ScrambleCoin.Application.Interfaces` and registered in DI as:

```csharp
builder.Services.AddScoped<IGameRepository, GameRepository>();
```

---

## Key Concepts

| Term | Description |
|------|-------------|
| **Persistence model** | `GameRecord` POCO — the EF Core entity. Contains only scalar columns and JSON string columns. Never used outside the Infrastructure layer. |
| **JSON column** | A `nvarchar(max)` column that holds a serialised JSON document. Used for all complex nested types (board state, lineups, scores, tracking sets). |
| **Round-trip** | The combined `SaveAsync` → `GetByIdAsync` path that produces a `Game` equivalent to the original (same field values, ready for domain operations). |
| **Reflection hydration** | Private backing fields and private-setter properties on `Game` that cannot be set through public API are populated via `System.Reflection` during reconstruction. |

---

## `GameRecord` — Persistence POCO

**Namespace:** `ScrambleCoin.Infrastructure.Persistence.Records`

`GameRecord` is the EF Core entity. Each instance corresponds to exactly one row in the `Games` table.

| C# Property | SQL Column | Type | Nullable | Description |
|-------------|------------|------|----------|-------------|
| `Id` | `Id` | `uniqueidentifier` PK | No | Game identity; `ValueGeneratedOnAdd` |
| `PlayerOne` | `PlayerOne` | `uniqueidentifier` | No | Player one's ID |
| `PlayerTwo` | `PlayerTwo` | `uniqueidentifier` | No | Player two's ID |
| `Status` | `Status` | `int` | No | `GameStatus` enum cast to int |
| `TurnNumber` | `TurnNumber` | `int` | No | Current turn counter |
| `CurrentPhase` | `CurrentPhase` | `int` | Yes | `TurnPhase` enum cast to int; `null` when no phase is active |
| `MovePhaseActivePlayer` | `MovePhaseActivePlayer` | `uniqueidentifier` | Yes | The player currently in MovePhase; `null` otherwise |
| `ScoresJson` | `Scores` | `nvarchar(max)` | No | JSON: `Dictionary<Guid, int>` |
| `PiecesOnBoardJson` | `PiecesOnBoard` | `nvarchar(max)` | No | JSON: `Dictionary<Guid, int>` (pieces each player has on the board) |
| `PlacePhaseDoneJson` | `PlacePhaseDone` | `nvarchar(max)` | No | JSON: `string[]` of player GUIDs that have acted in the current PlacePhase |
| `MovedPieceIdsJson` | `MovedPieceIds` | `nvarchar(max)` | No | JSON: `string[]` of piece GUIDs that have already moved this MovePhase |
| `LineupPlayerOneJson` | `LineupPlayerOne` | `nvarchar(max)` | Yes | JSON: `PieceDto[]`; `null` until PlayerOne submits a lineup |
| `LineupPlayerTwoJson` | `LineupPlayerTwo` | `nvarchar(max)` | Yes | JSON: `PieceDto[]`; `null` until PlayerTwo submits a lineup |
| `BoardStateJson` | `BoardState` | `nvarchar(max)` | No | JSON: `BoardStateDto` (all obstacles + tile occupants) |

> **Note:** The C# property names include a `Json` suffix for clarity; the actual SQL column names do not (mapped via `HasColumnName` in `OnModelCreating`).

---

## JSON DTOs

All DTOs are `internal sealed record` types in `ScrambleCoin.Infrastructure.Persistence.Records`. They exist only to cross the serialisation boundary and are never exposed outside Infrastructure.

### `PositionDto`
```csharp
internal sealed record PositionDto(int Row, int Col);
```
Serialised form of a board `Position`.

### `RockDto`
```csharp
internal sealed record RockDto(int Row, int Col);
```
Serialised form of a `Rock` obstacle (single tile).

### `LakeDto`
```csharp
internal sealed record LakeDto(int TopLeftRow, int TopLeftCol);
```
Serialised form of a `Lake` obstacle. Only the top-left tile of the 2×2 area is stored.

### `FenceDto`
```csharp
internal sealed record FenceDto(int FromRow, int FromCol, int ToRow, int ToCol);
```
Serialised form of a `Fence` obstacle. The two orthogonally adjacent tile positions define the blocked edge.

### `TileOccupantDto`
```csharp
internal sealed record TileOccupantDto(
    int Row, int Col,
    bool IsCoin, int? CoinType, Guid? PieceId);
```
Represents one occupied tile. Exactly one of `CoinType` or `PieceId` is set:
- `IsCoin = true` → `CoinType` holds the `CoinType` enum value.
- `IsCoin = false` → `PieceId` holds the piece's GUID.

### `BoardStateDto`
```csharp
internal sealed record BoardStateDto(
    List<RockDto> Rocks,
    List<LakeDto> Lakes,
    List<FenceDto> Fences,
    List<TileOccupantDto> Occupants);
```
Complete snapshot of all board obstacles and all occupied tiles. Stored in the `BoardState` JSON column.

### `PieceDto`
```csharp
internal sealed record PieceDto(
    Guid Id, string Name, Guid PlayerId,
    int EntryPointType, int MovementType,
    int MaxDistance, int MovesPerTurn,
    int? PositionRow, int? PositionCol);
```
Serialised form of a `Piece`, including its current board position (`null` when the piece has not yet been placed). Stored in the `LineupPlayerOne` / `LineupPlayerTwo` JSON columns.

---

## `GameRepository`

**Namespace:** `ScrambleCoin.Infrastructure.Persistence`  
**Implements:** `ScrambleCoin.Application.Interfaces.IGameRepository`

### `GetByIdAsync(Guid id, CancellationToken)`

Loads a `GameRecord` from EF Core by primary key and reconstructs the full `Game` aggregate.

**Throws:** `InvalidOperationException` — if no record exists with the given `id`.

**Reconstruction steps:**
1. Deserialise piece DTOs for both lineups.
2. Materialise `Piece` domain objects (without positions).
3. Reconstruct `Board` with all obstacles (rocks, lakes, fences).
4. Place tile occupants (coins and pieces) onto the board; restore each piece's `Position` in the process.
5. Construct `Game` via its public constructor.
6. Restore private-setter properties (`Status`, `TurnNumber`, `CurrentPhase`, `MovePhaseActivePlayer`) via reflection.
7. Restore `LineupPlayerOne` / `LineupPlayerTwo` via reflection (bypasses the `WaitingForBots` guard that `SetLineup` enforces).
8. Restore readonly `Dictionary` fields (`_scores`, `_piecesOnBoard`) by clearing and repopulating them in-place via reflection.
9. Restore readonly `HashSet` fields (`_placePhaseDone`, `_movedPieceIds`) in-place via reflection.
10. Clear any domain events raised by the constructor.

### `SaveAsync(Game game, CancellationToken)`

Persists the current state of a `Game` aggregate atomically.

- If the game does not yet exist in the database, it is inserted (`_context.Games.Add`).
- If it already exists, `CurrentValues.SetValues` is used to update all columns in-place.
- `SaveChangesAsync` commits the transaction.
- `game.ClearDomainEvents()` is called after a successful save — domain events are transient and are not stored.

---

## `ScrambleCoinDbContext`

**Namespace:** `ScrambleCoin.Infrastructure.Persistence`

| Member | Description |
|--------|-------------|
| `DbSet<GameRecord> Games` | Maps to the `Games` table |
| `OnModelCreating` | Configures the `GameRecord` entity: primary key, required columns, column name aliases for JSON properties |

---

## `DesignTimeDbContextFactory`

**Namespace:** `ScrambleCoin.Infrastructure.Persistence`

Enables `dotnet ef` tooling to create and run migrations from the Infrastructure project without requiring a running Web host or a live database connection.

```bash
# Add a migration (run from the Infrastructure project directory)
dotnet ef migrations add <MigrationName> \
  --project src/ScrambleCoin.Infrastructure \
  --startup-project src/ScrambleCoin.Web

# Apply migrations to the database
dotnet ef database update \
  --project src/ScrambleCoin.Infrastructure \
  --startup-project src/ScrambleCoin.Web
```

The factory uses a localdb connection string for design-time purposes only. Production connection strings come from environment variables / Azure App Configuration.

---

## EF Core Migration

**Migration name:** `20260430190239_AddGameTable`

Creates the `Games` table with all scalar and JSON columns. The `Down` method drops the table entirely.

Applied with:
```bash
dotnet ef database update --project src/ScrambleCoin.Infrastructure --startup-project src/ScrambleCoin.Web
```

Or automatically on container startup (see [Release and Deploy](Release-and-Deploy)).

---

## Invariants & Rules

- **Domain isolation** — the Domain layer has no reference to EF Core. `GameRecord` and all DTOs are Infrastructure-internal.
- **Atomic save** — `SaveAsync` issues a single `SaveChangesAsync` call; the entire game state is written as one database transaction.
- **Domain events are transient** — events raised during gameplay are cleared after `SaveAsync` succeeds; they are never stored in the database.
- **In-place collection updates** — readonly `Dictionary` and `HashSet` fields on `Game` are modified in-place (`.Clear()` + repopulate) rather than replaced, because the fields are `readonly` C# references.
- **Reflection scope** — only `BindingFlags.NonPublic | BindingFlags.Instance` fields and properties on `Game` are accessed; no other types are manipulated via reflection.
- **`GetByIdAsync` throws on miss** — callers must handle `InvalidOperationException` when a game ID does not exist; there is no `null` / `Optional` return.
- **JSON serialisation** — `JsonSerializerOptions` uses `PropertyNameCaseInsensitive = true`. `Guid` dictionary keys are serialised as strings (JSON objects cannot have non-string keys).

---

## Examples

### Save a new game

```csharp
var game = new Game(Guid.NewGuid(), playerOneId, playerTwoId, board);
await gameRepository.SaveAsync(game);
```

### Load a game and advance it

```csharp
var game = await gameRepository.GetByIdAsync(gameId);
game.StartGame(); // domain operation
await gameRepository.SaveAsync(game); // persists updated state
```

### Check player scores after a round-trip

```csharp
var saved = await gameRepository.GetByIdAsync(gameId);
int score = saved.Scores[playerOneId]; // fully hydrated IReadOnlyDictionary
```

---

## Related Pages

- [Architecture](Architecture) — layer boundaries and dependency rules
- [Game Rules](Game-Rules) — `Game` aggregate, `GameStatus`, turn flow, domain events
- [Pieces](Pieces) — `Piece`, `Lineup`, `MovementType`, `EntryPointType`
- [Board and Tiles](Board-and-Tiles) — `Board`, `Tile`, `Coin`, obstacle types
