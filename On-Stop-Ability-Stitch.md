# On-Stop Ability — Stitch (Path Destroyer)

> **Last updated:** issue #49 — Piece ability: On-stop abilities

## Piece Identity

- **Name:** Stitch
- **Character:** Disney's Stitch (from *Lilo & Stitch*)
- **Movement Type:** Orthogonal (cardinal directions only)
- **Max Distance:** 3 tiles per move
- **Entry Point:** Borders (outer edge tiles)
- **Moves Per Turn:** 1 (single move)
- **Unlock Rank:** 99

## On-Stop Ability: Destroy Fences Along Movement Path

**What it does:** When Stitch moves orthogonally, he can **pass through fences** by destroying them. For each step of movement, if a fence blocks the path, Stitch destroys the fence and continues moving.

**When it triggers:** **Step-by-step during Stitch's orthogonal movement**, not post-move. For each step, if blocked by a fence, the fence is destroyed and passage is allowed.

**Range:** Orthogonal movement path only (up, down, left, right).

**Key difference from other destroyers:**
- Most destroyers (Ralph, Pumbaa) trigger **post-move** and destroy adjacent obstacles
- Stitch triggers **during each step** of movement and destroys **obstacles on the path**
- Stitch **can pass through fences** (fence destruction is the mechanism)
- Stitch **cannot pass through rocks or lakes** (not destroyable)

---

## Ability Mechanics

### Step-by-Step Fence Destruction

For each orthogonal step Stitch attempts:

```
Current position: (2, 2)
Next step target: (2, 3) [moving right]

Check: Is movement blocked by fence?
  ├─ YES: Destroy fence(s) on the edge, allow passage
  ├─ NO: Normal step, no fence destruction
  └─ ROCK/LAKE: Cannot pass (not destroyable), movement stops
```

### Fence Detection

A fence exists on the **edge between two tiles**. For Stitch to cross from (2,2) to (2,3):
- Check for fences on the **edge between (2,2) and (2,3)**
- If present: Destroy fence(s), Stitch moves to (2,3)
- If absent: Stitch moves normally to (2,3)

### Destroyable vs. Impassable

| Obstacle | Destroyable? | Stitch Can Pass? | Result |
|----------|--------------|------------------|--------|
| Fence | ✓ Yes | ✓ Yes | Fence destroyed, Stitch passes |
| Rock | ✗ No | ✗ No | Rock blocks movement, Stitch stops |
| Lake | ✗ No | ✗ No | Lake blocks movement, Stitch stops |
| Other piece | ✗ No | ✗ No | Piece blocks movement, Stitch stops |

### Domain Events

- **`FenceDestroyed`** — One event per destroyed fence per step
  - Parameters: `(GameId, TurnNumber, Position, Timestamp)`

---

## Examples: Stitch's Ability

### Example 1: Stitch Moves Through Single Fence

Stitch moves orthogonal from (2,1) to (2,4), with a fence blocking at step 1:

```
Board state BEFORE Stitch's move:
  Columns: 0 1 2 3 4 5 6 7
Rows:
  0: . . . . . . . .
  1: . . . . . . . .
  2: . S F . . . . .   (S = Stitch at (2,1), F = fence edge between (2,1)-(2,2))
  3: . . . . . . . .

Move action: Stitch moves orthogonal right up to 3 tiles

Step 1: (2,1) → (2,2)
  - Fence blocks edge → Destroy fence ✓
  - Stitch moves to (2,2)
  - FenceDestroyed event raised

Step 2: (2,2) → (2,3)
  - No fence blocks edge
  - Stitch moves to (2,3)

Step 3: (2,3) → (2,4)
  - Player chose 3-tile move, completing

Board state AFTER Stitch's move:
  Columns: 0 1 2 3 4 5 6 7
Rows:
  0: . . . . . . . .
  1: . . . . . . . .
  2: . . S . . . . .   (Stitch at (2,4), fence removed)
  3: . . . . . . . .

Domain events:
  - PieceMoved (Stitch from (2,1) to (2,4))
  - FenceDestroyed (fence at edge removed)
```

### Example 2: Stitch Moves Through Multiple Fences

Stitch moves right through multiple fences:

```
Before:
  . S F . F . . .   (S = Stitch, F = fences on edges)
  
Stitch's path moving right:
  Step 1: (2,1) → (2,2): Fence blocks → Destroy fence, move ✓
  Step 2: (2,2) → (2,3): No fence, move ✓
  Step 3: (2,3) → (2,4): Fence blocks → Destroy fence, move ✓

After:
  . . S . . . . .   (Stitch at (2,4), both fences destroyed)

Events:
  - PieceMoved
  - FenceDestroyed (step 1)
  - FenceDestroyed (step 3)
```

### Example 3: Stitch Blocked by Rock

Stitch attempts to move through a fence, then hits a rock:

```
Before:
  . S F . R . . .   (S = Stitch, F = fence, R = rock)

Move: Stitch moves orthogonal right up to 3 tiles

Step 1: (2,1) → (2,2)
  - Fence blocks edge → Destroy fence ✓, move to (2,2)

Step 2: (2,2) → (2,3)
  - Rock at (2,3) blocks → Cannot pass (rock not destroyable)
  - Movement stops at (2,2)

After:
  . . S . R . . .   (Stitch at (2,2), fence destroyed but rock stops movement)

Player moved Stitch 1 tile (not 3) because rock blocked further movement.

Events:
  - PieceMoved (1 tile movement)
  - FenceDestroyed (fence removed at step 1)
```

### Example 4: Stitch Encounters Piece in Path

Stitch moves orthogonal and hits an opponent piece:

```
Before:
  . S . . O . . .   (S = Stitch, O = opponent piece)

Move: Stitch moves orthogonal right up to 3 tiles

Step 1: (2,1) → (2,2): No obstacle, move ✓
Step 2: (2,2) → (2,3): No obstacle, move ✓
Step 3: (2,3) → (2,4): Opponent piece at (2,4) blocks → Stop

After:
  . . . S O . . .   (Stitch at (2,3), opponent blocks further movement)

Stitch moved 2 tiles (pieces are impassable).

Events:
  - PieceMoved (2 tile movement)
```

---

## Comparison with Other Destroyers

| Aspect | Ralph | Pumbaa | Stitch |
|--------|-------|--------|--------|
| **Movement** | Orthogonal (3 tiles) | Charge (slides to obstacle) | Orthogonal (3 tiles) |
| **Ability Trigger** | Post-move | Post-move | Step-by-step |
| **Destroys Rocks?** | ✓ Yes | ✗ No | ✗ No |
| **Destroys Fences?** | ✓ Yes | ✓ Yes | ✓ Yes |
| **Destruction Scope** | Adjacent tiles (4 directions) | Adjacent tiles (8 directions) | Fences on movement path only |
| **Entry Point** | Borders | Borders | Borders |

**Stitch's unique characteristic:**
- Stitch **cannot destroy obstacles post-move** — he only destroys obstacles that **block his path**
- Ralph and Pumbaa destroy all adjacent obstacles; Stitch only destroys obstacles that impede movement
- Stitch's ability is **integrated into movement validation**, not a separate post-move phase

---

## Public API Reference

### Stitch Creation

```csharp
// Create Stitch
var stitch = PieceFactory.Create("Stitch", playerId);

// Stitch's properties
Console.WriteLine(stitch.Name);              // "Stitch"
Console.WriteLine(stitch.EntryPointType);    // EntryPointType.Borders
Console.WriteLine(stitch.MovementType);      // MovementType.Orthogonal
Console.WriteLine(stitch.MaxDistance);       // 3
Console.WriteLine(stitch.MovesPerTurn);      // 1
Console.WriteLine(stitch.IsOnBoard);         // false (until placed)
```

### Ability Execution (Internal)

The `Game.ApplyStitchAbility(from, to)` method (private) executes for each step:

```csharp
// Pseudocode: called during orthogonal movement validation
public bool ApplyStitchAbility(Position from, Position to)
{
    // Check if the move is blocked by a fence
    if (Board.IsFenceBlocked(from, to))
    {
        // Destroy all fences on the edge
        var fencesDestroyed = Board.DestroyFence(from);
        for (int i = 0; i < fencesDestroyed; i++)
        {
            _domainEvents.Add(new FenceDestroyed(
                Id, TurnNumber, from, DateTimeOffset.UtcNow));
        }
        fencesDestroyed = Board.DestroyFence(to);
        for (int i = 0; i < fencesDestroyed; i++)
        {
            _domainEvents.Add(new FenceDestroyed(
                Id, TurnNumber, to, DateTimeOffset.UtcNow));
        }

        return true; // Allow the move despite the fence
    }

    return false; // Move was passable without needing the ability
}
```

---

## Invariants & Rules

- Stitch **can pass through fences** by destroying them
- Stitch **cannot pass through rocks or lakes** (not destroyable)
- Stitch **cannot pass through pieces** (other pieces block movement)
- Fence destruction is **mandatory** if a fence blocks the path
- Fence destruction is **integrated into movement validation**, not a separate ability phase
- Stitch **can move orthogonally up to 3 tiles** (standard orthogonal movement rules apply)
- Destroyed fences are **immediately removed** from the board
- Each destroyed fence raises a **separate `FenceDestroyed` event**
- Stitch **cannot destroy multiple fences on the same edge** (only 1–2 fences per edge, destroyed as a unit)

---

## Interaction with Other Mechanics

### Coin Collection

Stitch collects coins at each tile he passes through (standard orthogonal rules):
- Step 1: Collect coins at destination tile (if any)
- Step 2: Collect coins at destination tile (if any)
- Step 3: Collect coins at destination tile (if any)

Fence destruction doesn't affect coin collection.

### Multi-tile Movement (Single Move)

Stitch moves **up to 3 tiles** in a single move action. The player chooses the distance (1, 2, or 3 tiles):
- If blocked before reaching the chosen distance, Stitch stops at the blockage
- Fences are destroyed along the way, but rocks/lakes/pieces still block movement

### Piece Limit

On-stop abilities and path destruction don't bypass the 3-piece board limit.

---

## Test Coverage

### Unit Tests (`OnStopAbilitiesTests.cs`)

Test cases for Stitch's ability:

1. **Basic fence destruction** — Fence on path is destroyed, Stitch passes
2. **Multiple fences** — Multiple fences on path all destroyed
3. **Rock blocks movement** — Rock stops Stitch (fence before rock is destroyed, but rock remains)
4. **Piece blocks movement** — Piece stops Stitch
5. **No fences on path** — Normal orthogonal movement (no ability trigger)
6. **Fence destruction accuracy** — Correct number of FenceDestroyed events
7. **Coin collection** — Coins collected at each tile despite fence destruction

### Integration Tests (`OnStopAbilitiesIntegrationTests.cs`)

1. Stitch moves through fences in full game flow
2. Stitch blocked by rocks after destroying fences
3. Multiple moves across multiple turns
4. Score tracking with Stitch's movement and coin collection

---

## Strategic Implications

- **Fence-focused utility** — Stitch is specifically designed to overcome fence obstacles
- **Flexible distance** — Can move 1, 2, or 3 tiles as needed
- **Path-based** — Unlike Ralph/Pumbaa, Stitch only destroys fences that block him
- **No adjacent destruction** — Fences adjacent to Stitch's final position are NOT destroyed
- **Complements Charge pieces** — Stitch can navigate fenced areas where Pumbaa/WALL•E might be blocked

---

## Edge Cases

| Scenario | Behavior | Result |
|----------|----------|--------|
| Stitch at board edge moving outward | Cannot move off board | Move validation fails |
| Stitch next to fence moving parallel | Fence not on path | No destruction, normal move |
| Stitch with multiple fences in sequence | Each fence destroyed | All FenceDestroyed events raised |
| Stitch blocked by piece after fence | Piece stops movement | Fence destroyed, Stitch stops at piece |
| Stitch with no fences on path | Normal movement | No ability triggered, standard orthogonal |
| Stitch moving through lake (with fence) | Lake blocks (not destroyable) | Fence may be destroyed before lake, then movement stops |

---

## Domain Events

- **`FenceDestroyed`** — One per fence destroyed per step
  - Raised for fences on both the source and target edges of the crossing
  - Parameters: `(GameId, TurnNumber, Position, Timestamp)`
- **`PieceMoved`** — Standard movement event
  - Parameters: `(GameId, TurnNumber, PlayerId, PieceId, From, To, Path, Timestamp)`

---

## Related Pages

- [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities) — Overview of all 8 on-stop ability pieces
- [On-Stop Ability — Ralph](On-Stop-Ability-Ralph) — Destroyer: rocks + fences, adjacent
- [On-Stop Ability — Pumbaa](On-Stop-Ability-Pumbaa) — Destroyer: fences only, adjacent
- [On-Stop Ability — Push Pieces](On-Stop-Ability-PushPieces) — Pushers (WALL•E, Sulley, Rafiki)
- [On-Stop Ability — Scar & Daisy](On-Stop-Ability-Scar-Daisy) — Thieves
- [Movement Types](Movement-Types) — Orthogonal movement reference
- [Board and Tiles](Board-and-Tiles) — Obstacle types (rocks, fences, lakes)
- [Game Rules](Game-Rules) — Movement validation and turn sequence
