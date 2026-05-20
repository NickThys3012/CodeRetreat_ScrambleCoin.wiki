# Multi-Step Movement Mechanics — Technical Reference

> **Last updated:** issue #48 — Implementation details and code walkthrough

## Overview

This page provides deep technical details on how multi-step movement is implemented in the domain layer. For a developer-friendly guide, see [Piece Movement Multi-Step](Piece-Movement-Multi-Step).

---

## Domain Model

### Per-Segment Metadata on Piece

The `Piece` entity stores segment-specific movement constraints using two optional properties:

```csharp
public sealed class Piece
{
    // Existing properties
    public int MovesPerTurn { get; }               // Number of segments (1 = single-move)
    public MovementType MovementType { get; }      // Fallback for segments
    public int MaxDistance { get; }                // Fallback for segments
    
    // NEW: Per-segment movement constraints
    public IReadOnlyList<MovementType>? SegmentMovementTypes { get; private set; }
    public IReadOnlyList<int>? SegmentMaxDistances { get; private set; }
    
    // NEW: Accessor methods (fallback pattern)
    public MovementType GetSegmentMovementType(int segmentIndex)
    {
        if (SegmentMovementTypes != null && segmentIndex < SegmentMovementTypes.Count)
            return SegmentMovementTypes[segmentIndex];
        return MovementType;  // Fallback to primary
    }
    
    public int GetSegmentMaxDistance(int segmentIndex)
    {
        if (SegmentMaxDistances != null && segmentIndex < SegmentMaxDistances.Count)
            return SegmentMaxDistances[segmentIndex];
        return MaxDistance;  // Fallback to primary
    }
    
    // NEW: Setter methods (called by PieceFactory)
    public void SetSegmentMovementTypes(params MovementType[] types)
    {
        if (types != null && types.Length > 0)
            SegmentMovementTypes = types.ToList().AsReadOnly();
    }
    
    public void SetSegmentMaxDistances(params int[] distances)
    {
        if (distances != null && distances.Length > 0)
            SegmentMaxDistances = distances.ToList().AsReadOnly();
    }
}
```

### Backward Compatibility

Single-move pieces (Mickey, Minnie, etc.) work without modification:
- `SegmentMovementTypes` is `null` → `GetSegmentMovementType(0)` returns `piece.MovementType`
- `SegmentMaxDistances` is `null` → `GetSegmentMaxDistance(0)` returns `piece.MaxDistance`
- `MovesPerTurn` defaults to 1

### PieceFactory Definitions

All 6 multi-step pieces are registered in `PieceFactory.cs` with segment constraints in a private `PieceTemplate` record:

```csharp
private sealed record PieceTemplate(
    EntryPointType EntryPointType,
    MovementType MovementType,
    int MaxDistance,
    int MovesPerTurn,
    MovementType[]? SegmentTypes = null,
    int[]? SegmentMaxDistances = null);

private static readonly IReadOnlyDictionary<string, PieceTemplate> Catalogue =
    new Dictionary<string, PieceTemplate>
    {
        ["Cogsworth"] = new(
            EntryPointType.Borders, MovementType.AnyDirection, 1, 2,
            SegmentTypes: new[] { MovementType.AnyDirection, MovementType.Orthogonal },
            SegmentMaxDistances: new[] { 1, 2 }),
        
        ["Lumiere"] = new(
            EntryPointType.Borders, MovementType.AnyDirection, 1, 2,
            SegmentTypes: new[] { MovementType.AnyDirection, MovementType.Diagonal },
            SegmentMaxDistances: new[] { 1, 2 }),
        
        ["Remy"] = new(
            EntryPointType.Borders, MovementType.Diagonal, 2, 2,
            SegmentTypes: new[] { MovementType.Diagonal, MovementType.Diagonal },
            SegmentMaxDistances: new[] { 2, 2 }),
        
        ["Anna"] = new(
            EntryPointType.Borders, MovementType.Orthogonal, 1, 3,
            SegmentTypes: new[] { MovementType.Orthogonal, MovementType.Orthogonal, MovementType.Orthogonal },
            SegmentMaxDistances: new[] { 1, 1, 1 }),
        
        ["Olaf"] = new(
            EntryPointType.Anywhere, MovementType.AnyDirection, 1, 2,
            SegmentTypes: new[] { MovementType.AnyDirection, MovementType.AnyDirection },
            SegmentMaxDistances: new[] { 1, 1 }),
        
        ["Kristoff"] = new(
            EntryPointType.Borders, MovementType.Diagonal, 1, 3,
            SegmentTypes: new[] { MovementType.Diagonal, MovementType.Diagonal, MovementType.Diagonal },
            SegmentMaxDistances: new[] { 1, 1, 1 }),
    };

public static Piece Create(string pieceName, Guid playerId)
{
    if (!Catalogue.TryGetValue(pieceName, out var template))
        throw new DomainException($"Unknown piece name '{pieceName}'...");
    
    var piece = new Piece(pieceName, playerId, template.EntryPointType, 
        template.MovementType, template.MaxDistance, template.MovesPerTurn);
    
    // Apply per-segment constraints
    if (template.SegmentTypes != null && template.SegmentTypes.Length > 0)
        piece.SetSegmentMovementTypes(template.SegmentTypes);
    
    if (template.SegmentMaxDistances != null && template.SegmentMaxDistances.Length > 0)
        piece.SetSegmentMaxDistances(template.SegmentMaxDistances);
    
    return piece;
}
```

---

## Movement Validation in Game.MovePiece()

The `Game.MovePiece()` method (lines 692–900+) validates multi-step movements. Here's the key validation logic:

### Segment Count Validation (lines 731–744)

```csharp
// Validate segment count matches MovesPerTurn
if (segments.Count != piece.MovesPerTurn)
{
    // Exception: piece is completely blocked, single-move, and submitted 1 empty segment
    var allowedStuckException =
        !hasAnyValidMove &&
        piece.MovesPerTurn == 1 &&
        segments is [{ Count: 0 }];
    
    if (!allowedStuckException)
        throw new DomainException(
            $"Piece {pieceId} requires exactly {piece.MovesPerTurn} segment(s), " +
            $"but {segments.Count} were provided.");
}
```

**For multi-step pieces:**
- Anna requires `segments.Count == 3`, otherwise throws error
- Kristoff requires `segments.Count == 3`, otherwise throws error
- Cogsworth requires `segments.Count == 2`, otherwise throws error
- etc.

### Per-Segment Validation Loop (lines 748–920)

```csharp
for (var segIndex = 0; segIndex < segments.Count; segIndex++)
{
    var segment = segments[segIndex];
    
    // Get the per-segment movement type and max distance
    var segmentMovementType = piece.GetSegmentMovementType(segIndex);
    var segmentMaxDistance = piece.GetSegmentMaxDistance(segIndex);
    
    // Handle empty segment (piece blocked)
    if (segment.Count == 0)
    {
        var hasValidMoveAtCurrentPos = segmentMovementType == MovementType.Jump
            ? Board.HasAnyValidMove(currentPosition, segmentMovementType, segmentMaxDistance)
            : Board.HasAnyValidMove(currentPosition, segmentMovementType);
        
        if (hasValidMoveAtCurrentPos)
            throw new DomainException(
                $"Piece {pieceId}, segment {segIndex}: an empty segment is not allowed " +
                $"when a valid move exists.");
        continue;
    }
    
    // Switch on segment's movement type (not the primary movement type!)
    switch (segmentMovementType)
    {
        case MovementType.Orthogonal:
            ValidateOrthogonalSegment(segment, segmentMaxDistance, segIndex, pieceId);
            break;
        case MovementType.Diagonal:
            ValidateDiagonalSegment(segment, segmentMaxDistance, segIndex, pieceId);
            break;
        case MovementType.AnyDirection:
            ValidateAnyDirectionSegment(segment, segmentMaxDistance, segIndex, pieceId);
            break;
        // ... other movement types (Charge, Ethereal, Jump)
    }
    
    // Update current position for next segment
    currentPosition = segment[^1];  // Last tile in this segment
}
```

**Key points:**
- Each segment uses `piece.GetSegmentMovementType(segIndex)` — the **per-segment** type
- Each segment uses `piece.GetSegmentMaxDistance(segIndex)` — the **per-segment** distance
- The loop processes segments sequentially; each segment's start is the previous segment's end

### Distance Validation Example

For **Orthogonal segment validation** (similar pattern for other types):

```csharp
private void ValidateOrthogonalSegment(
    IReadOnlyList<Position> segment, 
    int maxDistance, 
    int segmentIndex, 
    Guid pieceId)
{
    // Segment must be within max distance
    if (segment.Count > maxDistance)
        throw new DomainException(
            $"Piece {pieceId}, segment {segmentIndex}: segment has {segment.Count} " +
            $"step(s), but max distance is {maxDistance}.");
    
    // Each step must be orthogonally adjacent
    for (int i = 0; i < segment.Count; i++)
    {
        var from = (i == 0) ? currentPosition : segment[i - 1];
        var to = segment[i];
        
        if (!from.IsOrthogonallyAdjacentTo(to))
            throw new DomainException(
                $"Piece {pieceId}, segment {segmentIndex}, step {i}: " +
                $"move from {from} to {to} is not orthogonally adjacent.");
    }
}
```

---

## Testing Strategy

### Unit Tests (Domain.Tests)

File: `MultiStepMovementTests.cs` (23 tests)

Tests cover:
- ✅ Creating multi-step pieces via PieceFactory
- ✅ SegmentMovementTypes and SegmentMaxDistances properties
- ✅ GetSegmentMovementType() and GetSegmentMaxDistance() accessor fallback
- ✅ All 6 multi-step pieces have correct segment counts
- ✅ Single-move pieces backward compatibility

Example test:
```csharp
[Fact]
public void Cogsworth_HasCorrectSegmentTypes()
{
    var cogsworth = PieceFactory.Create("Cogsworth", playerId);
    
    Assert.Equal(2, cogsworth.MovesPerTurn);
    Assert.Equal(MovementType.AnyDirection, cogsworth.GetSegmentMovementType(0));
    Assert.Equal(MovementType.Orthogonal, cogsworth.GetSegmentMovementType(1));
    Assert.Equal(1, cogsworth.GetSegmentMaxDistance(0));
    Assert.Equal(2, cogsworth.GetSegmentMaxDistance(1));
}
```

### Integration Tests (Application.Tests)

File: `MultiStepMovementIntegrationTests.cs` (16 tests)

Tests cover:
- ✅ Valid multi-step sequences for each piece
- ✅ Invalid segment types (wrong movement constraint)
- ✅ Distance exceeded per segment
- ✅ Incomplete sequences for Anna/Kristoff
- ✅ Valid empty segment (piece blocked)
- ✅ Repository persistence of moves

Example test:
```csharp
[Fact]
public async Task Cogsworth_InvalidSegment2Type_Rejected()
{
    // Move attempted: Any 1 (valid), then Diagonal 2 (invalid — must be Orthogonal)
    var segments = new List<IReadOnlyList<Position>>
    {
        new[] { new Position(2, 3) }.ToList(),      // Segment 1: valid
        new[] { new Position(3, 4) }.ToList()       // Segment 2: diagonal instead of orthogonal
    };
    
    var ex = await Assert.ThrowsAsync<DomainException>(
        () => _game.MovePiece(playerId, cogsworthId, segments));
    
    Assert.Contains("must be Orthogonal", ex.Message);
}
```

---

## Performance Considerations

- **O(1) accessor lookups:** Segment metadata stored in arrays; direct index access
- **Bounded loop:** Max 3 segments per piece; constant-time validation
- **No database queries:** Segment constraints loaded with piece; no additional queries
- **Memory overhead:** ~50 bytes per multi-step piece (two nullable list properties)

---

## Known Limitations & Design Decisions

1. **No optional segments:** Anna & Kristoff require all moves (game design intent)
2. **Segments sequential:** Cannot reorder or skip segments
3. **Atomic validation:** All segments validated; if any fail, the entire move fails
4. **Single-move submission:** Cannot submit segments incrementally
5. **No segment-specific obstacles:** Segments use shared Board state (ice patches, coins, pieces)

---

## Trace Example: Cogsworth Move

**Initial state:**
- Cogsworth at (2, 2)
- Cogsworth.MovesPerTurn = 2
- Cogsworth.SegmentMovementTypes = [AnyDirection, Orthogonal]
- Cogsworth.SegmentMaxDistances = [1, 2]

**Move submitted:**
```
segments = [
  [(2, 3)],              // Segment 1
  [(1, 3), (0, 3)]       // Segment 2
]
```

**Validation trace:**

| Step | Action | Result |
|------|--------|--------|
| 1 | Check `segments.Count (2) == piece.MovesPerTurn (2)` | ✓ Pass |
| 2 | **Segment 0 validation** | |
| 2a | Get `segmentMovementType = piece.GetSegmentMovementType(0)` → `AnyDirection` | - |
| 2b | Get `segmentMaxDistance = piece.GetSegmentMaxDistance(0)` → `1` | - |
| 2c | Check `segment[0].Count (1) ≤ maxDistance (1)` | ✓ Pass |
| 2d | Check `(2,2)` → `(2,3)` is adjacent in any direction | ✓ Pass |
| 2e | Check `(2,3)` is free (no piece/obstacle) | ✓ Pass |
| 2f | `currentPosition = (2, 3)` | - |
| 3 | **Segment 1 validation** | |
| 3a | Get `segmentMovementType = piece.GetSegmentMovementType(1)` → `Orthogonal` | - |
| 3b | Get `segmentMaxDistance = piece.GetSegmentMaxDistance(1)` → `2` | - |
| 3c | Check `segment[1].Count (2) ≤ maxDistance (2)` | ✓ Pass |
| 3d | Check `(2,3)` → `(1,3)` is orthogonal | ✓ Pass |
| 3e | Check `(1,3)` is free | ✓ Pass |
| 3f | Check `(1,3)` → `(0,3)` is orthogonal | ✓ Pass |
| 3g | Check `(0,3)` is free | ✓ Pass |
| 3h | `currentPosition = (0, 3)` | - |
| 4 | Move succeeds; Cogsworth placed at (0, 3) | ✅ Success |

---

## Related Documentation

- [Piece Movement Multi-Step](Piece-Movement-Multi-Step) — User guide for bot developers
- [Game Rules](Game-Rules) — Full movement rules
- [Piece Entity](Pieces) — Piece class documentation
