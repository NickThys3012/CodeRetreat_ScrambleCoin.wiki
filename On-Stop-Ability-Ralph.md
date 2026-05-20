# On-Stop Ability — Ralph (Destroyer)

> **Last updated:** issue #49 — Piece ability: On-stop abilities

## Piece Identity

- **Name:** Ralph
- **Character:** Disney's Ralph (from *Wreck-It Ralph*)
- **Movement Type:** Orthogonal (cardinal directions only)
- **Max Distance:** 3 tiles per move
- **Entry Point:** Borders (outer edge tiles)
- **Moves Per Turn:** 1 (single move)
- **Unlock Rank:** 69

## On-Stop Ability: Destroy Adjacent Obstacles

**What it does:** When Ralph stops moving (completes his move), he destroys all **adjacent rocks AND fences** in the four orthogonal directions (up, down, left, right). This removes obstacles from the board permanently.

**When it triggers:** After Ralph completes his orthogonal movement and lands on his final position.

**Range:** Only the 4 orthogonally adjacent tiles (not diagonals).

**Interactions:**
- Ralph can destroy obstacles that blocked his own movement
- Destroyed obstacles immediately disappear from the board (domain events raised)
- If an adjacent tile has no obstacle, nothing happens at that tile

---

## Ability Mechanics

### Adjacent Tile Checking

Ralph's position becomes the "center" and he checks all 4 orthogonal neighbors:

```
        Up
        ↑
    Left ← Ralph → Right
        ↓
       Down
```

### Destruction Logic

For each of the 4 adjacent orthogonal tiles:
1. **Check for a rock** → if present, destroy it (raise `RockDestroyed` event)
2. **Check for fences** → if present, destroy them (raise `FenceDestroyed` event for each)

### Domain Events

- **`RockDestroyed`** — One event per destroyed rock
  - Parameters: `(GameId, TurnNumber, Position, Timestamp)`
- **`FenceDestroyed`** — One event per destroyed fence (may be multiple per tile)
  - Parameters: `(GameId, TurnNumber, Position, Timestamp)`

---

## Public API Reference

### Ralph Movement and Ability

**Namespace:** `ScrambleCoin.Domain.Factories` (via `PieceFactory`)

```csharp
// Create Ralph
var ralph = PieceFactory.Create("Ralph", playerId);

// Ralph's properties
Console.WriteLine(ralph.Name);              // "Ralph"
Console.WriteLine(ralph.EntryPointType);    // EntryPointType.Borders
Console.WriteLine(ralph.MovementType);      // MovementType.Orthogonal
Console.WriteLine(ralph.MaxDistance);       // 3
Console.WriteLine(ralph.MovesPerTurn);      // 1
Console.WriteLine(ralph.IsOnBoard);         // false (until placed)
```

### On-Stop Ability Execution

The `Game.ApplyRalphAbility(piece)` method (private) executes when Ralph completes a move:

```csharp
// Pseudocode: this is internal to Game.MovePiece
private void ApplyRalphAbility(Piece piece)
{
    var position = piece.Position!;
    var adjacentPositions = Board.GetOrthogonallyAdjacentPositions(position);

    foreach (var adjacent in adjacentPositions)
    {
        // Destroy rocks
        if (Board.DestroyRock(adjacent))
        {
            _domainEvents.Add(new RockDestroyed(
                Id, TurnNumber, adjacent, DateTimeOffset.UtcNow));
        }

        // Destroy fences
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

- Ralph **always destroys adjacent obstacles** — the ability cannot be disabled or skipped
- Ralph destroys **both rocks AND fences** (unlike Pumbaa who only destroys fences)
- Only the **4 orthogonal neighbors** are checked (not the 4 diagonal neighbors)
- Ralph **can destroy obstacles that blocked his own movement** — he's not limited to fences/rocks he moved through
- Destroyed obstacles are **immediately removed** from the board state
- Ralph **cannot** destroy:
  - Lakes (impassable obstacles, not destroyable)
  - Pieces (other pieces are not obstacles in this context)
  - Obstacles outside the 4 orthogonal directions

---

## Examples

### Example 1: Ralph Destroys Adjacent Rock and Fence

Ralph moves orthogonal from (2,0) to (2,2), landing next to a rock and fence:

```
Board state BEFORE Ralph's move:
  Columns: 0 1 2 3 4 5 6 7
Rows:
  0: . . R . . . . .   (R = Rock at (0,2))
  1: . . . . . . . .
  2: S . X . . . . .   (S = starting pos, X = target, F = Fence edge)
  3: . F . . . . . .   (Fence below at (3,2) edge)
  4: . . . . . . . .
  5: . . . . . . . .
  6: . . . . . . . .
  7: . . . . . . . .

Ralph's move: (2,0) → (2,2) [orthogonal right 2 tiles]

Board state AFTER Ralph stops at (2,2):
Ralph is at (2,2). Check 4 orthogonal neighbors:
  - Up (0,2): Rock present → Destroyed ✓
  - Down (4,2): Empty
  - Left (2,1): Empty
  - Right (2,3): Empty

Also check for fences:
  - Fence at edge (2,2) ↔ (3,2) [south edge]: Destroyed ✓

Result:
  0: . . . . . . . .   (rock removed)
  1: . . . . . . . .
  2: . . R . . . . .   (Ralph at (2,2))
  3: . . . . . . . .   (fence removed)
  4: . . . . . . . .
  5: . . . . . . . .
  6: . . . . . . . .
  7: . . . . . . . .

Domain events raised:
  - RockDestroyed(gameId, turn, (0,2), timestamp)
  - FenceDestroyed(gameId, turn, (2,2), timestamp) [fence on south edge]
```

### Example 2: Ralph Destroys Multiple Obstacles

Ralph stops surrounded by fences and rocks:

```
Before:
  . . . . . . . .
  . R F . . . . .   (R = Rock, F = Fence edges)
  . F R F . . . .   (Ralph will move here)
  . . F . . . . .
  . . . . . . . .

Ralph at (2,2) after move:
  - Up (1,2): Rock + Fence → Both destroyed ✓
  - Down (3,2): Fence → Destroyed ✓
  - Left (2,1): Fence → Destroyed ✓
  - Right (2,3): Fence + Rock → Both destroyed ✓

After ability:
  . . . . . . . .
  . . . . . . . .   (all obstacles removed)
  . . R . . . . .   (Ralph at (2,2))
  . . . . . . . .
  . . . . . . . .

Domain events: 5 obstacles destroyed
  - RockDestroyed × 2
  - FenceDestroyed × 3
```

### Example 3: Ralph's Ability With No Adjacent Obstacles

Ralph stops in an open area:

```
Before:
  . . . . . . . .
  . . . . . . . .
  . . R . . . . .   (Ralph at (2,2))
  . . . . . . . .
  . . . . . . . .

All 4 orthogonal neighbors are empty:
  - Up (1,2): Empty
  - Down (3,2): Empty
  - Left (2,1): Empty
  - Right (2,3): Empty

Result: No destruction occurs, no domain events raised
```

---

## Comparison with Similar Pieces

### Ralph vs. Pumbaa

Both are destroyers, but with key differences:

| Aspect | Ralph | Pumbaa |
|--------|-------|--------|
| **Movement** | Orthogonal (3 tiles) | Charge (slides until blocked) |
| **Adjacent Range** | 4 orthogonal neighbors only | All 8 neighbors (orthogonal + diagonal) |
| **Destroys Rocks?** | ✓ Yes | ✗ No (fences only) |
| **Destroys Fences?** | ✓ Yes | ✓ Yes |
| **Entry Point** | Borders | Borders |

**Strategic Difference:**
- Ralph is a **precision destroyer** — he removes rocks too, making him better at clearing blocked zones
- Pumbaa is a **fence specialist** — his Charge allows sliding and his ability covers all 8 directions

---

## Test Coverage

### Unit Tests (`OnStopAbilitiesTests.cs`)

Test cases for Ralph's ability:

1. **Basic destruction** — Rock and fence adjacent to Ralph are destroyed
2. **Selective destruction** — Only rocks and fences are destroyed; other obstacles (lakes) are not
3. **Orthogonal-only** — Diagonal neighbors are NOT affected
4. **Multiple obstacles** — Multiple adjacent rocks/fences all destroyed
5. **No obstacles** — Ralph ability with no adjacent obstacles (no events raised)
6. **Board boundaries** — Ralph at board edge; only in-bounds neighbors checked
7. **Event accuracy** — Correct number and type of events raised

### Integration Tests (`OnStopAbilitiesIntegrationTests.cs`)

Test cases for Ralph in full game flow:

1. **Ralph move and destroy** — Full game flow: place Ralph, move, verify board state and events
2. **Coin collection** — Ralph collects coins while moving, then destroys obstacles
3. **Multiple turns** — Ralph's ability works correctly across multiple turns
4. **Score tracking** — Game score unaffected by obstacle destruction (only coins affect score)

---

## Invariants & Rules (Detailed)

- Ralph **must be placed on a Border tile** (outer edge: row 0, row 7, col 0, or col 7)
- Ralph **moves orthogonally only** (up/down/left/right)
- Ralph **moves up to 3 tiles per turn** (player chooses 1–3)
- Ralph **can move through pieces and empty tiles** (standard orthogonal movement)
- Ralph **cannot move through rocks or lakes** (standard obstacles block movement)
- Ralph **collects coins at each tile** during his movement path
- After Ralph **completes his move**, his on-stop ability triggers automatically
- The ability **destroys all adjacent rocks and fences** in the 4 orthogonal directions
- Destroyed obstacles **cannot be recreated** (they are permanently removed from the board)
- Ralph **has no limit** on how many obstacles he can destroy per turn (depends on adjacent obstacles)

---

## Related Pages

- [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities) — Overview of all 8 on-stop ability pieces
- [On-Stop Ability — Pumbaa](On-Stop-Ability-Pumbaa) — Similar destroyer; fences only, all 8 directions
- [On-Stop Ability — Stitch](On-Stop-Ability-Stitch) — Path destroyer; removes fences along movement path
- [Movement Types](Movement-Types) — Orthogonal movement reference
- [Board and Tiles](Board-and-Tiles) — Obstacle types (rocks, fences, lakes)
- [Game Rules](Game-Rules) — Movement validation and turn sequence
