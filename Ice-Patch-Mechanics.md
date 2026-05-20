# Ice Patch Mechanics — Technical Reference

> **Last updated:** issue #47 — Elsa ice patches implementation and sliding logic

## Domain Model

### Storage

Ice patches are stored in the `Board` class as a `HashSet<Position>`, separate from tile occupants:

```csharp
private readonly HashSet<Position> _icePatches = [];
```

This design ensures O(1) lookup time and idempotent insertion (placing ice on the same tile twice has no effect).

### Public API

#### Board Class Methods

```csharp
/// <summary>
/// Returns <c>true</c> if <paramref name="position"/> currently has an ice patch.
/// </summary>
public bool HasIcePatch(Position position) => _icePatches.Contains(position);

/// <summary>
/// Adds an ice patch to <paramref name="position"/> (idempotent).
/// If the position already has ice, this is a no-op.
/// </summary>
/// <exception cref="DomainException">If position is out of bounds.</exception>
public void PlaceIcePatch(Position position) => _icePatches.Add(position);

/// <summary>
/// Returns a read-only set of all positions currently covered by ice.
/// </summary>
public IReadOnlySet<Position> GetIcePatches() => (IReadOnlySet<Position>)_icePatches;

/// <summary>
/// Clears all ice patches from the board (used for testing only).
/// </summary>
public void ClearIcePatches() => _icePatches.Clear();
```

#### Piece Class

```csharp
/// <summary>
/// Returns <c>true</c> if this piece is Elsa (identified by name).
/// Elsa pieces leave ice patches on tiles they pass through during movement.
/// </summary>
public bool IsElsa => Name.Equals("Elsa", StringComparison.OrdinalIgnoreCase);
```

## Movement Integration

### When Ice is Checked

Ice patch sliding is checked **only after a piece lands** on a tile during movement. The flow differs by movement type:

#### 1. Orthogonal / Diagonal / AnyDirection (Step-by-step Movement)

**Location in code:** `Game.MovePiece()` lines 940–1007 (non-Jump else block)

```
For each step in the move:
  1. Move piece to next position
  2. Collect coins at position
  3. → [CHECK ICE] ← if HasIcePatch(currentPosition): ApplyIcePatchSlide()
```

**Code flow:**
```csharp
// Simplified pseudocode
foreach (var step in moveSegment.Steps)
{
    // Move piece to step
    Board.RemovePiece(segFrom);
    Board.PlacePiece(step, piece);
    segFrom = step;
    
    // Collect coins
    if (Board.GetTile(step).AsCoin is not null)
        /* collect coin */;
    
    // Apply ice patch slide if present
    if (Board.HasIcePatch(step) && !piece.IsJump)
    {
        var slidePosition = ApplyIcePatchSlide(step, previousStep, playerId, pieceId);
        Board.RemovePiece(step);
        Board.PlacePiece(slidePosition, piece);
        segFrom = slidePosition;  // Continue from slide position
    }
}
```

#### 2. Ethereal Movement

**Location in code:** `Game.MovePiece()` lines 806–858 (ethereal block)

Same as step-by-step, but Ethereal pieces also slide on ice (they are not Jump pieces):

```
For each ethereal step:
  1. Move piece to next position (through obstacles/pieces if intermediate)
  2. Collect coins at position
  3. → [CHECK ICE] ← if HasIcePatch(currentPosition): ApplyIcePatchSlide()
  4. Continue ethereal sequence from slide position
```

#### 3. Charge Movement

**Location in code:** `Game.MovePiece()` lines 772–802 (charge block)

Ice is checked **after** the Charge completes:

```
1. Calculate charge slide (until blocked)
2. Move piece to final charge position
3. Collect coins along charge path
4. → [CHECK ICE] ← if HasIcePatch(finalChargePosition): ApplyIcePatchSlide()
```

**Code flow:**
```csharp
// Charge slides until blocked
var chargeEndPosition = /* calculate final position after slide */;
Board.RemovePiece(chargeStartPosition);
Board.PlacePiece(chargeEndPosition, piece);

// Collect coins along charge path
/* for each position in charge path: collect coins */;

// Apply ice patch slide AFTER charge completes
if (Board.HasIcePatch(chargeEndPosition) && !piece.IsJump)
{
    var slidePosition = ApplyIcePatchSlide(
        chargeEndPosition,
        chargeDirectionFrom,  // Previous position (for direction calculation)
        playerId,
        pieceId);
    Board.RemovePiece(chargeEndPosition);
    Board.PlacePiece(slidePosition, piece);
}
```

#### 4. Jump Movement

**Location in code:** `Game.MovePiece()` lines 862–900 (jump block)

**No ice interaction.** Jump pieces teleport to destination and are not affected by ice:

```csharp
// Jump teleports directly to destination
// No step-by-step movement, no ice checking
Board.RemovePiece(currentPosition);
Board.PlacePiece(destination, piece);
// Collect coin at destination only
```

### Sliding Helper Method

**Location in code:** `Game.ApplyIcePatchSlide()` lines 1253–1290

```csharp
/// <summary>
/// Applies an ice patch slide to a piece that has landed on an ice patch.
/// 
/// When a non-Jump piece lands on an ice patch, it slides one additional tile in the 
/// direction of travel (calculated from the previous position). If the slide is blocked
/// by a fence, obstacle, piece, or board edge, the piece stays at the ice patch position.
/// </summary>
/// <param name="currentPosition">Current position of the piece (on the ice patch).</param>
/// <param name="previousPosition">Position before landing on the ice patch (used to calculate direction).</param>
/// <param name="playerId">Player ID (for scoring).</param>
/// <param name="pieceId">Piece ID (for events).</param>
/// <returns>The final position after slide (or ice patch position if blocked).</returns>
private Position ApplyIcePatchSlide(
    Position currentPosition,
    Position previousPosition,
    Guid playerId,
    Guid pieceId)
{
    // 1. Calculate the direction vector from previous to current position
    var rowDelta = Math.Sign(currentPosition.Row - previousPosition.Row);
    var colDelta = Math.Sign(currentPosition.Col - previousPosition.Col);
    
    // 2. Calculate the target position for the slide (one tile in same direction)
    var slideRow = currentPosition.Row + rowDelta;
    var slideCol = currentPosition.Col + colDelta;
    
    // 3. Check if the slide would go out of bounds
    if (slideRow < 0 || slideRow >= Board.Size || slideCol < 0 || slideCol >= Board.Size)
        return currentPosition; // Out of bounds: blocked
    
    var slideTarget = new Position(slideRow, slideCol);
    
    // 4. Check if the slide is blocked by a fence
    if (!Board.IsPassable(currentPosition, slideTarget))
        return currentPosition; // Blocked by fence or obstacle
    
    // 5. Check if the slide target is occupied by a piece
    var slideTile = Board.GetTile(slideTarget);
    if (slideTile.AsPiece is not null)
        return currentPosition; // Blocked by piece
    
    // 6. The slide is valid. Collect any coin at the slide destination.
    var coin = slideTile.AsCoin;
    if (coin is not null)
    {
        slideTile.ClearOccupant();
        AddScore(playerId, coin.Value);
        _domainEvents.Add(new CoinCollected(
            Id, TurnNumber, playerId, pieceId, slideTarget,
            coin.CoinType, coin.Value, DateTimeOffset.UtcNow));
    }
    
    // 7. Return the slide destination (caller will move piece there)
    return slideTarget;
}
```

**Key points:**
- Direction is calculated as `Math.Sign(delta)`, so diagonals work correctly (e.g., `(2, 2)` → `(1, 1)`)
- Slide is blocked by: bounds, fences, pieces, or obstacles (checked via `Board.IsPassable()`)
- Coins at slide destination are collected and scored
- The method returns a position; the caller moves the piece to that position

### Elsa Ice Patch Placement

**Location in code:** `Game.PlaceElsaIcePatches()` lines 1296–1304

```csharp
/// <summary>
/// Places ice patches on all intermediate positions that Elsa passed through.
/// Excludes the starting position and the final destination.
/// </summary>
/// <param name="startPosition">The position where the move began (not included).</param>
/// <param name="fullPath">All visited positions in order (excluding start, but including final destination).</param>
private void PlaceElsaIcePatches(Position startPosition, IReadOnlyList<Position> fullPath)
{
    // Ice patches are placed on all positions except the final destination.
    // fullPath contains the visited positions in order (not including the starting position).
    for (var i = 0; i < fullPath.Count - 1; i++)
    {
        Board.PlaceIcePatch(fullPath[i]);
    }
}
```

**Callsite:** `Game.MovePiece()` lines 1038–1048

```csharp
// If the piece is Elsa, place ice patches on all intermediate positions
if (piece.IsElsa)
{
    PlaceElsaIcePatches(moveSegment.From, fullPathTaken);
}
```

**Path construction:** The `fullPathTaken` is built during movement:
- For step-by-step movement: accumulated as each step is taken
- For Charge: calculated as the full charge path (from start to final blocked position)
- For Jump: only contains the destination (so no intermediate ice is placed — Jump doesn't move through tiles)

## Interaction with Other Mechanics

### Coin Collection Order

When a piece lands on ice:
1. **Coin at landing position** is collected first
2. **Slide occurs**
3. **Coin at slide destination** is collected (if any)

### Multi-Move Pieces

For multi-move pieces (e.g., Anna with 3 Orthogonal moves):
- Each move is independent
- Ice sliding happens within each move
- The slide **does not consume** a move action
- Example: Anna moves 1, slides for free, moves 2, moves 3 — all 3 moves are used

### Charge Pieces

Charge pieces have special interaction:
- **Charge happens first:** Piece slides in chosen direction until blocked
- **Ice check happens after:** If final charge position is on ice, slide once more
- **Possible early termination:** If the ice slide lands on another piece, that's the final position (Charge is already complete)

Example:
```
Charge piece at (3,3), chooses to slide east
Path: (3,3) → (3,4) → (3,5) [BLOCKED by obstacle]
Final charge position: (3,4)
Ice patch at (3,4)
Slide target: (3,5) [but that's blocked]
Final position: (3,4) [stays at ice patch]

OR

Ice patch at (3,4), slide target would be (3,5) [free]
Final position: (3,5) [slides to free tile]
```

### Events

When ice sliding occurs and coins are collected, a `CoinCollected` event is published:

```csharp
_domainEvents.Add(new CoinCollected(
    Id,                    // Game ID
    TurnNumber,           // Current turn
    playerId,             // Player who collected
    pieceId,              // Piece ID
    slideTarget,          // Position of collection
    coin.CoinType,        // Silver/Gold
    coin.Value,           // 1 or 3
    DateTimeOffset.UtcNow // Timestamp
));
```

## Testing Strategy

### Unit Tests

**File:** `tests/ScrambleCoin.Domain.Tests/IcePatchesTests.cs` (37 tests)

- ✅ Ice patch storage (add, check, list, clear)
- ✅ Elsa identification (`IsElsa` property)
- ✅ Ice placement on intermediate tiles (excluding start/end)
- ✅ Ice placement for different move distances
- ✅ Ice patches persist across multiple moves
- ✅ Slide direction calculation (all 8 directions)
- ✅ Slide blocking: board edges
- ✅ Slide blocking: fences
- ✅ Slide blocking: pieces
- ✅ Slide blocking: obstacles (rocks/lakes)
- ✅ Coin collection during slide
- ✅ Multiple pieces on ice (no cascading)

**File:** `tests/ScrambleCoin.Domain.Tests/IceSlidingTests.cs` (additional ice sliding tests)

- ✅ Non-Jump pieces slide
- ✅ Jump pieces do not slide
- ✅ Ethereal pieces slide
- ✅ Charge pieces slide after completion
- ✅ Coin collection during slide for all piece types

### Integration Tests

**File:** `tests/ScrambleCoin.Application.Tests/IcePatchMovementIntegrationTests.cs` (13 tests)

- ✅ Full move command flow with ice patches
- ✅ Repository persistence of ice patches across game state snapshots
- ✅ Event publishing (PieceMoved, CoinCollected)
- ✅ Multi-player scenarios (both players on same ice)
- ✅ Ice patches in board state API response
- ✅ All piece types tested (Elsa, Orthogonal, Jump, Charge, Ethereal)

## Performance Considerations

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| Ice patch lookup (`HasIcePatch`) | O(1) | HashSet lookup |
| Add ice patch (`PlaceIcePatch`) | O(1) average | HashSet insertion |
| Get all patches (`GetIcePatches`) | O(1) | Return read-only reference |
| Slide validation (5 checks) | O(1) | Bounds check, passability, occupancy |
| **Per-move cost** | O(#steps) | Constant-factor operations per step |

**Memory footprint:**
- 8×8 board = max 64 ice patches
- Each `Position` = 4 bytes (two ints)
- Max memory: 256 bytes (negligible)

## Known Limitations & Future Enhancements

### Current Limitations

1. **No ice removal mechanic** — Patches persist for the entire game
   - Future: Could add ability for opponent to remove patches (e.g., Elsa has "melt" action)

2. **No cascading slides** — A piece slides once, even if landing on another patch
   - Future: Could enable cascading for strategic depth (piece on ice → slides → lands on another ice → slides again)

3. **No visual effects** — Ice represented in board state JSON only
   - Future: Render ice tiles as visual overlay in spectator UI

4. **No partial obstruction** — A piece completely blocks a slide (no "push through")
   - Future: Could add mechanics where certain pieces push others along ice

5. **Direction calculation uses `Math.Sign`** — Works for all 8 directions but assumes orthogonal/diagonal only
   - Limitation: Movement types beyond 8 directions would need different calculation (unlikely in current game)

### Possible Future Enhancements

- **Ice variants:** Different ice types with variable slide distances (e.g., "thick ice" slides 2 tiles, "thin ice" slides 1)
- **Elsa mechanics expansion:** Elsa could remove her own ice, or have limited ice budget per game
- **Interactive ice:** Ice could trigger effects (e.g., swap pieces, freeze piece for 1 turn)
- **Cascade mechanics:** Sliding onto another ice patch triggers another slide (adds complexity but more interesting)

## Related Pages

- [Piece Movement — Elsa](Piece-Movement-Elsa) — Public guide for bot developers
- [Movement Types](Movement-Types) — Overview of movement and ice patch effects
- [Game Rules](Game-Rules) — Game aggregate and movement validation
