# Domain Model

> **Last updated:** issue #8 — Turn structure & phase enforcement

## Overview

The domain layer (`ScrambleCoin.Domain`) contains the core business logic of ScrambleCoin. It has **no external dependencies** — no NuGet packages beyond the .NET runtime. All domain rules are enforced here, making the domain independently testable.

The domain is organised into:
- **Entities** — objects with identity (`Board`, `Tile`, `Coin`, `Piece`)
- **Value Objects** — immutable objects compared by value (`Position`, `Lineup`)
- **Enums** — typed constants (`CoinType`, `MovementType`, `EntryPointType`, `GameStatus`, `TurnPhase`)
- **Exceptions** — domain rule violations (`DomainException`)
- **Obstacles** — board obstacles (`Rock`, `Lake`, `Fence`)
- **Events** — domain events raised by aggregates (`GameStarted`, `GameEnded`, `TurnPhaseAdvanced`)

## Key Concepts

| Term | Definition |
|------|-----------|
| **Domain invariant** | A rule that must always hold within the domain; violations throw `DomainException` |
| **Value object** | An immutable type with no identity; equality is based on its properties |
| **Entity** | An object with a unique identity that persists across state changes |
| **Aggregate** | An entity that acts as the consistency boundary for a cluster of related objects |

---

## Public API Reference

### `DomainException`

**Namespace:** `ScrambleCoin.Domain.Exceptions`

Thrown whenever a domain invariant is violated. All domain code throws this exception — callers should catch it to handle business-rule errors.

| Member | Type | Description |
|--------|------|-------------|
| `DomainException(string message)` | constructor | Creates an exception with the given message |
| `DomainException(string message, Exception inner)` | constructor | Wraps an inner exception |

**Inherits from** `System.Exception`.

```csharp
try
{
    var pos = new Position(row: -1, col: 0); // row out of bounds
}
catch (DomainException ex)
{
    Console.WriteLine(ex.Message); // "Row -1 is out of bounds. Must be between 0 and 7."
}
```

---

### `CoinType`

**Namespace:** `ScrambleCoin.Domain.Enums`

The type of a coin on the board. The underlying integer value equals the coin's point value.

| Value | Integer | Points |
|-------|---------|--------|
| `Silver` | `1` | 1 pt |
| `Gold` | `3` | 3 pts |

```csharp
var coin = new Coin(CoinType.Gold);
Console.WriteLine(coin.Value); // 3
```

---

### `Position`

**Namespace:** `ScrambleCoin.Domain.ValueObjects`

Represents a cell coordinate on the 8×8 board. Both `Row` and `Col` are validated to be in `[0, 7]` at construction time.

| Member | Type | Description |
|--------|------|-------------|
| `MinValue` | `const int` = `0` | Minimum valid row/col index |
| `MaxValue` | `const int` = `7` | Maximum valid row/col index |
| `Row` | `int` | Zero-based row index (0 = top) |
| `Col` | `int` | Zero-based column index (0 = left) |
| `Position(int row, int col)` | constructor | Throws `DomainException` if row or col is outside `[0, 7]` |
| `IsOrthogonallyAdjacentTo(Position other)` | `bool` | Returns `true` when the positions differ by exactly 1 in row XOR col |
| `IsDiagonallyAdjacentTo(Position other)` | `bool` | Returns `true` when the positions differ by exactly 1 in both row and col |
| `Equals(Position?)` | `bool` | Value equality by row and col |
| `ToString()` | `string` | Format: `"(Row, Col)"` |

Implements `IEquatable<Position>`, `==`, and `!=`.

**Throws `DomainException`** when `row < 0`, `row > 7`, `col < 0`, or `col > 7`.

```csharp
var a = new Position(3, 4);
var b = new Position(3, 5);

a.IsOrthogonallyAdjacentTo(b); // true (same row, adjacent col)
a.IsDiagonallyAdjacentTo(b);   // false
a == b;                         // false
```

## Invariants & Rules

- `Position.Row` and `Position.Col` must each be in `[0, 7]`; construction throws `DomainException` otherwise.
- `CoinType` integer values directly represent point values (Silver = 1, Gold = 3).
- `DomainException` is the single exception type used to signal domain-rule violations throughout the entire domain layer.

## Related Pages

- [Board and Tiles](Board-and-Tiles)
- [Pieces](Pieces)
- [Architecture](Architecture)
