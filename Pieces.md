# Pieces

> **Last updated:** issue #6, #44, #48, #59 — Piece domain model · Jump movement type · Multi-step movement sequences · Piece turn-availability conditions

## Overview

A piece is a player's figurine placed on the board and moved each turn to collect coins. Each piece has a unique identity, an owner, movement characteristics, and an entry-point constraint that controls where it can be placed. Before a game starts, each player submits a `Lineup` — an immutable, ordered selection of exactly five pieces.

Most pieces move once per turn with uniform movement constraints. However, **multi-step pieces** (e.g., Cogsworth, Lumiere) perform multiple sequential moves in a single turn, with distinct movement constraints for each segment. See [Multi-Step Movement](Piece-Movement-Multi-Step) for details.

## Key Concepts

| Term | Definition |
|------|-----------|
| **Piece** | A player-owned figurine that moves on the board collecting coins |
| **Entry point** | The set of tiles where a piece may be placed when entering the board |
| **Movement type** | The set of directions a piece may move |
| **Max distance** | The maximum number of tiles the piece may travel in one move action |
| **Moves per turn** | How many move actions the piece must use per turn; all must be consumed |
| **Movement pattern** | Per-segment movement constraints for multi-step pieces (movement type + max distance per segment) |
| **Lineup** | An immutable ordered collection of exactly 5 pieces submitted before the game |

---

## Public API Reference

### `Piece`

**Namespace:** `ScrambleCoin.Domain.Entities`

A player's piece that can be placed on the board and moved around.

| Member | Type | Description |
|--------|------|-------------|
| `Id` | `Guid` | Unique identifier for this piece |
| `Name` | `string` | Display name (e.g. `"Mickey Mouse"`); must not be null or whitespace |
| `PlayerId` | `Guid` | Identifier of the owning player |
| `Position` | `Position?` | Current board position; `null` when the piece has not been placed yet |
| `EntryPointType` | `EntryPointType` | Controls which tiles are valid when placing the piece |
| `MovementType` | `MovementType` | Controls the allowed movement directions (base type; see `MovementPatterns` for multi-step pieces) |
| `MaxDistance` | `int` | Maximum tiles per move action (≥ 1); base value (see `MovementPatterns` for multi-step pieces) |
| `MovesPerTurn` | `int` | Number of move actions per turn; all must be used (≥ 1) |
| `MovementPatterns` | `IReadOnlyList<MovementPattern>` | Per-segment movement constraints for multi-step sequences. Count equals `MovesPerTurn`. For single-move pieces, contains one default pattern matching base `MovementType` and `MaxDistance` |
| `AvailableFromTurn` | `int?` | Earliest turn (1-based) at which this piece may be placed on the board. `null` means no restriction (placeable from turn 1). Must be ≥ 1 when set. Enforced by `Game.PlacePiece` and `Game.ReplacePiece` |
| `IsOnBoard` | `bool` | `true` when `Position` is not `null` |
| `Piece(Guid id, string name, Guid playerId, EntryPointType, MovementType, int maxDistance, int movesPerTurn, int? availableFromTurn = null)` | constructor | Full constructor; throws `DomainException` for invalid arguments |
| `Piece(string name, Guid playerId, EntryPointType, MovementType, int maxDistance, int movesPerTurn, int? availableFromTurn = null)` | constructor | Convenience constructor that auto-generates `Id` |
| `PlaceAt(Position position)` | `void` | Sets `Position` to the given value. Throws `DomainException` if `position` is `null` |
| `RemoveFromBoard()` | `void` | Sets `Position` to `null`; the piece is no longer on the board |

**Throws `DomainException`** in the constructor when:
- `name` is `null` or whitespace
- `maxDistance < 1`
- `movesPerTurn < 1`
- `availableFromTurn` is supplied and `< 1`
- `movementPatterns` is provided but `movementPatterns.Count != movesPerTurn`

**Throws `DomainException`** from `PlaceAt` when `position` is `null`.

---

### `MovementPattern`

**Namespace:** `ScrambleCoin.Domain.ValueObjects`

Represents movement constraints for a single segment of a multi-step movement sequence.

| Member | Type | Description |
|--------|------|-------------|
| `MovementType` | `MovementType` | The allowed directions for this segment |
| `MaxDistance` | `int` | Maximum tiles this segment may cover (≥ 1) |
| `MovementPattern(MovementType, int maxDistance)` | constructor | Creates a pattern; throws `DomainException` if `maxDistance < 1` |
| `Equals(object?)` | `bool` | Equality based on both `MovementType` and `MaxDistance` |
| `GetHashCode()` | `int` | Hash code for use in collections |

See [Multi-Step Movement](Piece-Movement-Multi-Step) for detailed information about constructing and using movement patterns.

---

### `MovementType`

**Namespace:** `ScrambleCoin.Domain.Enums`

Determines the directions in which a piece may move and the movement behavior.

| Value | Description |
|-------|-------------|
| `Orthogonal` | Up, down, left, right (cardinal directions only) |
| `Diagonal` | Four diagonal directions only |
| `AnyDirection` | Any of the eight directions (orthogonal or diagonal) |
| `Jump` | Teleports directly to destination, ignoring obstacles and pieces along the path; only collects coins at the destination tile |

**Note:** Jump uses Chebyshev distance (max of |Δrow|, |Δcol|) to determine if the destination is within range. See [Game Rules — Jump Movement](Game-Rules#jump-movement-issue-44) for complete details.

---

### `EntryPointType`

**Namespace:** `ScrambleCoin.Domain.Enums`

Determines which tiles on the board are valid when a player places (or re-places) a piece.

| Value | Description |
|-------|-------------|
| `Borders` | Any tile on the outer edge of the board (row 0, row 7, col 0, or col 7) |
| `Corners` | Only the four corner tiles: `(0,0)`, `(0,7)`, `(7,0)`, `(7,7)` |
| `Anywhere` | Any free tile on the board |

---

### `Lineup`

**Namespace:** `ScrambleCoin.Domain.ValueObjects`

An immutable, ordered selection of exactly 5 pieces submitted by a player before the game starts. Equality is order-dependent and based on piece `Id`s.

| Member | Type | Description |
|--------|------|-------------|
| `RequiredPieceCount` | `const int` = `5` | The fixed size of every lineup |
| `Pieces` | `IReadOnlyList<Piece>` | The ordered list of pieces in this lineup |
| `Lineup(IEnumerable<Piece> pieces)` | constructor | Creates a lineup; throws `DomainException` for invalid inputs (see below) |
| `Equals(Lineup?)` | `bool` | Order-dependent equality by piece `Id` sequence |

Implements `IEquatable<Lineup>`, `==`, and `!=`.

**Throws `DomainException`** in the constructor when:
- `pieces` is `null`
- The collection does not contain exactly 5 pieces
- Any piece in the collection is `null`
- Any two pieces share the same `Id` (duplicates)

---

## Invariants & Rules

- Every `Piece` must have a non-empty `Name`.
- `MaxDistance` must be at least `1`.
- `MovesPerTurn` must be at least `1`. When `MovesPerTurn > 1`, all move actions must be consumed on each turn — partial use is not allowed.
- `MovementPatterns.Count` must equal `MovesPerTurn`.
- For single-move pieces, if `movementPatterns` is `null` in the constructor, a default pattern is auto-generated matching the base `MovementType` and `MaxDistance`.
- A `Lineup` contains exactly **5** pieces with **unique** `Id`s.
- Lineup equality is **order-dependent**: `[A, B, C, D, E] ≠ [B, A, C, D, E]`.
- A maximum of **3 pieces per player** may be on the board at any time (enforced by the `Game` aggregate).
- A piece with `AvailableFromTurn = N` may not be placed (or used as the *new* piece in a replace) while `Game.TurnNumber < N`. Starter pieces have no restriction.

---

## Turn-availability conditions

Some pieces have a *Play Condition* in [`SCRAMBLECOIN_OVERVIEW.md`](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/blob/main/SCRAMBLECOIN_OVERVIEW.md) that prevents them from being placed before a specific turn. The catalogue in `PieceFactory` wires these as follows:

| Piece | `AvailableFromTurn` |
|-------|--------------------:|
| Remy | 2 |
| Elsa | 2 |
| Daisy | 2 |
| Mike Wazowski | 3 |
| Scar | 3 |
| Rapunzel | 3 |
| Merlin | 4 |

All other pieces in the catalogue (including the starter set Mickey, Minnie, Donald, Goofy, Scrooge) have `AvailableFromTurn = null` and are placeable from turn 1.

> ℹ️ This list reflects only the pieces currently wired in `PieceFactory`. EVE and Oswald appear in the overview but are not yet in the catalogue; restrictions will be added when they are wired.

### Enforcement

Both `Game.PlacePiece` and `Game.ReplacePiece` (on the *new* piece) reject early placement with a `DomainException`:

```
Piece '<Name>' (<pieceId>) cannot be placed before turn <N>. Current turn: <M>.
```

The restriction applies only at placement time. A piece already on the board is unaffected (the situation is unreachable in normal play).

### Bot guidance

The `PieceDto` returned by `GET /api/games/{gameId}/state` exposes the value as `availableFromTurn` (nullable int). Bots should filter their lineup before deciding which piece to place:

```csharp
var placeable = state.YourPieces
    .Where(p => !p.IsOnBoard)
    .Where(p => p.AvailableFromTurn is null || p.AvailableFromTurn <= state.Turn)
    .ToList();
```

## Examples

### Example 1: Single-Move Piece (Mickey)

```csharp
var playerId = Guid.NewGuid();

// Create Mickey (single-move piece)
var mickey = new Piece(
    name:          "Mickey",
    playerId:      playerId,
    entryPointType: EntryPointType.Borders,
    movementType:  MovementType.Orthogonal,
    maxDistance:   3,
    movesPerTurn:  1);
    // movementPatterns: null (auto-generates default)

// Default pattern auto-generated
Console.WriteLine(mickey.MovesPerTurn);           // 1
Console.WriteLine(mickey.MovementPatterns.Count); // 1
Console.WriteLine(mickey.MovementPatterns[0].MovementType); // Orthogonal
Console.WriteLine(mickey.MovementPatterns[0].MaxDistance);  // 3

// Place it on the board
mickey.PlaceAt(new Position(0, 3));
Console.WriteLine(mickey.IsOnBoard); // true
Console.WriteLine(mickey.Position);  // (0, 3)

// Remove from board
mickey.RemoveFromBoard();
Console.WriteLine(mickey.IsOnBoard); // false
```

### Example 2: Multi-Step Piece (Cogsworth)

```csharp
var playerId = Guid.NewGuid();

// Create Cogsworth using PieceFactory (multi-step piece)
var cogsworth = PieceFactory.Create("Cogsworth", playerId);

// Cogsworth has 2 segments with distinct constraints
Console.WriteLine(cogsworth.MovesPerTurn);           // 2
Console.WriteLine(cogsworth.MovementPatterns.Count); // 2

// Segment 1: AnyDirection, max 1 tile
Console.WriteLine(cogsworth.MovementPatterns[0].MovementType); // AnyDirection
Console.WriteLine(cogsworth.MovementPatterns[0].MaxDistance);  // 1

// Segment 2: Orthogonal, max 2 tiles
Console.WriteLine(cogsworth.MovementPatterns[1].MovementType); // Orthogonal
Console.WriteLine(cogsworth.MovementPatterns[1].MaxDistance);  // 2
```

### Example 3: Custom Multi-Step Piece

```csharp
var playerId = Guid.NewGuid();

// Create a custom 2-move piece: Diagonal 1, then Orthogonal 2
var patterns = new[] {
    new MovementPattern(MovementType.Diagonal, 1),
    new MovementPattern(MovementType.Orthogonal, 2)
};

var customPiece = new Piece(
    name:              "CustomPiece",
    playerId:          playerId,
    entryPointType:    EntryPointType.Borders,
    movementType:      MovementType.Diagonal,  // Base type (informational)
    maxDistance:       2,                      // Base distance (informational)
    movesPerTurn:      2,
    movementPatterns:  patterns);

Console.WriteLine(customPiece.MovementPatterns.Count);  // 2
Console.WriteLine(customPiece.MovementPatterns[0].MovementType); // Diagonal
Console.WriteLine(customPiece.MovementPatterns[1].MovementType); // Orthogonal
```

### Example 4: Build a Lineup

```csharp
var playerId = Guid.NewGuid();

// Create 5 pieces
var mickey   = new Piece("Mickey", playerId, EntryPointType.Borders, MovementType.Orthogonal, 3, 1);
var minnie   = new Piece("Minnie", playerId, EntryPointType.Borders, MovementType.Diagonal, 3, 1);
var donald   = new Piece("Donald", playerId, EntryPointType.Corners, MovementType.AnyDirection, 3, 1);
var goofy    = new Piece("Goofy", playerId, EntryPointType.Corners, MovementType.Jump, 3, 1);
var cogsworth = PieceFactory.Create("Cogsworth", playerId);

// Build a lineup of 5 pieces
var lineup = new Lineup(new[] { mickey, minnie, donald, goofy, cogsworth });
Console.WriteLine(lineup.Pieces.Count); // 5

// Lineups are order-dependent for equality
var lineup2 = new Lineup(new[] { cogsworth, mickey, minnie, donald, goofy });
Console.WriteLine(lineup == lineup2);   // false (different order)
```

## Related Pages

- [Domain Model](Domain-Model) — Value objects and entities in the domain layer
- [Board and Tiles](Board-and-Tiles) — Tile model, obstacles, position validation
- [Movement Types](Movement-Types) — Detailed reference for all movement types
- [Piece Movement Multi-Step](Piece-Movement-Multi-Step) — Multi-step movement sequences (Cogsworth, Lumiere, Remy, Anna, Olaf, Kristoff)
- [Game Rules](Game-Rules) — Movement validation, coin collection, turn sequence
- [Bot API](Bot-API) — `PieceDto.availableFromTurn` exposure for bot decision-making
