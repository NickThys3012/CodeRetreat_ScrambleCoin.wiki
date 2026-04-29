# Board and Tiles

> **Last updated:** issues #5, #10, #11 — Board & Tile domain model · Piece placement entry-point helpers · Movement validity helper

## Overview

The board subsystem models the physical 8×8 grid on which ScrambleCoin is played. It is composed of `Board` (the grid container), `Tile` (individual cells), `Coin` (collectible tokens), and three obstacle types (`Rock`, `Lake`, `Fence`). The board is responsible for tracking tile occupancy, managing obstacles, and answering movement-passability queries.

## Key Concepts

| Term | Definition |
|------|-----------|
| **Tile** | A single cell on the grid identified by a `Position` |
| **Occupant** | The object currently on a tile — either a `Coin`, a `Piece`, or `null` |
| **Obstacle** | An impassable element placed on the board before the game starts |
| **Passable** | A move from tile A to tile B is passable when no obstacle blocks it |
| **Edge tile** | A tile on the outer border of the board (row 0, row 7, col 0, or col 7) — 28 tiles total |
| **Corner tile** | One of the 4 tiles where two edges meet: `(0,0)`, `(0,7)`, `(7,0)`, `(7,7)` |
| **Entry point** | A tile that is valid for piece placement, governed by the piece's `EntryPointType` |

---

## Public API Reference

### `Board`

**Namespace:** `ScrambleCoin.Domain.Entities`

The 8×8 game board. Manages the tile grid, obstacles, and passability queries.

| Member | Type | Description |
|--------|------|-------------|
| `Size` | `const int` = `8` | Board dimension (both width and height) |
| `Board()` | constructor | Initialises all 64 tiles with their positions |
| `GetTile(Position position)` | `Tile` | Returns the tile at the given position. Throws `DomainException` if position is out of bounds |
| `AddRock(Rock rock)` | `void` | Registers a rock obstacle on the board |
| `AddLake(Lake lake)` | `void` | Registers a lake obstacle on the board |
| `AddFence(Fence fence)` | `void` | Registers a fence obstacle on the board |
| `IsPassable(Position from, Position to)` | `bool` | Returns `true` if a piece may move from `from` to `to` (see passability rules below). Throws `DomainException` if the two positions are not adjacent |
| `GetAllCoins()` | `IReadOnlyList<Tile>` | Returns all tiles whose occupant is a `Coin` |
| `GetAllOccupiedTiles()` | `IReadOnlyList<Tile>` | Returns all tiles with any occupant (coin or piece) |
| `GetAllObstacles()` | `BoardObstacles` | Returns a snapshot of all rocks, lakes, and fences |
| `IsEdgeTile(Position position)` | `bool` | Returns `true` if `position` is on any board edge (row = 0 or 7, or col = 0 or 7) |
| `IsCornerTile(Position position)` | `bool` | Returns `true` if `position` is one of the 4 corner tiles |
| `IsValidEntryPoint(Position position, EntryPointType entryPointType)` | `bool` | Returns `true` if `position` satisfies the entry-point constraint for the given `EntryPointType`. Throws `DomainException` for unknown enum values |
| `IsObstacleCovering(Position position)` | `bool` | Returns `true` if a `Rock` or `Lake` covers `position`. Fences are on tile edges and are not included |
| `GetFreeTiles()` | `IReadOnlyList<Tile>` | Returns all tiles that are empty and not covered by a `Rock` or `Lake` |
| `HasAnyValidMove(Position currentPos, MovementType movementType)` | `bool` | Returns `true` if the piece at `currentPos` has at least one reachable adjacent tile given `movementType`. A tile is reachable if it is within bounds, passable (`IsPassable`), and not occupied by another piece. Used by `Game.MoveAllPieces` to allow empty segments for fully-blocked pieces. |

#### `BoardObstacles` record

```csharp
public sealed record BoardObstacles(
    IReadOnlyList<Rock>  Rocks,
    IReadOnlyList<Lake>  Lakes,
    IReadOnlyList<Fence> Fences);
```

Returned by `Board.GetAllObstacles()`.

---

### `Tile`

**Namespace:** `ScrambleCoin.Domain.Entities`

A single cell on the 8×8 board.

| Member | Type | Description |
|--------|------|-------------|
| `Position` | `Position` | The cell's coordinates |
| `Occupant` | `object?` | Current occupant — `Coin`, `Piece`, or `null` |
| `IsEmpty` | `bool` | `true` when `Occupant` is `null` |
| `AsCoin` | `Coin?` | Casts `Occupant` to `Coin`, or `null` if occupant is not a coin |
| `AsPiece` | `Piece?` | Casts `Occupant` to `Piece`, or `null` if occupant is not a piece |
| `SetOccupant(object? occupant)` | `void` | Places a coin or piece on the tile. Throws `ArgumentException` if the occupant is not a `Coin`, `Piece`, or `null` |
| `ClearOccupant()` | `void` | Sets `Occupant` to `null` |

**Throws `ArgumentException`** (not `DomainException`) from `SetOccupant` when an unsupported type is passed.

---

### `Coin`

**Namespace:** `ScrambleCoin.Domain.Entities`

An immutable token placed on a tile. Collected by pieces when they move through or land on a tile.

| Member | Type | Description |
|--------|------|-------------|
| `CoinType` | `CoinType` | Whether the coin is silver or gold |
| `Value` | `int` | Point value — `(int)CoinType` (Silver = 1, Gold = 3) |
| `Coin(CoinType coinType)` | constructor | Creates a coin of the given type |

---

### `Rock`

**Namespace:** `ScrambleCoin.Domain.Obstacles`

A single-tile impassable obstacle.

| Member | Type | Description |
|--------|------|-------------|
| `Position` | `Position` | The tile the rock occupies |
| `Rock(Position position)` | constructor | Creates a rock at the given position |

---

### `Lake`

**Namespace:** `ScrambleCoin.Domain.Obstacles`

A 2×2 impassable obstacle. Defined by its top-left corner; covers four tiles.

| Member | Type | Description |
|--------|------|-------------|
| `TopLeft` | `Position` | Top-left corner of the lake |
| `CoveredPositions` | `IReadOnlyList<Position>` | All four positions covered: `(r,c)`, `(r,c+1)`, `(r+1,c)`, `(r+1,c+1)` |
| `Lake(Position topLeft)` | constructor | Throws `DomainException` if the 2×2 area would extend beyond row 7 or col 7 |
| `Covers(Position position)` | `bool` | Returns `true` if the lake covers the given position |

**Throws `DomainException`** when `topLeft.Row + 1 > 7` or `topLeft.Col + 1 > 7`.

---

### `Fence`

**Namespace:** `ScrambleCoin.Domain.Obstacles`

An obstacle placed on the **edge between two orthogonally adjacent tiles**. Blocks movement across that edge.

| Member | Type | Description |
|--------|------|-------------|
| `From` | `Position` | One side of the fenced edge |
| `To` | `Position` | The other side of the fenced edge |
| `Fence(Position from, Position to)` | constructor | Throws `DomainException` if `from` and `to` are not orthogonally adjacent |
| `IsOnEdge(Position a, Position b)` | `bool` | Returns `true` if this fence lies on the edge between `a` and `b` (direction-independent) |

**Throws `DomainException`** when `from` and `to` are not orthogonally adjacent.

---

## Invariants & Rules

### Entry-point validation (`Board.IsValidEntryPoint`)

When a piece is placed on the board during `PlacePhase`, the target tile must satisfy the piece's `EntryPointType` constraint:

| `EntryPointType` | Required tile | Helper used |
|-----------------|---------------|-------------|
| `Borders` | Any edge tile (row = 0 or 7, col = 0 or 7) | `IsEdgeTile` |
| `Corners` | One of the 4 corner tiles | `IsCornerTile` |
| `Anywhere` | Any free tile (no additional positional restriction) | — |

`IsValidEntryPoint` throws `DomainException` for unknown `EntryPointType` values. Note: the method only validates the **position** rule; obstacle and occupancy checks are the caller's responsibility (enforced by `Game.PlacePiece` / `Game.ReplacePiece`).

### Passability (`Board.IsPassable`)

A move from `from` to `to` is **blocked** when any of the following are true:

| Condition | Reason |
|-----------|--------|
| `to` is a `Rock` position | Rock occupies the destination tile |
| `to` is covered by a `Lake` | Lake occupies the destination tile |
| Move is **orthogonal** and a `Fence` exists on the `from`→`to` edge | Fence directly blocks the path |
| Move is **diagonal** and two fences form an L-corner at the `from`-side intersection | Diagonal cut blocked at the source corner |
| Move is **diagonal** and two fences form an L-corner at the `to`-side intersection | Diagonal cut blocked at the destination corner |

`IsPassable` throws `DomainException` when `from` and `to` are not adjacent (neither orthogonally nor diagonally).

### Other invariants

- A `Lake` top-left position must satisfy `row ≤ 6` and `col ≤ 6` (so the 2×2 stays within the board).
- A `Fence` must connect two orthogonally adjacent tiles; diagonal fence edges are not valid.
- `Tile.SetOccupant` only accepts `Coin`, `Piece`, or `null`; any other type throws `ArgumentException`.

### Movement validity (`Board.HasAnyValidMove`)

`HasAnyValidMove(Position currentPos, MovementType movementType)` returns `true` when at least one adjacent tile is reachable from `currentPos` for the given movement type. A candidate tile is considered reachable when all three conditions hold:

1. It is within board bounds.
2. `IsPassable(currentPos, candidate)` returns `true` (no blocking Rock, Lake, or Fence).
3. The tile is not occupied by another piece.

Deltas checked per `MovementType`:

| `MovementType` | Directions checked |
|---------------|-------------------|
| `Orthogonal` | Up, Down, Left, Right (4 directions) |
| `Diagonal` | Four diagonal directions (4 directions) |
| `AnyDirection` | All 8 adjacent directions |

`HasAnyValidMove` is used exclusively by `Game.MoveAllPieces` to determine whether an empty segment is permitted for a piece. It does **not** throw; it silently skips out-of-bounds or `IsPassable`-throwing candidates.

## Examples

```csharp
var board = new Board();

// Place a coin
var tile = board.GetTile(new Position(3, 4));
tile.SetOccupant(new Coin(CoinType.Silver));
Console.WriteLine(tile.AsCoin?.Value); // 1

// Add obstacles
board.AddRock(new Rock(new Position(0, 0)));
board.AddLake(new Lake(new Position(2, 2))); // covers (2,2),(2,3),(3,2),(3,3)
board.AddFence(new Fence(new Position(1, 1), new Position(1, 2)));

// Check passability
board.IsPassable(new Position(1, 1), new Position(1, 2)); // false — fence blocks it
board.IsPassable(new Position(1, 0), new Position(0, 0)); // false — rock at (0,0)
board.IsPassable(new Position(4, 4), new Position(4, 5)); // true — no obstacles

// Entry-point queries (used during PlacePhase)
board.IsEdgeTile(new Position(0, 3));   // true  — top edge
board.IsEdgeTile(new Position(4, 4));   // false — inner tile
board.IsCornerTile(new Position(0, 0)); // true  — top-left corner
board.IsCornerTile(new Position(0, 3)); // false — edge but not corner

board.IsValidEntryPoint(new Position(0, 5), EntryPointType.Borders);  // true
board.IsValidEntryPoint(new Position(4, 4), EntryPointType.Borders);  // false
board.IsValidEntryPoint(new Position(7, 7), EntryPointType.Corners);  // true
board.IsValidEntryPoint(new Position(7, 3), EntryPointType.Corners);  // false
board.IsValidEntryPoint(new Position(4, 4), EntryPointType.Anywhere); // true

// Find free tiles for placement
var freeTiles = board.GetFreeTiles(); // excludes tiles with occupants or obstacle coverage

// Check whether a piece at (4,4) with Orthogonal movement has any valid move
board.HasAnyValidMove(new Position(4, 4), MovementType.Orthogonal); // true if any orthogonal neighbour is free & passable
board.HasAnyValidMove(new Position(4, 4), MovementType.Diagonal);   // true if any diagonal neighbour is free & passable
```

## Related Pages

- [Domain Model](Domain-Model)
- [Pieces](Pieces)
- [Game Rules](Game-Rules)
