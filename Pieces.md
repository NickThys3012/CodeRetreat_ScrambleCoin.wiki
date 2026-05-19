# Pieces

> **Last updated:** issue #6, #44 — Piece domain model · Jump movement type

## Overview

A piece is a player's figurine placed on the board and moved each turn to collect coins. Each piece has a unique identity, an owner, movement characteristics, and an entry-point constraint that controls where it can be placed. Before a game starts, each player submits a `Lineup` — an immutable, ordered selection of exactly five pieces.

## Key Concepts

| Term | Definition |
|------|-----------|
| **Piece** | A player-owned figurine that moves on the board collecting coins |
| **Entry point** | The set of tiles where a piece may be placed when entering the board |
| **Movement type** | The set of directions a piece may move |
| **Max distance** | The maximum number of tiles the piece may travel in one move action |
| **Moves per turn** | How many move actions the piece must use per turn; all must be consumed |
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
| `MovementType` | `MovementType` | Controls the allowed movement directions |
| `MaxDistance` | `int` | Maximum tiles per move action (≥ 1) |
| `MovesPerTurn` | `int` | Number of move actions per turn; all must be used (≥ 1) |
| `IsOnBoard` | `bool` | `true` when `Position` is not `null` |
| `Piece(Guid id, string name, Guid playerId, EntryPointType, MovementType, int maxDistance, int movesPerTurn)` | constructor | Full constructor; throws `DomainException` for invalid arguments |
| `Piece(string name, Guid playerId, EntryPointType, MovementType, int maxDistance, int movesPerTurn)` | constructor | Convenience constructor that auto-generates `Id` |
| `PlaceAt(Position position)` | `void` | Sets `Position` to the given value. Throws `DomainException` if `position` is `null` |
| `RemoveFromBoard()` | `void` | Sets `Position` to `null`; the piece is no longer on the board |

**Throws `DomainException`** in the constructor when:
- `name` is `null` or whitespace
- `maxDistance < 1`
- `movesPerTurn < 1`

**Throws `DomainException`** from `PlaceAt` when `position` is `null`.

---

### `MovementType`

**Namespace:** `ScrambleCoin.Domain.Enums`

Determines the directions in which a piece may move and the movement behavior.

| Value | Description |
|-------|-------------|
| `Orthogonal` | Up, down, left, right (cardinal directions only) |
| `Diagonal` | Four diagonal directions only |
| `AnyDirection` | Any of the eight directions (orthogonal or diagonal) |
| `Charge` | Slides automatically in one orthogonal direction until blocked by obstacle, piece, fence, or board edge; player specifies direction only; collects coins along entire slide path |
| `Jump` | Teleports directly to destination, ignoring obstacles and pieces along the path; only collects coins at the destination tile |

**Note:** Jump uses Chebyshev distance (max of |Δrow|, |Δcol|) to determine if the destination is within range. Charge automatically computes the slide distance. See [Movement Types](Movement-Types) for complete details, and [Charge Movement](Charge-Movement) for Charge-specific rules.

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
- A `Lineup` contains exactly **5** pieces with **unique** `Id`s.
- Lineup equality is **order-dependent**: `[A, B, C, D, E] ≠ [B, A, C, D, E]`.
- A maximum of **3 pieces per player** may be on the board at any time (enforced by the `Game` aggregate).

## Examples

```csharp
var playerId = Guid.NewGuid();

// Create a piece (Id auto-generated)
var mickey = new Piece(
    name:          "Mickey Mouse",
    playerId:      playerId,
    entryPointType: EntryPointType.Borders,
    movementType:  MovementType.Orthogonal,
    maxDistance:   3,
    movesPerTurn:  1);

// Place it on the board
mickey.PlaceAt(new Position(0, 3));
Console.WriteLine(mickey.IsOnBoard); // true
Console.WriteLine(mickey.Position);  // (0, 3)

// Remove from board (e.g. replaced by player)
mickey.RemoveFromBoard();
Console.WriteLine(mickey.IsOnBoard); // false

// Build a lineup of 5 pieces
var lineup = new Lineup(new[] { mickey, minnie, donald, goofy, scrooge });
Console.WriteLine(lineup.Pieces.Count); // 5
```

## Related Pages

- [Domain Model](Domain-Model)
- [Board and Tiles](Board-and-Tiles)
- [Game Rules](Game-Rules)
