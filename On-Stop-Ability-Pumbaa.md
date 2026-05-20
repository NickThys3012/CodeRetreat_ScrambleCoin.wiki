# On-Stop Ability — Pumbaa (Fence Master)

> **Last updated:** issue #49 — Piece ability: On-stop abilities

## Piece Identity

- **Name:** Pumbaa
- **Character:** Disney's Pumbaa (from *The Lion King*)
- **Movement Type:** Charge (slides until blocked)
- **Max Distance:** 8 tiles (board width allows sliding full distance)
- **Entry Point:** Borders (outer edge tiles)
- **Moves Per Turn:** 1 (single move)
- **Unlock Rank:** 84

## On-Stop Ability: Destroy Adjacent Fences (All Directions)

**What it does:** When Pumbaa stops moving (completes his Charge), he destroys all **adjacent fences** in all 8 directions (orthogonal + diagonal). Unlike Ralph, Pumbaa does **NOT** destroy rocks.

**When it triggers:** After Pumbaa completes his Charge movement and lands on his final position.

**Range:** All 8 adjacent tiles (orthogonal + diagonal).

**Interactions:**
- Pumbaa can destroy fences that blocked his own movement path
- Destroyed fences immediately disappear from the board (domain events raised)
- Rocks adjacent to Pumbaa are **NOT** affected (fence specialist only)
- If an adjacent tile has no fence, nothing happens at that tile

---

## Ability Mechanics

### Adjacent Tile Checking

Pumbaa's position becomes the "center" and he checks all 8 neighbors:

```
        Up-Left   Up   Up-Right
           ↖      ↑      ↗
        Left ← Pumbaa → Right
           ↙      ↓      ↙
      Down-Left  Down  Down-Right
```

### Destruction Logic

For each of the 8 adjacent tiles:
1. **Check for fences** → if present, destroy them (raise `FenceDestroyed` event for each)
2. Rocks are **ignored** (not destroyed)

### Domain Events

- **`FenceDestroyed`** — One event per destroyed fence (may be multiple per tile)
  - Parameters: `(GameId, TurnNumber, Position, Timestamp)`

---

## Charge Movement Review

Before diving into Pumbaa's on-stop ability, remember that Pumbaa uses **Charge movement**:

**Charge mechanics:**
- Pumbaa chooses a direction (orthogonal: up, down, left, right)
- Pumbaa slides in that direction **until blocked** by:
  - A rock, lake, or other obstacle
  - Another piece (ally or opponent)
  - The board edge
- The distance is **automatically determined** by the first blockage
- Pumbaa **collects coins at every tile** along the slide path
- No player choice of distance (unlike Orthogonal or AnyDirection pieces)

For example, if Pumbaa charges right and encounters a rock at tile 4, Pumbaa stops at tile 3 and his Charge is complete.

---

## Public API Reference

### Pumbaa Movement and Ability

**Namespace:** `ScrambleCoin.Domain.Factories` (via `PieceFactory`)

```csharp
// Create Pumbaa
var pumbaa = PieceFactory.Create("Pumbaa", playerId);

// Pumbaa's properties
Console.WriteLine(pumbaa.Name);              // "Pumbaa"
Console.WriteLine(pumbaa.EntryPointType);    // EntryPointType.Borders
Console.WriteLine(pumbaa.MovementType);      // MovementType.Charge
Console.WriteLine(pumbaa.MaxDistance);       // 8 (maximum slide distance)
Console.WriteLine(pumbaa.MovesPerTurn);      // 1
Console.WriteLine(pumbaa.IsOnBoard);         // false (until placed)
```

### On-Stop Ability Execution

The `Game.ApplyPumbaaAbility(piece)` method (private) executes when Pumbaa completes a Charge:

```csharp
// Pseudocode: this is internal to Game.MovePiece
private void ApplyPumbaaAbility(Piece piece)
{
    var position = piece.Position!;
    var adjacentPositions = Board.GetAllAdjacentPositions(position);

    foreach (var adjacent in adjacentPositions)
    {
        // Destroy fences (not rocks)
        var fencesDestroyed = Board.DestroyFence(adjacent);
        for (int i = 0; i < fencesDestroyed; i++)
        {
            _domainEvents.Add(new FenceDestroyed(
                Id, TurnNumber, adjacent, DateTimeOffset.UtcNow));
        }
    }
}
```

---

## Invariants & Rules

- Pumbaa **always destroys adjacent fences** — the ability cannot be disabled or skipped
- Pumbaa destroys **fences ONLY** — rocks and lakes are NOT destroyed
- All **8 adjacent neighbors** are checked (orthogonal + diagonal)
- Pumbaa **can destroy fences that blocked his Charge** — he's not limited by his movement path
- Destroyed fences are **immediately removed** from the board state
- Pumbaa **cannot** destroy:
  - Rocks (despite Charge potentially being blocked by them)
  - Lakes (impassable obstacles, not destroyable)
  - Pieces (other pieces are not obstacles in this context)
- Pumbaa **has no limit** on how many fences he can destroy per turn (depends on adjacent fences)

---

## Examples

### Example 1: Pumbaa Charges and Destroys Surrounding Fences

Pumbaa charges right from (2,0), hitting a rock at (2,5) and stopping at (2,4):

```
Board state BEFORE Pumbaa's Charge:
  Columns: 0 1 2 3 4 5 6 7
Rows:
  0: . . . . . . . .
  1: F . F . . . . .   (F = Fence edges)
  2: S . X . . R . .   (S = start, X = stop (blocked by rock at (2,5)), R = rock)
  3: . . F . . . . .

Pumbaa charges right: (2,0) → (2,4) [Charge slides 4 tiles until blocked by rock]

Board state AFTER Pumbaa stops at (2,4):
Pumbaa is at (2,4). Check all 8 neighbors:
  - Up-Left (1,3): Empty
  - Up (1,4): Empty
  - Up-Right (1,5): Empty
  - Left (2,3): Empty
  - Right (2,5): Rock ← NOT destroyed (rock, not fence)
  - Down-Left (3,3): Empty
  - Down (3,4): Empty
  - Down-Right (3,5): Empty

Check for fences at all neighbors:
  - Fence edges at (1,2), (1,3), (3,2) within adjacent range: Destroyed ✓

Result:
  0: . . . . . . . .
  1: . . . . . . . .   (fences removed)
  2: . . . . P . R .   (Pumbaa at (2,4), rock remains)
  3: . . . . . . . .

Domain events raised:
  - FenceDestroyed × 3 (for each fence adjacent to Pumbaa)

Note: Rock at (2,5) remains — Pumbaa does not destroy rocks!
```

### Example 2: Pumbaa Surrounded by Fences

Pumbaa charges and stops surrounded by fences in all directions:

```
Before:
  . F . F .
  F . . . F
  F . P . F   (P = Pumbaa's final position after Charge)
  F . . . F
  . F . F .

Pumbaa at (2,2) checks all 8 neighbors:
All 8 neighbors have fences → All destroyed ✓

After ability:
  . . . . .
  . . . . .
  . . P . .   (Pumbaa at (2,2), all surrounding fences gone)
  . . . . .
  . . . . .

Domain events: FenceDestroyed × 8
```

### Example 3: Pumbaa Charges to Board Edge (No Blockage)

Pumbaa charges right from (2,0) to the board edge at (2,7) [no obstacles blocking]:

```
Before:
  . . . . . . . .
  . . . . . . . .
  S . . . . . . X   (S = start, X = stop at board edge)
  . . . . . . . .

Pumbaa charges right: (2,0) → (2,7) [Charge slides 7 tiles until board edge]

After:
  . . . . . . . .
  . . . . . . . .
  . . . . . . . P   (Pumbaa at (2,7))
  . . . . . . . .

Adjacent tiles from (2,7):
  Only in-bounds neighbors exist:
  - (1,6), (1,7) [Up neighbors]
  - (2,6) [Left neighbor]
  - (3,6), (3,7) [Down neighbors]
  - Right, Up-Right, Down-Right: Off board (not checked)

If any fences in these in-bounds neighbors: Destroyed ✓
```

### Example 4: Pumbaa Encounters Rocks (Not Destroyed)

Pumbaa charges into multiple rocks and stops:

```
Before:
  . . . . . . . .
  . R . . . . . .
  S R R . . . . .   (R = rocks, S = start position)
  . R . . . . . .

Pumbaa charges right: (2,0) → (2,2) [Charge stops when hitting rock at (2,3)]

After:
  . . . . . . . .
  . . . . . . . .
  . R R P . . . .   (Pumbaa at (2,2), rocks remain)
  . . . . . . . .

Adjacent to Pumbaa:
  - Rocks at (1,2), (2,1), (2,3), (3,1), (3,2) remain ← Rock not destroyed
  - Any fences in adjacent tiles would be destroyed

Result: Rocks stay, only fences are destroyed
```

---

## Comparison with Ralph

Ralph and Pumbaa are both "destroyers," but they differ significantly:

| Aspect | Ralph | Pumbaa |
|--------|-------|--------|
| **Movement** | Orthogonal (3 tiles, player chooses distance) | Charge (slides until blocked, auto distance) |
| **Adjacent Range** | 4 orthogonal neighbors | All 8 neighbors |
| **Destroys Rocks?** | ✓ Yes | ✗ No |
| **Destroys Fences?** | ✓ Yes | ✓ Yes |
| **Entry Point** | Borders | Borders |
| **Max Distance** | 3 | 8 |

**Strategic Difference:**
- Ralph is a **precision destroyer** with control over movement distance and can destroy rocks
- Pumbaa is a **Charge specialist** with automatic distance determination but only destroys fences in all directions

---

## Test Coverage

### Unit Tests (`OnStopAbilitiesTests.cs`)

Test cases for Pumbaa's ability:

1. **Basic fence destruction** — Fences adjacent to Pumbaa are destroyed
2. **No rock destruction** — Rocks adjacent to Pumbaa remain (not destroyed)
3. **All 8 directions** — Fences in all 8 adjacent tiles destroyed (if present)
4. **Multiple fences** — Multiple adjacent fences all destroyed
5. **No fences** — Pumbaa ability with no adjacent fences (no events raised)
6. **Board boundaries** — Pumbaa at board edge; only in-bounds neighbors checked
7. **Event accuracy** — Correct number of FenceDestroyed events raised

### Integration Tests (`OnStopAbilitiesIntegrationTests.cs`)

Test cases for Pumbaa in full game flow:

1. **Pumbaa Charge and destroy** — Full game flow: place Pumbaa, Charge, verify board state
2. **Coin collection during Charge** — Pumbaa collects coins while sliding, then destroys adjacent fences
3. **Blocked Charge** — Pumbaa blocked by rock/piece at certain distance, then destroys adjacent fences
4. **Multiple turns** — Pumbaa's ability works correctly across multiple turns

---

## Charge Movement Details

For detailed information about how Charge movement works, see [Charge Movement](Charge-Movement).

Key reminders for Pumbaa's Charge:
- **Direction chosen**: The player selects one of 4 orthogonal directions (up, down, left, right)
- **Slide until blocked**: Pumbaa continues until hitting an obstacle, piece, or board edge
- **Distance automatic**: The distance is determined by the first blockage, not player choice
- **Coin collection**: Every tile along the slide collects coins (if present)
- **No partial Charge**: Pumbaa must use his Charge move each turn (cannot use only part of it)

---

## Related Pages

- [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities) — Overview of all 8 on-stop ability pieces
- [On-Stop Ability — Ralph](On-Stop-Ability-Ralph) — Similar destroyer; rocks + fences, 4 directions only
- [On-Stop Ability — Stitch](On-Stop-Ability-Stitch) — Path destroyer; removes fences along movement
- [Charge Movement](Charge-Movement) — Charge movement type reference and mechanics
- [Movement Types](Movement-Types) — Movement type reference
- [Board and Tiles](Board-and-Tiles) — Obstacle types (rocks, fences, lakes)
- [Game Rules](Game-Rules) — Movement validation and turn sequence
