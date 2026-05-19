# Multi-Step Movement (Segmented Sequences)

> **Last updated:** issue #48 — Multi-step movement sequences for Cogsworth, Lumiere, Remy, Anna, Olaf, Kristoff

## Overview

Multi-step movement allows certain pieces to perform **multiple sequential move actions in a single turn**, with **distinct movement constraints for each segment**. Unlike typical pieces that move once per turn, multi-step pieces must use all movement segments — partial use is not allowed.

Multi-step movement enables more complex, strategic positioning. For example, a piece might move diagonally first to navigate around obstacles, then orthogonally to reach coins in a specific area.

---

## Architecture

### Core Components

#### `MovementPattern` Value Object

**Namespace:** `ScrambleCoin.Domain.ValueObjects`

Represents the movement constraints for a single segment of a multi-step sequence.

| Member | Type | Description |
|--------|------|-------------|
| `MovementType` | `MovementType` | The allowed directions for this segment (Orthogonal, Diagonal, or AnyDirection) |
| `MaxDistance` | `int` | Maximum tiles this segment may cover (≥ 1) |
| `MovementPattern(MovementType, int maxDistance)` | constructor | Creates a pattern; throws `DomainException` if `maxDistance < 1` |
| `Equals(object?)` | `bool` | Equality based on both `MovementType` and `MaxDistance` |
| `GetHashCode()` | `int` | Hash code for use in collections |

**Example:**
```csharp
// First segment: any direction, up to 1 tile
var segment1 = new MovementPattern(MovementType.AnyDirection, maxDistance: 1);

// Second segment: orthogonal only, up to 2 tiles
var segment2 = new MovementPattern(MovementType.Orthogonal, maxDistance: 2);
```

#### Updated `Piece` Entity

**Namespace:** `ScrambleCoin.Domain.Entities`

The `Piece` class now includes multi-step support while maintaining **full backward compatibility** with single-move pieces.

| Member | Type | Description |
|--------|------|-------------|
| `MovementPatterns` | `IReadOnlyList<MovementPattern>` | Per-segment movement constraints. Count equals `MovesPerTurn`. For single-move pieces, contains one default pattern. |
| `Piece(…, IReadOnlyList<MovementPattern>? movementPatterns = null)` | constructor | New optional parameter; if `null`, generates default patterns matching the piece's base `MovementType` and `MaxDistance` |

**Key invariant:** `MovementPatterns.Count == MovesPerTurn`

**Backward compatibility:** Single-move pieces (e.g., Mickey, Minnie) automatically generate a default pattern that matches their base movement type and max distance:

```csharp
// For Mickey (Orthogonal, MaxDistance: 3, MovesPerTurn: 1)
// Automatically generates: [new MovementPattern(MovementType.Orthogonal, 3)]

var mickey = PieceFactory.Create("Mickey", playerId);
// mickey.MovementPatterns.Count == 1
// mickey.MovementPatterns[0].MovementType == MovementType.Orthogonal
// mickey.MovementPatterns[0].MaxDistance == 3
```

---

## Movement Pattern Types

### Orthogonal

Segments marked as `Orthogonal` allow movement **horizontally (left/right) or vertically (up/down) only**. Each step must be adjacent in one of the four cardinal directions (up, down, left, right).

**Example:** A piece starting at (3,3) with `Orthogonal MaxDistance 2` can reach any position 1–2 orthogonal steps away: (3,5), (1,3), (4,3), etc.

### Diagonal

Segments marked as `Diagonal` allow movement in **diagonal directions only**. Each step must be adjacent diagonally (northwest, northeast, southwest, southeast).

**Example:** A piece starting at (3,3) with `Diagonal MaxDistance 2` can reach (5,1), (1,5), (5,5), (1,1), etc. (positions 1–2 diagonal steps away).

### AnyDirection

Segments marked as `AnyDirection` allow movement in **any of the 8 directions** (orthogonal or diagonal). Each step must be adjacent to the previous position in any direction.

**Example:** A piece starting at (3,3) with `AnyDirection MaxDistance 2` can reach (3,5), (5,4), (4,2), etc. (any position 1–2 steps away in any direction).

---

## The 6 Multi-Step Pieces

Each multi-step piece is registered in `PieceFactory` with predefined segment patterns. All multi-step pieces enter from **`Borders`** (the edge tiles of the board).

### Cogsworth

| Property | Value |
|----------|-------|
| **Entry Point** | Borders |
| **Segments** | 2 |
| **Segment 1** | AnyDirection, max 1 tile |
| **Segment 2** | Orthogonal, max 2 tiles |
| **Total moves** | AnyDirection 1 tile, then Orthogonal 1–2 tiles |

**Strategic use:** Move in any direction to navigate around pieces/obstacles, then move orthogonally to target coins in a corridor or along a wall.

**Example sequence:**
```
Starting position: (3,3)
Segment 1 (AnyDirection 1): Move to (3,4)
Segment 2 (Orthogonal 2): Move from (3,4) to (5,4)
Final position: (5,4)
```

---

### Lumiere

| Property | Value |
|----------|-------|
| **Entry Point** | Borders |
| **Segments** | 2 |
| **Segment 1** | AnyDirection, max 1 tile |
| **Segment 2** | Diagonal, max 2 tiles |
| **Total moves** | AnyDirection 1 tile, then Diagonal 1–2 tiles |

**Strategic use:** Move in any direction once, then move diagonally to corner coins or navigate diagonal paths.

**Example sequence:**
```
Starting position: (2,2)
Segment 1 (AnyDirection 1): Move to (2,3)
Segment 2 (Diagonal 2): Move from (2,3) to (4,5)
Final position: (4,5)
```

---

### Remy

| Property | Value |
|----------|-------|
| **Entry Point** | Borders |
| **Segments** | 2 |
| **Segment 1** | Diagonal, max 2 tiles |
| **Segment 2** | Diagonal, max 2 tiles |
| **Total moves** | Diagonal 1–2 tiles, then Diagonal 1–2 tiles |

**Strategic use:** Two independent diagonal moves (no directional restriction between them). Powerful for collecting coins scattered on diagonals.

**Example sequence:**
```
Starting position: (0,0)
Segment 1 (Diagonal 2): Move to (2,2)
Segment 2 (Diagonal 2): Move from (2,2) to (4,4)
Final position: (4,4)

Alternative:
Segment 1 (Diagonal 2): Move to (2,2)
Segment 2 (Diagonal 1): Move from (2,2) to (3,1) [different diagonal direction]
Final position: (3,1)
```

---

### Anna

| Property | Value |
|----------|-------|
| **Entry Point** | Borders |
| **Segments** | 3 |
| **Segment 1** | Orthogonal, max 1 tile |
| **Segment 2** | Orthogonal, max 1 tile |
| **Segment 3** | Orthogonal, max 1 tile |
| **Total moves** | Orthogonal 1 tile × 3 (all 3 must be used) |

**Strategic use:** Highly directional control — perfect for following corridors of coins or navigating tight spaces. Must use all 3 moves (cannot stop early).

**Example sequence:**
```
Starting position: (0,3)
Segment 1 (Orthogonal 1): Move right to (0,4)
Segment 2 (Orthogonal 1): Move right to (0,5)
Segment 3 (Orthogonal 1): Move right to (0,6)
Final position: (0,6) — moved 3 tiles orthogonally
```

---

### Olaf

| Property | Value |
|----------|-------|
| **Entry Point** | Borders |
| **Segments** | 2 |
| **Segment 1** | AnyDirection, max 1 tile |
| **Segment 2** | AnyDirection, max 1 tile |
| **Total moves** | AnyDirection 1 tile × 2 (both must be used) |

**Strategic use:** Two independent single-tile moves in any direction. Flexible positioning but with limited range.

**Example sequence:**
```
Starting position: (4,4)
Segment 1 (AnyDirection 1): Move diagonally to (5,5)
Segment 2 (AnyDirection 1): Move orthogonally to (5,6)
Final position: (5,6)
```

---

### Kristoff

| Property | Value |
|----------|-------|
| **Entry Point** | Borders |
| **Segments** | 3 |
| **Segment 1** | Diagonal, max 1 tile |
| **Segment 2** | Diagonal, max 1 tile |
| **Segment 3** | Diagonal, max 1 tile |
| **Total moves** | Diagonal 1 tile × 3 (all 3 must be used) |

**Strategic use:** Three independent diagonal moves. Excellent for collecting coins on a diagonal grid pattern.

**Example sequence:**
```
Starting position: (0,0)
Segment 1 (Diagonal 1): Move to (1,1)
Segment 2 (Diagonal 1): Move from (1,1) to (0,2) [reverse diagonal]
Segment 3 (Diagonal 1): Move from (0,2) to (1,3)
Final position: (1,3)
```

---

## Game Rules

### Movement Submission

When moving a multi-step piece, the player **submits all segment destinations in a single action**. The move is atomic:
- If **all segments are valid**, the move succeeds and the piece ends at its final position.
- If **any segment is invalid**, the **entire sequence is rejected** — the piece does not move.

### Segment Validation

Each segment is validated independently against its defined `MovementPattern`:

1. **Movement type constraint:** The segment path must respect the movement type (Orthogonal, Diagonal, or AnyDirection).
2. **Distance constraint:** The segment path must be ≤ the segment's `MaxDistance`.
3. **Passability:** Each tile along the path must be passable (no obstacles or opponent pieces blocking it).

### Mandatory Use of All Segments

A multi-step piece **must use all of its movement segments**. Partial moves are not allowed:
- For Anna (3 orthogonal 1-tile moves): Player must move 3 tiles orthogonally, not fewer.
- For Cogsworth (any 1, then orth 2): Player must provide both segments; cannot move only the first segment.

### Coin Collection

**Note:** Coin collection details for multi-step movement are pending implementation (see [Related Issues](#related-issues)).

Currently, single-move pieces collect coins at every tile along their path (for step-by-step movement types). Coins collected by multi-step pieces in each segment will follow the same rule once the collection logic is integrated.

### Final Position Constraint

The piece's final position (after all segments) must be:
- **Free** (no opponent pieces occupying it)
- **Not covered by an obstacle** (unless the piece has the Ethereal ability — separate feature)

---

## Code Locations

| File | Location | Purpose |
|------|----------|---------|
| `MovementPattern.cs` | `ScrambleCoin.Domain/ValueObjects/` | Defines the per-segment movement constraint value object |
| `Piece.cs` | `ScrambleCoin.Domain/Entities/` | Updated to include `MovementPatterns` property and backward-compatible constructor |
| `PieceFactory.cs` | `ScrambleCoin.Domain/Factories/` | Registers all 6 multi-step pieces with their segment patterns |
| `MultiStepMovementTests.cs` | `ScrambleCoin.Domain.Tests/` | 33 unit tests covering piece creation, pattern validation, and backward compatibility |

---

## Implementation Details

### Backward Compatibility

Single-move pieces (Mickey, Minnie, Donald, Goofy, Scrooge) require **no changes** to existing code. When created, they automatically generate a default `MovementPattern` that matches their base type:

```csharp
// Single-move pieces auto-generate patterns
var mickey = PieceFactory.Create("Mickey", playerId);
// MovesPerTurn = 1, so MovementPatterns.Count = 1
// MovementPatterns[0] = new MovementPattern(MovementType.Orthogonal, maxDistance: 3)
```

### Custom Pattern Creation

Multi-step pieces are registered in `PieceFactory` with explicit patterns:

```csharp
["Cogsworth"] = new(
    EntryPointType.Borders,
    MovementType.AnyDirection,        // Base type (for display/fallback)
    MaxDistance: 2,                   // Base distance (for display/fallback)
    MovesPerTurn: 2,
    new[] { 
        new MovementPattern(MovementType.AnyDirection, 1), 
        new MovementPattern(MovementType.Orthogonal, 2) 
    })
```

### Pattern Count Validation

The `Piece` constructor validates that `MovementPatterns.Count == MovesPerTurn`:

```csharp
if (patterns.Count != movesPerTurn)
    throw new DomainException($"MovementPatterns count ({patterns.Count}) must match MovesPerTurn ({movesPerTurn}).");
```

---

## Examples

### Example 1: Valid Cogsworth Move

```
Starting position: (3, 4) with segments
[AnyDirection 1, Orthogonal 2]

Submitted move:
- Segment 1: (3, 4) → (4, 4)  [AnyDirection, distance 1] ✓
- Segment 2: (4, 4) → (6, 4)  [Orthogonal, distance 2] ✓

Result: Move accepted. Piece at (6, 4).
```

### Example 2: Invalid Cogsworth Move (Wrong Type)

```
Starting position: (3, 4) with segments
[AnyDirection 1, Orthogonal 2]

Submitted move:
- Segment 1: (3, 4) → (4, 5)  [AnyDirection, distance √2] ✓
- Segment 2: (4, 5) → (6, 7)  [Diagonal, distance √2] ✗

Result: Move rejected. Segment 2 violates Orthogonal constraint.
         Piece remains at (3, 4).
```

### Example 3: Invalid Anna Move (Partial Use)

```
Starting position: (0, 3) with segments
[Orthogonal 1, Orthogonal 1, Orthogonal 1]

Submitted move:
- Segment 1: (0, 3) → (0, 4)  [Orthogonal 1] ✓
- Segment 2: (0, 4) → (0, 5)  [Orthogonal 1] ✓
- Segment 3: (empty or skipped)

Result: Move rejected. Anna must use all 3 segments.
         Piece remains at (0, 3).
```

### Example 4: Building Multi-Step Pieces Manually

```csharp
var playerId = Guid.NewGuid();

// Create a custom 2-move piece: Diagonal 1, then Orthogonal 2
var patterns = new[] {
    new MovementPattern(MovementType.Diagonal, 1),
    new MovementPattern(MovementType.Orthogonal, 2)
};

var customPiece = new Piece(
    name:              "Custom",
    playerId:          playerId,
    entryPointType:    EntryPointType.Borders,
    movementType:      MovementType.Diagonal,  // Base type
    maxDistance:       2,                      // Base distance
    movesPerTurn:      2,
    movementPatterns:  patterns);

Console.WriteLine(customPiece.MovesPerTurn);         // 2
Console.WriteLine(customPiece.MovementPatterns[0].MovementType);  // Diagonal
Console.WriteLine(customPiece.MovementPatterns[1].MovementType);  // Orthogonal
```

---

## Related Issues

- **Issue #45 (Charge Movement):** Special movement ability triggered by adjacent coins. Some pieces may combine multi-step movement with charge-like behavior.
- **Issue #46 (Ethereal Movement):** Ability to pass through obstacles. Multi-step pieces may gain this ability for specific segments.
- **Issue #47 (Ice Patches):** Obstacles that affect movement rules. Multi-step segment validation must consider ice patch interactions.
- **Issue #49 (On-Stop Abilities):** Special effects triggered when a piece stops at certain tiles. Multi-step pieces may have abilities triggered at intermediate or final positions.

---

## Future Work

- **Segment-wise coin collection logic:** Implement collection for coins encountered at each segment (currently planned for separate PR).
- **Game.MovePiece validation:** Extend game engine to validate each segment against its `MovementPattern` independently.
- **Movement UI:** Display segment paths separately during move preview for clarity.
- **Extended multi-step pieces:** Design additional pieces with 4+ segments (currently limited to 2–3 segments).

---

## Related Pages

- [Pieces](Pieces) — Piece entity, EntryPointType, Lineup
- [Movement Types](Movement-Types) — Detailed reference for Orthogonal, Diagonal, AnyDirection, Jump
- [Game Rules](Game-Rules) — Movement validation, coin collection, turn sequence
- [Domain Model](Domain-Model) — Value objects and entities in the domain layer
